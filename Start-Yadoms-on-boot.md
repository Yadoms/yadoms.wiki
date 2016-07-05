# How to start Yadoms on boot


## Linux

Create a file named yadoms located at /etc/init.d/ as administrator

`sudo nano /etc/init.d/yadoms`

Set the right path of yadoms and copy the following text into the file.

~~~~sh
#!/bin/bash
# /etc/init.d/yadoms

### BEGIN INIT INFO
# Provides:          yadoms
# Required-Start:    $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Yadoms daemon
# Description:       This is the Yadoms server
### END INIT INFO


case "$1" in
    start)
        # Executed commands launched with "start" parameter (during boot)
        /opt/yadoms/yadoms --daemon
        ;;
    stop)
        # Executed commands launched with "stop" parameter (during system halt)
        ;;
    reload|restart)
        stop
        start
        ;;
    *)
        echo "Usage: start|stop|restart|reload"
        exit 1
esac
exit 0
~~~~

Make script executable :

~~~~
sudo chmod +x /etc/init.d/yadoms
sudo update-rc.d yadoms defaults
~~~~

