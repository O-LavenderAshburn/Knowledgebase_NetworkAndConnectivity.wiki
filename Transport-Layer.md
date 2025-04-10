## Transport Layer Protocols 

These protocols are responsible for transportation of data over a network, delivering data reliably and or effectively. Common transport protocols are 
- TCP - Transport Control Protocol
- UDP - User Datagram Protocol
- QUIC 
- TFTP - Trivial File Transfer Protocol

## Use Cases

Different transfer protocols have their own pros and cons and usually used based on their appropriate use case as some are more reliable but have more overhead and some less reliable but faster. 

| Protocol | Pros | Cons | Common Use Cases |
|----------|------|------|------------------|
| **TCP** (Transmission Control Protocol) | - Reliable, ordered data delivery  <br> - Error checking and correction  <br> - Congestion and flow control  <br> - Widely supported | - Slower due to overhead  <br> - Handshake and state tracking required | - Web browsing (HTTP/HTTPS)  <br> - Email (SMTP, IMAP, POP3)  <br> - File transfers (FTP over TCP) |
| **UDP** (User Datagram Protocol) | - Fast, low-latency  <br> - Minimal overhead  <br> - Good for broadcast/multicast | - No delivery guarantees  <br> - No ordering or retransmission | - Live video/audio streaming  <br> - Online gaming  <br> - VoIP (e.g., Zoom, Skype) |
| **QUIC** (Quick UDP Internet Connections) | - Secure (built-in TLS)  <br> - Faster connection setup than TCP+TLS  <br> - Multiplexed streams without head-of-line blocking | - Less mature than TCP  <br> - Not as widely supported by legacy systems | - Modern web traffic (used by HTTP/3)  <br> - Mobile-first apps and services  <br> - Google services like YouTube, Gmail |
| **TFTP** (Trivial File Transfer Protocol) | - Very lightweight and simple  <br> - Easy to implement in embedded systems | - No authentication or encryption  <br> - Unreliable (built on UDP)  <br> - Limited command set | - Booting devices (PXE boot)  <br> - Firmware uploads in embedded systems  <br> - Network config transfers (routers/switches) |



