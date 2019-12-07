1. Install Arduino for your operating system (tested on 1.8.7)
. **https://www.arduino.cc/en/main/software**

1. Install ESP32 support 
. **https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/**
1. Start Arduino and select the WEMOS LOLIN32 board from the "tools->Board" menu
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_03.png)
1. Download and unzip ClockIOT repository (ClockIOT_master.zip)
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_04.png)
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_04.1.png)
1. Set arduino library path to "<path_to_ClockIOT_folder>/arduino".  On my computer this is "/Users/Justin/tmp/ClockIOT_master/arduino" as seen below.  Replace "/Users/Justin/code" to the location of the top level ClockIOT_master directory.
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_05.png)
1. Restart Arduino, open File->Sketchbook->ClockIOT
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_07.png)
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_07.1.png)
1. Before plugging ClockIOT in, note port options, then plug ClockIOT into USB port.  Select newest port (Tools->port it may already be selected for you)
1. Click upload and cross fingers!
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_08.png)
![Select Board](https://github.com/wyolum/ClockIOT/blob/master/Wiki/Images/ClockIOT_Flash_08.1.png)
1. If you have any issues, post a github issue with your operating system and version, arduino version, and complete error message.
1. Now go to [**QuickStart**](https://github.com/wyolum/ClockIOT/wiki/Quick-Start) to complete the setup