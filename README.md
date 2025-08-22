# Demo 2 
this is a repo created in the local machine

to make this a git repo in git hub, in the command line (terminal) type git init

if you git push origin main this, it will have an error, since we did not clone this from github, git does not have an idea where to push this

we need to create the connection. 
one option is to create an empty repository on github with the same name of folder that was created.
copy the link/ssh
now in the terminal do the command
git remote add origin paste the link we coppied 
to check if the reference is added type the command
git remote -v
to eliminate the need to type origin main, we can assign it using -u origin main after git push