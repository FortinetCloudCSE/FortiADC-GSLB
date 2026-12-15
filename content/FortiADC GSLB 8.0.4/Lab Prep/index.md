---
title: "Lab Prep"
LinkTitle: "Lab Prep"
weight: 35
---

1. From the evoke admin console, log into either one of the clients and open Firefox
<br>
<br>
{{< figure src="evoke-admin-console.png" >}}
<br>
<br>
2. Log into both FortiADC's.  There are bookmarks already configured in the browser.
<br>
<br>
{{< figure src="backup-restore.png" >}}
<br>
3. From the Main Menu in the FortiADC Dashboard, under **admin** go to **Configuration > Backup&Restore**
<br>
<br>
{{< figure src="backup-restore1.png" >}}
<br>
4. Select **Restore**
5. Select **Local PC/Server**
6. Select **Choose File**
7. Go to **/home/fortinet/fortiadc-backups/fortiadc-no-gslb-backups/**
<br>
<br>
{{< figure src="backup-restore2.png" >}}

8. Select a Backup File, one for each:
- FAD-East: 192.168.0.4
- FAD-West: 192.168.0.5





