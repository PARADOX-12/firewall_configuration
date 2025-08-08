# Firewall Configuration Task - Windows Defender Firewall

## Task Overview
This repository documents the process of configuring and testing basic firewall rules to allow or block network traffic using Windows Defender Firewall. The goal was to enhance system security by setting up, verifying, and documenting firewall rules that control access to specific ports and services on a Windows system.

## Objective
Configure and test basic firewall rules to block inbound traffic on a specific port (Telnet - port 23) and demonstrate understanding of network traffic filtering.

## Tools Used
- Windows Defender Firewall with Advanced Security
- Command Prompt
- Telnet Client

## Steps Performed

### Step 1: Access Windows Defender Firewall Advanced Settings
1. Opened **Control Panel** → **System and Security** → **Windows Defender Firewall**
2. Clicked **Advanced settings** to open Windows Defender Firewall with Advanced Security
3. Navigated to **Inbound Rules** to view current firewall configuration

![inbound_firewall_rules](./screenshots/inbound_rules_list.png.png)
*shows the current list of inbound firewall rules*

### Step 2: Create New Inbound Rule to Block Port 23
1. Clicked **New Rule...** in the Actions panel
2. Selected **Port** as the rule type to control connections for TCP/UDP ports

![Rule_type_selection](./screenshots/rule_type_selection.png)
*Rule type selection (Port)*

### Step 3: Configure Protocol and Port Settings
1. Chose **TCP** protocol and specified port **23** (Telnet)
2. Selected **Specific local ports** and entered port number 23

![Protocol_and_port_configuration](./screenshots/protocol_port_config.png)
*Protocol and port configuration (TCP port 23)*

### Step 4: Set Rule Action
1. Selected **Block the connection** as the action
2. This ensures all incoming connections on port 23 will be blocked

![Action_selection](./screenshots/block_action_selection.png)
*Action selection (Block the connection)*

### Step 5: Apply Rule to Network Profiles
1. Selected all network profiles for the rule to apply:
   - **Domain**: Applies when computer is connected to its corporate domain
   - **Private**: Applies when computer is connected to a private network (home/work)
   - **Public**: Applies when computer is connected to a public network location
2. All three profiles were checked to ensure comprehensive protection across all network types

![Network_profile_selection](./screenshots/profile_selection.png) 
*Network profile selection (Domain, Private, Public)*

### Step 6: Name and Complete the Rule
1. Named the rule "Block Telnet port 23" for easy identification
2. Added optional description for rule documentation
3. Clicked **Finish** to create the rule

![Rule_Naming](./screenshots/rule_naming.png)
*Rule naming and completion*

### Step 7: Test the Firewall Rule
1. Opened Command Prompt
2. Executed the command: `telnet localhost 23`
3. Connection attempt failed with message: "Could not open connection to the host, on port 23: Connect failed"
4. This confirms the firewall rule is working correctly and blocking inbound connections on port 23

![Telnet_test_connection](./screenshots/telnet_test_blocked.png) 
*Shows failed Telnet connection attempt*

### Step 8: Verify Rule Implementation
1. Returned to Windows Defender Firewall with Advanced Security
2. Verified the new rule "Block Telnet port 23" appears in the Inbound Rules list
3. Confirmed rule is enabled and properly configured

## Key Learning Outcomes

### Network Profile Significance
The firewall rule was applied to all three Windows network profiles to ensure consistent security:

- **Domain Profile**: Used when the computer is connected to a domain network (corporate environment)
- **Private Profile**: Used for trusted networks like home or workplace networks
- **Public Profile**: Used for untrusted networks like public Wi-Fi hotspots

Applying the rule to all profiles ensures that Telnet connections are blocked regardless of the network environment, providing comprehensive protection.

### How Firewall Filters Traffic
A firewall acts as a network security barrier that monitors and controls incoming and outgoing network traffic based on predetermined security rules. In this task:

1. **Packet Inspection**: The firewall examines each network packet's header information (source, destination, port, protocol)
2. **Rule Matching**: Incoming packets are compared against configured rules in order of priority
3. **Profile Context**: The active network profile determines which set of rules apply
4. **Action Execution**: When a packet matches a rule, the specified action (Allow/Block) is applied
5. **Default Behavior**: Packets that don't match any specific rule follow the default firewall policy

### Network Security Benefits
- **Access Control**: Prevents unauthorized connections to specific services
- **Attack Surface Reduction**: Blocking unused ports reduces potential entry points for attackers
- **Protocol Security**: Blocking insecure protocols like Telnet (unencrypted) forces use of secure alternatives
- **Cross-Network Protection**: Applying rules to all profiles ensures consistent security across different network environments
- **Traffic Monitoring**: Provides visibility into network connection attempts

## File Structure
```
/
├── README.md                           # This documentation file
├── screenshots/                        # Directory containing all task screenshots
│   ├── inbound_rules_list.png         # Current firewall rules before changes
│   ├── rule_type_selection.png        # New rule wizard - rule type selection
│   ├── protocol_port_config.png       # Protocol and port configuration
│   ├── block_action_selection.png     # Action selection (block connection)
│   ├── profile_selection.png          # Network profile selection
│   ├── rule_naming.png                # Rule naming and completion
│   └── telnet_test_blocked.png        # Failed Telnet connection test
```

## Commands Used
```bash
# Test Telnet connection to verify rule is working
telnet localhost 23

# Expected output when rule is active:
# Connecting To localhost...Could not open connection to the host, on port 23: Connect failed
```

## Security Considerations
- **Telnet Protocol Risk**: Telnet transmits data in plaintext, making it vulnerable to eavesdropping
- **Port 23 Blocking**: Blocking port 23 prevents use of this insecure protocol
- **Multi-Profile Protection**: Applying rules across all network profiles ensures consistent security
- **SSH Alternative**: For remote access, SSH (port 22) should be used instead as it provides encryption
- **Regular Rule Review**: Firewall rules should be regularly reviewed and updated based on security requirements

## Task Completion Status
- ✅ Opened firewall configuration tool
- ✅ Listed current firewall rules  
- ✅ Added rule to block inbound traffic on port 23
- ✅ Applied rule to all network profiles (Domain, Private, Public)
- ✅ Tested the rule by attempting Telnet connection
- ✅ Documented all steps with screenshots
- ✅ Summarized how firewall filters traffic
---

*This task demonstrates practical firewall configuration skills and understanding of network security principles essential for cybersecurity professionals.*
