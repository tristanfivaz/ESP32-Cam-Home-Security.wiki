[![MasterHead](https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/0fbbed61-1fdd-4d9f-bdc2-ae9ad1e35f24)](https://github.com/tristanfivaz/ESP32-Cam-Home-Security)

Before continuing through this guide, I recommend that you have some prior experience programming with Arduino and Microcontrollers.  
You can find the components required for the base project below!  
  
- [ESP32 Cam](https://www.aliexpress.com/item/1005001621697965.html?spm=a2g0o.productlist.main.15.1a70fAvCfAvCPs&algo_pvid=7e79e7ba-d3bb-4bbd-8f55-5dd430bd3fde&algo_exp_id=7e79e7ba-d3bb-4bbd-8f55-5dd430bd3fde-7&pdp_npi=4%40dis%21AUD%217.46%216.11%21%21%214.92%21%21%402103146f17027481654297132ef0a7%2112000016846475558%21sea%21AU%210%21AB&curPageLogUid=R23JGLpAVxib) in the CAM-MB With Antenna package.  
- And any microUSB cable you have lying around, it has to be able to transfer data!  

## Prerequisites  
To start off installing the libraries and boards necessary, launch your Arduino IDE.  
- Navigate to File > Preferences.  
- Fill in the “Additional Board Manager URLs” field with the following. ```https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json```  
- Then press okay in the bottom right.  
- Now navigate to Tools > Board > Boards Manager and install the following device.  
  - "ESP32" package by Espressif Systems.  
- Now navigate to Sketch > Include Library > Manage Libraries and install the following libraries.  
  - "NTPClient" library by Fabrice Weinberg.  
  - "Blynk" library by Blynk Inc  
- Download the Person_Detection_Type_2.zip file in the Resources page of this repository before the following.  
  - Now navigate to Sketch > Include Library > Add .ZIP Library and select the .ZIP file downloaded from this repository.  
  
Almost there! Now restart your Arduino IDE.  
  
## Blynk  
Blynk is a low-code IOT software platform for businesses and developers. We'll be using their free service to create an autonomous connection to our mobile phone so we can receive live notifications!  
  
Create an account [here.](https://blynk.cloud/dashboard/login)  
  
I also recommend installing the mobile app which is on the Google Play store and Apple store for free! (Again, this is so that you can receive notifications)  
  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/6b50eb07-4681-4dd6-ad68-af680a82f3ff" width="400"/> 
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/ea7fb917-5405-49b8-9257-372dcc75c92a" width="400"/>  
  
[Select the next page to continue!](https://github.com/tristanfivaz/ESP32-Cam-Home-Security/wiki/2:-Setting-up-Blynk-%E2%80%90-Web)