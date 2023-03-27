# Diagram

sudo nmap -v -sS --version-light --traceroute --data-length 25 --spoof-mac Cisco --exclude-ports 80,9100 --scan-delay 1075ms --script "default or (discovery and safe)" -D \<decoys\> -oA \<out\> --randomize-hosts \<list\>