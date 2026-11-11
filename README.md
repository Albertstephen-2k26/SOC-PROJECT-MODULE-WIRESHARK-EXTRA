# SOC PROJECT MODULE WIRESHARK EXTRA
 In this project, i take a role of  SOC analyst i will  investigate 6 live labs in my browser.


# WHAT'S SOC ?
A Security Operations Center (SOC) Analyst is a frontline cybersecurity professional responsible for monitoring an organization's network, servers, and endpoints to detect, analyze, and respond to security incidents.

SOC teams are typically structured in a tiered hierarchy, with each level carrying distinct responsibilities.


# LABS INCLUDED IN THIS PROJECT
  1. Identify the Attacker's IP
  2. Follow TCP Stream part one (1)
  3. Follow TCP Stream, Part 2
  4. Catch the Brute Force Attacker
  5. HTTP Plain Text Credentials
  6. Catch the Call Scammer

# LAB REQUIREMENTS
A standard, highly effective SOC lab architecture can be set up entirely on a single modern computer using virtualization software.

Howerever for this lab purpose, everything is entirely from a remote windows machine hosted by 
Networkwalks.

![VIRTUALMACHINE](VIRTUALPC.jpg)


# Identify the Attacker's IP
SCENARIO
A staff member has reported unusual traffic to your company’s web server. Capture the
packets and analyze them in Wireshark. Find out what type of attack this is and what the attacker’s IP address is

Finding the target

Which IP address is the target of the attacker’s packets?

Hint 1: Type tcp.flags.syn == 1 in the filter bar and find the long block of packets sent by one IP address.
Hint 2: Look at the Destination column of the packets in that block.
Answer: 192.168.10.20
Solution: Type
tcp.flags.syn == 1
in the filter bar. The long block of packets comes from the attacker. The Destination column of those packets
shows 192.168.10.20, the web server.


# Follow TCP Stream part one (1)
Capture the traffic and use Follow TCP Stream to read one chat and see what was shared.


![TCPFOLLOW](tcpfollow.png)





# Follow TCP Stream, Part 2

Scenario. A staff member browsed the company intranet. An admin thinks someone left a secret inside one of the web pages. Capture the traffic and use Follow TCP Stream to find the hidden text.


![](text.jpeg)



# Catch the Brute Force Attacker
 The FTP server owner reports many failed sign-ins in the last minutes. Capture the traffic, find who is guessing passwords and whether the attacker got in.

 ![](brutattack.png)



# HTTP Plain Text Credentials
This lab explains a Scenario of an old staff portal still runs on plain HTTP. Capture the traffic and find out what a person can read from a sign-in that is not encrypted.

![plaintext](plaintexthttp.png)

Results
''
1. Username = farhan.k
2. password = mango2025



# Catch the Call Scammer
 scenario. A phone call was made through the company VoIP system. Capture the traffic, find the call and play it back to learn what was said.

 ![](sip.png)


#Author
ALBERT
Lindkdln:www.linkedin.com/in/albert-stephen-2k26
