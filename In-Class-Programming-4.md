## Team Details :
* Veeresha M Thotigar ; Class Id 53
* Sai Sampath Kumar ; Class Id 41

## Objective :
* Creating Android  Device Emulator 
* Understanding  Android  Directory structures
* Android  Programming  Basics
* Request/Response  handling  in Android  App
* Run Android  App in emulator/device

## Approach :
The basic android development was started using android studio IDE, very first started with creating the basic hello world application and played with input texts and buttons along with there attributes.

For the in the class programming assignment, started developing using source code by adding two spinners for selecting language from and to respectively. Added controller logic to access the data from input fields.

## Code Explanation :
1. Change of credentials,
The very first thing I did is changing up the validation logic, in LoginActivity.java --> checkCredentials() method rewrote the condition to other credentials.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/loginCredentials.PNG)

2. Adding multiple language selection,
In content_translate.xml file drag and dropped the two spinner containers one to select source and one to destination language. Added unique ID's to each of them as spinnerSrc and spinnerDest.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/view1.PNG)

In TranslateActivity.java file, declared dropdownSrc, dropdownDest Spinner objects to access two inputs respectively. In onCreate function the array of available languages are set to this 2 spinners.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/logic1.PNG)

In TranslateActivity.java file -> translateText() method, added the logic to handle this inputs and concatenated the selected inputs along with text to translate to the url.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/logic2.PNG)

3. Logout from home to login activity.
In content_translate.xml file drag and dropped dropped button for log out under the translate button, added the attribute onClick with value logOut().
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/view2.PNG)

Then in TranslateActivity.java file added logOut() public method and added the below logic.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/logic3.PNG)

## Input and Output :
Launch the application in the device.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/login.png)

Type credentials other than the right ones and click sign in, prints an error message.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/failure.png)

Type right credentials and click sign in button, home page is launched.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/launch.png)

select English from the first dropdown, select Japanese from the second dropdown and type meaningful word or sentence in English then click translate button.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/output1.png)

select Japanese from the first dropdown, select English from the second dropdown and type meaningful word or sentence in Japanese then click translate button.
![](https://github.com/veereshthotigar/CS5551_team_1-2_ICP/blob/master/ICP_4/docs/output2.png)

## Conclusion :
Learnt the very first basic development of android application, learnt how to run and emulate the application both on emulator and device.

## References :
* https://developer.android.com/training/basics/firstapp/creating-project
* https://alvinalexander.com/search/node?keys=andriod%20cheat%20sheet

## Bonus :
1.  Differentiate –Linear, Framed, Relative & Constrained layouts.
In Linear layout, children containers are organised in linear or vertical fashion.
In Relative layout, children containers can be traced easily. Just like tree structure.
In Framed layouts, to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame.
In Constrained layouts, is similar to a Relative Layout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.

2. Differentiate –implicit and explicit intent
explicit intents are used to call application activity whereas implicit intents are used to call system level activity to choose the target.

3. Do the android apps have main() –Justify your answer in either  case
There is no need of main() for android apps, In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.