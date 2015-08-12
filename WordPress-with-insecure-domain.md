##WordPress with insecure domains

Jumpstarter makes it possible to use a WordPress installation with a random generated password defined for the `admin` user but still be able to login using using a feature we call `reflected login`. Since you as a user is authenticated in our system and we know that you own the site that you're trying to log in to, we create an authentication cookie that the site can verify is correct and log you in without the need for passwords. 

However, this comes at a price. Jumpstarter will only send these authentication cookies over secure communication lines (eg. HTTPS). This means that if you add a domain that doesn't support the https protocol you will no longer be able to use the `reflected login` system since the authentication cookie would be sent in cleartext over the internet.

If you've added a domain to your WordPress site and now is unable to login please follow the following steps:

### Steps for setting the `admin` password

* Go to your WordPress site in the Jumpstarter panel
* Remove all domains connected to it
* Click the `WordPress Login` button
* In the WordPress panel, navigate to `Users → Your Profile` and set a password for the `admin` account
* Go to your WordPress site in the Jumpstarter panel
* Re-add your domain

Now you should be able to login to the site with the username `admin` and the password you chose.
