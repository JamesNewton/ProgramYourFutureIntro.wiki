Welcome to the Program Your Future Intro wiki!

## Android App Inventor
Blocks 2 through 6 are based on Android App Inventor. To build an app, open:<BR>
http://ai2.appinventor.mit.edu
<BR>Sign in with a Google account (required) and start coding! To test your app, you can "Connect" to the "Emulator" or install the "App Inventor Companion" from the play store on your real phone, then load the app via  QR code from "Connect" / "AI Companion" if your phone and PC are on the same WiFi (they aren't at Malcolm X) or via a USB cable, after enabling USB Debugging on the phone.

Note: On Android 4.2 and newer, Developer options is hidden by default. To make it available, go to Settings > About phone and tap Build number seven times. Return to the previous screen to find Developer options, including "USB Debugging".

[Day 1, Blocks 1 and 2](Day-1) Intro, account setup, github issue checkin and notes

[Day 2, Blocks 3 and 4](Day-2) Canvas, drawing, sprites, animation and games

# Day 3
## Block 5 Lists, For-Each, and Persistence. 1 to 2:30pm

Open up App Inventor<BR>
http://ai2.appinventor.mit.edu
<BR>and start a new project. Call it whatever you like.

The sample application tries to send texts. Texting will not work from the Emulator, it can only work with a real phone, which we can't use because the machines at Malcolm X aren't on a WiFi network and we haven't had USB cables or real phones. If you have an Android phone, bring it, and bring your charging cable so we can try a [USB debug connection](http://appinventor.mit.edu/explore/ai2/setup-device-usb.html). Otherwise, just replace the texting component with a label and set the label text to the message to simulate sending the text. The key point is that you can program a real phone to send messages of some sort to other people, get messages, and respond automatically. 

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

## Break: 2:30 to 4 pm
## Block 6: Location aware apps 4 to 4:30

http://www.appinventor.org/content/CourseInABox/textingLocation/WhereAmI

You can use your cell phone GPS or other location service to detect when your position changes, and then store your location, show it on a map, or save a place to find later. <BR>
http://www.appinventor.org/content/CourseInABox/textingLocation/LocationNugget
<BR>_Note: This will NOT work on the emulator as it requires a google account and the emulator won't let you log in._ If you have an actual Android phone and can connect on the same WiFi or use the USB cable, you can play with a ready made app at:<BR>
http://ai2.appinventor.mit.edu/?galleryId=6563992209195008
<BR> Just click "open the app" and accept (or change) the app name. 

Try to think of an app that uses location information to solve a problem and start a page about it in your wiki. or just start a page about any app you want to write. Examples:
- Where is the nearest person who has the same interests that I do?
- The virtual zombies are coming from which direction (and how far do I have to run in the opposite direction to avoid them today?) 
- Can I drive my electric car to the nearest charging station with the amount of power left in it's batteries?

## iOS / iPhone app development

[Day 4](Day-4) is in development and subject to change.