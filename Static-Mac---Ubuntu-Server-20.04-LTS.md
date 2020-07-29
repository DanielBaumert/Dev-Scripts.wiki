Set ``dhcp4: yes`` and ``dhcp-identifier: mac`` to ``/etc/netplan/00-installer-config.yaml``

# Example
```bash
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160: 
      dhcp4: yes
      dhcp-identifier: mac
  version: 2
```