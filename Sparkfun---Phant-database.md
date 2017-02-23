I elected to run my own instance of the Sparkfun phant database. One reason is to be able to talk to the instance with https protocol, since using http would expose the private token used to update the database.

Since I have a VMware server running already and I'm somewhat familiar with Tunrkey Linux, I just downloaded and deployed the Turnkey Linux Nodejs server. Once it was up, I was able to do "npm phant" and things started working.

More work was required, however. TBD

* cert
* port forwarding
* use https instead of http
* set up .env file to locate streams, cert, key, etc
* reliably start as a service on reboot
* stream naming