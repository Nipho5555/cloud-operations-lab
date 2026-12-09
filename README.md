# cloud-operations-lab
My lab
What happens when a web browser requests a page ?
A Browser is an application software in a serch engine that collects requests in other applications 
what i think happens first is when we click the domain name on the search engine , there is a DNS server in that network pool that converts the name to an IP address the client understands . 
the web browser will then transport your request from your network to the  other network by NTP(converting the private ip to a public one ),  a default internet gateway ,  a 3way handshake tcp agreement betweeen the client and web application , surf through the internet by hopping off routers  via tcp ,ipsec protocols  to the public subnets router , a load balencer will direct the traffic to the  web servers. The web server will have some kind of cache stored to make the request quicker and offer the presentation of the page .
