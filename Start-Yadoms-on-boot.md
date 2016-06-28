# How to start Yadoms on boot


## Linux

Create a file named yadoms located at /etc/init.d/ as administrator

`sudo nano /etc/init.d/yadoms`

Set the right path of yadoms and copy the following text into the file.

> \#!/bin/bash<br>
> case "" in<br>
> &nbsp;&nbsp;&nbsp;&nbsp;start)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Executed commands launched with "start" parameter (during boot)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/opt/yadoms/yadoms-sources/yadoms/builds/yadoms --daemon<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;stop)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Executed commands launched with "stop" parameter (during system halt)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;reload|restart)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stop<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;start<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;<br>
> &nbsp;&nbsp;&nbsp;&nbsp;*)<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo "Usage:  start|stop|restart|reload"<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exit 1<br>
> esac<br>
> exit 0<br>

