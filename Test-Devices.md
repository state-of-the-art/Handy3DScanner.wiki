## Phones
The most important requirement for the phone is support of USB 3.1 speeds, because amount of data flowing through the connection (1080p,720p/30fps for a number of channels) is enormous for the usual USB 2.0. We supporting USB 2.0 connection, but it will not be the best user experience.

| Device | Model | Arch | Release Date | OS | USB | OpenGL |
| ------ | ----- | ---- | ------------ | -- | --- | ------ |
| [ASUS ZenFone 2 Laser](https://www.gsmarena.com/asus_zenfone_2_laser_ze500kl-7474.php) | ZE500KL | ARM64 | Aug 2015 | Android 5.0.2 | microUSB 2.0 | ES 3.0 |
| [Lenovo Phab 2 Pro Tango](https://www.gsmarena.com/lenovo_phab2_pro-8145.php) | PB2-690Y | ARM64 | Jun 2016 | Android 6.0.1 | microUSB 2.0 | ES 3.1 |
| [ASUS ZenFone AR](https://www.gsmarena.com/asus_zenfone_ar_zs571kl-8502.php) | V570KL | ARM64 | Jan 2017 | Android 7.0 | USB-C 2.0 | ES 3.2 |
| [Samsung Galaxy S8](https://www.gsmarena.com/samsung_galaxy_s8-8161.php#g950u) *root | G950U1 | ARM64 | Jun 2017 | Android 7.0 | USB-C 3.1 | ES 3.2 |
| [Motorola Moto Z2 Play](https://www.gsmarena.com/motorola_moto_z2_play-8674.php) | XT1710-02 | ARMv7 | Jun 2017 | Android 8.0 | USB-C 3.1 | ES 3.2 |
| [Xiaomi Redmi Note 6 Pro](https://www.gsmarena.com/xiaomi_redmi_note_6_pro-9333.php) | M1806E7TG | ARM64 | Oct 2018 | Android 8.1.0 | microUSB 2.0 | ES 3.2 |
| [Google Pixel](https://www.gsmarena.com/google_pixel-8346.php) | Pixel | Oct 2016 | Android 9 | ARM64 | USB-C 3.0 | ES 3.2 |
| [Samsung Galaxy S10](https://www.gsmarena.com/samsung_galaxy_s10-9536.php#sm-g973f/ds) *root | G973F | Mar 2019 | Android 10 | ARM64 | USB-C 3.1 | ES 3.2 |

## [Realsense Cameras D400](https://www.intelrealsense.com/)
[[doc/d400-cameras.jpg|alt=D400 cameras]]
This cameras are a huge step forward in quality of the pointclouds capture - most of them have embedded ir-projector to simplify the stereo images comparison and boost the model quality for each capture. They are perfect for 0.1-10m range (mug, people, car, interiors) scanning.

* [D415](https://www.intelrealsense.com/depth-camera-d415/#tech_specs_product)
* [D435i](https://www.intelrealsense.com/depth-camera-d435i/#tech_specs_product)
* [Real Sense Modules](https://www.mouser.com/new/Intel/intel-realsense-camera-400/) [datasheet](https://dev.intelrealsense.com/docs/intel-realsense-d400-series-product-family-datasheet):
  * [Depth Module D415](https://www.mouser.com/ProductDetail/intel/82635dsasrcprq/?qs=w%2Fv1CP2dgqr1%2FNFDC8oSpw%3D%3D)
  * [Vision Processor D4 card](https://www.mouser.com/ProductDetail/intel/82635dsasmdlprq/?qs=wd5RIQLrsJhT7QD5H29iow%3D%3D)
  * [D400 50-pin Interposer](https://www.mouser.com/ProductDetail/intel/82635dsitr50p/?qs=wd5RIQLrsJhIJqpBcxiaKQ%3D%3D)

## Cables and adapters
[[doc/cables.jpg|alt=Cables]]
Quite important part of the setup - quality of the cable is really matters if you want to make sure your phone will recognize the camera. Please avoid any weird ways to connect the phone & D400 camera - that could lead to not detected camera or even breaking your phone.

> We're not responsible for any damage to your hardware - please be careful and use a good quality components.

### USB-C 3.1
Almost any cable supporting USB 3.1 Gen 1 will be good:
* [CableCreation USB 3.1 Type C Gen 2 Cable 1ft](https://www.amazon.com/dp/B072Q3M84N/)

### USB 2.0
Your phone could provide not enough power to the camera, so you need some additional power source to make sure your camera will work stable:
* [CHENYANG CY Micro USB 2.0 OTG Host Adapter with USB Power](https://www.amazon.com/dp/B00M7X6XNG/)

#### Micro USB -> USB-C 2.0
We're using OTG cable with a simple Micro USB -> USB-C adapter.
* [CableCreation Micro USB to Micro USB OTG](https://www.amazon.com/dp/B01M5GZ3N0/)
* [Anker USB-C (Male) to Micro USB (Female) Adapter](https://www.amazon.com/dp/B01AHKYIRS/)

#### USB-C -> USB-C 2.0
Some phones have USB-C connector, but supports only 2.0 protocol speeds. Cables that supporting 3.1 Gen 1 also could not work with such phones - please be careful.
* [Cable Matters USB C to USB C Cable](https://www.amazon.com/dp/B071H86QB6)