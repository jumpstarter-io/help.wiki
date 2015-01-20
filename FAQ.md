## SSH Keys

### How do I generate a public SSH key?
**Mac/Unix/Linux**
* Open the terminal
* Type the following command to generate an SSH key 

`ssh-keygen -t rsa`

* Keep pressing enter until the key is generated
* Type the following command to view the newly generated SSH key

`cat  ~/.ssh/id_rsa.pub`

It should look something like this:

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ(lots of text)5U52RJLpuIkL user@host
```

* Copy the entire contents of the file
* Go to SSH Keys in Jumpstarter and paste the contents of your key, then click Add Public Key
* Log into one of your Jumpstarter projects without entering a password to validate that it works!

**Windows**
* Download PuTTygen
* (Parameters Panel) At the bottom panel you are able to choose what type of key to generate. Select SSH2 RSA
* (Actions Panel) Click the **Generate** button
* (Key Panel) Move the mouse around in order to generate the key until the progress bar is full
* (Key Panel) Enter a passphrase in **Key Passphrase** and confirm it in the field below **Confirm passphrase**
* (Actions Panel) Click the **Save private key** button. You have to save it in order for the public key to work
* (Key Panel) Right click in the field **Public key for pasting into…** and choose Select All
* (Key Panel) Right click again in the same text field and choose **Copy**
* Go to SSH Keys and paste the contents of your key, then click **Add Public Key**
* Log into one of your Jumpstarter projects without entering a password to validate that it works!

### What is an SSH key?
Imagine logging into your Jumpstarter projects without EVER using a password.

SSH keys allows you to do just that. It's a way of authenticating logins without using a password. This is extremely convenient when you have multiple Jumpstarter projects that you need to access frequently and want to avoid the pain of entering a password each time.

