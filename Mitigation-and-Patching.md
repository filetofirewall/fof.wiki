**Disable UPnP**

If at all possible, mitigate this vulnerability by simply disabling UPnP.  Instructions on how to do so should be provided by the router's manufacturer.

**Patching**

We highly recommend that vendors implement their UPnP stack with randomly generated identifiers in their Control URLs. 

* **Randomized URLs in the UPnP implementation** – If the URLs for the UPnP implementation have randomly generated characters in them, this attack would be almost impossible to implement. An attacker would already need to have access to systems behind the firewall to find the correct URLs to make UPnP requests. Randomly generated characters in the control URLs are relatively easy to implement and they do not disrupt other devices or functionality. This is already present in certain routers from Actiontec, Huawei, and possibly others. **In our opinion, this is the easiest and most prudent way to prevent this attack. It has no side effects on the rest of the devices that use UPnP.**

**Mitigation**
* **Prevent the DNS Rebind Attack** – This vulnerability has been kind of fixed in a few different DNS server implementations, but the vast majority are still vulnerable. It is also important to note that fixing this may break websites or applications relying on this functionality. The way to fix this is to prevent an external domain from resolving to an internal IP address.

* **Authentication** – If devices behind the firewall were required to authenticate to open UPnP ports, it would be much harder for an attacker to perform this attack. Username/Password or IP address authentication are good ways to prevent this. For example, [PFSense](https://www.pfsense.org/) has IP address authentication capabilities built into its UPnP implementation.