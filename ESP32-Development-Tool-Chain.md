This page documents the tool chain we are using to develop the SBSMark3 robot. We are using Visual Studio Code with the PlatformIO plugin to develop Arduino C++ code that runs on top of FreeRTOS. The development board we are using is Adafruit ESP32 Feather, meaning that the Espressif ESP-WROOM-32 SOC is at the core of our circuit architecture. On the journey to select this tool chain we played with a few other development tool chain options that we have currently elected to not use but make mention of below.

# Short Version
If you want to use the same tool chain that we are using then install the following (Doug uses a Windows machine, Andrew uses a Mac. Both seem to work just fine):
* Install [Visual Studio Code](https://code.visualstudio.com/download)
* Start Visual Studio Code 
* Add the plugin Native Debug
* Add the plugin PlatformIO
* Install git when prompted to do so

# Visual Studio Code

## Visual studio errors #543 
When using VS as an IDE and compiling gcc/g++ projects such as for ESP8266, VS Intellisense puts out errors. These are all related to differences between VS idea of c/c++ and those of gcc/Clang. Eg. asm, attribute etc. The actual compile works fine.
I propose enhancing the visualstudio .tpl file to include NMakeForceInclude node in the generated .vxcproj file. This item should point to an include file that is part of the platformio package somewhere.
Here is the [solution](https://github.com/platformio/platformio-core/issues/543) to this issue.

# PlatformIO 
* Quick start [link](http://docs.platformio.org/en/latest/ide/vscode.html#quick-start)
* Configuration [link](https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194)
* Platform.io and esp-if [link](http://www.instructables.com/id/Develop-ESP32-With-PlatformIO-IDE/)
* About [IntelliSense](https://msdn.microsoft.com/en-us/library/hcw1s69b.aspx)
*** Intellisense is not correct out of the box. Check this [out](https://community.platformio.org/t/the-esp32-)

# FreeRTOS
* Notes on FreeRTOS [priorities](https://www.freertos.org/RTOS-task-priority.html)
## Wire & WiFi contention on the ESP32
The following notes capture what was done to stabilize I2C (wire library) and Websockets (WiFi library) to relieve conflicts that made I2C unreliable. 

```After about 10 minutes I have a completely stable I2C bus going. I essentially made two changes. First I bumped up the I2C process priority from 8 to 24 (max value as configured at this time). Then I put Mutex semaphores around all WiFi and wire calls. At this point things are fine until I use web services at which point things lock up, apparently because of my Mutex Semaphore code.``` 

```I removed the Mutex stuff around the web server service “new client connect event” and that resulted in the root web page being properly served up to the browser. All the interactions from the web client use JSON messaging which still has the Mutex semaphore logic embedded in it. Any command sent from the web client locks up the ESP32.  As I remove the code that is meant to lock out conflicts things sort of start to work again.``` 

```I am going to go at this again tomorrow with a clear head to see if in the end all I need is the high priority assigned to the task handling I2C. I will do this by systematically removing the Mutex code.```

```As a side note, I looked at the behavior of this Mutex macro because of the questions that you were asking me about. The macro to try and grab the semaphore is xSemaphoreTake . Sure enough, you were right, the macro will wait to get the token for as many tickets as specified in the call, at which point it will time out. YoIt returns a value to let you know if it successfully acquired the semaphore. I am not using very good coding practices here as I never check the return value, and because I am using max ticket in all my calls I may be leaving things in an endless loop.``` 

```I should have a bit of time tomorrow before you get here to play with this a bit more. I am not convinced we are out of the woods just yet but at least we have solid I2C stuff going and I think we are on the right track to resolve this, hopefully without needing to wait around for an updated Arduino library.```

* Here is a link that shows more about this Mutex semaphore I am going on [about](http://esp32.info/docs/esp_idf/html/d1/d19/group__xSemaphoreTake.html)

# Other tool chain options investigated

## VisualGDB
Put notes here

## Espressif SDK (ESP-IDF)

To see some great notes on the Espressif IDE (a.k.a. ESP-IDF) check out this [Handy guide](http://esp-idf.readthedocs.io/en/latest/). Spark has a fun write you can check out [here](https://learn.sparkfun.com/tutorials/esp32-thing-hookup-guide#installing-the-esp32-arduino-core). Here is an excerpt from that link: 

```Installing the ESP32 Arduino Core```

```The pair of Tensilica cores in the ESP32 are Xtensa-based – not your standard ARM or AVR. Fortunately, there is still a GNU compiler available for the ESP32, which opens up a a world of possible development environment (IDE) set ups! The rest of this tutorial covers setting up the Arduino IDE with ESP32 support, and documents a few simple example sketches to help get your WiFi/BLE microcontroller off the ground.```

```In abstracting away a lot of the complicated overhead, the Arduino IDE for the ESP32 also eliminates access to some of the SoC's more advanced features. If you'd like to try your hand at setting up a more advanced tool chain for the ESP32, we recommend checking out Espressif's esp-idf GitHub repository. The esp-idf – short for IoT Development Framework – is Espressif's software development kit (SDK) for the ESP32.```

* Here is a link for the [Espressif SDK](https://www.espressif.com/en/products/software/esp-sdk/overview)

## Arduino Null Pointers
Coding trick. When calling ISRs and defining threads you may need to define a null pointer. You can use this syntax
```#define NULL 0```

Explanation for the above can be found [HERE](https://stackoverflow.com/questions/18781514/correct-way-of-defining-null-and-null-pointer?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)

### Programming guide
Here is a [programming guide](https://esp-idf.readthedocs.io/en/latest/)

### Setting up Eclipse and Espressif SDK to develop ESP32 apps
We have elected to use VSC for our IDE, but you can also use other IDEs. Here is a [link](https://esp-idf.readthedocs.io/en/latest/get-started/index.html) for using Eclipse as your IDE for the IDF-SDK. 

### Basic Notes
* Code can go anywhere on computer
* echo $IDF_PATH shows where tool chain from Espressif is installed. In my case it is
  /Users/andrewmitchell/esp/esp-idf
* In a Terminal session
** Create a new project
** Go to the directory /Users/andrewmitchell/Documents/ESP32/esp-idf
** make new directory with the name of the application you want to make
** Go into that directory
** Copy an existing project into the directory
  Local directory eg: cp -r $IDF_PATH/examples/get-started/hello_world .
  Git hub eg: git clone https://github.com/libgit2/libgit2 mylibgit 

### Configuring the project
* While in the directory where the code is
* Command "make menuconfig" runs a utility that allows you to do all sorts of stuff I do not understand like managing partitions etc.
* Need to learn a lot more about this tool
* At the very least use this tool to set the Default serial port to
  /dev/cu.SLAB_USBtoUART (on my Mac)

### Build
* After you edit your code and while in the directory where the code is
* "make all" will 
  compile the app
  compile the bootloader and 
  generate a partition table based on the config. (make menu config above)

### Flash
* "make flash" will flash the entire project (app, bootloader and partition table) to a new chip. The settings for serial port flashing can be configured with make menuconfig.
* You don’t need to run make all before running make flash, make flash will automatically rebuild anything which needs it.

### Compiling & Flashing Just the App
* After the initial flash, you may just want to build and flash just your app, not the bootloader and partition table
* "make app" builds just the app.
* "make app-flash" flashes just the app. "make app-flash" will automatically rebuild the app if it needs it.
* There’s no downside to reflashing the bootloader and partition table each time, if they haven’t changed.

## Mongoose
Specific notes for using Mongoose for a ESP32 Feather on Andrew's MAC

### Pre-steps
* Install Mongoose OS tool chain using these instructions: 
  https://mongoose-os.com/software.html
  Note: the mos tool can run as a web or command line tool per
  (https://mongoose-os.com/docs/quickstart/setup.html)
* Install Visual Studio and appropriate plug-ins using these instructions:
  https://code.visualstudio.com/docs/setup/mac
* Add Mongoose OS IDE Visual Studio plugin using these instructions:
  https://mongoose-os.com/docs/reference/ide.html
  Note1 This is one option for programming the ESP32 within VS
  Note2 Extra VS help & info here: https://code.visualstudio.com/docs?start=true

### Setting up Mongoose OS WiFi
Can code Mongoose frim within Visual Studio Code. See setup details [here](https://github.com/Scalpel78/Ghost/blob/master/MongooseOS/Readme.md)
* Tip: if you already have a c_cpp_properties.json file you need to generate a new one with the command (mos-ide: Generate Mongoose-OS cpp config

* Get the latest Mongoose image as follows:
```mos update latest```

* Mongoose OS can use the ESP32 WiFi but needs to know the access point SSID and password. We can set this from the command line using:

```$ mos wifi <SSID> <PASSWORD>```
```mos wifi SHAW-546F30 2511770F2849```

### Connecting to connected ESP32 
* export MOS_PORT=/dev/cu.SLAB_USBtoUART

### Create a new Mongoose OS App
* Create a directory under /Documents/ESP32/mongoose
* Run: mos init --arch esp32
  This will populate the current directory with: 
```./mos.yml```
```./fs```
```./src/main.c```
```./src/conf_schema.yaml```

* Open Folder in Visual Studio
* Go into settings.json and edit "files.autoSave": "off" to "onFocusChange"
* Write code

### Build and deploy application 
* mos build – Builds the application, brings in dependencies specified in mos.yml, creates artefact
* mos flash – deploys the artefact to the device and restarts it
* mos console – attaches a console to the device so you can see any output

### Check configuration
* mos call Sys.GetInfo

### Error with include:
* Note that our MOS is installed at /Users/andrewmitchell/.mos
  include files are at /Users/andrewmitchell/.mos/mongoose-os/fw/include
* Need a c_cpp_properties.json file that contains path to this
* Working example under the MBLINK project
* Note you may need to use the auto fix option, but for that to work it should suggest
  adding a build path, which only happens if the above steps are done
  


