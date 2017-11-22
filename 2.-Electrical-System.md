## Power
* [22.2V 5000mAh LiPo Battery](https://smile.amazon.com/gp/product/B016UI8DMW/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
   * Charged via [TB6-B Balance Charger](https://smile.amazon.com/gp/product/B00466PKE0/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
   * Note: make sure you know all about correct charging and discharging of LiPo batteries. They are great batteries, but when used improperly they can "puff" and become unusable or even catch fire.
* Two [DC Buck Converter 8-22V to 1-15V](https://smile.amazon.com/gp/product/B00C0KL1OM/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [SparkFun Logic Level Converter](https://www.sparkfun.com/products/12009)

## Drive System
* [Teensy 3.6 Microcontroller](https://smile.amazon.com/PJRC-Teensy-3-6-with-pins/dp/B01NBKW6VN/ref=sr_1_1?s=industrial&ie=UTF8&qid=1511376419&sr=1-1&keywords=teensy+3.6)
   * See [Controller Software](https://github.com/sethmnielsen/offxyz_ch/wiki/Controller-Software) page for more info on how to use it
* Four [Nema 23 114mm 3Nm Stepper Motor](https://smile.amazon.com/gp/product/B00PNEPW4C/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
* Four [4.2A 24-50V Stepper Motor Driver](https://smile.amazon.com/gp/product/B00DFSF9GE/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)

## Computing
* [Nvidia Jetson TX2 Module](https://www.arrow.com/en/products/900-83310-0001-000/nvidia)
* [Orbitty Carrier Board for Jetson TX1/2](http://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/)

## Sensors
* [Intel RealSense R200 Depth Camera](https://software.intel.com/en-us/realsense/previous) (requires USB 3.0)
* [Adafruit IMU BNO055](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/overview)
   * Note: I had better results connecting the IMU directly to the Jetson rather than the Teensy. Use [this](http://www.jetsonhacks.com/2015/07/01/bosch-imu-under-ros-on-nvidia-jetson-tk1/) JetsonHacks tutorial. I had to implement a fix found in the comment by Nick Fragale on that page, and I changed I2CBus=1 to I2CBus=0 in the same file. Connect the IMU's SCL and SDA pins to pins 11 (I2C CLK) and 12 (I2C SDA) on the Orbitty board, respectively.
* [RPLIDAR A2 Laser Scanner](http://www.robotshop.com/en/rplidar-a2-360-laser-scanner.html)
   * [rplidar ROS](http://wiki.ros.org/rplidar) package
   * [Good tutorial](https://github.com/robopeak/rplidar_ros/wiki) on how to use it with ROS

## Wireless
* Two [XBee 1mW Wire Antenna - Series 1 (802.15.4)](https://www.sparkfun.com/products/8665)
   * [Tutorial](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu) on how to configure and use XBees
* [SparkFun XBee Explorer Regulated](https://www.sparkfun.com/products/11373)
* [SparkFun XBee Explorer Dongle](https://www.sparkfun.com/products/11697)

The whole system is powered by one 22.2V LiPo battery. The stepper drivers take in the full voltage while the two buck converters step the voltage down to 12V for the Jetson and 5V for everything else.

When testing or developing on the Jetson, there is an AC adapter modified to connect to the carrier board that you can use to plug the Jetson into an outlet so as to not depend on the battery. 