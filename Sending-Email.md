This page documents the best practices when developing Jumpstarter apps that must be capable of sending email.

## Signing up for an Email SMTP Relay

Sending email in contemporary systems is more restricted than it was 15 years ago. Most email delivery providers aggressively combat spam and it has become the norm simply reject email sent from untrusted peers that don't follow a long list of requirements. **To send email reliably today you need an email relay** that is whitelisted and implements the complex infrastructure that is required.

Jumpstarter does not (and will likely never) provide an email relay service as Jumpstarter is not in the email business. Instead you are recommended to use one of these two great email relay services. They can be used for free in volumes that are small enough:

* [Mandrill](https://mandrill.com/)
* [Sendgrid](https://sendgrid.com/)

After you have signed up you should look for the SMTP details. The information you are looking for is:

* SMTP Host (e.g. smtp.mandrillapp.com)
* SMTP Port (e.g. 587)
* SMTP Username (e.g. user@example.org)
* SMTP Password (e.g. myapikey1234567)

The port should not be 25 as this port is blocked by firewall in Jumpstarter (and on most networks) and it's generally a bad idea to use non-encrypted connections anyway.

Remember that you don't want the end user to be able to see these configuration details as that would allow them to send emails to the SMTP relay directly, bypassing the logic in your application and possibly using it for malicious purposes like spam. You generally want full control over what emails are sent. An app for sending large volumes of email also likely want to implement quotas or plan restrictions.

You could also theoretically force your end-users to provide their own SMTP settings if you are building a mail-oriented app and you expect your users to be technical enough to understand what SMTP is. But it's not generally recommended since it greatly impacts the usability of your app in a negative way.

## Sending email from PHP

The `mail()` PHP function is deprecated as it relies on the (also mostly deprecated) `sendmail` UNIX binary that is not installed in Jumpstarter since it require the local system to act as a mail relay. Avoid it.

You should look up the SMTP facilities/libraries that exist in whatever framework you are using.

## Sending email from Wordpress

For Wordpress we recommend using [the WP Mail SMTP plugin](https://wordpress.org/plugins/wp-mail-smtp) that overrides the `wp_mail()` function so it uses SMTP instead of the deprecated `mail()` PHP function. It also solves the problem of hiding the SMTP admin page and hard coding the SMTP details via its WPMU support.

**Step 1.** Install the WP Mail SMTP plugin in your assembly by downloading it from: https://wordpress.org/plugins/wp-mail-smtp

**Step 2.** The plugin needs to be automatically activated when Wordpress is installed and starts. Enable the plugin in the app env by adding `"wp-mail-smtp/wp_mail_smtp.php"` to the `plugins` array. Here's an example "Assembly Test App Env":

    {
        "id": null,
        "label": null,
        "tagline": null,
        "market_url": null,
        "price_usd": null,
        "extra_env": {
            "plugins": [
                "wp-mail-smtp/wp_mail_smtp.php"
            ]
        },
        "icon_url": null
    }

Restart the assembly after updating the test app env and try starting init. Look at the log and make sure it prints "`[js-init.php] activating app plugin [wp-mail-smtp/wp_mail_smtp.php] (WP-Mail-SMTP)`".

**Step 3.** Now we want to configure all the SMTP details. Normally the plugin expects the end user to specify these details in an admin page it adds, but this UX is poor. Instead we want to run the plugin in WPMU mode so it hides the SMTP admin page and use hard-coded SMTP settings in `wp-config.php` instead.

If you look at the top of `wp_mail_smtp.php` you can see the WPMU mode documented. Here's the recommended config that you should put in `wp-config.php`:

    // Include js_get_env() to set config from Jumpstarter environment.
    require_once __DIR__ . "/wp-content/plugins/jumpstarter/js_get_env.php";

    define('WPMS_ON', true);
    define('WPMS_MAIL_FROM', js_get_env()["ident"]["user"]["email"]);
    define('WPMS_MAIL_FROM_NAME', js_get_env()["ident"]["user"]["name"]);
    define('WPMS_MAILER', 'smtp');
    define('WPMS_SET_RETURN_PATH', 'false');
    define('WPMS_SMTP_HOST', 'smtp.mandrillapp.com'); // <- Enter SMTP host here.
    define('WPMS_SMTP_PORT', 587);
    define('WPMS_SSL', 'tls');
    define('WPMS_SMTP_AUTH', true);
    define('WPMS_SMTP_USER', 'username@example.org'); // <- Enter username here.
    define('WPMS_SMTP_PASS', 'password/api key');     // <- Enter password here.

Change `WPMS_SMTP_HOST`, `WPMS_SMTP_USER` and `WPMS_SMTP_PASS`.

Also make sure you're using version 3.0 (released 2015-01-15) or later of [the Jumpstarter plugin](https://github.com/jumpstarter-io/wp-jumpstarter) as `js_get_env()` support was added in 3.0.

**Step 4.** Finally we should test our setup. The simplest way to do this is to send ourself a password reset. Start the Wordpress blog and go to `/wp-login.php?action=lostpassword`. If the email is delivered, everything works.

If an email is not delivered you most likely want to debug the problem. The simplest way to do that is to add `$phpmailer->SMTPDebug = 2;` after the line `apply_filters('wp_mail_smtp_custom_options', $phpmailer);` in `wp_mail_smtp.php`. This will echo the whole SMTP session to the browser and you can see any errors sent by the server. Just don't forget to remove the line when you're done!

## Sending email from Node

[Here's a great blogpost by Nodejitsu on using SMTP from a Node app.](http://blog.nodejitsu.com/sending-emails-in-node/)

## Sending an email to the app owner

The email address of the app owner can be found in the env (`/app/env`) at `ident.user.email`.