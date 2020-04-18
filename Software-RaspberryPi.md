> Last edited: 18-04-20 by William Rousseau
> Author: William Rousseau



## Raspberry Pi Setup :
The RaspberryPi is used to sending and receiving Data from to Android App to the OpenCr card. Also, it is used to save The Data of the positions to a csv files named Data.JSON. The RaspberryPi start the bluetooth connection and the Main program for the data transmission on startup.


### 1. Python3 IDLE
you need to download the Python3 IDE.

#### Open up the Terminal Window and type:
```
sudo apt update
sudo apt install python3 idle3
```
https://projects.raspberrypi.org/en/projects/generic-python-install-python3

### 2. Download Code_For_RaspberryPi
Simply download this Github in your RaspberryPi IN A LOCATION THAT IS EASY TO FIND.

### 3. Start the program
FIRST, Make sure that the OpenCR card is connected and has the right code in it.
#### Open up the Terminal Window and type:
```
python3 /home/pi/Argyll---developement/Software/Code_For_RaspberryPi/Main.py
```

Where /home/pi/Argyll---developement/Software/Code_For_RaspberryPi/ is the direction of your file. It may change, depends on where you downloaded it. Check the line below to see where it is:

PUT THE PICTURE OF THE LINE

### 4. Start the program on StartUp

Go to the file systemd by typing this line:
```
cd /etc/systemd/system/
```
Create a new file
```
sudo nano MainToExecute.service
```
#### In the file MainToExecute.service write
```
[Unit]
Description=-------- To Execute the Main When The Raspberry Pi starts
After=bluetooth.target
Requires=bluetooth.target

[Service]
Type=simple
Restart=always
RestartSec=1
ExecStart=/usr/bin/python3 -u Main.py
WorkingDirectory=/home/pi/Argyll---developement/Software/Code_For_RaspberryPi

[Install]
WantedBy=multi-user.target
```
After, try it in the Terminal Window by typing:
```
sudo systemctl start MainToExecute.service
```
Then
```
sudo systemctl stop MainToExecute.service
```
If it works correctly:
```
sudo systemctl enable MainToExecute.service
```
#### To Disable the Program on StartUp
```
sudo systemctl disable MainToExecute.service
```