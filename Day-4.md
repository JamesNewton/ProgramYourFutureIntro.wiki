## Block 7: iOS XCode Swift 1pm to 2:30. 

First step: Run Xcode and get us to log you in with the admin user name and password. Xcode will want to update, and that will take a while. 

Your Android programming was with blocks, but although it makes it a little easier, you still learn a lot about programming. It's a good idea to continue with block programming on your own time to learn programming ideas without having to deal with syntax, typing, and other things that distract and slow down. The layout system ("Design" tab) in App Inventor is also simplified. Please understand: That is NOT specific to Android! You can write "serious" text code for Android and there are block programming systems for iOS. 

But we are spooling up now and moving into a more complex system, a very complete IDE (_what does IDE stand for? Make a note in github_) and actual text programming. The class will move faster, you will need to rush to keep up or work on your own time to catch up. Luckily the iPhone emulator seems to be a bit better, so we can do more without a real phone. If you DO have a real iPhone, I recommend trying to use it if you have time.

We are going to use this video series<BR>
https://codewithchris.com/how-to-make-iphone-apps-with-no-programming-experience/
<BR>A video series of about the right length with "hello world" in the first video, and a card game as the finished project.

The total length of the videos is a little bit more than the actual time we have. So, in youtube, click the gear in the lower right, then select "speed" and change it to 1.5. You will get done faster, and have time to pause the video when you need to. HURRY! 

_Programmer: An organism that turns caffeine and cold pizza into code... at a high rate of speed... while not appearing to move._

- Lesson 1: Intro, getting started with XCode<BR>
https://www.youtube.com/watch?v=YIZxSZJMU2Y 
<BR>Just a quick video on how to get started in XCode. HURRY!
<BR>_hint: Hold down 'command' and click the link to open in a new tab_
<BR>_Note: If you are working on your own, you will need to install Xcode from the App Store, but to do that, you will need an Apple ID. They will want your email, phone, and a payment method and will verify all that before you can continue. Xcode 9.4.1 requires macOS 10.13.2 or later_

Note that most IDE's have those templates where you can start from blank or from something that is pre-setup for a certain type of project. The layout of the screen is also pretty standard. Navigator on the left, main workspace in the center, properties on the right. Usually you can re-arrange those, but that format works well.

- Lesson 2: Autolayout, basic screen setup<BR>
https://www.youtube.com/watch?v=aUTj6uiJpOc
<BR>You can get the [picture he used](https://codewithchris.com/code/Lesson2Assets.zip) (note: you may need to switch browser to download) but there is no reason you can't use an image that makes you happy instead. I really recommend you pick your own photo and change the layout to make it look good for you. I wasn't able to drag either image in, but with control+click under 'app icon' I selected 'import...' and then I could find the download and bring it in that way.

At 7:00 He makes a mistake when working with the constraints. You need to UNcheck 'Constrain to margins' _before_ you start changing the pulldowns from 'Safe area' to 'View' or it won't respect your choice. That's why he had trouble with the first one. 

Also notice that each time you add a constraint with the little tool that looks like a tie fighter, it puts it in the constraint list as a new entry; it doesn't overwrite the old version of the constraint. So if you end up with a bad one, be sure to delete it before adding a new one or they will conflict and cause errors.

I took the time to reverse all the constraints that went in 'backwards' as it just bothered me. E.g. it should be 'landscape.top = top' and not 'top = landscape.top'. It seems to work either way, until you get to the view.height part (at 16:42 in the video), but I like being neat because it helps me avoid confusion in the future.

Also notice that the order matters if the constraint constant is not zero. E.g. if you specify the label.trailing as 20 from the Superview.trailing, that puts it off the right edge of the screen. In that case, you want the constant to be -20 (negative 20) instead. 

Check your constraints carefully by clicking each element in the list and ensuring the little bars are blue, not red and show up were you expect.

- Lesson 3: Stacked views.<BR>
https://www.youtube.com/watch?v=m6etXFenlpg
<BR>Again, [his images](https://codewithchris.com/code/Lesson3Assets.zip) but use your own to build a menu for your favorite foods. Keep in mind, you don't need to do every single thing he does, just learn from it and use what you learn to get the job done. You can make a lot of money building apps like this for restaurants. 

Pay close attention to the arrangement of the objects in the document outline

- Lesson 4: Starting on the War card game<BR>
https://www.youtube.com/watch?v=FDArb30hD0g
<BR>This builds a complex view and introduces variations by device size. For this one, you will need [his image assets](https://codewithchris.com/code/Lesson4Assets.zip) because they have the card faces in different sizes.

IMPORTANT: Note that your computers will totally ERASE anything you have after the break, and this lesson starts a new project that we will be building on. Its very important that you use the special location to save the project before you leave for break. 

First, be sure you have a local repository. You need to save the project, and then check to make sure the repo is created by going to the "Source Control" menu and selecting "Create Git Repositories..." If it says everything is already in source control, that's good, just go on. Otherwise follow the prompts to set it up.

You should also upload the project to your GitHub repo. The basic way to do this is just go to YOUR repo, to the '<> Code' tab, select 'Upload files' and drag in the project folder from the desktop. 

The better way to do this, especially if you are working from your own computer, is to setup a direct connection between Xcode and GitHub to make this process more automatic. Go to the 'Source Control Navigator' (it's the second icon from the left, next to the 'Project Navigator'). Now, control+click on the '_project name_ master' line, and select 'Create _project name_ Remote on GitHub'. Pull down the 'Account' line and select 'Add a GitHub Account...' then enter your GitHub username and password. You can edit the repo name and description, but keep the visibility and remote name the same, then click 'Create'. Go back to your GitHub account and check under your user name, 'profile', 'Repositories' to see the new repo has been created. <br>
https://www.raywenderlich.com/153084/use-git-source-control-xcode-9

When your files are gone from the computer, or you are working on a new computer, you can go to your GitHub.com repo for the project (not the ProgramYourFuture one) and on the code tab, under 'Clone or download' just select 'Open in Xcode'. It will ask where you want to save it, and you are right back to work.

## Break:  2:30 to 3pm

## Block 8: Swift language, iOS War card game 3 to 4:30pm (or 5 if you need extra time)

Now we are moving into "real" programming, or more difficult programming because you have to start memorizing the commands. If you have to look up the "spelling" and "grammar" of everything you code, you won't get done in time. You can get a [Swift cheat-sheet](https://codewithchris.com/swift-cheat-sheet/) from the author if you share your email address with him (expect spam) but I've seen it and I think your own notes would be better.

In App Inventor, we didn't have to worry about what _type_ of data we are storing in a variable. The variable "boxes" were one size fits all. Maybe they are bags? Anyway, Swift is a typed language, so each variable can only hold a number, or a string, or whatever. You can't assign a number to a string variable (unless you convert it into a string) and you can't assign a string to a number variable (unless it can be converted into a number). What's the difference? "123" is not 123 and "Five" is not 5. Even more confusing, 1.23 is a different _type_ of number, called a "float" and 123 is an "integer" so they are NOT the same type! You can't change 123 to 1.23 because that's changing an integer to a float. Swift "guesses" the data type from the first value you assign. Better hope it guesses correctly? Well, there are tricks to hint to Swift which type to make. If you want a float, but you want it to start as a zero, don't assign it 0, because it will think it's an integer, but instead use 0.0 which is the float version of zero. This sort of confusion goes on and on, so watch out for it. Why do something so annoying? Because it makes the program run faster, and more reliably. 

Also Swift has constants (or constant variables, but that sounds wrong) which can have values, but you can't change the values. 

- Lesson 5: Swift Programming<BR>
https://www.youtube.com/watch?v=-zIBlg-I5BY
<BR>Getting started with Swift, and how it does variables, constants and data types. Welcome to big time programming. HURRY! _you may need to ask an assistant to enter an admin password for you when you open the playground_

Note that making good comment is _critical_ to programming because you will be re-using code, or working on the same code in the future. The you that is you today is not the same you as the you that is you in the future. 

'import' in Swift, Java or '#include' in C, C++ is a way of bringing in other code, without actually adding to the file you are working on. It give you additional powers without clutter.

Notice when you are typing in new commands, that the editor helps you by showing valid statements and what they take in and give back.

A lot of _good_ programming is keeping yourself, or the next person (which might be you) from making a mistake. Constants are one way of doing that. Once you declare a constant (with 'let' in Swift) then no one can change it. Datatypes can also help with that, although their main reason for existing is so that the computer knows how much space to allocate for them and what sort of processes can act on them.

- Lesson 6: Functions<BR>
https://www.youtube.com/watch?v=Z8uKuNiHfIQ
<BR>Functions are like the Procedures we used in App Inventor, but more complex. HURRY!

Functions are _defined_ at compile time, but they don't execute until _runtime_. Compile time: When the program is written and turned into an executable program. This is happening automatically in the playground, which is cool. Runtime: When the program actually executes. The playground is doing this automatically after compile, so it's hard to see the difference. 

Parameters can be constants at compile time (the function DOES know what it's being passed when it compiles) or variables (the function does NOT know what it's getting until runtime). With variables, if the function knows what _type_ of data it is going to get, it doesn't need to include as many different processes as it would if it doesn't know the type.

Changing the number or type of parameters that a function takes can cause errors somewhere else in the program where the function is called, until the call is changed to match it. In very large programs, this is a serious issue. It can be better to make a new function, that takes care of the new parameters, and calls the old function with the remaining parameters. Argument labels are a great feature in Swift; use them.

"Information hiding" includes the idea that variables used inside a function should not be accessible outside the function even if there is a variable outside with the same name. That way, you don't have to keep track of what variable names were used in the functions. You can re-used variable names and they don't interfere with each other.

- Lesson 7: Classes<BR>
https://www.youtube.com/watch?v=fLOIkGZvYm8
<BR>Classes are "an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods)." This is an advanced, but important concept, and it's great to start learning it now. HURRY!

"Scope" is also an important concept that you will need to understand during your programming career. It's related to Information Hiding. When you try to access a variable declared in a function (or class) from outside, you can't because it's out of scope.

I like to think of Classes as descriptions of physical, real, objects. There is a rock class. A human class. A car class. It is the description of everything that makes a car a car; its methods (like "go", "stop", "crash", etc..), it's status or variables (like it's speed, position, direction, color), and it's properties or constants (like make, model, or shape). 

It's important to understand that the description of an object (Class) is NOT the object. The car class explains what a car is... it isn't a car. The class is defined at compile time. To make a car, you have to "instantiate" (pronounced "in" "Stan" "tea" "ate") the car. Then, you can do things with the car at run time. For example:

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

Other resources <BR>
- A guided tour of Swift from Apple<BR>
https://docs.swift.org/swift-book/GuidedTour/GuidedTour.html#

- https://github.com/Wolg/awesome-swift

- https://www.raywenderlich.com/