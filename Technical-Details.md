The basic idea is that we need to communicate with the user's firewall on the port that it uses to service UPnP requests and on the correct URL that it uses to process the requests.  These values are normally static in the specific UPnP implementation used on the device.  This is where the vulnerability lies.  If an attacker knows this information, it is possible to design a website to interact with the user's router on this port and at this URL.

**Combined Attacks**

* DNS Rebind (Multiple A record attack in Chrome and Firefox)
* JavaScript port scanner
* WebRTC Private IP disclosure (WebRTC implemented in Chrome and Firefox)

**Step-By-Step**

1. The user visits the main page.

2. The main page has WebRTC code that retrieves the user’s private IP address.

3. The JavaScript code scans the user’s gateway for common UPnP ports.

4. The JavaScript code sends the discovered UPnP port and Gateway to the attacker’s server.

5. The attacker’s server relays the information through memcache to the attacker’s DNS server.

6. The JavaScript code then redirects the user to a unique domain name created for the user and to the UPnP port discovered.

7. The attacker’s DNS server returns the unique domain name query as a multiple A record response (The first A record being the attacker’s web server, the second being the user’s gateway IP address).

8. The user’s browser is redirected to that domain and first reaches the attacker’s web server.

9. Once the JavaScript begins to run it notifies the attacker’s web server that it is ready to begin the attack.

10. The attacker’s web server implements an iptables rule to block traffic from the user’s IP on the UPnP port.

11. The JavaScript then starts attempting to query the user’s gateway.

12. The first request will fail, and the browser will fail-over to the secondary A record.

13. Now the user’s browser is sending queries to the gateway on the UPnP port.

14. The next step is for the JavaScript to find the Control URL. This is inside the XML that gives devices information on how to send requests to the UPnP service.

15. The JavaScript goes through a relatively short list of URLs before it finds the correct XML file. Many UPnP implementations use identical XML URLs and it is quite easy to build a list of XML URLs that are used.

16. Once the correct control URL is found, the JavaScript code then makes UPnP requests for a predefined set of ports to open traffic to both the gateway internal IP and the user’s internal IP.

17. The JavaScript sends the attacker’s server a list of the Public to Private IP address mappings.

18. At this point, these steps (1-17) will have taken approximately 2-3 seconds on normal systems.

19. The next step is the JavaScript begins opening up all of the devices on a user's network.  For a /24 network (255 IPs), this takes less than 45 seconds depending on browser speed.

20. The JavaScript code makes a final submission to the attacker’s server with the updated list of address mappings.

21. Most of the time these entries will remain until the router is restarted.