---
layout: singlefull
permalink: /teaching/cs201winter27/lunarLander.html
---

[Back to course schedule](schedule.html)

# Lunar Lander

## Project overview
Computer simulations are used by engineers to test out their ideas before building expensive or dangerous real-world systems. For example, NASA uses simulations before actually launching rockets or sending astronauts into space. 

For this project, you'll create a simulation of a vehicle landing on the moon. This is also the concept behind the classic video game [Lunar Lander](https://en.wikipedia.org/wiki/Lunar_Lander_(1979_video_game)). 

The goal of the game is to safely land your lunar lander on the moon. Gravity accelerates the lander as it falls, and if it lands with too much speed it'll crash. You have a single control, a thrust button that burns fuel as a counter to gravity. You only have a fixed amount of fuel though, so if you use it up too early, you'll end up crashing. 

## Learning goals
The primary goal of this assignment is to get you used to writing code in Kotlin. Along the way, you'll also get a refresher on object-oriented programming and with working with larger projects.

## Logistics
This project is due at 10PM on January 15 (late deadline 10PM on January 17). You may collaborate (discuss ideas and code organization) with one classmate of your choice, however, you must each type up your solution independently. Therefore, it's quite unlikely that any two solutions are identical! 

### Getting help
You may get debugging help from classmates, course staff, and lab assistants. Cite these interactions in your code (if applicable to specific line(s) of code) and in the project reflection. You may also use online sources (textbook, search, AI) for *specific* debugging/syntax queries, but not for help in solution design or code generation. You should also cite these sources inline if applicable and in the reflection. Please include a URL or a copy of your prompt. 

### Grading
You will satisfy the core learning objectives for this project if:
* You submit the project to Gradescope by the late deadline. 
* You pass all automated tests. 
* You complete parts 1 & 2 successfully.
* Your program is written to work in general, not only with the specific test cases we provide. 
* You provide a collaboration/references statement at the end of your program. 

You will satisfy the advanced learning objectives for this project if: 
* You submit the project to Gradescope by the standard deadline OR you use a late token to submit it by the late deadline. 
* You complete part 3 successfully.
* You consistently use good coding style (see the bottom of this document for guidelines). 
* You provide a reflection at the end of your program. 

## Getting started 
Mount the COURSES drive and navigate to your STUWORK folder. Download the [starter code](https://annapmeyer.github.io/files/cs201winter27/lunarLander.zip), unzip it, and copy the `lunarLander` folder to your STUWORK folder. Open the `lunarLander` folder in IntelliJ. If you need a refresher on how to complete these steps, refer back to the [in-class lab](kotlinScavengerHunt.html) from the first day of class.

### Building your code with Maven
The project uses Maven, which adds an extra layer around the normal `kotlinc`+`kotlin` commands that we use to run a program. For this project, you can use the following commands in a terminal to execute your code (note that you must be in the top level `lunarLander` folder for these to work). 
* `mvn test` runs the tests that we provided (see details below) with a lot of extra output
* `mvn compile exec:java` compiles and runs your code as specified in the `main` function

If you want to see less output from Maven, you can use the `-q` ("quiet") flag, i.e., `mvn -q test` and `mvn -q compile exec:java`. 

If you run the tests now with the starter code, you will get errors because you haven't written any code yet. 

### Code structure
Inside the `src/main/kotlin` folder, there's a file called `LunarLander.kt`. This is where you'll be writing all of your code for this project. `LunarLander.kt` has one class, `LunarLander`, and a main function.

There are also a number of tests in the `src/test/kotlin` directory. You can take a look if you're curious, but don't modify them. 

## Part 1: `LunarLander` class
You'll need to modify the `LunarLander` class to store the following information in instance variables:

* `altitude`: how far the ship is from the surface of the moon (in meters). Default initial value is 1000 meters.
* `velocity`: how fast the ship is moving (in meters/second). A positive velocity means that the ship is moving towards the moon, while a negative velocity means it's moving away. Default initial value is 40 meters/second. 
* `fuel`: how many units of fuel remain in the tank. Default initial value: 25 units.

The `LunarLander` class should have the following methods (you may add additional methods, too, if you wish):

* A constructor that creates a `LunarLander` object with a specified starting altitude, velocity, and fuel. For example, we should be able to run the following code in `main`: 

```
val lander1 = LunarLander(1000, 40, 25)
val lander2 = LunarLander(2000, 20, 16)

// Assigns altitude = 900, velocity = 30, and default fuel = 25
val lander3 = LunarLander(900, 30)

// Assigns altitude = 900, default velocity = 40, and default fuel = 25
val lander4 = LunarLander(900)

// Assigns default altitude = 1000, default velocity = 40, and default fuel = 25
val lander4 = LunarLander()
```

* `burn(fuelAmt)` simulates one second of activity, where the astronaut has requested to burn `fuelAmt` units of fuel. Specifically, `burn` should do the following:
   1. Check that there is enough fuel available. If not, just burn all the remaining fuel in the following steps.
   2. Subtract the amount of fuel being burned from the available amount of fuel.
   3. Decrease the velocity by 4 meters/second for each unit of fuel that is being used.
   4. Modify your velocity to account for gravity: each second, gravity increases the velocity by 2 meters/second. 
   5. Determine the new altitude for the lander, which is the old altitude minus the new velocity. 


* `status()` determines the condition of the lander:
   1. If the altitude is greater than 0, `status` should return the string "in flight"
   2. Otherwise, this means the lander has hit the moon. `status` should return the string "crashed" if the velocity is greater than or equal to 5, and the string "landed" otherwise. 

After completing these steps, you can run the Maven tests as described under the Getting Started header. 

If all the tests pass, you should see output that ends in the following text: 
```
[INFO] -------------------------------------------------------     
[INFO]  T E S T S
[INFO] -------------------------------------------------------     
[INFO] Running LanderTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.139 s -- in LanderTest
[INFO] 
[INFO] Results:
[INFO]
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  12.109 s
[INFO] Finished at: 2026-12-30T21:38:18-05:00
[INFO] ------------------------------------------------------------------------
```

## Part 2: Single player simulation
Now that your `LunarLander` class works, you can implement a `main` function that creates a `LunarLander` object, greets the user, and -- in a loop -- displays the current information of the lander, asks the player how much fuel to burn, and takes the next game step. 

Your main function should detect when the lander hits the moon, and should then give the user a message letting them know whether they crashed or landed safely. Here's a sample game interaction (for now, you can leave off the "How many players" question):

```
Welcome to Lunar Lander! How many players? 1

    Alt = 1000 Vel = 40 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 958 Vel = 42 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 914 Vel = 44 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 868 Vel = 46 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 820 Vel = 48 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 770 Vel = 50 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 718 Vel = 52 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 664 Vel = 54 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 608 Vel = 56 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 550 Vel = 58 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 490 Vel = 60 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 428 Vel = 62 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 364 Vel = 64 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 298 Vel = 66 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 230 Vel = 68 Fuel = 25
    How much fuel to burn this round? 0
    Alt = 160 Vel = 70 Fuel = 25
    How much fuel to burn this round? 2
    Alt = 96 Vel = 64 Fuel = 23
    How much fuel to burn this round? 0
    Alt = 30 Vel = 66 Fuel = 23
    How much fuel to burn this round? 0
    Alt = -38 Vel = 68 Fuel = 23
    Oh no, you crashed!
```

## Part 3: Two player simulation
To satisfy the advanced learning requirements for this assignment, you should modify `main` so that it supports a two-player game as well (ask the user to input `1` or `2` before beginning game play). If the player chooses `1`, the game should operate as above. But if they choose `2`, your code should create two `LunarLander` objects each controlled by different users and each descending to the moon independently. The two players will altenrate back and forth until something triggers the end of game (either one player wins by landing successfully, or loses by crash landing). 

## Extra notes

### Collaboration statement and reflection
Make sure to include a collaboration/references statement that includes details about (1) any real people who helped you on this assignment, and what the nature of that help was and (2) any outside sources you consulted. For (2) please include URLs for static websites, prompts for questions answered by AI, or links to AI chats if it was an ongoing conversation. 

You should also answer the following reflection questions:
1. Where there any particular issues or challenges you dealt with while completing this assignment? `1-2 sentences is fine.
2. How long did you spend on this assignment? 

Here are some example reflections:
```
// Reflection:
// I had trouble getting the LunarLander constructor to work.
// I had to look up how to get user input in Kotlin documentation and scavenger hunt examples.
// I spent 6 hours on this assignment.
```

```
// Reflection:
// I started late, so I had to rush to make sure I knew how to test my code.
// It may be good to start early next time.
// I spent 5 hours on this assignment.
```

```
// Reflection:
// It went fine; I found what I needed in my notes.
// I spent 3 hours on this assignment.
```

### Hints
* When testing your program, you can use a smaller initial altitude and larger initial fuel amount to make the game quicker to play and easier to win. 
* You can use default values for parameters by placing `= X` after the type of the parameter (replace `X` with the default value you want to use). 
* The textbook contains a ton of helpful syntax, for instance, you may want to reference the [Input and Output](https://runestone.academy/ns/books/published/kotlinds/introduction_input-and-output.html?mode=browsing) section.

### Coding style checklist
This is not meant to be an exhaustive list of good coding style, but in this assignment graders will be checking whether:
* Each member function has a comment describing what it does. Blocks of code that are more than a few lines long have a short description of what they do, too. 
* Variables have descriptive and meaningful names (e.g., `number` and `thing` are not descriptive; nor are `i` and `j` unless they're being used as indices in a loop). 
* Horizontal whitespace and indentation (e.g., matching curly braces at a consistent indentation level) is consistent.
* Vertical whitespace (e.g., blank lines between logical chunks of code) is consistent
* There are no extra print statements or old commented-out lines of code
* Computations are efficient (e.g., no computations in a loop that could be done after the loop instead)

### Project submission
Submit `LunarLander.kt` to Gradescope. 

### Anna's acknowledgements
I adapted this assignment from Dave Musicant's teaching materials. 