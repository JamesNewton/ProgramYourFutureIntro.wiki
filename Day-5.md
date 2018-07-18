
Because we had so much to do, only one student actually finished all the lessons from last week. I hope most of you have made up the bulk of the lessons at home or during the Wednesday Makeup session at 4pm, same location. Today we will review the last subject but we don't have time to re-watch that video (you can re-watch it before class or on the break). 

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
<BR>Before you start this class, it is VERY IMPORTANT that you download your War Repo from github. Go to github.com, to your own account, and to your War repo. (created on [Day 4](Day-4), block 7, video Lesson 4). In that repo, on the <> code page, click on "Clone or download" and then "Open in XCode".

In this lesson, you will use the UIViewController class as a base, to expand on so that you don't have to write all the code required to control the view. Instead, you will _extend_ the code Apple supplies, to do things in your application. More than that, you will expand on the code for each object you placed in the design.

XCode makes it easy to access the Class for each object placed in the design, by dragging a line to the code window. You can also connect actions related to the objects into handlers in the code. See the video for exactly how to do that. The video also shows a lot of details on how to to solve issues and work around problems in XCode... it's not the most stable or bug free IDE in the world. 

But a lot of the advice applies to any IDE. For example, "only the first error message counts" and that's true for just about anything. Matching the _stupid_ curly braces, parentheses, is _critical_ and will be the bane of your programming career; it's great that XCode highlights the matching ones. Use that... Trust me, it's going to be important. 

Listen very carefully, and don't hesitate to stop and ask questions. 

- Lesson: 9: <BR>
https://www.youtube.com/watch?v=B0jR0M3eghg
<BR>
