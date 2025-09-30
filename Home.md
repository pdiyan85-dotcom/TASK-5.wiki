1 Basic capture metadata
•	File name, capture start/end times, duration, total packets, file size. (Wireshark: Statistics → Capture File Properties or CLI capinfos capture.pcap.)
2  Protocol breakdown
•	Use Statistics → Protocol Hierarchy for counts and percentages.
3  Top talkers / endpoints
•	Statistics → Endpoints and Statistics → Conversations.
4  Notable flows
•	For each interesting flow record: Client IP:port → Server IP:port, number of packets, bytes, start time.
5  DNS resolution evidence
•	Query names, response IPs, any NXDOMAIN or long resolution chains.
6  TCP handshake & TLS
•	Show the SYN/SYN-ACK/ACK packets (frame numbers), and TLS Client Hello / Server Hello (versions, cipher suites).
7  HTTP requests/responses
•	If HTTP is plain: include the GET/POST lines, status codes, content types.
•	If HTTPS: note that payload is encrypted; show TLS details.
8  Anomalies / problems
•	Retransmissions: tcp.analysis.retransmission.
•	Duplicate ACKs: tcp.analysis.duplicate_ack.
•	Unexpected ports, many small packets, many DNS queries (possible exfil or misconfiguration).
9  Screenshots / exports
•	Save Protocol Hierarchy screenshot, Conversation table, and at least 3 packet detail screenshots (handshake, DNS response, HTTP GET or TLS Client Hello).
10  Attach the .pcap and any exported objects (File → Export Objects → HTTP).

