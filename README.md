# Amrit-thapa
This project is a security firewall built to act as a protective barrier between a trusted internal network and untrusted external traffic. As modern systems become increasingly connected, networks are constantly exposed to unauthorized access, port scanning, malicious payloads, and traffic-based attacks. Our firewall addresses these risks by continuously inspecting incoming and outgoing data packets and enforcing customizable security policies in real time—all without slowing down legitimate network performance.
How It Works
The firewall operates as an active checkpoint at the network boundary, processing traffic through four core stages:
1. Traffic Interception: Every incoming and outgoing data packet is captured before it reaches the host system or target application. The firewall reads essential packet metadata, including source and destination IP addresses, port numbers, and communication protocols (such as TCP, UDP, and ICMP).
2. Connection Tracking (Stateful Inspection): Rather than evaluating every packet in isolation, the firewall tracks active network sessions. If a packet belongs to an already verified and established connection, it is fast-tracked to keep network latency low.
3. Rule Evaluation & Filtering: Unverified or new traffic is checked against a prioritized set of security rules and threat patterns. Based on these policies, the firewall either allows safe traffic through, blocks/drops suspicious or unauthorized packets, or flags/rate-limits unusual spikes that resemble scanning or denial-of-service behavior.
4. Real-Time Logging & Alerts: Every allow or block decision is recorded with timestamps and traffic details, giving administrators clear visibility into network activity, attempted intrusions, and overall system health.
Applications
Enterprise and Campus Networks: Secures internal infrastructure by blocking unauthorized external connections, isolating sensitive departments, and preventing attackers from moving laterally across the network.
Cloud and Server Environments: Protects web servers, APIs, and databases by restricting access strictly to approved ports and trusted IP ranges.
IoT and Smart Devices: Safeguards smart home or industrial IoT devices—which often lack built-in security—by preventing them from communicating with unknown or malicious external servers.
Personal and Remote Work Security: Adds a strong layer of defense for everyday users and remote workers operating on untrusted public Wi-Fi networks.
Cybersecurity Education and Testing: Functions as a practical learning and testing tool for students and researchers to observe packet behavior, test security rules, and simulate real-world threat mitigation.
