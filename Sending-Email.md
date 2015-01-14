This page documents the best practices when developing Jumpstarter apps that must be capable of sending email.

## Signing up for an Email SMTP Relay

Sending email in contemporary systems is more restricted than it was 15 years ago. Most email delivery providers aggressively combat spam and it has become the norm simply reject email sent from untrusted peers that don't follow a long list of requirements. **To send email reliably today you need an email SMTP relay** that is whitelisted and implements the complex infrastructure that is required.

Jumpstarter does not (and will likely never) provide an email relay service. This is because we believe in doing few things well, not doing many things poorly. Some other services we don't provide is lawn mowing and piano lessons.

Here are two great email relay services we recommend that can be used for free in volumes that are small enough:

* [Mandrill](https://mandrill.com/)
* [Sendgrid](https://sendgrid.com/)

After you have signed up you should look for the SMTP details. The information you are looking for is:

* SMTP Host (e.g. smtp.mandrillapp.com)
* SMTP Port (e.g. 587)
* SMTP Username (e.g. user@example.org)
* SMTP Password (e.g. myapikey1234567)

The port should not be 25 as this port is blocked by firewall in Jumpstarter (and on most networks) and it's generally a bad idea to use non-encrypted connections anyway.

Remember that you don't want the end user to be able to see these configuration details as that would allow them to send emails to the SMTP relay directly, bypassing the logic in your application and possibly using it for malicious purposes like spam. You generally want full control over what emails are sent and should even consider implementing quotas or plan restrictions if users of your app could send large volumes.

You could also theoretically force your end-users to provide their own SMTP settings if you are building a mail-oriented app and you expect your users to be technical enough to understand what SMTP is. But it's not generally recommended since it greatly impacts the usability of your app in a negative way.

## Sending email from Wordpress

## Sending email from PHP

## Sending email from Node

[A great blogpost with examples on how to build a Node app that sends email.](http://blog.nodejitsu.com/sending-emails-in-node/)
