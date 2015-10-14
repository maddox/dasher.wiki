## Running Dasher on Bootup

If you would like your Pi to start up Dasher automatically on reboot, you will need to install an "init script". This free [init script template](https://github.com/fhd/init-script-template) is a great place to start.

For example, first go to the [raw template file](https://raw.githubusercontent.com/fhd/init-script-template/master/template) and select the whole page and copy it to your clipboard. Then connect to your pi:

```sh
ssh pi.local
sudo nano /etc/init.d/dasher 
[paste clipboard contents]
```

Now you'll need to modify the top of the file. Here's an example:

```sh
#!/bin/sh
### BEGIN INIT INFO
# Provides: homebridge
# Required-Start:    $network $remote_fs $syslog
# Required-Stop:     $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start daemon at boot time
# Description:       Enable service provided by daemon.
### END INIT INFO

dir="/home/pi/dasher"
cmd="DEBUG=* node app.js"
user="root"
```

This assumes you have installed Dasher to `/home/pi/dasher`.

Now type CTRL+o to save, then enter, then CTRL+x to exit. Now change the file permissions and "install" the script:

```sh
sudo chmod 755 /etc/init.d/dasher
sudo update-rc.d dasher defaults
```

It should now run when your Pi reboots. You can also start it up manually like this:

```sh
sudo /etc/init.d/dasher start
```

To view the running logs, you can `tail` the output log or error log:

```sh
tail -f /var/log/dasher.log
tail -f /var/log/dasher.err
```