---
layout: singlefull
permalink: /teaching/cs201winter27/kotlinScavengerHunt.html
---

[Back to course schedule](schedule.html)

# Kotlin Scavenger Hunt
Today's lab is meant to get you started with reading and running Kotlin code. You'll create your own reference sheet about how to do basic tasks in Kotlin.

This is an **in-class lab**, which means it's ungraded and you don't have to hand anything in. However, I encourage you to put a real effort into completing it (including finishing it outside of class, if necessary). It'll be useful when it comes to completing the homework!

## A note on the learning process
My assumption is that you learned Python previously, either in CS111 at Carleton or in a different course. If you took AP CS in high school and learned Java, or if you're coming into this course with a different background, different pieces of Kotlin may feel more or less familiar. 

Regardless, learning your second programming language is a different experience than learning your first one: we'll be less focused on the basics of programming (e.g., the role of `if` statements or `for` loops) and more on the specific syntax. However, this doesn't mean that learning your second programming language is easy! Oftentimes, people don't find it "easy" to learn a new programming language until they've gone through the process of learning several. 

## Getting started
I've written some code in Python and Kotlin. Follow these steps to get started (ask Anna or the prefect for help if you get stuck!)
1. Log into the lab computer and [mount COURSES](https://stolafcarleton.teamdynamix.com/TDClient/3356/Portal/KB/Article/152558/2025-26-Workflow-in-Olin308-and-Olin310-Labs) -- but ignore the steps about VSCodium, as we'll be using a difference IDE in this class. 
2. Download this [zip file](https://annapmeyer.github.io/files/cs201winter27/ComparingPythonKotlin.zip) and double-click it to unzip it. Then, move the folder called `ComparingPythonKotlin` into your `STUWORK/username` folder.
4. Open IntelliJ (click the "Apps" icon on the bottom toolbar, and then search for it). 
5. Open the `ComparingPythonKotlin` folder in IntelliJ via this pathway in the top menu: `File`-->`Open`. 

## Part 1: Basics
1. How do you write comments in Kotlin? Find examples of, and write down the syntax for both single-line and multi-line comments.
2. What does a "Hello, world!" program look like? The canonical first-program in any new programming language prints "Hello, world!" because this boiler-plate code shows you have to write a main function, print to the user, and encode strings. Find an example of how to write a "Hello, world" program in Kotlin and write it down on your worksheet.
3. How do you create variables? This is important to be able to do in any programming language! Add the syntax to your worksheet. Can you figure out the difference between `val` and `var`? (We'll talk about this in class on Wednesday.)

## Part 2: Control flow
This section will help you with syntax for how to write more interesting programs. Find examples of the following and write down the syntax on your reference sheet.
1. A `for` loop
2. A `while` loop
3. A conditional

## Part 3: User interaction
Find examples of the following and write down the syntax on your reference sheet.
1. Getting user input
2. Printing the value of a variable
3. Reading from a file


## Part 4: Working with data
We'll talk more about lists later this week, but knowing how to use them will be useful! Find examples of the following, and write down the syntax on your referecne sheet:

1. Making a list
2. Adding to a list
3. Accessing an item from a list
4. Looping over the items in a list

## Part 5: Running a program
Of course, you need to know how to run a program! First, you need to compile the code. In the terminal, navigate to the `ScavengerHunt` directory and run 

```
kotlinc Hello.kt
```

Then, you can run the program with the command

```
kotlin HelloKt.class
```

Add these commmands to your reference sheet. Note that each time you make changes to your Kotlin code, you need to recompile it in order for the changes to take effect.

## Part 6: Working with classes
We'll talk more about classes later this week. For now, find examples of the following and write down the syntax on your reference sheet. 

1. Making a constructor for a class
2. Instantiating an instance of a class
3. Writing methods for a class
4. Calling methods for a class


## Extra time?
Try the following exercises:
1. Find examples of the following, and add them to your reference sheet: 
    * Importing a library
    * Generating a random number
2. Modify the `Die` class so that the dice are rolled one-by-one, and the user must tell the system when to roll the next dice.

## Anna's acknowledgments
This lab was adapted from Anya Vostinar's teaching materials.