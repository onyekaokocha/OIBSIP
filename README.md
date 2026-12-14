I installed ubuntu on my VMware and configured it.

I processed to install nmap using the command "Sudo apt install nmap"
then i proceeded to checking for my ip address with the "ip a" command and proceeded to carrying out a basic scan on my target ip and all port were closed and were on ignore state.

I carried out a service version scan to identify running services, after scanning the result came back as all port were in an ignored state.

I proceeded to install apache2 to access https with port 80.

I performed an operating system detection scan with "Nmap -O [target IP]" command and the  result brought multiple os systems running.

The only open port is port 80 and it runs an http services

What is port 80 and http services?
This is a standard port used to used for http web traffic. it allows web browers to communicate with web server and access websites over the internet.
This service hosts websites and web applications, allows browsers to send requests to web servers, transfers web pages, images, and other website content.

What is Nmap?
Nmap (Network Mapper) is an open-source network scanning tool used by cybersecurity professionals and network administrators to discover devices connected to a network, identify open ports, detect running services, and assess potential security vulnerabilities.

It helps users understand which services are accessible on a network and identify possible security weaknesses.

Why is Network Scanning Important?
Network scanning is important because it helps organizations understand and secure their network infrastructure.

Ethical use guidelines
1. Only scan networks and devices you own or have explicit authorization to test.
2. Do not attempt to access private information or systems without permission.
3. Conduct scans responsibly to avoid affecting network performance or services.
4. Ensure scanning activities comply with relevant cybersecurity laws and regulations.
5. Inform the network owner about discovered security weaknesses and recommend appropriate solutions.
