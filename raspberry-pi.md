**You can use instamsg-python with raspberry-pi. **

You have to download script from [here](https://github.com/InstaMsg/instamsg-python/blob/master/examples/instamsg-raspberrypi.sh)

After download instamsg-raspberrypi.sh change the location of log and python script according to your script location.
**e.g:** if your python script location is /home/pi/instamsg-app.py <br />
so change value of SCRIPT_LOCATION =/home/pi/instamsg-app.py

**Make the file executable:**
$ sudo chmod 777 /etc/init.d/instamsg-raspberrypi

**Now tell your pi to run this script at boot:** 
$ sudo update-rc.d -f instamsg-raspberrypi start 4 <br />
(Note: You can safely ignore the "missing LSB tags" warning.)
