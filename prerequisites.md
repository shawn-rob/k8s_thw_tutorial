# Prerequisites #

In the initial setup, the prerequisites are to set up four different virtual machines:

1. The jumpbox: which runs as the admin of the group
2. The server: which is the server of the group
3. node-0: one K8s worker node
4. node-1: another k8s worker node

All four are provisioned to run Debian 12 bookworm.

They are all setup on VM Workstation Pro

<img src="/k8s_screenshots/prereq.png" alt="VMworkstation Pro with four virtual machines" width="400" height="600">