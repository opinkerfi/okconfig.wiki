# Q: I get the following error: <i>Error: Directory /usr/share/okconfig/client/windows//nsclient not found</i>

You will need a copy of nsclient for windows to deploy on windows servers. Feel free to use our configuration:
    
    # Get nsclient 32-bit and 64-bit copies from opinkerfi github repo:
    cd /opt
    git clone http://github.com/opinkerfi/misc
    
    # Copy nsclient to where okconfig expects it to live:
    cp -r misc/nsclient/src /usr/share/okconfig/client/windows//
    
    # Put the ip address of the nagios server in here:
    vim /usr/share/okconfig/client/windows//datafiles/allowed_hosts.ini