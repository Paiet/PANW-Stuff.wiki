
### Site-to-site IPsec VPN: network to network
- A site-to-site IPsec VPN lets businesses extend their network resources to branch offices, home offices, and business partner sites. Organizations use site-to-site VPNs when distance makes it impractical to have direct network connections between these sites. Establishing and maintaining site-to-site VPN connections requires dedicated equipment,

### In a paragraph, define user-to-site VPN and list 3 reasons that they are used
- Palo Alto Networks allows User-to-Site VPNs through the use of its GlobalProtect Agent. The GlobalProtect agent is a small piece of software that resides on the end user's PC (Mac too). This Agent can be delivered to the user automatically via Active Directory, SMS, or Microsoft System Configuration Manager or downloaded directly from the GlobalProtect Portal. The Agent does three key things: It communicates to the GlobalProtect Portal to obtain the appropriate policy for the user. It establishes and maintains a secured connection to the nearest (fastest) Palo Alto Networks GlobalProtect Gateway. And lastly -- if you have a GlobalProtect license, it compiles a Host Information Profile (HIP) of the client device, including patch level, disk encryption, antivirus version, and a whole lot more!

### In a paragraph, identify and explain an issue that might arise with private addressing, NAT, and site-to-site VPNs
- I have a No-NAT rule on my GolbaProtect gateway due to the fact that all traffic from the inside zone to the outside zone uses source nat, so I needed a nat policy rule so that internal requests for the GP portal wouldn't get their address translated by the egress rule. I also had to move rules around to fix the order of which the fw would process rules.


GlobalProtect Agent
-------------------
The GlobalProtect agent is a small piece of software that resides on the end user's PC (Mac too). This Agent can be delivered to the user automatically via Active Directory, SMS, or Microsoft System Configuration Manager or downloaded directly from the GlobalProtect Portal. The Agent does three key things: It communicates to the GlobalProtect Portal to obtain the appropriate policy for the user. It establishes and maintains a secured connection to the nearest (fastest) Palo Alto Networks GlobalProtect Gateway. And lastly -- if you have a GlobalProtect license, it compiles a Host Information Profile (HIP) of the client device, including patch level, disk encryption, antivirus version, and a whole lot more!

GlobalProtect Portal
--------------------
The GlobalProtect Portal provides centralized management for the solution. Any Palo Alto Networks firewall can act as the portal while performing its everyday duties as a next-generation firewall. However, each GlobalProtect deployment will only have one portal at a time (this is also a single point of failure config). The portal provides three essential functions:
- It delivers the GlobalProtect Agent to users.
- It provides the GlobalProtect Agents with a list of available GlobalProtect Gateways.
- It manages the authentication certificates for the solution.
The GlobalProtect Portal, like all Palo Alto Networks, can be run as a high-availability pair to ensure high uptime and redundancy.

GlobalProtect Gateway
---------------------
The GlobalProtect Gateways are responsible for most of the actual security enforcement in the solution. Like the portal, any Palo Alto Networks firewall can be a gateway for the GlobalProtect solution. However, unlike the portal, you can leverage as many gateways simultaneously as possible, ensuring multiple potential routes between an agent and Gateway. The Gateway has three core functions: First and foremost, it performs the full breadth of next-generation firewalling functionality, including application control, threat prevention, URL filtering, user visibility, etc., on all traffic from associated GlobalProtect Agents. It also provides the end of the secure connection established by the Agent. Lastly, it receives the Host Information Profile (HIP) and enforces policies accordingly.