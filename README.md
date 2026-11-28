# Active-Directory-Scan-Detection  

##. Detection: Brute Force Attack (Event ID 4625)  
 To simulate a credential brute-force attack, I used 'smbclient' from the Parrot OS  attacker machine to attempt an authentication against the Domain Controller using a fake password.

**Attack Command:**
'smbclient -L //10[.]18[.]118[.]113 -U Administrator'
![command overview](screenshot/attacker-smbclient.png)

**Wazuh Detetcion:**
I queried the Wazuh dashboard using the filter 'data.win.system.eventID: 4625'. Wazuh successfully correlated the failed authentication attempt, triggering a high-severity alert.

*  **Target Account:** 'Administrator'
*  **Attacker IP:** '10[.]18[.]118[.]254' (Parrot OS)
*  **Failure Reason:** Unknown user name or bad password.

## Wazuh Dashboard Overview
![wazuh overview](screenshot/wazuh-dashboard.png)  


![wazuh overview](screenshot/wazuh-smb.png)  


![wazuh overview](screenshot/wazuh-smb2.png)  

![wazuh overview](screenshot/wazuh-smb3.png)
