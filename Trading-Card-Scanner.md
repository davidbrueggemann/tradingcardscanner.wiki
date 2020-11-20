# Introduction and motivation
[Magic the Gathering](https://en.wikipedia.org/wiki/Magic:_The_Gathering) is one of the oldest, biggest and well-known trading card games. It exists since 1993.<br/> Currently there are over 20000 unique cards available and every year many cards are added and reprinted in [Base/Core Sets](https://en.wikipedia.org/wiki/List_of_Magic:_The_Gathering_sets#Base/core_set_editions), [Expansion Sets](https://en.wikipedia.org/wiki/List_of_Magic:_The_Gathering_sets#Expansion_sets), and [others](https://en.wikipedia.org/wiki/List_of_Magic:_The_Gathering_sets#Other_sets). <br/> <br/> Some cards could become very expensive, because of power in game in certain game formats or because of rareness.<br/> <br/> 
Personally, I have several cards in my inventory. In case I ordered new cards to extend the inventory or upgrade my decks, I needed to inventory the cards manually to check the price and keep my inventory list up to date. I wanted to automate this.

## Idea
I got the pattern and idea for this project from this video: [YouTube](https://www.youtube.com/watch?v=L8qgvaLiFcc).

# Requirement
The main goal with this project is to build a [Lego](https://en.wikipedia.org/wiki/Lego) robot which is controlled via [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi) and several servos (no lego mindstorm or something like that).<br/><br/> 
The robot will sequently take pictures of a bulk of trading cards and discard the card after the picture. The used camera will be a special PI camera. In this project I focused on Magic the Gathering as trading card franchise.<br/><br/> 
The pictures will be used to find the cards name via Optical character recognition ([OCR](https://en.wikipedia.org/wiki/Optical_character_recognition)). The resulting list can be used to lookup prices of cards for instance or just saved as an inventory. 

# Hardware
* Raspberry Pi Zero with Wifi and GPIOs
* micro SD card >=16GB
** Adapter to write on SD card
* Pi Zero Camera
* micro USB charger 
* Breadboard 
* Jumper cables
* Breadboard Power adapter module 5V
* 2x Servo 360°
* 1x Servo 180°
* Lego 

# Software
* PI operating system
* Python 
* SSH on operating computer for remote control
* AWS S3 for OCR
* Amazon Rekognition feature for OCR 

# Setup
## Raspberry Pi
* Download and install [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) to the micro SD card. Use the lite version of the Raspberry OS if you want to use the raspberry remotely only.
* Create an empty SSH file in resulting boot partition on the SD card to enable the SSH remote access
* Create a [wpa_supplicant.conf](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) in boot partition
* Update System and install pip for Python which is necessary to install additionally Python packages <br/>
`sudo apt-get update`<br/>
`sudo apt-get install python-pip`<br/>
* install Pillow for python using pip <br/>
`pip install Pillow`
* install git for script access
`sudo apt-get install git`
* IN CASE OF Python3
`sudo apt-get install python3-dev python3-rpi.gpio`
`sudo -H python3.7 -m pip uninstall numpy&&sudo apt purge python3-numpy&&sudo -H python3.7 -m pip install --upgrade pip&&sudo -H python3.7 -m pip install numpy`
`sudo -H apt install python3-picamera`
`sudo apt install libwebp6 libtiff5 libjbig0 liblcms2-2 libwebpmux3 libopenjp2-7 libzstd1 libwebpdemux2`
`sudo apt-get install libatlas-base-dev`

## AWS on Rasp Pi
* install boto3 to python for uploading files to AWS via python
`python -m pip install boto3`
* Create ~/.aws/credentials own raspberry with your credential from https://console.aws.amazon.com/iam/home?region=eu-central-1#/security_credentials like 
`[default]
aws_access_key_id=XXXXXXXXXXXXXX
aws_secret_access_key=YYYYYYYYYYYYYYYYYYYYYYYYYYY`
## AWS

* [Examples for text detection ](https://docs.aws.amazon.com/rekognition/latest/dg/text-detecting-text-procedure.html)

## Camera 
<img src="./images/optimizedCameraSetting.png" width="48%" alt="Optimized Camera setting validated with mpeg Stream"><br/>
<img src="./images/optimizedCameraSettingWithCard.png" width="48%" alt="Optimized Camera setting (with Card) validated with mpeg Stream"><br/>

## Breadboard
TBD


# Scripts
* [servotest.py](https://github.com/davidbrueggemann/tradingcardscanner/blob/main/servotest.py)
* [awsupload.py](https://github.com/davidbrueggemann/tradingcardscanner/blob/main/awsupload.py)
* [awsdetecttext.py](https://github.com/davidbrueggemann/tradingcardscanner/blob/main/awsdetecttext.py)

Card falls after text rekognition (may you need to wait for a short time to see the animation)<br/>
![](./images/cardFallsAfterScan.GIF)<br/>
First success for text rekognition<br/>
<img src="./images/firstSuccessTextReg.png" width="48%" alt="First success for text rekognition"><br/>

# Lego robot patterns
### Lego robot under construction
<img src="./images/theBeginning2.jpg" width="48%" alt="Lego robot under construction with more progress"><br/>
### First pattern of Lego robot
<img src="./images/fristPatternUnderConstruction.jpg" width="48%" alt="First pattern of Lego robot"><br/>
First approach to embed the card movement servo<br/>
<img src="./images/firstapproachServo.jpg" width="48%" alt="Second pattern of Lego robot"><br/>
### New pattern because the card movement servo didn't fit the requirements
<img src="./images/secondPattern2.jpg" width="48%" alt="Second pattern of Lego robot other perspective"><br/>
Used a 360° servo with a wheel this time<br/>
<img src="./images/secondPattern.jpg" width="48%" alt="Second pattern of Lego robot"><br/>
pattern optimized<br/>
<img src="./images/secondPatternOptimized.jpg" width="48%" alt="Second pattern of Lego robot optimized"><br/>
Close look to card movement servo<br/>
<img src="./images/servoCardMovementClose.jpg" width="48%" alt="Close look to card movement servo"><br/>
Camera front<br/>
<img src="./images/cameraFront.jpg" width="48%" alt="Camera front"><br/>
Camera back<br/>
<img src="./images/cameraBack.jpg" width="48%" alt="Camera back"><br/>
Lego Bumpers for card stopper to improve card flow<br/>
<img src="./images/cardStopperWithBumpers.jpg" width="48%" alt="Lego Bumpers for card stopper"><br/>
Second wheel for card movement<br/>
<img src="./images/newSecondServo.jpg" width="48%" alt="Second wheel for card movement"><br/>
Card falls after text rekognition<br/>
![](./images/cardMovementTwoWheels.GIF)<br/>
Additional cable management for second wheel<br/>
<img src="./images/newCableFlowForServos.jpg" width="48%" alt="Cable management second wheel"><br/>

New Card flow for piles (not optimised yet)<br/>
![](./images/pileCardFlow.gif)<br/>
New Lego pattern for card movement robot to handle pile of cards<br/>
<img src="./images/firstScanningWithPile.jpg" width="48%" alt="New Lego pattern for card movement robot"><br/>
Card separator which should prevent to drop more than one card<br/>
<img src="./images/cardSeparator.jpg" width="48%" alt="Card separator"><br/>
Complete pattern after update of card movement robot to handle pile of cards<br/>
<img src="./images/newLayoutForPile.jpg" width="48%" alt="New overall Lego pattern for card movement robot"><br/>


# Good to know section
* Pi Camera has a [manual focus](https://projects.raspberrypi.org/en/projects/infrared-bird-box/6)
# Log book
Protocol for progress and reminder for new wiki entries.

## 18.09.2020
* Creating AWS account
* Creating servo test python script

## 23.09.2020
* Setup raspberry pi zero
> fail: camera cable is not compatible with pi zero (ordered a compatible one which is also cheaper 🎉)
* first build of robot using lego
> fail: used servo for the card movement was only able to rotate 180° but needed 360°
> the card stopper and release servo works like a charm
* currently using test cards until its save (or at least saver 😜 )

## 30.09.2020
* update robot pattern with new servo for card movement
* install new pi zero camera hard and software
> problem picture properties must be optimated 
> fail: camera cable not correctly plugged in 

## 02.10.2020
* setup git repo and write Wiki page
* add servo test script to git repo
* add aws upload script to git repo
* experimenting with camera focus

## 07.10.2020
* add second wheel for card movement
* optimize card flow while movement with lego bumper
* implement second wheel in python
* add pictures for docu

## 16.10.2020
* separate picture and camera handling in python script
* redesign lego pattern for card movement robot
* now possible (but not optimal) to scan a pile of cards 

## 6.11.2020
* optimise camera setting using https://github.com/jacksonliam/mjpg-streamer to stream the cam to laptop
* add text file creation
* add parameters for main to disable AWS upload and camera usage
* add card pile count and control flow using the count
* rename main 
* improve stability

## 20.11.2020
* add Python 3 support
* add motion detection via camera