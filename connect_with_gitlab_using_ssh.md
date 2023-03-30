Connecting your gitlab (or any other git) using SSH is preferred because no secrets are send over the internet. Also, you do not have to enter your password anymore and only your laptop can connect to gitlab. Instead you simply have to set it up and replace your ssh keys once every say year or so. This is the quick guide to set this up on a Windows machine.

> NOTE!! user `edwin` is an example username, replace that with your own username. 

1. On your Windows machine open Command prompt
2. commands 
```bat
C:
cd \Users\edwin\.ssh
ssh-keygen -C "edwin@gitlab.xlrit.com" -f edwin_at_gitlab.xlrit.com
```
3. Press enter a couple of times to accept the defaults of the `ssh-keygen` command. 

Now 2 files have been generated: 
* `edwin_at_gitlab.xlrit.com`: your private key (which is secret and should never leave your laptop)
* `edwin_at_gitlab.xlrit.com.pub`: your public key

4. Open https://gitlab.xlrit.com/-/profile menu **SSH Keys** copy paste the content of your public key into the field **Key** and click button **Add key**
5. In file `C:\Users\edwin\.ssh\config` add the following:
```
Host gitlab.xlrit.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/edwin_at_gitlab.xlrit.com
```
6. To verify use command `ssh -T git@gitlab.xlrit.com`. The first time it will ask you to add the fingerprint of the server. Say yes to that. The second time you should get the message:
```
Welcome to GitLab, @edwin!
```

You are now ready to do all sorts of git. For instance clone projects. Of course now you should **Clone with SSH** instead of HTTPS. The latter will still work but as we said, it is less conveniant and less safe. 