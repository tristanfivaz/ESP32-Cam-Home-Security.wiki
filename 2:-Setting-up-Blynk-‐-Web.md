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
  
Now select Web Dashboard > Edit:  
You should now have a drop and drag UI in front of you with various available settings.  
- Drag the ```Label``` block in, from the left menu, so it looks like this.  
  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/1400e20f-3f4d-403b-b8e3-1966c43d3723" width="400"/>  
  
- Hover over the label until you see the settings icon appear which you can select.  
- Set the Title to ```status```  
- Set the Datastream to ```status (V0)```  
- Select ```Save```  
- Select ```Save``` again after completing the widget.  
  
Congrats! You've just completed your very own web dashboard! Only a couple more configurations to go.  
  
- Navigate to Events > Edit > Add New Event:  
- Set the Event Name to ```person_detection```  
- Set the Event Code to ```person_detection```  
- Set the Type to ```Critical```  
- Set the Event will be sent to user only once per ```1 Minute```  
- Navigate to the Notifications tab  
- Select enable notifications  
- Set Push Notifications to ```Device Owner```  
- Select Deliver push notifications as alerts  
- Select Enable notifications management  
- Select ```Create```.  
- Select ```Save```.  
  
The page should now look like this!  
<img src="https://github.com/tristanfivaz/ESP32-Cam-Home-Security/assets/42950803/56abb600-bc81-46dc-ae51-5316070517e2" width="400"/>  
  
[Select the next page to continue!](https://github.com/tristanfivaz/ESP32-Cam-Home-Security/wiki/3:-Setting-up-Blynk-%E2%80%90-Mobile)  