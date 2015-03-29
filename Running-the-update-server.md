The purpose of the update server is to allow administrators to remotely update a server (e.g. an AWS deployment) without having to directly SSH into the server.
In order to run the update server, you first have to install a few prerequisites. 
To begin, you must have python (2.6/2.7 supported, though others may work). Then, install the twisted python package through either pip or easy_install.

Before running the server, make sure that your firewall (or security policy if using AWS) allows incoming connections on ports 4774 and 5885 (these ports can be changed in the get_updates.py file).

After installing the server, you can run it with python "get_updates.py". Then, from a remote host, entering the command "telnet {server address} 4774" will cause the web-server to restart itself, and "telnet {server address} 5885" will call a git pull and update the local repository.