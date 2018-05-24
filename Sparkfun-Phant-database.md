### December 2017 - Phant declared dead

Earlier this month, Sparkfun announced that Phant was no longer being developed or supported. See https://github.com/sparkfun/phant/blob/master/README.md

## Personal Phant Database

I elected to run my own instance of the Sparkfun phant database. One reason is to be able to talk to the instance with https protocol, since using http would expose the private token used to update the database.

Since I have a VMware server running already and I'm somewhat familiar with Turnkey Linux, I just downloaded and deployed the Turnkey Linux Nodejs server. Once it was up, I was able to do "npm phant" and things started working.

More work was required, however.

## Cert

I've been using STARTSSL for free certs. I don't do this often, so each time I have to do it I have to relearn the process.
* sign-in using personal cert
* validate email
* validate domain
* generate CSR on nodejs server using preferred external name  
(don't forget to add a DNS entry for this external name)
* request cert using the CSR
* download cert
* place certificates in the correct location (/etc/ssl/private) and do some work to get them into the correct format
* direct phant https_server to use the certs

In lib/https_server.js, I changed the lines:

    var app = {
       cert: false,
       key: false
     };

to look like: 

    var app = {
       cert: '/etc/ssl/private/cert.pem',
       key: '/etc/ssl/private/cert.key'
    };
  
(These values should be set up in elsewhere, but it requires some modifications of the .bin/serve script where they are accessed as Phant.httpsServer.cert and Phant.httpsServer.key. Or perhaps there is yet some other way to do this configuration. But I've undone the above modifications to lib/https_server.js on my clone).

**Dec 2017 note: STARTSSL has shut down the free cert service I was using, need to move on to Let's Encrypt.**

## Port forwarding

I'm on DSL with dynamically assigned IP addresses, so i use DDNS service dynu.com.

I choose some 5-digit port number to be the external port for phant database on my domain. My router is instructed to forward this port to port 8080 on the nodejs server.

## Use HTTPS instead of HTTP

The only instructions I found on this were at [this Sparkfun/phant issue](https://github.com/sparkfun/phant/issues/197). There a user had modifed https_server.js in a different way than I did, but the advice also said to replace all instances of http_server in the .bin/serve file with https_server

This combination seems to work.

## Set up .env file to locate streams, cert, key, etc

TBD

Meanwhile, I brute-forced the issue by changing .bin/serve as follows around line 20:

    directory: process.env.PHANT_STORAGEDIR || 'phant_streams'

to

    directory: process.env.PHANT_STORAGEDIR || '/var/local/phant_streams'

and again around line 24, but this time with commas

    directory: process.env.PHANT_STORAGEDIR || 'phant_streams',

to

    directory: process.env.PHANT_STORAGEDIR || '/var/local/phant_streams',

(I'm still trying to use dotenv to get the result I want. I've undone that change to .bin/serve in my clone.)

## Reliably start phant as a service on reboot

The Turnkey Nodejs server comes with pm2 and forever already installed, but here's what I did:

(based on [#2559](https://github.com/Unitech/pm2/issues/2559))

(depends on git being installed)

    # npm install Unitech/pm2#development -g
    # pm2 update
    # pm2 startup systemd                         (or, on Alpine, # pm2 startup openrc)
    # pm2 start phant                             (no longer think it's a good idea to say --watch)
    # pm2 save

After that, I did a reboot and verified that phant was restarted on reboot

## Stream naming

For informal use, you can use the stream's alias in the access URL. For uploading, you need to use the proper tokens in your request and to download data programmatically, you appear to need to use the long cryptic stream name. The format of the data coming back is controlled by the suffix. It looks like the .csv or .json formats will be fairly easy to use. You can use things like ?limit=5 and other directives to control how much data is retrieved.

## Future plans

As an educational experiment, I'm looking at running a "phant/nodejs" docker container with /var/local/phant_streams as a storage volume for persistent storage. I've created a fork of sparkfun/phant on GitHub to host this experiment, to which I'll add the customization needed for the parameterization mentioned above.  
* Found https://hub.docker.com/r/jturpin/phant/ which works for http service
* registered with www.npmjs.com so I can publish my results
* trying to confine my changes to .bin/serve with .env for configuration (this seems to be mostly working)
* if specifying the system cert and key files, needs to run as root in order to be able to read them
* can't run vagrant on the tiny nodejs appliance, would have to make several adjustments
* don't know about Grunt yet
* have to make major changes to package.json to be able to publish to npmjs.com

* next step: acquire a new cert just for the database; put the files where phant can find them as user 'node';
* switch to using LetsEncrypt certs?

## CPU usage question

When running on its own Turnkey nodejs host (as a virtual machine), I see approximately 50% CPU usage, which looks like there's something in a single-thread busy loop. Right now, this isn't causing a lot of trouble, but it makes Phant a bad neighbor. Debugging nodejs applications is a whole new territory for me.

### Hints

The logfiles for phant appear under /root/.pm2/logs

So far, the indication is that something is repeatedly trying to restart phant (although it is already running) and that restart fails when it finds it can't bind to port 8080 (because that's where the already running instance is). Perhaps this is a problem with my pm2 configuration?

pm2 ls - shows running apps

Once you figure out which index is causing the problem, it can be stopped with

pm2 stop N --watch 0

where N is the index, usually 0 or 1.

But for a more final solution, just do

pm2 delete N

to get rid of the "extra" process. I then rebooted and checked that there was just one instance running. Checking the status from the vSphere app, I see that the node is now running with minimal CPU.

#### 2018-05-24

Not only is Phant dead, but the substrate of Nodejs has moved on to the extent that it no longer works unless you go back to an older version. I had hopes of applying some fixes and carrying Phant forward, but I no longer have any expectation that I can get this to work.

The interim workaround is to use the stock Phant code on a stock Turnkey-Linux-Nodejs appliance with HAProxy and acme.sh added in to provide https coverage.

Meanwhile, I have not had much success getting either a Thingspeak server or a Thingsboard server instantiated. Thingsboard opaquely requires Zookeeper, which I think I set up on Rancher, but the install of the Thingsboard stack on Rancher still won't go. I haven't found the recipes for Thingspeak to be much easier to follow. So this improvement will likely take me a while.