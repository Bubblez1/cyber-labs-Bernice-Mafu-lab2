# Network Traffic Analysis Annotation: Selected Packets

This table annotates 10 specific packets observed
* Client: [172.20.10.2]
* Server: [185.27.134.119]
* Application: Secure Web Traffic (HTTPS/TLS)

| No. (Approx.) | Time (s) | Source | Destination | Protocol | Info Summary | Annotation/Context |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| 82 | 1.109548 | 172.20.10.2 | 185.27.134.119 | TLSv1.3 | Client Hello (SNI:streahlive.42web.io) | Initiates the TLS handshake, proposing TLSv1.3 and specifying the target hostname via Server Name Indication (SNI).  |
| 84 | 1.109569 | 172.20.10.2 | 185.27.134.119 | TCP | 66 39282 > 443 [ACK] | A simple TCP Acknowledgment packet, likely confirming receipt of a previous packet from the server before continuing the TLS process. |
| 91 | 1.115038 | 185.27.134.119 | 172.20.10.2 | TLSv1.2 | Server Hello, Certificate, Server Key Exchange, Server Hello Done | The server's response to the Client Hello, negotiating TLSv1.2. Sends its certificate for authentication and key exchange parameters. |
| 96 | 1.115857 | 172.20.10.2 | 185.27.134.119 | TLSv1.2 | Change Cipher Spec, Encrypted Handshake Message | The client selects the cryptographic parameters and sends the first encrypted message, completing its part of the handshake. |
| 105 | 1.121345 | 185.27.134.119 | 172.20.10.2 | TLSv1.2 | Encrypted Handshake Message, Application Data | The server acknowledges the client's finish message and begins sending encrypted application data (e.g., the web page content). |
| 4 | 0.565810 | 185.27.134.119 | 172.20.10.2 | TCP | 66 443 > 56631 [ACK] | An acknowledgment packet from the server during what appears to be a sustained data transfer phase, ensuring reliability. |
| 10 | 0.817228 | 172.20.10.2 | 185.27.134.119 | TCP | 78 39282 > 443 [TCP Dup ACK] | A TCP Duplicate Acknowledgment sent by the client, indicating it received out-of-order packets and is requesting the missing sequence number again.  |
| 116 | 99.820435 | 185.27.134.119 | 172.20.10.2 | TCP | 74 42186 > 443 [SYN, ACK] | Part of a /TCP Three-Way Handshake/ attempt, likely for a new connection or a retransmission for a failed attempt (indicated by the high Time value). |
| 120 | 99.775848 | 172.20.10.2 | 185.27.134.119 | TLSv1.3 | 1388 Client Hello (SNI:streahlive.42web.io) | A subsequent or retransmitted (Client Hello) packet, likely attempting to establish a new secure session (or retry an old one) after a long delay. |
| 20 | 1.134240 | 172.20.10.2 | 185.27.134.119 | TCP | 90 39282 > 443 [ACK] | A standard TCP Acknowledgment packet, possibly acknowledging a large chunk of application data received from the server. |
