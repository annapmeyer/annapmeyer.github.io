---
layout: singlefull
permalink: /teaching/cs201winter27/kotlinBasics.html
---

[Back to course schedule](schedule.html)

# Kotlin Basics Lab
Today's lab has two goals:
1. Continue to build familiarity with Kotlin syntax by reading code.
2. Refresh your memory about programming basics like conditionals and functions.

This is an **in-class lab**, which means it's ungraded and you don't have to hand anything in. However, I encourage you to put a real effort into completing it (including finishing it outside of class, if neecessary). It'll be useful when it comes to completing the homework!

## Setup
1. Follow the steps from the [Scavenger Hunt lab](http://annapmeyer.github.io/teaching/cs201winter27/kotlinScavengerHunt.html) to mount the COURSES drive and open IntelliJ. 
2. Make a folder `BasicsLab` in your `STUWORK/username` folder and open it in IntelliJ. 

## Part 1: Conditionals
Predict what will print when we run the following code: 

```
fun main() {
    val x: Int = 4
    val y: Int = 10
    var z: Int = 8

    if (x != y) {
        println(2+x)
    } else {
        println(y-x)
    }

    when {
        x > y -> println("a")
        x == y -> println("b")
        y > z -> println("c")
        x < z -> println("d")
        else -> println("e")
    }

    z += 2

    if (y == z) {
        println("They're the same now!")
    }
} 
```

Test your predictions by creating a new file in the `BasicsLab` folder, copying the code into it, and running it. If anything prints differently than you predicted, try to figure out why.

Recall that you can run Kotlin code with the following commands in terminal (the first step compiles the code, the second runs the compiled code).

```
kotlinc filename.kt
kotlin filenameKt
```

## Part 2: Loops
Predict what will print when we run the following code:

```
for (x: Int in 1..5) {
    println(x * x)
}

println("----")

for (x: Int in 2..<8 step 2) {
    println(x)
}

println("----")

for (x: Int in 10 downTo 1 step 3) {
    println(x)
}

println("----")

for (s: String in listOf("apple", "banana", "canteloupe")) {
    println("String: $s")
}

println("----")

var y = -10
while (y > 0) {
    println(y)
    y -= 4
}

println("----")

var z = -10
do {
    println(z)
    z -= 4
} while (z > 0)
```

Test your predictions by copying the code into another file and running it. Remember, you'll need to put the code inside a `main` function. Again, if anything prints differently than you expected, try to figure out why.

## Part 3: Functions
Predict the output of the this program:

```
fun greet() {
    print("What is your name? ")
    val name: String? = readLine()
    println("Hi $name!")
}

fun mult(x: Int, y: Int) {
    println(x * y)
}

fun mult2(x: Int, y: Int): Int {
    return x * y
}

fun main() {
    greet()

    val res = mult(2, 3)
    println(res)

    val res2 = mult2(3, 4)
    println(res2)
}
```

As with the previous sections, copy the code to a new file and run it. Did anything unexpected happen?

## Part 4: Maps
Try updating the following `calculateGPA` function to use a map. Copy this code to a file called `GPA.kt` and update it.

```
fun calculateGPA(grades: AddCollectionType): AddReturnType{
    // The ? belongs there, we'll talk about its role on Friday
    val gpaMap: Map<String, Double?> = mapOf("A" to 4.0, 
                                             "A-" to 3.667,
                                             "B+" to 3.333,
                                             "B" to 3.0,
                                             "B-" to 2.667,
                                             "C+" to 2.333,
                                             "C" to 2.000,
                                             "C-" to 1.667,
                                             "D+" to 1.333,
                                             "D" to 1.0,
                                             "D-" to 0.667,
                                             "F" to 0.0)
    
    var totalGradePoints: Double = 0.0

    // Add code here to iterate over the lists
        var gradePoint = // Missing code to look up value in gpaMap
        if (grade_point != null) {
            // necessary null check in Kotlin, we'll discuss on Friday
            totalGradePoints += gradePoint
        }
    }

    val gpa = String.format("%.2f", totalGradePoints / grades.count())
    return gpa
}

fun main() {
    println("Student's GPA: ${calculateGPA(listOf("A-", "B+", "C", "A"))}")
    println("Student's GPA: ${calculateGPA(listOf("C-", "B", "D+", "A-"))}")
	println("Student's GPA: ${calculateGPA(listOf("F", "A-", "C+", "B-"))}")
}
```

## Acknowledgements
I adapted materials from Anya Vostinar, Tanya Amert, and Jean Salac. 
