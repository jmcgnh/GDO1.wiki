So, attempting to follow the instructions from:

https://letsencrypt.org/getting-started/

https://certbot.eff.org/#debianjessie-nginx

Created file named /etc/apt/sources.list.d/letsencrypt.sources.list containing the line

`deb http://ftp.debian.org/debian jessie-backports main`

then did 

`sudo apt-get install certbot -t jessie-backports`

which appeared to run successfully.

Next step was to run

`certbot certonly`

which ran into a python2-dialog error. Fortunately, other people have run into this, so I found

https://lists.debian.org/debian-backports/2016/08/msg00069.html

which suggested doing

`sudo apt-get install python-dialog=3.3.0-2~bpo8+1`

This solved the dialog error. The next error is that I wanted to run certbot standalone, so I had to supply work, log, and config directories

`certbot --config-dir config --logs-dir logs --work-dir work certonly`

Then I found I had to stop the currently running nginx instance on port 443

`sudo systemctl stop nginx`

And I finally got what appeared to be successful results. These files, however, do not look like the .key or .cert files I ultimately need. Also, these certs only last 90 days, so I need to configure a cron job to renew them in a timely manner and put the results in the proper format and location.

