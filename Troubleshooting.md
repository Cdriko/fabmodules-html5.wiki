## When I calculate paths rendering doesn't work i.e. I see a blank screen

Fab Modules use tags like Canvas which are not supported equally in all browsers.
Make sure you are using a recent version of either [Google Chrome](http://www.google.com/chrome/) or [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/) as a browser. They are available on all platforms. 

## In Roland Mill module I cannot move the x,y, but the machine will home and stop

In the current version, before being able to move to a given x,y you need to select a process i.e. (PCB Traces) first.

## In machine modules when I hit the send button I receive the following message: can't connect to 127.0.0.1:12345

You need to have the mod_server.js web socket server running locally for sending data to machines. Please read the install instructions.