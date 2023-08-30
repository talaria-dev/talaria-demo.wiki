**Please note that this is an advanced topic and most likely is not needed.**

Talaria client loaded in the webpage must communicate with the Talaria server and Twilio's cloud (if using conferencing) in order to function. This guide lists the IP address ranges and protocols used to communicate with the Talaria server and Twilio's cloud. If necessary, use this information to configure your firewall to enable communication.

## Peer-to-peer Communication

rtc.talaria.solutions on port 443 HTTPS and WSS

global.vss.twilio.com on port 443 WSS


## Conferencing

sdkgw.us1.twilio.com on port 443 WSS and media servers depending on location:

Ports used: 10,000 - 60,000 UDP/SRTP/SRTCP or TLS/443 or UDP/3478

| Region ID | Location | Server IPv4 Address Range |
| --- | --- | --- |
| au1 | Australia | 13.210.2.128/27 (13.210.2.128 - 13.210.2.159)<br>54.252.254.64/26 (54.252.254.64 - 54.252.254.127)<br>3.25.42.128/25 (3.25.42.128 - 3.25.42.255) |
| br1 | Brazil | 18.231.105.32/27 (18.231.105.32 - 18.231.105.63)<br>177.71.206.192/26 (177.71.206.192 - 177.71.206.255)<br>18.230.125.0/25 (18.230.125.0 - 18.230.125.127) |
| de1 | Germany | 52.59.186.0/27 (52.59.186.0 - 52.59.186.31)<br>18.195.48.224/27 (18.195.48.224 - 18.195.48.255)<br>18.156.18.128/25 (18.156.18.128 - 18.156.18.255) |
| ie1 | Ireland | 52.215.253.0/26 (52.215.253.0 - 52.215.253.63)<br>54.171.127.192/26 (54.171.127.192 - 54.171.127.255)<br>52.215.127.0/24 (52.215.127.0 - 52.215.127.255)<br>3.249.63.128/25 (3.249.63.128 - 3.249.63.255) |
| in1 | India | 52.66.193.96/27 (52.66.193.96 - 52.66.193.127)<br>52.66.194.0/26 (52.66.194.0 - 52.66.194.63)<br>3.7.35.128/25 (3.7.35.128 - 3.7.35.255) |
| jp1 | Japan | 13.115.244.0/27 (13.115.244.0 - 13.115.244.31)<br>54.65.63.192/26 (54.65.63.192 - 54.65.63.255)<br>18.180.220.128/25 (



