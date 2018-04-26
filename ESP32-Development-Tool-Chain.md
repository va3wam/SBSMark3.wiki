To do: fix intellisense issue and document tool chain for vscode, esp-Idf (including freertos) adafruit 32featherboard

-------
Also mention other Mongoose vscode tool chain

Document how to get the latest versions of everything

IntelliSense: https://msdn.microsoft.com/en-us/library/hcw1s69b.aspx

Visual studio errors #543 
When using VS as an IDE and compiling gcc/g++ projects such as for ESP8266, VS Intellisense puts out errors. These are all related to differences between VS idea of c/c++ and those of gcc/Clang. Eg. asm, attribute etc. The actual compile works fine.
I propose enhancing the visualstudio .tpl file to include NMakeForceInclude node in the generated .vxcproj file. This item should point to an include file that is part of the platformio package somewhere.

Solution:
https://github.com/platformio/platformio-core/issues/543

-------
Configure: https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194

#define NULL 0
https://stackoverflow.com/questions/18781514/correct-way-of-defining-null-and-null-pointer?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
-------
Visual Studio Code - mongoose
Setup: https://github.com/Scalpel78/Ghost/blob/master/MongooseOS/Readme.md
Tip: if you already have a c_cpp_properties.json file you need to generate a new one with the command (mos-ide: Generate Mongoose-OS cpp config

mos update latest
-------
Espressif SDK
Spark fun write Up: https://learn.sparkfun.com/tutorials/esp32-thing-hookup-guide#installing-the-esp32-arduino-core

Excerpt: 
Installing the ESP32 Arduino Core

The pair of Tensilica cores in the ESP32 are Xtensa-based – not your standard ARM or AVR. Fortunately, there is still a GNU compiler available for the ESP32, which opens up a a world of possible development environment (IDE) set ups! The rest of this tutorial covers setting up the Arduino IDE with ESP32 support, and documents a few simple example sketches to help get your WiFi/BLE microcontroller off the ground.

In abstracting away a lot of the complicated overhead, the Arduino IDE for the ESP32 also eliminates access to some of the SoC's more advanced features. If you'd like to try your hand at setting up a more advanced toolchainfor the ESP32, we recommend checking out Espressif's esp-idf GitHub repository. The esp-idf – short for IoT Development Framework – is Espressif's software development kit (SDK) for the ESP32.
Espressif SDK
https://www.espressif.com/en/products/software/esp-sdk/overview

Programming guide
https://esp-idf.readthedocs.io/en/latest/

Setting up Eclipse and Espressif SDK to develop ESP32 apps
https://esp-idf.readthedocs.io/en/latest/get-started/index.html



# Using PlatformIO to create projects

* Link: http://docs.platformio.org/en/latest/ide/vscode.html#quick-start
* Intellisense is not correct out of the box. Check this out: https://community.platformio.org/t/the-esp32-platformio-is-a-game-changer/3194
