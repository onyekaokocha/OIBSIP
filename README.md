**TASK 2: BASIC FIREWALL CONFIGURATION WOTH UFW**

**What a Firewall Does**
A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.
Its main purpose is to protect a computer or network from unauthorized access by allowing legitimate connections and blocking unwanted traffic.
In Ubuntu, UFW (Uncomplicated Firewall) provides a simple way to manage firewall rules through the command line.

**Explanation of Each Firewall Rule**
sudo apt install ufw Installs the UFW firewall.
sudo ufw enable	Activates the firewall.
ufw allow 22/tcp	Allows incoming SSH connections.
ufw allow 80/tcp	Allows incoming HTTP connections.
ufw allow 3360/tcp	Allows incoming TCP connections on port 3360.
ufw allow 3306/tcp	Allows incoming TCP connections on port 3306.

**WHY THESE SPECIFIC RULES WERE CHOSEN**
Provides a tool for managing firewall security.
Ensures firewall rules are enforced.
Enables secure remote administration.
Makes web services accessible through port 80.
Permits applications configured to use this port.
Permits MySQL database connections.
