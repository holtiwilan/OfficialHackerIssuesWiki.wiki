Welcome to the OpenSourceHackerMagicDevice wiki!
# Tipping Jar
If you appreciate my work, maybe you Tip me a coffee https://www.paypal.com/paypalme/TimHolzhausen

# IMPORTANT
iPhone Users:
Stay away from 17.4 update in Europe.
Since IOS 17.4 Add to Homescreen will not make the Web App fullscreen anymore.
[https://forums.developer.apple.com/forums/thread/745414](https://forums.developer.apple.com/forums/thread/745414)

This seems to be a go to solution:
https://apps.apple.com/de/app/kiosk-fullscreen-browser/id1544947623

Settings:

<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/a9cd858349bff73d9fee4b8ea141b8c0481d16d3/pictures_for_FAQ/IMG_0002.PNG" height="300">

# INSTALL
## OTA
With Version 1.7, I introduce OTA update possibility.
To use OTA you have to have at least Version 1.7 of my firmware installed. 
- Download the latest release [here](https://github.com/holtiwilan/OpenSourceHackerMagicDevice/releases)
- Log into the Wi-Fi provided by the Hacker Device
- Got to http://192.168.4.1/update
- upload the bin File you want to install
- There might be a "no Connection" error on the Screen. That's fine, the Wi-Fi will be gone because of the update.
- After the upload, wait for the device to reboot (known by the vibrations, takes about 20 seconds)
- You have to reconnect to the Wi-Fi.
- If the Web App looks weird, please reload the Page (close the Web App and reopen it)
## Wired
- Download the latest release [here](https://github.com/holtiwilan/OpenSourceHackerMagicDevice/releases)
- Go to this link on your computer (no tablets): https://esp.huhn.me. Open it MANDATORY with Chrome, Edge, or Opera.
- Click on "CONNECT".
- Plug your ESP8266 board or HACKER device into the computer. Select the option that appears.
- Click on "SELECT", then choose the .bin file you downloaded in Step 1
- Click on "ERASE" and wait for the word "FINISHED" to display.
- Then click on "PROGRAM" and wait...
- Unplug and turn on your ESP8266 board or HACKER device. Connect to the WIFI and go to the IP address: 192.168.4.1 or : http://magic.hacker

If if will not work with the Webside, try to install [esphome-flasher](https://github.com/esphome/esphome-flasher/releases)
- Pick the right COM Port and the firmware.
- click "Flash ESP"

If you want to go deeper into the Rabbithole follow these Instructions from Spacehuhn. --> https://deauther.com/docs/diy/installation-arduino

## Board Driver
Make sure your Board is recognized by your system. Plug it in, and check the Settings. If the board got a COM Port, everything is fine.
If not, install the needed driver:
The driver depends on the installed USB-to-serial chip. The manufacturers usually specify the driver required, otherwise a look at the data sheet helps to see which one is the right one:
- Virtual COM Port driver from FTDI --> http://www.ftdichip.com/Drivers/VCP.htm
- CP210x USB to UART Bridge VCP Drivers from Silicon Labs --> https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
- CH340/341-diver from WinChipHead chinese webside) --> http://wch.cn/download/CH341SER_ZIP.html

# Features
## General usage
Over all, the Features are the same as in the original Firmware, plus a few extras.

In case there are no Access points around, the device tries to find some for some time (up to 40 seconds) and then give up. It then vibrates once for 1 second (longer than normal) before it vibrates twice when ready, also when opening the Web App it will try to get the Access points in the aera for displaying them at the reveal. So it might take some time again. It will vibrate once long if there are no Wi-Fi's around.

If there are no WI-FI's at all, rethink, if the trick will be strong and is worth to perform.

## Export of Settings and Words
At the bottom of the Settings and Words section in the Web App you can export a JSON File.
For the Words file, this is handy, because you can edit it on your computer for your needs.
The Settings file can be used to restore your favorite Settings after installation of a new version.

## Import of Settings and Words
At the bottom of the Settings and Words section in the Web App you can import a JSON File.
You can search for a file via the Button.
### Importing Words
After clicking the import Button, the Import will start. It is finished, when you can see your new Words in the list. The Saved Messages come a bit too early.
### Importing Words for Booktest
You can import a Words JSON with up to 999 Words.
After the import, the words will NOT show up in the List!!!
### Importing via Textfield
With Version 1.10 there is a Textarea where you can paste a wordlist (e.g. from the [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1unuh5rzCvaLyW5ey7icqUp7igy-zzHYXf6zbUoN0eP4/edit?usp=sharing) )

### Exporting via Textfield
You also can export the Words to that Textaerea to insert the words to the Spreadsheet. But this might be done with a Computer which is also connected to the internet via Cable. to have A internet connection while connected to the Hacker Wi-Fi.


### Importing Settings
After clicking the import Button, the Import will start. It is finished, when the Saved Messages will come.

After importing, it might that the PIN Entry will not work. Just restart your device.

## Book test
You can now reveal up to 999 Words.
In the Settings, you can activate the Booktest Mode. If this Mode is active, you can import a JSON with up to 999 Words. This takes Place in the Words Section. An Example pages.json can be found in the ["Settings and Words" Folder on GitHub](https://github.com/holtiwilan/OpenSourceHackerMagicDevice/tree/main/settings_and_words) .
The Words for the Pages will be gone, when the Web app is reloaded or the device is restarted. 
It will only be present in the Working Storage of the Device.
To enter a Page number via the PIN entry, just start with Number 9 followed by the page number you want to reveal.
Remember to deactivate the Booktest Mode, if you want to reveal an "alphabet" Word.

##  HID Support
If you activate the HID Support in the Settings, you can enter the PIN via a Bluetooth keyboard or any device which will act as a keyboard like Illuminati Thumper 2.
Just enter a Number and Press Enter. The Broadcasting will start.
To end sending the beacons, press Backspace. It will stop the broadcast without the need to click on the Screen.

Activating this feature may lead into Problems with entering a SSID to the PIN field directly, because of interpretation of the Enter and Backspace key.

##  Rostami Clockswipe Support
<img src="https://rostamimagic.com/inject-manual/wp-content/uploads/2017/10/Clock_2.png" height="300">

With Version 1.11 you can use this mode to enter Cards with the Rostami clock face swiping metod.
Either on Screen or with a remote control like [this](https://www.google.com/imgres?imgurl=https://m.media-amazon.com/images/I/51F8Ga4qqgL._AC_UF894,1000_QL80_.jpg&tbnid=ryUDEV2VY-2TTM&vet=1&imgrefurl=https://www.amazon.com/Bluetooth-Page-Turner-Selfie-Remote/dp/B082DH1QSB&docid=2vSVintfnMmp6M&w=760&h=1000&source=sh/x/im/m1/2&kgs=d49a376a6a553d53)

This modes starts with a black screen with a little white dot in the top left corner. You can swipe and will get a vibration of the deivice if the swipe is registered. If the Card is entered, sending will start automaticaly and you will get noticed by vibrations. 
To Stop sending, make d doubleclick on screen or with remote.

To see the Screen, again, just doubelclick.

Sending of Wi-Fi's will start automatic, if the card is fully entered. To Stop sending just doubbleclick in the middle of the remote or on Screen.
Then you can immideatly enter a new card.
More informations [here](https://rostamimagic.com/inject-manual/home/getting-started/the-clock-face-swiping-method/?fbclid=IwAR1I6xnSwBKpohaZUSWSDRL5a6QCidUFMXEefUv6bGu0jqdkblndJiBVoZc)
### Rotate Clockswipe Remote
If you want to hold the remote upside down, activate this feature.

## Multichannel Broadcasting
If enabled, beacons will be sent on multiple channels, If disabled, channel 1 is used. Enabling will hopefully help with seeing the Wi-Fi's on Android phones. Channel 1 seemed to be the best choice with iPhone 15 phones. This Channel is also within the multichannel broadcast

## Broadcasting after a time delay
Enabling this feature will allow you to delay the broadcast of the Beacons after a settable amount of time.
Eg: You set the delay to 60 seconds. Then you enter a pin and press "Emergency" or "OK". The Broadcast will start after one minute.
You can set a time to vibrate before broadcasting the beacons. Then the device will vibrate (for example 5 seconds) before the Broadcast starts.

## Enable or Disable Vibrations
### Vibrate on startup
If enabled, the Device will vibrate once when you turn the power on.

### Vibrate when ready
If enabled, the Device will vibrate twice when the setup is done, and you can connect to its Wi-Fi. (Will take approx. 8-10 seconds after turning on).

## Use the hacker device as a thumper
The device can act as a thumper device and will vibrate the morse code of the inserted Word or Number. 

Enter the Word in the "Enter PIN" field and click "Emergency" or "OK". To just send one vibration as a thumper, use letter 2 for a short or letter t for a long vibration.

## Reverse the PIN entry
If in your language it makes sense to reverse the input of the Value and Suit you can enable this feature in the settings.
You then can input the Suit first (starting with 0) followed by the Value ex. 0312 --> Queen of Clubs

## Broadcasting multiple SSID's 
If you enable "Multi Broadcast" in the Settings, you will send Wi-Fi's for each Word in your Word-List.
Normally, they will appear in Alphabetic Order on the Spectator's Phone, so maybe add a prefix.
They should be sorted in this order:
0 9 ! " # $ % & ( ) * + , - . / : < > ? @ [ \ ] ^ _ ` a A z Z { | } ~
Please do not use semicolon, that will lead to problems.
To broadcast the multiple Names, enter anything on as PIN and start sending.
If you want to send only one Card or Word, you have to disable Multi Broadcast again.
### From Version 1.9.6 on: 
If you have the placeholder §ph in your Wordslist, you can enter a card via PIN or anything via Keyboard at the PIN field. This will replace the §ph placeholder and broadcast this. 
NOTE: The SSID's can be only 30 Charaters long!

## Over The Air updates
With Version 1.7, I introduce OTA update possibility.
* Download the latest release here
* Log into the Wi-Fi provided by the Hacker Device
* Got to [http://192.168.4.1/update] or follow the link on the Settings Screen
* upload the bin File you want to install

There might be a "no Connection" error on the Screen. That's fine, the Wi-Fi will be gone because of the update.
After the upload, wait for the device to reboot (known by the vibrations, takes about 20 seconds)
You have to reconnect to the Wi-Fi.
If the Web App looks weird, please reload the Page (close the Web App and reopen it)

## Send SSID on startup
With Version 1.9, there is the option to send a Wi-Fi directly after the start of the device.
The device will then vibrate 4 times when it start sending. You can enable this feature in the Settings and also enter a Wi-Fi name to send.

The device will stop sending, when you connect to it's (Hacker) Wi-Fi and open the Web App (or Webpage 192.168.4.1)

You then can use it as normal.

# Settings
## General Settings
<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/c3253bb8e562cd31bea189923cab76fdd1f5b462/pictures_for_FAQ/settings_general2.png" height="300">

### Device Name
The SSID the device will provide to connect to.
The Password will always be HACKER1234

### Vibrate on startup
If enabled, the Device will vibrate once when you turn the power on.

### Vibrate when ready
If enabled, the Device will vibrate twice when the setup is done, and you can connect to its Wi-Fi. (Will take approx. 8-10 seconds after turning on).

## Modes & Features
<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/b41564c5c61c32b724cc2ada4ee29bbc2cd7bb2e/pictures_for_FAQ/settings_modes_features.png" height="300">

### Booktest Mode
If this Mode is active, you can import a JSON with up to 999 Words. This takes Place in the Words Section. An Example pages.json can be found in the "Settings and Words" Folder on GitHub.
The Words for the Pages will be gone, when the Web app is reloaded or the device is restarted. It will only be present in the Working Storage of the Device.
To enter a Page number via the PIN entry, just start with Number 9 followed by the page number you want to reveal.
Remember to deactivate the Booktest Mode, if you want to reveal an "alphabet" Word.

### Multi Broadcast
If you enable "Multi Broadcast" in the Settings, you will send WiFi's for each Word in your Word-List.
They will appear in Alphabetic Order on the Spectator's Phone.
To broadcast the multiple Names, enter anything on as PIN and start sending.
If you want to send only one Card or Word, you have to disable Multi Broadcast again.

### Send Wi-Fi on Startup
If enabled, beacons will be send when the device is started

### Start SSID
The Wi-Fi Name to send if send Wi-Fi on Startup is enabled

## Reveal Settings
<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/b41564c5c61c32b724cc2ada4ee29bbc2cd7bb2e/pictures_for_FAQ/settings_reveal.png" height="300">

## Multichannel Broadcasting
If enabled, beacons will be send on multible channels, If disabled, channel 1 is used.

### Encrypted
The SSID('s) that will be sent are encrypted to look hacker like

### Without dot
The SSID('s) that will be sent will not have the dot in front. The dot will sort the SSID's at the beginning of the List of Wi-Fi's on the spectators phone

### Reveal Mode
If turned on this enabled the 'Glitch' reveal whereby 

### Reveal delay
The amount of seconds after pressing the "Wi-Fi" section on the screen, before the glitch will start. Since V1.12 if the delay is set to more than 3 seconds you will be secretly notified when the glitch is about to start. 3 seconds before the reveal begins a new Wifi network will appear at the top of the list called Netgear321. This allows you to time a magic moment to the reveal.

### Broadcast delay
Time to wait for seconds before broadcasting the SSID after pressing 'Emergency' or 'OK'

### Broadcast vibration
Time to vibrate before start of broadcasting. Must be smaller than Broadcast delay

### Reverse words for language
Will reverse the order of Suit and Value of the Card if that fits your language better.
Ex: "Queen of Hearts" will become "Hearts of Queen"

## Input Settings
<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/b41564c5c61c32b724cc2ada4ee29bbc2cd7bb2e/pictures_for_FAQ/settings_input.png" height="300">

### HID input
If enabled, you can input the numbers via a Keyboard or tumber device (Numbers 0-9, Backspace and Enter)

### Activate Rostami Clockswipe
If active, you can enter Cards with Clockswipe. On Screen or via Remote

### Rotate Clockswipe Remote
If active, you can use the Remote upside down.

### Show Reveal Word
If disabled, the SSID to be revealed will not be shown on Screen. In this case the Numbers you entered will be shortly shown in the Dots.

### No special Input-Modes
If enabled, no special Input Modes will be active.

### Reverse the order input 
When enabled you can input the Suit first (starting with 0) followed by the Value ex. 0312 --> Queen of Clubs

### Enter the Cards in Mnemonica 
If enabled, you can enter the Cards in Mnemonica. Start with 0. Reverse input will not work if enabled.

### Enter just numbers via PIN 
If enabled, you can enter Numbers via the PIN Pad to send.

### Vibrate in Morse Code
If enabled no Wi-Fis's will be send. Device act as a thumper device and will vibrate the morse code of the inserted Word or Number.
Enter the Word in the "Enter PIN" field and click "Emergeny" or "OK".
To just send one vibration as a thumper, use letter 2 for a short or letter t for a long vibration.



## Gui Settings
<img src="https://github.com/holtiwilan/OpenSourceHackerMagicDevice/blob/b41564c5c61c32b724cc2ada4ee29bbc2cd7bb2e/pictures_for_FAQ/settings_gui.png" height="300">

Change the Look of the PIN Entry