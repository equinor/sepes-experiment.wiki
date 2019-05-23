# Executive summary.
We believe there is a high probability that we can create secure experimentation environment on Azure where external vendor can experiment with our internal data with high control over data assets.

We create a Virtual network on Azure where we significantly reduce access when it might be contaminated by proprietary data. The only way to access a contaminated network is through a gateway service.
 
We have tested every critical part of the system as discrete components and found them acceptable for our need. But have not been able to do the engineering work to put it together as a demo solution.

# Background.
In AI and data science there is a lot of hype. The cost of testing a new digital technology is often high, or you need to transfer all or significant portion of your data to the vendor for them to demonstrate value. The consequence of this is that we could only do a few bets at great cost or open the data up with an increased business risk. With Sepes we try to find a third option.

After presenting the Sepes design concepts to internal and external stakeholders, we got confirmed that there was a great demand for something like Sepes. IT Sec did not find any obvious security flaws with the design, but that does not mean that is secured.

External vendors would be happy to accept the functionality limitations, if it meant quicker access to data, if only to look at the quality and structure while they go through a longer certification process.
Legal and Enterprise Data Management are working on new ways to streamline the approval of the data access and we hope that Sepes may be one of the options that can be helpful in this setting.

# The network.
Azure have a rich set of solutions for network security. But they are mostly focused on protecting a network from external treats. So, it’s a bit harder when the system you don’t trust is inside the network. That means that we need to be very careful what services expose to the network. Learnings we have made around Azure Virtual Network:

* There should be no way to give one Virtual machine (VM) access to two Virtual Network (VN). But it's very hard to stop a VM to connect to 2 subnets. Therefore, a pod should be its own network even if that means some extra management overhead.
* VN have a DNS service that may leak data even without internet access. This potential leakage was not tested.
* There are 3 ways to close a network:
  * Routing table.
    * Very coarse grain removal of access. 
    * May close access to storage services.
    * Was decided to be to “all or nothing”. 
  * Security groups.
    * Its easy to add and remove rulesets to a subnet.
    * Can close all ports and connections except to gateway.
    * Still only works on the address/port.
    * Looks like the best option right now.
  * Azure Firewall.
    * Super fine-grained control.
    * Hard to configure.
    * Very expensive for Sepes use case.
    * Could be used in later version to allow rest access to cloud services.

# Storage
Azures storage is mostly bounded in their Storage Account service. Also, here it’s the problem that the default direction of trust is in the wrong way. Learnings around storage:

* Service endpoints give access to azure services from inside a subnet.
* But only works on a service level.
* So even in a closed pod the user could connect to any storage account it has credentials to in the same region even on other accounts.
* There is a preview feature “service endpoint policies“ that allow you to lockdown accesses to specific storage accounts.
  * This is a critical feature for sepes. And sepes can’t be deployed to a region that misses this feature.
* Storage accounts have network firewall to only accept connection form specific subnets.

# Gateway
The gateway we have tested is Apache Guacamole. It has the raw materials we need but the UI and workflow are built for another purpose. So, will need some work to make it fit. 

* Uses a gateway server to terminate RDP VNC and/or SSH connection. Then send a video stream of the session to the user.
  * This means its not easy to dump a lot of data to a file using SSH.
* To disable copy paste you need to apply an unsupported patch.
  * The best had been that you can copy data in but not out.
  * Copy pasting from a runbook or guide is just to useful.
* We may need to contribute some changes to Guacamole if we want to use it for the final solution.

# Control panel
Sepes will need some way for vendors to self-mange sandboxes and pods. The hope is that azure can take the heavy lifting when it comes to access control.

* It is possible to create custom roles with very granular access so that vendors can use the Azure Portal for all their needs.
* A strategic use of resource groups can separate what resources are vendor own for what we as provider controls.
* We may need to create a small custom API/Service for action that vendors can trigger but should not control.
  * Creation of pods in a sandbox.
  * Closing of pods in a sandbox.
  * Deletion of pods in a sandbox.
* The creation of a control panel is not needed for an MVP version but could be convenient.
  * Control panel do not need any more access than the user that uses it.
  * It’s not a security critical piece of the infrastructure.

# Proposed next step.
We have tested the critical components of sepes separately. But to combine it into a simple prototype is bit more work that we can do as lab project. So, the next step is to find a team that can take over the development:

1. Create a working prototype based on our learnings.
   * The prototype is an MVP without a focus on security
   * Allows some holes for the sake of having something to play with.
2. Use the prototype to define:
   * Security best practice.
   * Features needed for an MVP.
   * Requirements for Sec Dev Ops.
3. Discard the prototype to start fresh with the MVP so that none of the security laziness form the prototype infects the sepes solution.
