# Summary
A solution where vendors can validate their solutions against private production data. With a system that is very resistant to exfiltration of data.

The current proposal is to have the vendor install its solution into a Azure virtual network. That network will lose all access to the internet when it gets access to the valuable data. Only remaining access trough a remote desktop like solution.  Internet will never be enabled to that network again.

Most of this project code will be setup of the sandbox, and tooling to make the life of the vendor easier given these constraints.

# High level road map.
1. Run experiments to validate critical features and reduse risks.
2. MVP/Prototype.
   * Have a opensource prof of the concept that we can use as starting point to when its needed.
   * Must at the very least have a runbook for creation, switching and deletion of sandboxes.
   * Should have some automation but may have significant (day worth) of configuration and setup.
3. Road to maturity.
   * Focus on automation, security and vendor convenience.
   * If project gains traction focus on community building.


# Business Features
## Critical Features.
Only requirements that if removed makes the whole solutions useless should be critical. Must rethink the whole project is one of the Critical requirements becomes unfeasible.
* Secure Network Jail.
* Secure Gateway/Bastion.
* Secure access to customer data.
* Users can only create whitelisted Azure resources in the correct network.
* Easy switch from open to closed.

## Hi Impact Features.
* Can create and access other Azure resources than VMs in a secure way.
* Give customer employees special access to sandbox.
* One click deploys of new sandboxes.
* Snapshot of sandbox before closing and restore from snapshot.
* Give warnings and destroy sandboxes that have lived to long.
* System for vendor to hide and encrypt the solutions from the customer.

## Nice To Have Features.
* Web Ui

# Operational Features
* Open Source and Open development
* The solutions should be low maintenance when deployed
* Continues hi quality code trough using automated testing and deployment.
* Security from day 0.

# Risks
* Escape from gateway/bastion.
* Escape thought unknown Azure feature or configuration.
* Creation of unsafe resources.
* Too hard to automate.
* Too annoying to use.
* Plan is not secure enough for data owners.
* Not what the market wants or need.

