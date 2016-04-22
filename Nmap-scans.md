## Default scan
When running with unprivileged user (not rootuser), a Connect Scan (Full TCP Handshake) is inititated.. If it is a privileged (with root), a SYN Scan is initiated.
nmap 10.0.0.0

## Port Scan
the basic mapping of individual or all ports.
nmap -p 1-65535 10.0.0.* 

## Change scan rate
Changes the speed at which you send packets for your scan. 1 is slowest, and 5 is fastest. The default scan rate is 3. It is not a stealthy scan.
nmap -T 5 10.0.0.* 

## Skip host discovery - Treat all hosts as online.
nmap -Pn 10.0.0.* 

## Half open scan - TCP SYN Scan
nmap -sS 10.0.0.* 

## TCP UDP Scan
nmap -sU 10.0.0.* 

## NMap OS and version detection
nmap -A 10.0.0.* 

## Verbose scan
You can use 2 and even 3 v’s but after 2 the output becomes less useful
nmap -v 10.0.0.* 

## Traceroute scan
Traceroute is useful to map how many hops your packets are taking to reach the destination host.
nmap --traceroute 10.0.0.* 

## Slow comprehensive scan
nmap -sS -sU -T4 -A -v -PE -PP -PS80,443 -PA3389 -PU40125 -PY -g 53 –script "default or (discovery and safe)" 10.10.10.77
