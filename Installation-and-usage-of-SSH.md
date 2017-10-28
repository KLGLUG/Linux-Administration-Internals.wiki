Open terminal in linux

Install SSH : sudo apt-get install ssh

When SSH is installed and your user created, login to the remote computer with this command:

ssh username@ip_address

after that type the password of remote host.

Copying Files using SSH :

Now that you've made the connection to your remote computer, you'll probably want to transfer or copy some files. The secure copy command (scp) allows you to securely copy files to and from the remote box. The syntax is as follows:

command : scp filename.extension remoteuser@ip_address:/destination_path

Now, Enter the password, after that the file will be in that destination path.