# Introduction
TBD

## Motivation
The motivation for this project is this video: [YouTube](https://www.youtube.com/watch?v=L8qgvaLiFcc).

# Requirement
The main goal with this project is to build a [Lego](https://en.wikipedia.org/wiki/Lego) robot which is controlled via [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi) and several servos (no lego mindstorm or something like that).<br/>
The robot will sequently take pictures of a bulk of trading cards and discard the card after the picture. The used camera will be a special PI camera. In this project I focused on [Magic the Gathering](https://en.wikipedia.org/wiki/Magic:_The_Gathering) as trading card franchise.<br/>
The pictures will be used to find the cards name via Optical character recognition ([OCR](https://en.wikipedia.org/wiki/Optical_character_recognition)). The resulting list can be used to lookup prices of cards for instance or just saved as an inventory. 

# Hardware
* Raspberry Pi Zero with Wifi and GPIOs
* micro SD card >=16GB
** Adapter to write on SD card
* Pi Zero Camera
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
TBD

# Scripts
TBD

# Lego robot patterns
### Lego robot under construction
<img src="./images/theBeginning.JPG" width="48%" alt="Lego robot under construction"><br/>
<img src="./images/theBeginning2.jpg" width="48%" alt="Lego robot under construction with more progress"><br/>
### First pattern of Lego robot
<img src="./images/fristPatternUnderConstruction.jpg" width="48%" alt="First pattern of Lego robot"><br/>
First approach to embed the card movement servo<br/>
<img src="./images/firstapproachServo.jpg" width="48%" alt="Second pattern of Lego robot"><br/>
### New pattern because the card movement servo didn't fit the requirements
<img src="./images/secondPattern2.jpg" width="48%" alt="Second pattern of Lego robot other perspective"><br/>
Used a 360° servo with a wheel this time<br/>
<img src="./images/secondPattern.jpg" width="48%" alt="Second pattern of Lego robot"><br/>

# Log book
Protocol for progress and reminder for new wiki entries.

## 18.09.2020
* Creating AWS account
* Creating servo test python script

## 23.09.2020
* Setup raspberry pi zero
** fail: camera cable is not compatible with pi zero (ordered a compatible one which is also cheaper 🎉)
* first build of robot using lego
** fail: used servo for the card movement was only able to rotate 180° but needed 360°
** the card stopper and release servo works like a charm
* currently using test cards until its save (or at least saver 😜 )

## 30.09.2020
* update robot pattern with new servo for card movement
* install new pi zero camera hard and software
** problem picture properties must be optimated 
** fail: camera cable not correctly plugged in 