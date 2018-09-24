## Team Details:
**Member 1:**
* Name : Veeresh M Thotigar
* Class ID: 53
* Mail Id: vmt9mm@mail.umkc.edu

**Member 2:**
* Name: Sai Sampath Kumar Raigiri
* Class Id: 41
* Mail Id: srtwr@mail.umkc.edu

### Professor: Dr.Yug Yung Lee.
### Course: CS5551-Advanced Software Engineering.

***
## Objective:
The assignment is about creating Android application showing marker with details of current latitude and longitude using map activity.

1. Started with new andriod project using andriod studio. Added an Google map activity to the project.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/mapsActivity.PNG)

2. Generated API key from google account and also enabled the maps for Android application, then copied the same API key to google_maps_api.xml file.
 
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/key.PNG)

3. Placed the location permission for the application in manifest file.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/manifest.PNG)

defined the private function to request run-time permission to grant/deny the use of location permission. Below to that overridden the onRequestPermissionsResult() function.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/locationPermission.PNG)

4. Placed the fragment element for maps in the activity file.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/view.PNG)

5. Defined the private function showCurrentLocation() to set the markers in the current location.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/showCurrentLocation.PNG)

6. On map ready @func onMapReady() all the above defined private functions been called as shown in the below logic.

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/onMapReady.PNG)

## Output:

![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_5/documents/output.png)

**Video Link :** https://youtu.be/oaSSb93iQPM

## Conclusion:
We learnt to build the Android application that shows the currents application with latitude and longitude on the marker.

## References:
* https://developer.android.com/docs/
* https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial
* https://developers.google.com/maps/documentation/android-sdk/signup

## Partner Wiki Page:
https://github.com/saisampathkumar/CS5551_41_ICP/wiki/In-Class-Programming-5