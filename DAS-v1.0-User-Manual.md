One of the main features of the DAS is the web server that runs on the Raspberry Pi which allows us to collect data from the Raspberry Pi with any device connected to the same network as the DAS. To achieve this, we use a Telstra USB Dongle as our router.

# Setting up the Local Area Network
To get the dongle up and running, you will need to plug the Telstra USB Dongle to any USB port that is powered (Power bank, wall adapter, laptop etc. is fine). 

Once the USB is up and running, you should be able to view the MHP_MobileNet wifi network that the Telstra USB Dongle has created.

To connect to the network, using the password provided on the Google Docs. Once connected, the device that you are using is on the same network as the DAS!

# Turning on the DAS
To turn on the DAS, all you need to do is flick the switch, located at the bottom of Figure 5, to the left. Flicking the switch to the right will turn the DAS off.

Once you turn on the DAS, you will see LEDs blinking. The LEDs will keep blinking for around 1-2 minutes in order to wait for the Raspberry Pi to boot up. 

Once the LEDs stop blinking, you are ready to record data!


# Recording data on the DAS
At this point, you will have:
- Set up the Telstra USB dongle
- Logged into the MHP_MOBILENET network
- Turn on the DAS
- Lights have stopped blinking

To record data, all you need to do is press the red button.

As a form of user feedback, the DAS will shine a green LED when recording. The red LED will turn on as well if the GPS module is unable to collect data.

To stop recording, press the red button again. Once stopped recording, the LEDs will turn off as well.

# Collecting data
To get the data off the Raspberry Pi, go onto any web browser and type the following into the address bar: http://192.168.100.1/html/home.html

_Important: Make sure you are on the MHP_MOBILENET network!!!_

Upon typing the address onto a web browser, you will see the web page in Figure 8. Using this, we are able to see what IP address the Raspberry Pi, on the DAS, is currently using. To do this, click on the Wifi symbol located on the top right of the page.

From Figure 10, we can see that the Raspberry Pi is currently using the IP address of 192.168.100.102 . 

_Important: IP address may change every time the Raspberry Pi needs to reconnect to the network._

Now that we know the IP address of the Raspberry Pi, go and type <raspberry-pi-address>:5000 into any web browser. For example: 192.168.100.102:5000

If you followed everything correctly, you will be greeted by a beautiful website as seen below in Figure 11.

Once you are able to see this web page, you will have followed every step correctly so far.
- To collect a list of files on the DAS type: <ip-address>:5000/files
- To download the latest csv file from the DAS: <ip-address>:5000/files/recent
- To download a specific file from the DAS: <ip-address>:5000/files/<file-name>

All commands can be found in the README file on the repository https://github.com/monash-human-power/MHP-DAS-Web-Server

Normal usage would be to type in <ip-address>:5000/files/recent to download the latest csv file that the DAS would have written into.

If that does not get the right file, type in <ip-address>:5000/files to get a list of files stored on the pi, find the csv file that you want and use <ip-address>:5000/files/<file-name> to download that specific file.

Note that, each csv file will be named: data_YYYY_MM_DD_HHMMSS.csv


# Troubleshooting
How do I connect the wires?
See https://drive.google.com/open?id=1ETzLpIgzdDKVkMsS51CXOlEhoNlFyMby
for wiring diagram.


When I press the red button (record), the light doesn’t turn on!
Have you tried turning it off and on again?


I can’t connect to the web server
There are many reasons why, here are some fixes:
- Is the Telstra USB dongle plugged in and have lights switched on?
- Are you logged into MHP_MOBILENET?
- Did you turn on the DAS?
- Did the LEDs stop blinking after you turned it on?
- Did you connect to the IP address of the Raspberry Pi?
- Did you also add the :5000 (To signify port 5000) to the end of the IP address?

The DAS didn’t record data
- Try pressing the record button and see if the LED turns on. 
- Check if a new file has been created on the web server when you press the record button by typing <ip-address>:5000/files
- Otherwise, just turn it off and on again.

The LED keeps blinking help!!
You have to wait at least a minute for the Raspberry Pi to boot up!







