Back to [[Home|Home]]
***
### Thematic content - numeral systems, condition statements and multiple choice operators.

_[[(bg) version|Седмица2 Тема]]_
***
###  Numeral Systems
* Numeral systems are ways of representing numbers from a finite set of graphic digits - numbers. The symbols that you can represent to the numbers in a numeral system can be interpreted as its alphabet. In addition, every numeral system has a basis. The base is a number equal to the number of different digits. The digits are used by the system to record the numbers in it.

_For example, the Arabic numeral system is decimal because it has 10 digits_

![image](https://raw.githubusercontent.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/bgteam/Useful%20things/images/Week2/arabicCountingSystem.jpg)
***

###  Types of numeral systems
 - _Positional numeral systems_ - the location of the digits matters for the value of a number. This means that the value of the digit in the number is undefined and depends on the position of the digit in a number. _`For example: in the number 351, the number 1 has the value one and in the number 1024 it has the value a thousand.`_

**Example: conversion from decimal to binary numeral system**

```
static void Main(string[] args)
 {
    int value = 35;
    string binary = Convert.ToString(value, 2);
    Console.WriteLine("Binary of the number : " + binary);
 }
```
_Result: `Binary of the number: 100011`_

 - _Non-positional numeral systems_ - the value of each digit is constant.It does not depend on its place in the number. _`An example of such numeral systems is Roman, Greek and others.`_

 ![image](https://raw.githubusercontent.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/bgteam/Useful%20things/images/Week2/roman.png)
***
### Basic Condition Statements
  * If we want to execute some expression but only if some condition is met, then we need to use conditional statements. To create such a statement we need to use `if` and `else` keywords.
***
 **Example: `if-else` construction**

_Create a program that compares two numbers._

``` 
static void Main(string[] args)
{
    int first = 3;
    int second = 5;
    
    if (first > second)
    {
        Console.WriteLine("{0} is bigger than {1}", first, second);
    }
    else
    {
        Console.WriteLine("{0} is bigger than {1}", second, first);
    }
}
```
### Result: `5 is bigger than 3`

***

 **Example: `if-else-if-else` construction.**

 _Create a program that shows what part of the week it is._

```
static void Main(string[] args)
{
    string day = "Monday";
    string begining = "Monday";
    string end = "Sunday";

    if (day == end)
    {
      Console.WriteLine("It is the last day of the week.");
    }
    else if (day == begining)
    {
      Console.WriteLine("It is the first day of the week.");
    }
    else
    {
      Console.WriteLine("It's midweek.");
    }
}
```
### Result: `It is the first day of the week.`
***
**Example: Nested `if` construction.**
```
static void Main(string[] args)
 {
   int firstNum = 5;
   int secondNum =3;

   if (firstNum == secondNum)
   {
     Console.WriteLine("These two numbers are equal.");
   }
   else
   {
     if (firstNum > secondNum)
      {
        Console.WriteLine("The first number is greater.");
      }
      else
      {
        Console.WriteLine("The second number is greater.");
      }
    }
  }
```
### Result: `The first number is greater.`
***
###  Switch-Case Statements
* When we need more than one or two conditions to execute some expression, using multiple branching could be an advantage. To use multiple branching in `C#`, we need to use `switch` and `case` keywords.
* The `break` operator is required!
***
**Example: `switch-case` construction.**

_Write a program that shows what kind of person you are, compared to the season you were born._
```
class Program
{
   static void Main(string[] args)
   {
     Console.WriteLine("Enter what season you were born.");
     string favSeason = Console.ReadLine();

     switch(favSeason)
     {
       case "spring": Console.WriteLine("You are a very positive person. "); break;
       case "summer": Console.WriteLine("You are a very temperamental person."); break;
       case "autumn": Console.WriteLine("You are a generous person."); break;
       case "winter": Console.WriteLine("You are unpredictable and difficult person."); break;
       default: Console.WriteLine("I don't know which is that season."); break;
    }
  }
}
```
  ![image](https://raw.githubusercontent.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/bgteam/Useful%20things/images/Week2/lastExampleWeek2.png)

***
_[[In class exercises!|https://github.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/wiki/Week2-In-Class-Exercises]]_

_[[Homework!|https://github.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/wiki/Week2-Homework]] - deadline: 14-October-19 23:59 hour._
***
_[[Past Homework from 2018 year|https://github.com/BaiGanio/pu-intro-with-csharp/wiki/Homeworks2017#homework-2]]_

