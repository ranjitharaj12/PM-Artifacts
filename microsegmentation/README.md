The scenario: FinCo (fictional)

FinCo is a mid-size financial services company. It already runs microsegmentation on-prem and has just bought
microsegmentation solution for its cloud estate.

• Estate: about 1,200 workloads, roughly 60% in AWS and 40% in Azure. Mostly VMs, autoscaling
groups and VM scale sets, plus some managed databases.

• No agents: the platform team doesn't allow agents on most cloud workloads, so enforcement
has to be agentless.

• Existing rules: about 400 Security Groups and NSGs, written over five years by several teams.
Many broadly allow traffic within the VPC or VNet. The team can't say with confidence what
they all do.

• Ownership: the platform team owns those existing rules and won't let change,
reorder or delete them.

• Mandate: the CISO wants production isolated from dev/test, and the payments application (PCI
scope) ring-fenced, before an audit in 90 days.

• History: "The last time we tightened a security group, we took down payments for 40 minutes.
I'm not doing that again." (FinCo cloud security lead)
