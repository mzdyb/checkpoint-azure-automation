# Check Point Cloud Firewall on Azure with Ansible Automation Platform

This demo shows Check Point automation with Ansible Automation Platform (AAP) for the following use cases:

1. **Infrastructure as code on Azure:** It creates the resource group, spoke VNets, peering, UDRs and NSGs.
2. **Check Point provisioning and initial configuration:** It deploys a Check Point Cloud Firewall VM from
   the official ARM template in standalone mode (gateway and Security Management on one VM). Then it opens
   management access to AAP and the admin workstation, sets the Gaia hostname, DNS, NTP and static routes,
   creates the network objects and access rules defined in Git, and installs the policy on the gateway.
3. **Firewall configuration as code:** Network objects and access rules are defined in Git. After a push,
   you run an AAP workflow that applies the changes to the firewall and installs the policy.
4. **Standard changes from ServiceNow:** A simplified ServiceNow workflow for low-risk firewall rule changes
   between the spokes: one approval, no change request or CAB review. ServiceNow sends the approved request to
   Event-Driven Ansible. AAP checks the request, adds or deletes the rule, verifies, publishes and installs the
   policy, then closes the ticket.

## Architecture

```mermaid
flowchart LR
    git["Git repository<br/>playbooks, roles, data"]
    snow["ServiceNow<br/>rule request + approval"]
    subgraph aap["Ansible Automation Platform"]
        eda["Event-Driven Ansible"]
        ctl["Automation controller<br/>workflows"]
    end
    subgraph azure["Azure, resource group rg-cp-demo"]
        arm["Azure Resource Manager"]
        subgraph hub["vnet-cp-demo 172.16.0.0/16"]
            cp["cpgw01<br/>gateway + management<br/>eth0 snet-frontend 172.16.0.4, public IP<br/>eth1 snet-backend 172.16.1.4"]
        end
        s1["vnet-spoke1<br/>10.20.0.0/16"]
        s2["vnet-spoke2<br/>10.30.0.0/16"]
    end

    git -- "project sync" --> ctl
    snow -- "approved request" --> eda
    eda -- "launch rule request" --> ctl
    ctl -- "update and close ticket" --> snow
    ctl -- "build network and VM" --> arm
    ctl -- "HTTPS 443: management and Gaia API" --> cp
    s1 -- "peering, default route" --> cp
    s2 -- "peering, default route" --> cp
```

## Sources of truth

A source of truth is the place that defines the intended state of the infrastructure and its configuration.
Use cases 1, 2 and 3 use Git as the source of truth. Access rules from ServiceNow requests are defined directly in
Check Point.

| What | Source of truth |
|---|---|
| Azure, firewall settings, objects and the rules in `policy.yml` | Git |
| Rules from ServiceNow requests | Check Point (`cpgw01`) |

## Provisioning Check Point Cloud Firewall environment on Azure

The AAP workflow **checkpoint-azure - deploy Check Point Cloud Firewall environment** builds the whole
environment in Azure.

![Deploy Check Point Cloud Firewall environment](files/deploy-check-point-cloud-firewall-environment.png)

- **deploy firewall** creates `rg-cp-demo` resource group, deploys the Check Point VM from the official ARM template in
  standalone mode, and waits for the management server.
- **azure network** creates the spokes, peers them with the hub, routes spoke traffic through the firewall, and
  opens the firewall management ports only to AAP and the admin IP.
- **mgmt access** lets AAP use the management API and adds the admin workstation as a SmartConsole client.
- **fw gaia** sets the hostname, DNS, NTP and the routes to the spokes.
- **fw objects** creates the objects from `objects.yml` and publishes them.
- **fw policy** creates the rules from `policy.yml`, verifies and publishes them, and installs the policy when needed.

The job template **checkpoint-azure - teardown Check Point Cloud Firewall environment** deletes `rg-cp-demo` and
everything in it. To rebuild the environment, run the teardown, then the deploy workflow.

## Firewall configuration as code

Firewall objects and access rules are defined in Git. AAP applies them to the firewall when you run the workflow.

1. Edit `playbooks/group_vars/all/objects.yml` (networks, hosts, groups) or `policy.yml` (access rules).
2. Commit and push changes.
3. Launch the AAP automation workflow **checkpoint-azure - apply fw configuration**. Each job syncs the project
   from Git first to have the latest configuration.

   ![Apply firewall configuration](files/apply-fw-configuration.png)
   - **fw objects** applies the objects and publishes them.
   - **fw policy** applies the rules, verifies and publishes them, and installs the policy when needed.

For example, to let a jump host reach the spokes over SSH, add the host to `objects.yml`:

```yaml
  hosts:
    - name: jump-host
      ip_address: 10.20.5.10
      state: present
```

and a rule to `policy.yml` at position 2, then change the position of "Spoke to spoke" to 3:

```yaml
    - name: Jump host to spokes
      layer: Network
      position: 2
      source:
        - jump-host
      destination:
        - grp-spokes
      service:
        - ssh
      action: Accept
      track:
        type: Log
      state: present
```

- `position` is the rule number in SmartConsole.
- Every entry has a `state`. To delete a rule or an object, change its `state` to `absent` and run the workflow.
  Once it has run, you can remove the entry in Git. Check Point refuses to delete an object that a rule or group
  still uses, and the workflow changes objects before rules. To delete a rule and its objects, first delete the rule
  and run the workflow, then delete the objects and run it again.
- If a job fails, it discards its session, so nothing half-done is published. Fix the data and run it again.
- Request-driven rules in `automated-requests` are not in Git, and these jobs never touch them.

## Rule requests via ServiceNow

A requester orders the catalog item **Firewall rule request** in ServiceNow, and a member of the group Firewall
Approvers approves it. ServiceNow then sends the request to Event-Driven Ansible, which launches the AAP automation
workflow.

![Implement ServiceNow request](files/handle-firewall-rule-request.png)

- **apply rule request** checks the request, adds or deletes the rule, then verifies, publishes and installs the
  policy.
- **ticket update** writes the result to the ServiceNow request item (RITM) as a work note and closes the fulfillment
  task: Closed Complete for `added`, `deleted` and `no_change`, Closed Incomplete for `rejected` and `failed`.

A request from the catalog item adds or deletes one rule on the firewall:

- **Add:** one source and one destination (an IP address or CIDR inside the spokes), one or more `tcp/<port>` or
  `udp/<port>` services, and a business justification. The rule is named after the request number, for example
  `RITM0010016`, and the justification becomes its comment. Its objects are named after their value
  (`ip-10.20.1.0_24`, `tcp-443`).
- **Delete:** the request number (RITM) of the rule to delete. Its objects stay in Check Point.

AAP checks the request before applying it to Check Point. A wrong address or service rejects the request, and
nothing is implemented on the firewall. The work note lists the wrong addresses, or if those are fine, the wrong
services.

A request can only allow single TCP or UDP ports between addresses inside the spokes. This narrow scope makes it
a standard change in ITIL terms: the type of change is pre-approved as low risk. Anything outside this scope
(internet access, other protocols, port ranges etc.) is not a standard change, and this demo does not handle it.

**Where the rules go.** ServiceNow requests add and delete rules only inside the inline layer
`automated-requests`, under the rule **Spoke to spoke**. Git is the source of truth for every other rule. The inline
layer contains only Accept rules and its own cleanup rule, so the order of the request rules does not matter, and
new rules always go on top.

### Example: adding a rule

1. The requester orders **Firewall rule request** to let a web app in spoke 1 call an API in spoke 2 on
   `tcp/443` and `tcp/8443`.

   ![ServiceNow firewall rule request](files/rule-request-form.png)

2. After the approval, AAP adds the rule, installs the policy, and writes the result to the request item as a
   work note.

   ![Work note on the request item](files/rule-request-result.png)

3. In SmartConsole, rule `RITM0010018` is at the top of `automated-requests`, under **Spoke to spoke**. Its
   objects are named after the requested values.

   ![Rule on the firewall](files/rule-request-firewall.png)

## Author

[Michal Zdyb](https://www.linkedin.com/in/michal-zdyb-9aa4046/)

Built with assistance from [Claude Code](https://claude.com/claude-code).