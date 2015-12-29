**This will reduce your WinkHub to a simple wifi linux console, the hub will not connect to Winks cloud services and none of your app actions will work etc. If you must have Wink app usage consider investigating other means such as the new local controls APIs in the newer firmware.**

It is possible to cross-compile socat (http://www.dest-unreach.org/socat/) and pipe the raw serial link over IP to another host. Using this method we can communicate directly with the ZM5202 SOC on the WinkHub with other tools like OpenHab, Open Z-Wave Control Pannel, zensystools, etc.

The WinkHub connects to the Z-Wave SOC on /dev/ttySP1. Using a combination of /usr/sbin/zwavetest (to bootstrap the radio), and aprond the WinkHub communicates with the Z-Wave SOC, this means we will have to completely turn down aprond and in effect all WinkHub functions (read portal access and app access).

Writing a new init script to execute first zwavetest to bootstrap the radio and then socat we can then open up a TCP port by which any other host can connect and utilize the radio as if it were a local serial link.

`/usr/sbin/socat -d -d -lm tcp-l:54321,reuseaddr,fork file:/dev/ttySP1,nonblock,raw,echo=0,b115200,icanon=0,parenb=0,cstopb=0,cs8,waitlock=/var/lock/ttySP1 </dev/null &`

The completed init script can be found here [socat init script](https://github.com/wink-hub-root/demystified/blob/master/socat/socat).

We also must modify the default monit configuration and remove aprond from startup, edit /etc/monitrc comment out all lines  with the exception of set daemon. An example can be found here of my monitrc config: [monitrc](https://github.com/wink-hub-root/demystified/blob/master/socat/monitrc).

Lastly we must connect the new host to this serial IP link. Using OpenHab as an example, launch socat as the same user that OpenHab launches and create a pty link in a folder said user has read/write permissions.
`/usr/bin/socat pty,link=/var/lib/openhab/dev/Zwave,waitslave,ignoreeof tcp:WinkHub-IP:54321`
Modify the openhab startup script to add the below argument to JAVA_ARGS_DEFAULT so that the Java framework will be able to access the symbolic link pty interface. `-Dgnu.io.rxtx.SerialPorts=/var/lib/openhab/dev/Zwave` ([OpenHab and serial device symlinks](https://github.com/openhab/openhab/wiki/symlinks)

The OpenHab Z-Wave binding will now have full access to the WinkHub radio, expect that the radio will be identified as Sigma Designs UZB and also that it will not complete init in OpenHab due to a unrecognized specific device class 0x07 (Bridge Device), it will still function. It would also be a good idea to complete reset the radio at this point and start a new Z-Wave network from scratch using either Habmin or perhaps Open-Zwave-Control-Panel.