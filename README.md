# Azure Network Watcher – VM Connectivity Troubleshooting

## Overview
This project documents a real troubleshooting scenario involving connectivity issues between two Azure virtual machines. I used Azure Network Watcher to investigate why traffic was failing even though the VMs appeared to be configured correctly at a high level.

The goal was to walk through the same process I would use in a production environment to isolate where the failure was occurring.

<img width="1415" height="844" alt="Nw connection troubleshoot" src="https://github.com/user-attachments/assets/0a4b2e25-abfa-4331-a897-4cfa3d042e43" />
<img width="1419" height="850" alt="Nw toubleshoot test" src="https://github.com/user-attachments/assets/eed3af3d-f946-4b80-b7bb-714be253064a" />
<img width="1419" height="920" alt="Nw connection monitor" src="https://github.com/user-attachments/assets/f484e8fa-027e-45de-a78d-8c6ab2b9dbad" />


## Tools Used
- Azure Network Watcher  
- Connection Monitor  
- Connection Troubleshoot  
- NSG Diagnostics  
- Next Hop Analysis  
- Log Analytics  

## Scenario
Two Azure virtual machines (VM1 and VM2) were deployed in the same virtual network. Despite correct IP addressing and basic configuration, connectivity tests between the VMs were failing.

At first glance, nothing obvious appeared to be misconfigured, which made this a good candidate for deeper network diagnostics.

## Troubleshooting Approach
To narrow down the issue, I worked through the problem layer by layer:

1. Set up a Connection Monitor to establish baseline round‑trip time and probe success rates.
2. Used Connection Troubleshoot to test TCP connectivity between VM1 and VM2 on port 80.
3. Validated that both outbound and inbound Network Security Group (NSG) rules were allowing the traffic.
4. Confirmed routing behavior using Next Hop diagnostics to ensure traffic was following the expected path.
5. Reviewed probe results, which showed connectivity failures even though the network path itself was reachable.

## Outcome
- NSG rules and routing were confirmed to be correctly configured.
- The issue was isolated beyond the Azure networking layer, pointing to OS‑level firewall rules or application‑level behavior.
- This ruled out Azure networking as the root cause and helped focus further troubleshooting in the right place.

## Why This Matters
This scenario reflects real‑world Azure operations work, where issues are rarely caused by a single obvious misconfiguration. It demonstrates:

- A structured, methodical troubleshooting approach  
- How to separate network‑level, OS‑level, and application‑level problems  
- Effective use of Azure‑native diagnostic tools to reduce guesswork and speed up resolution




## Next Steps

Once Azure networking was ruled out, the focus of troubleshooting would shift to the destination virtual machine itself. At that point, the question is no longer whether traffic can reach the VM, but why the VM is not accepting it.

The next steps would depend on the operating system and the service expected to handle the traffic:

### Check the Service on the VM
First, confirm that the application or service is actually running and listening on the expected port. Even if the network is configured correctly, connectivity will fail if the service is stopped, misconfigured, or bound only to localhost.

### Review OS-Level Firewall Rules
Next, inspect the host-based firewall. On Windows, this means reviewing Windows Defender Firewall rules and confirming the port is allowed for the active network profile. On Linux, this would involve checking firewall rules such as iptables, firewalld, or UFW to ensure inbound traffic is permitted. In a controlled scenario, temporarily disabling the firewall can help confirm whether it is the blocking layer.

### Validate Application Behavior
If the firewall configuration looks correct, review application logs and configuration files. Some applications restrict inbound traffic by source IP, network range, or protocol, which can cause connectivity failures even when the port is technically open.

### Re-Test and Monitor
After making any OS or application-level changes, re-run Azure Network Watcher tests to confirm successful connectivity. Connection Monitor can then be used to validate probe success rates and ensure latency remains stable over time.

By isolating Azure networking early in the process, this approach helps avoid unnecessary changes to cloud resources and keeps troubleshooting focused on the layer that actually needs attention.



## Lessons Learned

This troubleshooting exercise reinforced how valuable it is to approach cloud issues one layer at a time instead of jumping straight to conclusions. Even when a problem appears to be “network‑related,” the root cause isn’t always at the Azure networking layer.

Using Azure Network Watcher made it possible to quickly rule out NSGs and routing, which prevented unnecessary changes to cloud resources. That clarity helped narrow the focus to the virtual machine itself, where OS‑level firewall rules or application behavior are much more likely to cause silent connectivity failures.

This also highlighted how important it is to trust diagnostic tools rather than assumptions. Without validating each layer, it would have been easy to spend time rewriting NSG rules or redeploying network components that were already functioning correctly.

Overall, the biggest takeaway was that effective cloud troubleshooting is less about memorizing tools and more about applying a calm, structured process. Isolating the problem early saves time, reduces risk, and leads to faster resolution—especially in production environments where changes should be deliberate and minimal.
