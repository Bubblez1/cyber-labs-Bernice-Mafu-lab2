The conversation is mainly between these two hosts:

| IP Address | Port Used |
| 185.27.134.119 | 39280 |
| Client | `172.20.10.2` | Random High Ports | Web Browser |
| Server | `185.27.134.119` | 443 (Standard HTTPS) | `streahlive.42web.io` |

Before any data can be exchanged reliably, TCP has to establish a session—the famous three-way handshake. Our capture shows this fundamental exchange clearly:
| Frame No. | Direction | Action | Description |
| 79 | Client → Server | SYN | The client starts the conversation, asking if the server is ready to talk. |
| 116 | Server → Client | SYN, ACK | The server replies, confirming the request and sending its own request back. |
| 117 | Client → Server | ACK | The client finalizes the connection setup, and the session is now ready for data. |

Immediately after the TCP connection is verified, the client starts building the secure, encrypted tunnel using TLS (Transport Layer Security).
Hello, I'd like to be secure. (Client Hello): Look at Frame [82] (and [120]). The client sends a [TLSv1.3 Client Hello], listing all its supported encryption methods and clearly stating which domain it's trying to reach: `streahlive.42web.io` (via SNI).
The FOLLOW UP: The server would respond with its own [Server Hello], its [Certificate] (to prove its identity), and key exchange details, kicking off the encryption process.

Packet Retries: We see multiple [Client Hello packets (Frames 74, 82, 120) and repeated [SYN] attempts (Frame 79). This indicates the client is trying, retrying, and potentially starting fresh connections, likely due to latency or dropped packets during the initial setup phase.
Out-of-Order Data (Frame 10):The [TCP Dup ACK] from the client means it received data segments in the wrong order and is urgently telling the server which specific missing piece it needs retransmitted. This suggests minor instability or congestion along the route.
Despite the small hitches, the communication was successful. Frames across the board (like 1, 4, 105) show continuous exchange of Application Data (which is fully encrypted TLS traffic), confirming the secure session was successfully established and is actively transporting data to the user.
