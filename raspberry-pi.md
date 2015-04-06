**You can use instamsg-python with raspberry-pi.** <br />

You have to downloading instamsg-raspberrypi.sh script from [here](https://github.com/InstaMsg/instamsg-python/blob/master/examples/instamsg-raspberrypi.sh)

After download instamsg-raspberrypi.sh change the location of log and python script according to your script log and python script location. <br />
**e.g:** if your python script location is /home/pi/instamsg-app.py <br />
so change value of SCRIPT_LOCATION =/home/pi/instamsg-app.py

**Make the file executable:** <br />
$ sudo chmod 777 /etc/init.d/instamsg-raspberrypi

**Now tell your pi to run this script at boot:**  <br />
$ sudo update-rc.d -f instamsg-raspberrypi start 4 <br />
(Note: You can safely ignore the "missing LSB tags" warning.)