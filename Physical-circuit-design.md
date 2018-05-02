The SBSMark3 features a couple of upgraded components over those used on the original SegbotSTEP as well as the SBSMark2. Here is a summary of the development boards around which the SBSMark3 is built.
 
* The main SOC is the Adafruit [ESP32 Feather](https://www.adafruit.com/product/3405) 
* We continue to use the GY-521 IMU board based on the Invensense MPU6050 3-Axis Acceleration Gyroscope 6DOF Module [Blue board](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
* The Motor controller may be [A4988](https://www.openimpulse.com/blog/products-page/product-category/red-a4988-stepper-motor-driver/)
* We have yet to select the stepper motors that will be used
* The LCD being used is the [Open Smart 1602 LCD Display](http://www.dx.com/p/open-smart-i2c-iic-lcd-1602-blue-display-module-for-arduino-443773#.WuEYiMgh1cA) with an attached I2C controller 

Communication between the ESP32, motor controllers and LCD will be done using an I2C bus, just like we did with the SBSMark-2. Unlike the SBSMark-2, which had boards hand built by Doug, the SBSMark3 is going to feature a PCB designed in EagleCAD and machined using our Tormach 770 (which we are in the process of purchasing). 

