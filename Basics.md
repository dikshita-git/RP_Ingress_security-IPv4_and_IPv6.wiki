-------------
## <u>Domains</u>

1. Domain Name is the address of our website that we type in the URL bar of browser.
2. Earlier when we wanted to access any website, we had to type its IP address which is very difficult to remember. So domain name solved this problem.


-----------------------
## <u>Working of Domains</u>

Refer to the picture below:

![working_domains](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/working_of_domains.PNG)
<p align="center">Fig B1: Working of domain</p>

1. When we enter a domain name in our web browser, it first sends a request to a global network of servers that form the Domain Name System (DNS).
2. These servers then look up for the name servers associated with the domain and forward the request to those name servers.
3. <b><u>Eg:</u></b> if our website is hosted on Bluehost, then its name server information will be like this:

ns1.bluehost.com

ns2.bluehost.com

4. These name servers are computers managed by your hosting company. 
5. Our hosting company will forward your request to the computer where our website is stored.
6. This computer is called a ***web server***. It has special software installed (Apache, Nginx are two popular web server software). The web server now fetches the web page and pieces of information associated with it.
7. Finally, it then sends this data back to the browser.

-----------------
## <u>DNS Records</u>

1. DNS Records is the smallest entity that stores the precise information about which domain name belongs to which target address.
2. Below is a picture of how the entry looks like:

![dns_record](https://github.com/dikshita-git/RP_Ingress_security-IPv4_and_IPv6/blob/main/Page_images/dns_record.PNG)
<p align="center">Fig B2: DNS records</p>

<p align="center"> ***NOTE:***  TTL indicates how long (in seconds) a name resolution that has just taken place is likely to remain valid</p>


--------------------------
## <u>Commonly used types of DNS Records</u>

|  Type   |   Description    |
|---------|------------------|
|  A (Host address) |  <ul><li>Most basic and the most commonly used DNS record type</li><li>Used to translate human friendly domain names such as "www.example.com" into IP-addresses such as 23.211.43.53 (machine friendly numbers).</li><li>A-records are the DNS server equivalent of the hosts file - a simple domain name to IP-address mapping.</li><li>This record type is defined in RFC1035</li></ul>  | 
|  AAAA (IPv6 host address)  |                  | 
|  ALIAS (Auto resolved alias) |                  | 
|  CNAME (Canonical name for an alias)  |                  | 
|  MX (Mail eXchange)     |                  | 
|  NS (Name Server)     |                  |  
|  PTR (Pointer)     |                  | 
|  SOA (Start Of Authority)     |                  |      
|  SRV (location of service)     |                  |
|  TXT (Descriptive text)     |                  | 