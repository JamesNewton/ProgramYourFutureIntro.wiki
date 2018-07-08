# Day 3
## Block 5 Lists, For-Each, and Persistence. 1 to 2:30pm

The sample application tries to send texts. Texting will not work from the Emulator, it can only work with a real phone, which we can't use because the machines at Malcolm X aren't on a WiFi network and we haven't had USB cables or real phones. If you have an Android phone, bring it, and bring your charging cable so we can try a [USB debug connection](http://appinventor.mit.edu/explore/ai2/setup-device-usb.html). 

- On Android 4.2 and newer, Developer options is hidden by default. To make it available, go to Settings > About phone and tap Build number seven times. Return to the previous screen to find Developer options, including "USB Debugging".
- Settings > Developer options, USB Debugging to ON (if it's grayed out, disconnect the USB cable, turn it on, reconnect)
- Download the [App Inventor Companion](https://play.google.com/store/apps/details?id=edu.mit.appinventor.aicompanion3) on your phone. Here is the scan code if you want to use that:<BR>
![App Inventor Companion](http://appinventor.mit.edu/explore/sites/all/files/SetupAI2/ai2storecompanionQR.png)
- In [App Inventor](http://ai2.appinventor.mit.edu), use Connect, USB instead. It should automatically start on the phone.

Otherwise, just replace the texting component with a label and set the label text to the message to simulate sending the text. The key point is that you can program a real phone to send messages of some sort to other people, get messages, and respond automatically. 

Open up App Inventor<BR>
http://ai2.appinventor.mit.edu
<BR>and start a new project. Pick a name that makes sense to you.

This block introduces the concept of the [_list_ and _for-each_ loops](http://www.appinventor.org/content/CourseInABox/textingLocation/ListsNugget). A list is just what it sounds like. But when you feed a list into a for-each, it does all the instructions inside, for each item on the list. So for-each(in-list={a,b,c},do=print(get(item))) prints out a then b then c. 

Read over this page and watch the video and build up a list of numbers and sum it in your app:<BR>
http://www.appinventor.org/content/howDoYou/Lists/sum
<BR>Keep in mind, there are many things we can do with a list. Send a message to a group, update the position of a bunch of sprites in a game, sort a list of files by name or datetime, keep track of the types of weapons a character has acquired, etc...

Another important idea is _Persistence_ where data can be stored in the phone even when the app is closed or the phone is restarted. This can be added with the TinyDB component. Read this page, watch the video and build up a list of numbers, then sum them with the code from the prior exercise.<BR>
http://www.appinventor.org/content/CourseInABox/textingLocation/PersistenceNugget
<BR>The TinyDB component, and Databases in general, are important tools for the program. Often, real applications require keeping a LOT of data, and getting to it quickly. The right number from your contacts list, all the streets and their positions in a map app, all the patient data for the people on your floor.

Follow the videos at:<BR>
http://www.appinventor.org/content/CourseInABox/textingLocation/NoTexting
<BR>And do try to build the app, but keep in mind, if you don't have a real phone, you can't actually send the texts.

## Break: 2:30 to 3 pm
## Block 6: Location aware apps 3 to 4:30

http://www.appinventor.org/content/CourseInABox/textingLocation/WhereAmI

You can use your cell phone GPS or other location service to detect when your position changes, and then store your location, show it on a map, or save a place to find later. <BR>
http://www.appinventor.org/content/CourseInABox/textingLocation/LocationNugget
<BR>_Note: This will NOT work on the emulator on Windows, as it requires a google account and the emulator won't let you log in. It DOES work in the emulator on the iMac, but the location is set and not changeable so it will only trigger the event when you restart the app. You can trigger the restart by changing anything in designer, or by resetting the connection._ 

If you have an actual Android phone and can connect on the same WiFi or use the USB cable, you can play with a ready made app at:<BR>
http://ai2.appinventor.mit.edu/?galleryId=6563992209195008
<BR> Just click "open the app" and accept (or change) the app name. 

If you are on Windows or don't have an actual phone, don't spend a lot of time on this location stuff. Just review the ideas and then spend your time learning more about the database and other related concepts. This tutorial is really good and shows how to build a database program which you could adapt into something useful. E.g. tracking a collection of some sort...

https://appinventor.pevest.com/?p=58

Try to think of an app that uses location information or a database or a list to solve a problem and start a page about it in your wiki. or just start a page about any app you want to write. Examples:
- Where is the nearest person who has the same interests that I do?
- The virtual zombies are coming from which direction (and how far do I have to run in the opposite direction to avoid them today?) 
- Can I drive my electric car to the nearest charging station with the amount of power left in it's batteries?
