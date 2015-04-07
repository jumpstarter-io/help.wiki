<a name="ssh-keys"></a>
#SSH Keys

SSH keys are one way of authenticating logins without using a password. This is extremely convenient when you have multiple Jumpstarter projects that you need to access frequently and want to avoid the pain of entering a password each time.

###How to generate ssh keys
**Linux / OS X**

* Open the terminal
* Type the following command to generate an SSH key 

`ssh-keygen -t rsa`

* Keep pressing enter until the key is generated
* Type the following command to view the newly generated SSH key

`cat  ~/.ssh/id_rsa.pub`

It should look something like this:

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ...lots of text...5U52RJLpuIkL user@host
```

* Copy the entire contents of the file
* Go to SSH Keys in Jumpstarter and paste the contents of your key, then click Add Key
* Start [jsc](Jumpstarter-Console) to verify that the key works

**Windows**

* Open cmd
* Run `mkdir C:\Users\<username>\.ssh`
* Download [PuTTygen](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* (Parameters Panel) At the bottom panel you are able to choose what type of key to generate. Select SSH2 RSA
* (Actions Panel) Click the **Generate** button
* (Key Panel) Move the mouse around in order to generate the key until the progress bar is full
* (Conversions Menu) Click `Export OpenSSH key`, ignore warning about passphrase. Save the file as `id_rsa` in `C:\Users\<username>\.ssh\`
* (Actions Panel) Click `Save public key`. Save the file as `id_rsa.pub` in `C:\Users\<username>\.ssh\`
* (Key Panel) Right click in the field **Public key for pasting into…** and choose Select All
* (Key Panel) Right click again in the same text field and choose **Copy**
* Go to SSH Keys and paste the contents of your key, then click **Add Key**
* Start jsc to verify that the key works

