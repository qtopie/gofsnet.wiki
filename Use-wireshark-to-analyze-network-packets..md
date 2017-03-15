In this project, you need to analyze EAP/EAPOL packets and DRCOM packets sent from a lan device.

### For EAP/EAPOL packets, you can use wireshark to do it directly:
- Open wirshark and select you network interface and capture the network packets;
- Then type `EAPOL` to filter the `EAPOL` packets;
![eapol](https://raw.githubusercontent.com/artificerpi/gofsnet/master/doc/img/eapol.png)
- Now click on a packet to see the data in detail:
![eapol-detail](https://raw.githubusercontent.com/artificerpi/gofsnet/master/doc/img/eapol-detail.png "Example of EAPOL Packet")



### For `DRCOM` packets, you may have to install the wireshark plugin [`drcom_*.lua`](https://github.com/drcoms/drcom-generic/blob/master/utils/), and then use wireshark to analyze the packets as  steps above mentioned.