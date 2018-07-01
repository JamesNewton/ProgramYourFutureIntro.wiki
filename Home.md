Welcome to the Program Your Future Intro wiki!

[Day 1, Blocks 1 and 2](Day-1) _(were moved to a sub page, click the link to review)_

# Day 2
## Block 3 "Drawing and Animated Games" 1pm to 2:30pm

Let's take a little time talk a little about ideas for applications that could solve a problem in the world. And then we will dive into the lessons.

In this block, you can learn to make drawings on the _Canvas_ and use variables, randomness, and a bit of math with the _Clock_ and _ImageSprite_ to do animation. These are simple programs, but the methods in it are used in almost every game and in movie CGI. There are several programs in this block, so you will need to move quickly to finish on time. Remember you can come back Wednesday at 4pm and work on this more, or work from your home if you have access to a computer there.

You already saw in the last lesson how the properties of the onscreen (and off screen) elements show up on the right and change the way the elements look and act. Those settings change the _initial_ properties, but we can also change properties in the program, and we can do that at any time. Properties can be _dynamic_ and we can change them with the "set" property blocks, and read their current value with the "get" property blocks. For more on this, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/rememberThings

Variables: Boxes with a label and stuff in them. Different sized boxes hold different things. Number size boxes hold numbers. Text size boxes hold text. Object boxes can hold more boxes. In the block programming language, variables are sort of "one size fits all" but most languages want to know what size box you need in advance, so just keep that in mind. The _Name_ of the variable is the label on the box. The value of the variable is the contents, and we can _set_ or _get_ those contents. For more on this, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/VariableNugget

Canvas: In web or iOS or Android dev, you put graphics, like lines, boxes, pictures, etc... on the screen with the _canvas_. If you remember graphing in math class, with X and Y values, the canvas is in the 4th quadrant but Y values are positive. That's just another way of saying that the upper left corner is 0, 0 and bigger numbers move you right and down. The "X" number sets how far left or right you are, and the "Y" sets how far up or down you are. If X is 1 and Y is 1, you are in the upper right corner. If X is 10 and Y is 1, you are on the same line, but over to the right. If X is 1 and Y is 10, you have moved down the left edge.

When you first add a Canvas element to your app, it will be tiny. You need to remember to tell it what size to be. You can set it to "Fill parent" meaning that it will take on the same size as the screen, or you can set a specific size in pixels or percentage of the parent. For more on the Canvas, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/CanvasComponent

### Paint Pot
First we will make a drawing program. Think about what the program needs to know to draw where the user touches. It needs to know where the user is touching, right? And what color the user wants to draw with. How big a line should be drawn. Some of this we have already done, like adding a button and doing something when it's clicked. We can add one button for each color and change the canvas color when it's clicked. Another common control is a slider, and we can add one to set the size. Canvas provides us with _Touched_ and _Dragged_ events which give us info about where the user touched the screen or where they drag their finger over the screen. For more on this, and a cool "take a picture" feature, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/paintpottext

Open up app inventor in one tab:<BR>
http://ai2.appinventor.mit.edu
<BR>and then open the video set in another and start following the instructions. <BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/PaintPot
<BR>Raise your hand and wait for an assistant if you have questions or problems. Remember: The first time you start the Emulator, it takes _forever_! Just be patient, read the little notifications, and then keep it open, it will update quickly and automatically as you change your program. _If you can't get the Emulator to start in one browser, switch to the other. It seem to work better in Safari._

Note: There are SEVEN videos (scroll down a bit to see the list) so as fast as you get one done, go on to the next.

Don't worry too much about the background image for the canvas, you can skip that. Or you can try uploading a picture. 

Also, the camera may not work on the emulated phone. Instead of a _Camera_ element, try adding the _ImagePicker_. <FONT COLOR="WHITE">The ImagePicker.image is the picture to put on the ImagePicker button. The ImagePicker.Selection is the image you picked with it. </FONT>

Note that he often starts with code that does NOT actually do what he wants (failing fast) and then corrects it (fixes). He also starts with the most complex part of the project, the canvas, instead of starting with the simple things like buttons (failing first). 

If you get bored with this, or it's something you have done before, try changing the app in small ways to make it better / different / more to your liking. If this is new or confusing, just follow the instructions this first time, but then try to find time to come back later and do it again, introducing your own changes. For example, change the colors, add more colors, change the text on the buttons (I thought "Camera" was a better name then "Take a Picture") 

When you are done, save the project and add it to your github repo. Use the "Project" menu in App Inventor, and select "Export selected project (.aia) to my computer" then in your github repo (see [Day-1 Block 1](Day-1) if you haven't set that up) select "Upload files" from the "code" tab and drag in or "choose your files" 

When you are done, do the ["quiz"](http://www.appinventor.org/content/CourseInABox/drawAnimate/Quiz2). Remember to take notes in your Wiki on GitHub to remember important ideas in your own words. 



## Break: 2:30 to 3pm
## Block 4: 3 to 4:30pm
### Mole Mash
This is our first Video Game. It starts out pretty lame, but gets to be more fun as you go, especially if you customize it. But there are a couple of ideas we need first. 

Often we need to increment (make a variable value bigger) or decrement (smaller) a variable or property. It's easy, just set the content of the variable to it's current value plus (or minus) the amount you want it to grow or shrink by. E.g. `box.setValue(math(box.getvalue, add, number(1)))` would increment box. For more on this, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/IncrementingNugget

The _Clock_ object has a property called _TimerInterval_ and an event called _Timer_. The Clock.Timer event gets done every Clock.TimerInterval milliseconds. Milliseconds are thousands of a second, so a TimerInterval of 1000 makes the Timer event happen once a second. For more on this, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/timerevent

_Proceedures_ are a really important idea as well, but it's explained by using it in the video. They are also called _Subroutines_ (e.g. in BASIC) or _Functions_ (e.g. in Javascript). 

And conditional execution is critical! You can use _If_ or _If_ and _Else_ to only do something under certain conditions. You'll see how in the video. 

Get started by downloading<BR>
http://www.appinventor.org/starterApps/AndroidMashStarter.aia
<BR>It has the pictures and sounds for this app. You can always change them to your own later. 
_note: If you get a "network error" using one browser, try another. e.g. if you can't download it in Safari, try Chrome or if Chrome doesn't work, try Safari._
Then start the videos at:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/MoleMash

Note that the Timer event fires every second no matter what. Even if you don't have valid X and Y locations for the sprite. That will cause an error. You can take the MoveTo block out of the Time event until you have it ready to put back in. 

Sound.Vibrate may not work on the Emulator. You can use the Sound.Play block instead, and in the designer, set the Sound.Source property to the DROIDsound.mp3 file. Or you can add a TextToSpeech block in the designer, and then use it's Speak method to deliver a Text message.

There are a LOT of opportunities to make this game better. As the score increases, move the sprite more often. Give the sprite a shield and decrease the score if the player clicks it when the shield is up. Add "bomb" sprites at random positions at random times, and have the target sprite start moving towards them. If it gets to one, your score goes to zero, but if you click the bomb in time, it disappears. Seriously, the possibilities are endless. But for now, we need to move on. 

Take ["Quiz 2"](http://www.appinventor.org/content/CourseInABox/drawAnimate/Quiz2) to review what you learned. Remember to take notes in your Wiki on GitHub to remember important ideas in your own words. 

## EXTRA CREDIT
Not required, but excellent homework if you have time.

### Pong
Pong was the first coin operated video game. And it didn't even have a computer in it. When the builder, Nolan Bushnell, got a call that it was busted, he was upset until he realized the problem was the coin box had filled up overnight. There is money in video games... far more than in movies. [18.4 BILLION last year](https://www.statista.com/topics/868/video-games/)

_Sprites_ make animation very easy. You can tell a sprite to move a certain number of pixels (they are calling that _speed_) each time _interval_ and in whatever _direction_ you set. Note: It will only move when it's _enabled_. You can give default properties to a sprite of course, but usually you want your program to update those properties on the fly. More more on that, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/AnimatonNugget

We can also do more complex animation on our own, by coupling the Clock object to the Sprites MoveTo or other properties using variables. With a little math, we can even simulate real world physics and make a ball bounce on the screen. Or an NPC fly through the air in a realistic way when you blast it. For a start on that idea, see:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/HowAnimationWorks
<BR>For extra credit, set a variable to 0, then add it to the Y position of the ball every timer event, and double it. When the Y is greater than the canvas.height, make the variable negative, and change the program so if it's negative, it divides it by 2. 

All gamers know about FPS. Frames Per Second are the TimerInterval divided _into_ 1. So FPS = 1 / TimerInterval. (Keep in mind TimerInterval is in milliseconds). What happens in a game when the FPS is too high for the computer?

The critical idea in this tutorial, introduced in video 5, is that procedures can be passed _parameters_. 

Another really good idea is comments, which is pointed out in video 6. Try to think about the things that don't make sense and you had to look up. Then comment those things. Because the you you are now, is not the you you will be when you are older and you look at your code again. 

Download the starter from<BR>
http://www.appinventor.org/starterApps/PongStarter.aia
<BR>And import the project. 

The videos are here:<BR>
http://www.appinventor.org/content/CourseInABox/drawAnimate/PongTutorial
<BR>Hurry, there are EIGHT!

Take ["Quiz 3"](http://www.appinventor.org/content/CourseInABox/drawAnimate/Quiz2) and remember to take notes about things you feel are important in your github wiki. 