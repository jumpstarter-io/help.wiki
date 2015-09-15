Setting up a custom domain on Jumpstarter is not as hard as it sounds, but if you have never done it before there is quite a bit of new terminology to swallow. This guide will help you to both understand how a domain works and how to set it up in order to properly link it to your new Jumpstarter project.

What do you want to do?

Buy a domain  | Configuration/setup | Troubleshooting
------------- | ------------- | -------------
["I want to buy a domain for my Jumpstarter Site"](#buy-a-domain) | ["I want to configure an existing domain for Jumpstarter"](#configure-a-domain-for-your-jumpstarter-site) | ["I need help, I've changed the settings for my domain but it doesn't work"](#troubleshooting)

##Terminology


Word  | Meaning
------------- | -------------
Custom Domain Name | All computers in the world have an IP-address (E.g: 192.168.0.1). A domain name is a human readable equivalent and is used to identify (one or more) IP addresses. You can buy your own domain from any registrar out there. Jumpstarter partners with [IWantMyName](https://iwantmyname.com/services/developer/jumpstarter-custom-domain) 
Top Level Domain (TLD) | Every domain has a suffix that indicates which top level domain it belongs to. (E.g: `.com` -  commercial business, `.gov` - Government agencies, `.se` - Sweden)
Apex | Also called naked, bare, or root domain. This is your plain domain name. E.g: `mydomain.com`
Subdomain | A subdivision of a domain. E.g: `www.mydomain.com`, `site.mydomain.com`
DNS | The domain name system (DNS) is the way that Internet domain names are located, distributed and translated into IP-addresses.
A record  | This is a DNS setting for a domain. The A stands for *Address*. An A record points directly to an IP-address. (E.g: `jumpstarter.io` → `5.150.253.28`)
CNAME record | This is a DNS setting for a domain. CNAME records can be used to alias one name to another, instead of pointing to a IP-address you point it to another domain name. CNAME stands for Canonical Name. (E.g: `jumpstarter.io`→`jump.st`)
MX record | MX Records tell email delivery applications where an email sent to your domain should be delivered. MX stands for Mail eXchange.
Registrar | A domain name registrar is an organization or commercial entity that manages the reservation of Internet domain names. The place you buy your domain names from.

#Buy a domain

You can buy a domain that is automatically setup for Jumpstarter through our partner [IWantMyName](https://iwantmyname.com/services/developer/jumpstarter-custom-domain). They offer 300+ different top level domains (domain extensions).

1. Go to [IWantMyName](https://iwantmyname.com/services/developer/jumpstarter-custom-domain)
2. Search for the domain name you want to buy and you will be presented with a list of domains available for purchase and their prices.
3. Buy the domain
4. Go to the "Setup" tab in your iwantmyname dashboard.
5. Choose Jumpstarter from the list of services and it will be automatically configured.
6. Login to Jumpstarter and go to your site and add your new domain in the "Custom Domains" field.

Please note that it can take up to 48 hours until the domain name changes has been propagated throughout the Internet.

#Configure a domain for your Jumpstarter Site

Pointing your existing domain name to your Jumpstarter Site requires you to make changes to the DNS settings of your domain name. This is done over at your registrar, the place where you bought your domain. 

If you do not remember where the domain name is registered you can find it out by using a WHOIS lookup service like [WHOis.net](https://www.whois.net/). In the search result you will find a field named `registrar` that will tell your where the domain is registered.

Login to your registrar and change the DNS settings for your domain. We do not offer A-records on Jumpstarter because of reliability and the limitations that comes with it, you can read more about that further down on this page: [Why don't you offer A-pointers?](#why-dont-you-offer-a-pointersthe-limitations-of-a-records)

###Step 1. Preparations

*In this example we will use `example.com` as your domain name.*

 Remove any record for `@`, `*` or `example.com` for your domain. (Any MX, TXT and SPF record should not be touched unless you know what you are doing)

###Step 2. Configuring your domain for Jumpstarter

Add a CNAME record for your domain:

Name / Host / Alias |	Time to Live (TTL) | Record Type | Value / Answer / Destination
------------- | ------------- | ------------- | -------------
empty, @ or * depending on your registrar  | 3600 (if required) | CNAME | jump.st

This will tell browsers that visits your domain to send the traffic to Jumpstarter. If you run into trouble here, please refer to the documentation or support at your registrar.

**NOTE:** Please note that your registrar might not allow CNAME on apex level (you can only apply CNAME records on subdomains). We have a section on this page that will help you with that: [My domain name provider doesn't allow CNAME on apex](#my-domain-name-provider-doesnt-allow-cname-on-apex)

###Step 3. Setting up your Jumpstarter site to accept incoming traffic from your domain

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/addomain.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

Login to Jumpstarter and navigate to your Site. Enter your domain in the field **Custom Domains** and press the `Add domain`-button.

If you want to use `www` or any other subdomain your should add this too (add the full url like so: `www.example.com`). You can add as many domains and subdomains to your site as you like.

###Step 4. Wait

<a href="https://raw.github.com/wiki/jumpstarter-io/help/images/check-domain.gif" target="blank">
<img src="https://raw.github.com/wiki/jumpstarter-io/help/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

Normally the result should be noticeable within 20 minutes but it can take up to 48 hours until the changes has been fully propagated to the entire Internet. 

Jumpstarter can automatically check if the DNS settings are correctly setup. To trigger the check you can click the dropdown menu for your domain under **Custom Domains**. If everything is configured correctly you will get a green check mark on your domain.

If your domain doesn't work after 30 minutes you should read more in our [Troubleshooting section](#troubleshooting) where we explain tools and tips that will help you test further.

##My domain name provider doesn't allow CNAME on apex.

It's common that your registrar only allows A-pointers on apex level (on your naked domain), in other words they do not allow you to set a CNAME for your domain as described above. Read more about the [limitations of A-pointers](#why-dont-you-offer-a-pointersthe-limitations-of-a-records) and why Jumpstarter don't support it.

There are several ways to circumvent this limitation and still be able to use your domain with Jumpstarter.

####Option 1: Use Cloudflare and make your site faster at the same time

Our recommended solution is to start using Cloudflare. There are a lot of benefits, your page will load faster and availability of your web site will increase, better search results and page rank, better protection from SQL injections and DDOS attacks. The best part is that it's free! Cloudflare is a Content Distribution Network and you can read more about it in our blog: How to use a CDN to speed up your web site. It also allows you to use CNAME for your apex domain. The process is simple, you will still pay for the domain at your registrar as usual but DNS settings will be done in Cloudflare.

1. Signup for a free account at https://www.cloudflare.com/
2. Follow the instructions in the signup process on Cloudflare.
3. Setup your DNS settings in cloudflare as described above [Configure a domain for your Jumpstarter Site](#configure-a-domain-for-your-jumpstarter-site).


####Option 2: In case your domain name provider offers ANAME.

Some registrars offer ANAME which is similar to CNAME. Follow the instructions on "Configure a domain for your Jumpstarter Site" but instead of a CNAME add a ANAME

####Option3: Use www instead of apex as primary domain.

Most registrar offers the possibility to redirect traffic from one subdomain to another, this is also possible for your root domain. So you can always redirect traffic from `example.com` to `www.example.com`. Then create the CNAME record for `www.example.com` instead. This is how you do it:

1. Sign in to your registrar.
2. Create a new subdomain: `www` and add a CNAME to `jump.st`.
3. Redirect traffic from your root domain (apex) to `www`. E.g: `example.com`→`www.example.com`.
4. Login to Jumpstarter and add `www.example.com` under Custom Domains for your site.
5. Wait.


##Why don't you offer A-pointers?/The limitations of A-records

In Internet's early days it was decided that your apex (root domain) could only have an A-record, and CNAME could only be assigned to subdomains. This old specification is still around, even though Internet has changed a lot since. An A-record points to an IP, and that might not sound like a big deal but can be extremely limiting. Cloud services like Jumpstarter, Amazon Web Services, Heroku etc reserves the right to change the ip address of your site/project for increased availability. If one site have some issues or need more resources, it can be moved to another server instantly without the guarantee that the IP-address will be the same. So for maximum scalability and increased availability you should avoid using A-pointers. CNAME is better suited for the modern day, since it is points to a domain instead, and therefore you should choose a registrar/DNS proivder that allows CNAME on apex level or use sub-domains (like www) exclusivly.

##Troubleshooting

If you need help with setting up your domain contact our support on support@jumpstarter.io