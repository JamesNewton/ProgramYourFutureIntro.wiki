## Block 14: 1 to 2:30 pm "the Document Object Model"

The next two parts are going to be done on the Udacity site. Udacity isn't perfect, but the advantage of using Udacity is that you can show others you have completed those classes, and they can be used to get a "NanoDegree" (prices are around a grand, a fraction of the cost of a regular university education) which they claim will help you get a job. But more importantly, it encourages you to take notes and develop sample projects on your GitHub which WILL help to land you a job. Hopefully you will be able to quickly sign up for an account there:<BR>
https://auth.udacity.com/sign-up?next=https://classroom.udacity.com/authenticated

Pro tip: Bump up the speed on the videos. Hit the gear icon (lower right) then "Speed" then "1.25" or "1.5".

The Document Object Model or DOM is critical to active HTML5 web development. It's how the scripts update the web page that the user sees. The web page is the Document. It's made up of Objects which Model the things the user sees. The DOM is a Model of the Objects in the Document. The script instantiates, manipulates, and handles events from those objects. So a .html (or .htm) document like this:

````
<!DOCTYPE html>
<html>
<head><title>My title</title></head>
<body>
<a href="something.html">My link</a>
<h1>My header</h1>
</body>
</html>
````
Is translated by the browser into a document object model like this:

<img src="https://www.w3schools.com/js/pic_htmltree.gif">

Notice how the hierarchy, the arrangement of the objects matches their order and nesting in the document. Each object models the tag it's associated with. Some tags surround text, which become properties of the object. Some tags have attributes (href) which are also properties. Not shown in this example, but each object also has methods, functions that can be called to make things happen. These can manipulate the objects to change attributes (style, text, links, etc...) and also to add new objects into the model. 

Start the lesson in the Chrome browser:<BR>
https://www.udacity.com/course/javascript-and-the-dom--ud117 Javascript and Web page Document interaction
<BR>Notes:
<BR>1. The intro video is pretty stupid, you might want to just skip to the end of it. 
<BR>2. On each lesson, scroll down and read the page / answer the questions / or do what they ask, then press Next. 
<BR>3. The first question they ask is stupid. var is the only way to declare a variable, but they keep saying "try again" when you select that. Don't worry about it, just go on. _Why isn't `const` a correct answer?_
<BR>4. When he says "open the console" you can do that in chrome by clicking the three vertical dots in the upper right corner, then select "More Tools" and then "Developer Tools". You can then select "Console" in the tabs of the new window. You can make that window a separate window by clicking it's own three vertical dot menu and selecting, the first icon next to "Dock side", the one that looks like two windows with one over the other. Then you can arrange it elsewhere.

The DOM thing might be a little boring, but I really recommend sticking with it.

## Break 2:30 to 3pm

## Block 15: 3 to 4:30pm The Canvas
The Canvas is probably the most important modern addition to HTML. It allows the screen to be directly controlled with graphics from JavaScript:<BR>
https://www.udacity.com/course/html5-canvas--ud292 The HTML5 Canvas
<BR>Note:
<BR>1. On that first quiz, you don't really have to go post a meme, but it's a good way to get started on the forum if you intend to really stay with Udacity and get a nano-degree or whatever. Just check the box and move on.
<BR>2. Some of the examples they show would be fun to put into your webpage repo on github. See what you can do with them, especially after class during the week. If you can, that will avoid the issue with saving back the images they mention in Lesson 1, section 9. Skip section 10 for now. It's fun to try when you have time, but either using your github page or just moving on is better for the time we have. Here is an [example page](https://github.com/JamesNewton/JamesNewton.github.io/blob/master/canvas.html) and [how it renders](https://jamesnewton.github.io/canvas.html)
<BR>3. The workspace they setup for you is cool because it updates automatically in a second. But it isn't retained. If you do something fun in it, you might want to copy the code out to your own github page. Because they don't provide a way to open it back up during the quizzes, just use your github site for that. You can start a new document for each quiz or just build one page up and change it between the quiz's. 


The canvas object models an area of the browser window as a direct graphics interface, allowing you to exactly position text, lines, shapes, pictures, etc... and do animation, respond to events (clicks, mouse movements, etc...), and save, restore, and replace the final image as seen on the screen. 

For some stunning examples of what you can do in a browser with canvas, and other things, check out<BR>
https://experiments.withgoogle.com/collection/chrome
<BR>Note: Many of these are extremely complex and will bring even a slightly older computer, and your internet connection, to it's knees. Some favorites:
- https://dood.al/pinktrombone/ control a mouth and hear what sound different movements make.
- https://www.airtightinteractive.com/demos/ribbons/ just fun to watch
- https://someuser-321.github.io/TreeGenerator/TreeD.html procedural generation of trees

I'd like to know if you like Udacity or CodeAcademy better.