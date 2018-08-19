Firstly check whether you have a SSH key in the ssh file in the user directory with the command `ls -a ~/.ssh`
### Generating SSH key
command line in your project directory: `ssh keygen -t rsa -b 4096 -C "youremail@address.com"` 
then `eval "$(ssh-agent -s)"` - check if ssh-agent is running.  `ssh-add ~/.ssh/id_rsa` the command to add the key.

Take the public key file and give it to 3rd party services like github. 
`pbcopy < ~/.ssh/id_rsa.pub` add key to your clipboard. Then go to settings in GitHub -> SSH keys -> add new SSH key. Paste in the key and give a title such as name of your computer (work/home/laptop).  

Test command to check if it was set up correctly.  `ssh -T git@github.com`.  This will try to make a SSH connection to the GitHub servers, and its either going to pass or fail. 

If you have set it up correctly go to your git repository in GitHub and change to SSH connection, copy the url to the clipboard and in the command line (and in your project directory) add the ssh remote.  `git remote add origin <ssh url> `