# Creating SSH keys

SSH keys should be in /var/spool/nagios/.ssh and owned by nagios:

```
mkdir /var/spool/nagios/.ssh
ssh-keygen -f /var/spool/nagios/.ssh/id_rsa
chown nagios:nagios /var/spool/nagios/.ssh -R
```

Test remote agent install with keys:
```
cat /var/spool/nagios/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys
```
![](https://i.imgur.com/ok9MX92.png)

If it works, you should see something like this:

![](https://i.imgur.com/vsqI0qU.png)