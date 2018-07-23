## Block 9: Review 1pm to 2:30
Because we had so much to do, only one student actually finished all the lessons from last week. I hope most of you have made up the bulk of the lessons at home or during the Wednesday Makeup session at 4pm, same location. Today we will review the last subject but we don't have time to re-watch that video (you can re-watch it before class or on the break).

This is serious programming, and you should be struggling to keep up. That's normal. Ask questions, and be sure you understand it. It's just going to get more complex, so be sure you are on it.

Also: It's very important to understand that this is NOT unique to Apple / iOS / iPhone whatever. Android Studio is the primary IDE for Android phones / tablets / devices, and it is every bit as powerful and complex as XCode. (And less buggy) There are block programming environments for Apple stuff (that cost money), and even App Inventor is being extended for iOS (not ready yet). So our use of block programming on the Android was simply a way to ease you into programming and is not platform specific.

- Review, Lesson 7: Classes<BR>
https://www.youtube.com/watch?v=fLOIkGZvYm8
<BR>Classes are "an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods)." This is an advanced, but important concept, and it's great to start learning it now. 

"Scope" is also an important concept that you will need to understand during your programming career. It's related to Information Hiding. When you try to access a variable declared in a function (or class) from outside, you can't because it's out of scope.

I like to think of Classes as descriptions of physical, real, objects. There is a rock class. A human class. A car class. It is the description of everything that makes a car a car; its methods (like "go", "stop", "crash", etc..), it's status or variables (like it's speed, position, direction, color), and it's properties or constants (like make, model, or shape). 

In computers we use Classes to make objects that are models of things that might or might not appear in the real world. We can make a class for a gun in a video game. Or we can make a class for the windows on the computer screen. In fact, the UIViewController class used in the next lesson is exactly that. 

It's important to understand that the description of an object (Class) is NOT the object. A "car" class explains what a car is... it isn't a car. The class is defined at compile time. To make a car, you have to "instantiate" (pronounced "in" "Stan" "tea" "ate") the car into an object. Then, you can do things with the car object at run time. For example:

````
import UIKit

class Car {
    let model: String
    let year: Int
    var color: String
    
    init(model: String, year: Int, color:String) {
        self.model = model
        self.year = year
        self.color = color
    }
    
    func crash() {self.color="scrap"}
}
````
Now, that only described what a car IS (in very basic terms), it doesn't make a car. Lets make some:
````
//instantiate a car from the description of a car
let car = Car(model: "Prius", year: 2015, color: "blue")
//can't change a constant object (commented out because it causes an error)
//car = Car(model: "Corvette", year: 2018, color: "red") //"Cannot assign to value"
// can't change a constant IN an object
//car.model = "Lambo" //if only! "Cannot assign to property"
// CAN change a variable in a constant object
car.color = "green" //got a paint job!
//instantiate a variable car object
var newCar = Car(model: "Corvette", year: 2015, color: "red")
//Now we can change it (what happened to the Corvette?)
newCar = Car(model: "Tacoma", year: 2018, color: "yellow")
//still can't change a constant even in a variable object.
//newCar.model = "Corvette" //"Cannot assign to property"
//all cars can do the same basic things
newCar.crash()
print (newCar.color) //prints "scrap"
````

- Lesson 8: Classes<BR>
https://www.youtube.com/watch?v=Fbwd7i209Co
<BR>Before you start this lesson, it is VERY IMPORTANT that you download your War Repo from github. Go to github.com, to your own account, and to your War repo. (created on [Day 4](Day-4), block 7, video Lesson 4). In that repo, on the <> code page, click on "Clone or download" and then "Open in XCode". (Or in Chrome, use Download ZIP) If you have problems with this, stop and ask for assistance.

_Note: For whatever reason, my repo for war doesn't seem to work. the one from Nathan:<BR>
https://github.com/SummerFlu/War
<BR>does seem to work, so if you can't get yours to download, try his. I've also copied his repo to<BR>
https://github.com/JamesNewton/War-1
<BR> so if he leaves github, it will still be accessible._

Classes can be "inherited" and extended. For example, we could extend the Car class to add properties and methods that are unique to trucks and make a new Truck class. 

In this lesson, you will use the UIViewController class as a base, to expand on so that you don't have to write all the code required to control the view. Instead, you will _extend_ the code Apple supplies, to do things in your application by defining a new class called ViewController, which is of type UIViewController. 

More than that, you will expand on the code for each object you placed in the design. Each image, label, button, etc... in your layout is a part of the overall UIKit class and we can reference them in our ViewController class with an IBOutlet, and we can provide event handlers for them with an IBAction.

XCode makes it easy to access the each object placed in the design from your ViewController, by dragging a line to the code window. You can also connect actions related to the objects into handlers in the code. See the video for exactly how to do that. The video also shows a lot of details on how to to solve issues and work around problems in XCode... it's not the most stable or bug free IDE in the world. 

But a lot of the advice applies to any IDE. For example, "only the first error message counts" and that's true for just about anything. Matching the _stupid_ curly braces, parentheses, is _critical_ and will be the bane of your programming career; it's great that XCode highlights the matching ones. Use that... Trust me, it's going to be important. 

Listen very carefully, and don't hesitate to stop and ask questions. 

## Break: 2:30pm to 3pm

## Block 10: Actions and event handlers 3pm to 4:30pm
- Lesson: 9: Handling Events<BR>
https://www.youtube.com/watch?v=B0jR0M3eghg
<BR>Now we will actually start making our App work! We can add code that does things when an event, exposed via an IBAction, is triggered. Our code can manipulate the properties of any of the objects we placed in the storyboard and connected to the ViewController via an IBOutput. 

The video also does a great job of demonstrating iterative programming: Take small steps and testing each one before continuing. This provides an opportunity for early failure, which is MUCH better than late failure. (why?) 

- Lesson: 10: Finishing up the game.<BR>
https://www.youtube.com/watch?v=5_xQg7wWFXw
<BR>This is a pretty easy lesson, you already understand conditionals, variables, and so on. 

Note the difference between = and ==. One thing I really don't like about this video is that he shows a very bad programming practice. You will often find yourself comparing a constant value, e.g. a number like 10 or a string like "hello" to a variable. When you do that ALWAYS put the constant on the left, and the variable on the right. e.g. Never do:<BR>
`if (x = 10) { \\BAD, WRONG!`<BR>
instead, do:<BR>
`if (10 = x) { \\better!`<BR>
because in the first line, you _changed_ x to the value of 10 when you intended to _compaire_ it to 10. (can you see why? stop until you see it. Ask if you don't) And the compiler won't error out on that code, it will just do what you told it to do. The second line will generate an error, and help you catch your mistake. What you really wanted to do is:<BR>
`if (10 == x) { \\There it is!`<BR>


