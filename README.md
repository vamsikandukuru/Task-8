# Working with VPNs and ProxyChains

## Overview
This project demonstrates a **multi-layered approach to secure and anonymous communication** using VPNs, Tor Browser, and ProxyChains. It focuses on understanding how encrypted tunnels, proxy routing, and anonymity networks work together to protect privacy, secure internet traffic, and simulate real-world penetration testing scenarios.

## Objective
- Set up and test a VPN connection to encrypt and secure traffic.  
- Integrate Tor Browser and ProxyChains for layered anonymity.  
- Verify IP address and location changes at each stage.  
- Understand practical applications of VPNs and proxies in ethical hacking and security research.

## Tools Used
| Tool | Purpose |
|------|---------|
| ProtoVPN (Windows) | Create encrypted VPN tunnel and mask real IP |
| Tor Browser (Windows) | Route browser traffic through multi-hop relays for anonymity |
| ProxyChains (Kali Linux) | Force command-line tools and applications through Tor or other proxies |
| Kali Linux | OS for penetration testing and ProxyChains configuration |

## Methodology
1. **VPN Setup:** Installed ProtoVPN on Windows and established a secure tunnel. Verified IP change using `curl ifconfig.me`.  
2. **Tor Browser Configuration:** Installed Tor Browser on Windows and confirmed multi-hop routing via [check.torproject.org](https://check.torproject.org).  
3. **ProxyChains Setup:** Configured ProxyChains in Kali Linux by editing `/etc/proxychains4.conf` and adding the Tor SOCKS proxy.  
4. **Verification:** Tested routing at each stage (VPN only, VPN + Tor, VPN + Tor + ProxyChains) and recorded IP and location changes.  
5. **Documentation:** Captured screenshots and recorded a demo video showing the setup and verification process.

## Results
##example
| Stage | IP Address | Location |
|-------|------------|----------|
| Without VPN | 103.58.94.XX | Hyderabad, India |
| VPN Only | 45.67.210.XX | Frankfurt, Germany |
| VPN + Tor | 185.220.101.XX | Amsterdam, Netherlands |
| VPN + Tor + ProxyChains | 91.203.5.XX | Zurich, Switzerland |

**Observation:** Each stage showed a different IP and location, confirming successful routing through the configured privacy layers.

## Protection, Privacy, and Security
- **Protection:** All traffic encrypted to prevent eavesdropping.  
- **Privacy:** Real IP hidden at every layer.  
- **Security:** Reduced risk of data interception during penetration testing or web browsing.

## Conclusion
The project successfully demonstrates the setup and verification of VPNs combined with Tor Browser and ProxyChains. Multi-layered routing was achieved and verified, highlighting the importance of these tools for secure communication, privacy protection, and ethical hacking labs.

## References
- [Tor Project Documentation](https://www.torproject.org/)  
- [Kali Linux ProxyChains Guide](https://www.kali.org/tools/proxychains/)  
- ProtoVPN User Guide


