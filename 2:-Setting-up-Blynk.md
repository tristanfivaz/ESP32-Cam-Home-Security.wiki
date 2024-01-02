[![MasterHead](https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/6322b493-8ca1-440f-9d8d-45c5fcabba4e)](https://github.com/tristanfivaz/ESP32-Cam-Home-Security)

Welcome to Blynk! Here's what your screen should look like after logging in.  
  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/b8dc8c96-524d-41e3-9a18-d47862ec71dd" width="400"/>  
  
- Start by selecting Developer Zone > My Templates > New Template.  
  
The following Screen should pop up.  
  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/3c8d9baa-a1cd-4ef9-a594-03b4765f80e7" width="400"/>  
  
- Enter a ```name for your application```, set the hardware to ```ESP32``` and make sure the connection type is ```WiFi```.  
- After this, navigate to Datastreams > New Datastream > Virtual Pin.  
  
Your screen should now look like this:  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/5deb92aa-05cd-41c3-a1f8-686aabd27185" width="400"/>  
  
Let's set the following parameters:  
- Set the Name and Alias to ```status```  
- Set the Pin to ```V0```  
- Set the Data Type to ```Integer```  
- Leave the rest as is.  
- Select ```Create```.  
- Select ```Save```.  
  
Your screen should now look like this:  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/f754b69c-45fe-485d-b558-de41681cb404" width="400"/>  
  
## Prerequisites  
To start off installing the libraries and boards necessary, launch your Arduino IDE.  
- Navigate to Developer Zone > My Templates.  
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
  
Select the next page to continue!  