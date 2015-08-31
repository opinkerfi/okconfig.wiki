# Creating SSH keys

SSH keys should be in /var/spool/nagios/.ssh and owned by nagios:

```
mkdir /var/spool/nagios/.ssh
ssh-keygen -f /var/spool/nagios/.ssh/id_rsa
chown nagios:nagios /var/spool/nagios/.ssh -R
```