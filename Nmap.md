# Create a graph

sudo nmap -vvvv -sS --version-light --traceroute --data-length 25 --spoof-mac Cisco --exclude-ports 80,9100 --scan-delay 1075ms --script "default or (discovery and safe)" -D <list of decoys> -oA <output filename> --randomize-hosts -iL <list of targets> --excludefile <list of targets to exclude>