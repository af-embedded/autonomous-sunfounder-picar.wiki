# Hardware Requirements
The following components are required for the car

| Component                              |  Purpose               | Vendor                                                     | Purchased From                                      |
| --------------------------             | ----------------       | ---------------------------------------------------------- | --------------------------------------------------- |
| Sunfounder PiCar v2                    | Car                    | [Sunfounder](https://www.sunfounder.com/smart-video-car-kit-v2-0.html)   | [Amazon fr](https://www.amazon.fr/gp/product/B06Y3RN2RN) |
| Raspberry Pi 3 B+                      | Brain of the car       | Commonly available | [kjell](https://www.kjell.com/se/sortiment/dator-natverk/raspberry-pi/raspberry-pi-3-model-b-enkortsdator-p88100) |
| 32 GB class 10 or better microSD       | Storage for Pi         | Vendor agnostic | [Amazon fr](https://www.amazon.fr/gp/product/B073JWXGNT) |
| 2x Li-ion 18650 batteries 3350 mAh     | Powering the car       | Commonly available | [kjell](https://www.kjell.com/se/sortiment/el-verktyg/batterier/laddningsbara-batterier/litium-ion-batterier/18650-li-ion-batteri-3-7-v-3350-mah-p32042) |
| RS030 Wheel Encoder Kit                | Odometry               | [Sparkfun](https://www.sparkfun.com/products/12629)    | [lawicel-shop](https://www.lawicel-shop.se/wheel-encoder-kit) |
| MPU-9250 9-DOF IMU Sensor              | Odometry               | [Sparkfun](https://www.sparkfun.com/products/13762)    | [Amazon fr](https://www.amazon.fr/gp/product/B06ZZ65WL9) |
| 2x HC-SR04 Ultrasonic sensors          | Obstacle detection     | Commonly available | [Amazon fr](https://www.amazon.fr/gp/product/B06XSJPVW9) |
| 2.54 mm straight headers               | Headers for the IMU    | Commonly available | [lawicel-shop](https://www.lawicel-shop.se/strip-header-straight-1x40-2-54mm-red) |
| Jumper wires                           | Connecting sensors     | Commonly available | [Amazon fr](https://www.amazon.fr/gp/product/B01JD5WCG2) |
| 18650 Battery charger                  | Charging batteries     | Vendor agnostic | [Amazon fr](https://www.amazon.fr/gp/product/B078RLHB9T ) |
| (Optional) AC adapter for Raspberry Pi | Powering Pi separately | Vendor Agnostic | [kjell](https://www.kjell.com/se/sortiment/dator-natverk/raspberry-pi/natadapter-for-raspberry-pi-2-5-a-utan-strombrytare-p88525) |

In addition to the above hardware you will need:
* A soldering iron. To solder the headers on the IMU sensor
* Tape or zip-ties to hold the wheel-encoder wires in place
* MicroSD card reader or jacket to burn OS image on the SD card

# Software Requirements
The following software is required on the Raspberry Pi

| Software        | Purpose                   | Instructions                                    |
| ----------      | ------------------------- | ----------------------------------------------- |
| Raspbian        | Operating System          | [raspberrypi.org](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)  |
| Python 3.5+     | Programming language      |                                                 |
| Python OpenCV 3 | Image Processing          |                                                 |
