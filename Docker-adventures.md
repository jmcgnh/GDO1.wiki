I've not used Docker before, but I've heard quite a bit about it. Perhaps it is overhyped? I know that there's some blog entries out there about how totally unsuitable it is, at least in its present state, for production use:

https://www.quora.com/What-are-the-most-common-failures-in-a-Docker-Container-based-based-production-env-And-is-it-possible-to-auto-remediate-from-it

https://thehftguy.com/2016/11/01/docker-in-production-an-history-of-failure/

https://thehftguy.com/2017/02/23/docker-in-production-an-update/

https://news.ycombinator.com/item?id=12872304

but there are also some people who seem to be using Docker successfully. For me, as an amateur hobbyist, failure may not be my biggest worry. But with the very small exposure I've had so far, I can see that there are certain immaturities in this technology.

## Philosophical approaches - minimal or maximal?

One thing I have seen is the different approaches people have to Docker. Some want to package everything needed for an application and its support into a single container. Others advocate keeping each container very simple and have methods for orchestrating the interaction of containers to achieve a similar result to the maxi container. I'm going to try the maxi approach for a while until I understand more.

## What to run it on?

My first docker experiments were on a Turnkey-Linux nodejs appliance. I simply added docker and related packages in attempt to get some experience. The difficulty I have not overcome is getting the configuration extracted enough to make it seem simple and to figure out why the dotenv package does not seem to be working (I'm almost certainly mixing up node and docker problems, as I don't yet have much idea of what I'm doing).

After doing some research on container-oriented Linux distributions, I thought I would try RancherOS first. The documentation is underwhelming. I did my best to follow the instructions at:

https://docs.rancher.com/os/running-rancheros/server/install-to-disk/

but found I was unable to log in to the system after installation: "Server refused our key". The best clue for me was at:

https://github.com/rancher/os/issues/1090

I rebooted from the ISO and mounted the installed-to-disk filesystem. In order to enable ssh logins, I did my usual copy of one of my .ssh folders from a different system into the /home/rancher/.ssh folder on the target. I also had to revisit it and chown rancher:rancher this .ssh folder and contents. Once I had done that, I was able to use ssh to login on the rancher username. The cloud-config.yml files looked right to me (but what do I know), however the ssh keys there were not being honored. There are quite a few error messages showing on the VM console as the machine boots up, but I haven't been able to capture those to see if they help. The stored logs in /var/log on the target file system did not appear to contain those error messages.

===

OK, some more becomes clear on RancherOS. The file user_config.yml file was not right and failed to parse. Fixed it, so maybe the .ssh folder is no longer needed.

Needed to run 

    sudo ros service enable open-vm-tools

and reboot in order to set up communication with ESXi kernel.

===

Also set up an Alpine-virtual instance. Installation required a lot more work than I expected for such a tiny distribution. After installation, needed some additional stuff.

    apk rsync vim open-vm-tools

The triggers for open-vm-tools did not quite do everything needed. 

    rc-update add open-vm-tools

    rc-service open-vm-tools start

## _Docker Containers_ by Christopher Negus

I splurged on buying this book at Barnes and Noble. What helped clinch the deal was that it also appears to get into Kubernetes, which is something one of my fellow robotics team mentors had mentioned as their next step beyond docker containers. I'm making my way through the book, step by step. It looks like I want to set up my own local container registry next so I don't keep on messing with the global docker name space ("phantj" anyone?). I still have a modest amount of space available on my home server, but I'm going to have to add some more datastore volumes to keep this up.