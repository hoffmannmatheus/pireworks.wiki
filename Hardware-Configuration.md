# Initial Audio Setup for RPi

## Prerequisites
* RPi 3
* Raspian Jesse
* USB Microphone
* Pierworks Source Code

## Required Packages
`sudo apt-get install` these packages
* python3
* portaudio19-dev
* pulseaudio 
* pulseaudio-module-zeroconf 
* alsa-utils 
* avahi-daemon

## Verification
Run `arecord -l`.  
The expected result is `card 1: Device [USB PnP Sound Device], device 0: USB Audio [USB Audio]`  
_**Note: If no devices are shown, the code will not properly execute.**_

## Running
Execute the test script by running `python mic_audio_fft.py`.  
The expected result is scrolling and changes values similar to this `low = 86 mid = 3014 high = 6029`