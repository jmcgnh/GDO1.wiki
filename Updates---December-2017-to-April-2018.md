## December 2017

## New Electric Imp IDE

I hadn't looked at this code for a while and only just today found that Electric Imp had upgraded their IDE, requiring a bit of code migration. The new IDE works a lot like the old one, so nothing too painful.

## server.save() and server.load()

I discovered a way to keep at least some secrets out of GitHub repositories. The availability of server-side persistent storage of a few kbytes means that things like passwords and keys can be initialized once and then pulled into subsequent agent code, even if the code is a complete rewrite. I added an example file imp-agent-initialization-example.squirrel to show how it is done. This makes it possible to upload Imp code to GitHub AS-IS which I considered to be a significant improvement.

## Phant is dead - StartSSL is no longer giving out free certs

I've been intending for some time to move my Phant server, but now perhaps the focus should be on replacing it. ThingSpeak seems like the most likely possibility at this point.

There's Let's Encrypt to replace StartSSL and I've had some success with the Acme.sh script (https://github.com/Neilpang/acme.sh).

## April 2018

## imp interface changes

Updated code to use imp.net.info().

Phant database still in use.