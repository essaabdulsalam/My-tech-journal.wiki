<pre>
C:\Users\essa.abdulsalam>ipconfig/all
Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Intel(R) Wi-Fi 6 AX201 160MHz
   Physical Address. . . . . . . . . : E0-D4-E8-84-86-9F
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::442c:aafa:3e48:d895%18(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.0.0.14(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, November 8, 2020 10:11:18 PM
   Lease Expires . . . . . . . . . . : Monday, November 9, 2020 10:11:14 PM
   Default Gateway . . . . . . . . . : 10.0.0.1
   DHCP Server . . . . . . . . . . . : 10.0.0.1
   DHCPv6 IAID . . . . . . . . . . . : 148952296
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-27-1B-6C-76-54-05-DB-31-B3-52
   DNS Servers . . . . . . . . . . . : 10.0.0.1
   NetBIOS over Tcpip. . . . . . . . : Enabled
</pre>

**"If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan?"**

I would be allowed to scan hosts between 192.168.1.33 - 192.168.1.62

**"If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan?"**
I would be able to scan hosts between 192.168.4.1 - 192.168.4.30 

# ZenMap

**What is the nmap command displayed in the Command window?**

`nmap -sn 10.0.0.1-255'

**Click Scan and wait for your scan to complete. Provide a synopsis of your results including:**
**1) the number of hosts scanned**
9
**2) the number that are up**
9
**3) how long the scan took.**
101.29 seconds

# Quick Scan

**What is the nmap command displayed in the Command window?**

nmap -T4-F 10.0.0.1-255

**Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?**

-T4 and -F are both commands that request the execution to be quick/fast

**1) the number of hosts scanned**
there was 9 hosts
**2) the number that are up**
all of them are up
**3) how long the scan took**
the scan took 79.68 seconds
**4) explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?
 **
the difference is the ping scan only tells the hosts to acknowledge us while the quick scan checked whether or not the ports were open

# Regular Scan

**What is the nmap command displayed in the Command window? **
nmap 10.0.0.1-255
**1) the number of hosts scanned**
9
**2) the number that are up**
9
**3) how long the scan took**
604.31 seconds
**4) The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”) **
the difference is that the scan took almost 7 times as long, which could be because the scan was "more thorough" due to more ports being scanned

# Intense scan

Command
nmap -T4 -A -v 10.0.0.1-255


-A option
Enables OS detection

-v option
increases verbosity level

# Quick Scan Plus

Command
nmap -sV -T4 -O -F --version-light 10.0.0.1-255

-sV option
opens up ports to get info

-O option
enables OS detection

--version-light

limits the scan to most likely probes

**Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).**
10.0.0.19 had 5 open
**Why did we start this assignment with a ping scan first?**

it started off with a ping scan first to get us familiar with the most basic command and then work our way up to more thorough scans




