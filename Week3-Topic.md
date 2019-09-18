Back to [[Home|Home]]

## Cycle of type  „arithmetic progression“ with aforetime known number of repetitions

In this article we will learn how to use loops  in C#, what type of loops exist and when to use them. We will use some examples take a closer look at the usage of each loop in C #.

**Content:**
* What is "loop" ?
* Types of loops
  - Loops with preconditions 
  - Loops with postconditions 
  - Construction for loop For
  - Construction for loop Foreach
  - Nested loops
  - Break operator
  - Continue operator

***

 # What is "loop" ?

Programming often requires multiple executions of sequence of operations. Loop is the basic construction in
programming that **allows multiple execution of a given**
**source code snippet**. Depending on the type of cycle, the program code in it
is repeated **fixed number of times, or until the condition returns true.**

***

# Types of loops

## Loops with preconditions  - While Loop
The While loop is loop with **precondition**. The condition
is an arbitrary expression that **determines how long the body of the loop will run** and returns a boolean result - true or false .The loop body is the program code executed at each iteration of the loop, ie. every time the input condition is true. This means that **we first check the condition and then**
**if the condition is true, we execute the expression in the body**. The body of
while loop may not be executed at all if the condition is violated at the outset
of the loop. One while loop looks like this:

```
Console.WriteLine("Enter your name,please !");
string name = Console.ReadLine();
Console.WriteLine("Confirm your name,please !");
string checkName = Console.ReadLine();

while (name != checkName) // loop condition 
{
    Console.WriteLine("Maybe you don't know your name, hahahha"); //loop body
    checkName = Console.ReadLine();
}
Console.WriteLine("Hallo , " + checkName);
```

**Example 1:**

_Condition : Find the sum of numbers between 1 and 10:_

```
static void Main(string[] args)
{
    int sum,x; // declaration of variable;
    x = 1; // initialization of variable(value assignment);
    sum = 0;

    while (x <= 10) // loop condition;
    {
        sum = sum + x; // body of loop;
        x++; // incrementing(updating) the variable with 1 ;
    }
    Console.WriteLine("The sum of the numbers bewtween 1 and 10 is " + sum); //print sum
}


```

***

## Loops with postconditions - Do-While Loop

Do-while loop is similar to while loop, except from that boolean condition check is performed after the executing of operations in loop. A do-while loop looks like this:

```
int x;
   do
   {
      Console.WriteLine("Enter a positive number, please!"); // code for executing or loop body
      x = int.Parse(Console.ReadLine());
      if (x <= 0) Console.WriteLine("Wrong number");
    } while (x >= 0); // loop condition
```


Initially, the body of the loop is executed. Then its condition is checked. If it is true, the body of the loop is repeated, otherwise the loop ends. **The body of the loop is repeated at least once.** If the condition of the loop is constantly true, the loop will never end. **The do-while loop is used when we want to ensure that the sequence of operations in it will be performed repeatedly and necessarily at least once at the beginning of the loop .**

***

## Construction for loop For

For-loops are a bit more complex than while and do-while
loops, but on the other hand, they can solve more complex tasks with less code.

They contain **initialization block, loop condition, loop body, and command for updating the leading variables.** Here's what the code for a for-loop looks like:


```
for (initialization; loop condition; updating)
{
   loop body;
}
``` 

We can look at this example : 

```
for (int i = 0; i < 10; i++)
{
    Console.WriteLine("the number is : " + i); // loop body
}
```

We use initialization at the beginning of the loop to give a value to the variable. The condition is used to determine when the loop is completed. Updating is the part where we increment or decrement our variable, initialized in the initialization part. The body is made up of all the expressions we have to fulfill as long as the condition is true.

It is important to know that the execution order is: **Initialization, condition, loop body, updating.**

**Initialization** 


```
for (int num = 0; ...; ...)
{
   // The variable num is visible here and can be used
}
// Here num cannot be used 
```

It is executed only once, just before entering the loop.The initialization block is used to declare a counter variable and set its initial value. This variable is "visible" and can only be used within the loop.

**Condition**

```
for (int num = 0; num < 10; ...)
{
   loop body
}
```

The loop condition is executed once, before each iteration of the loop, just like the while loops. When the result is true, the loop body is executed - when it is false is skipped and completed.

**Updating the variable**

```
for (int num = 0; num < 10; num++)
{
   loop body;
}
```

This code is executed after each iteration after the execution of the loop body has completed. It is most often used to update the counter value.

**Example 2:**

_In the following example, we will write a program that calculates the number n of degree m, using the for-loop:_

```

static void Main(string[] args)
{
   Console.Write("n = ");
   int n = int.Parse(Console.ReadLine());
   Console.Write("m = ");
   int m = int.Parse(Console.ReadLine());
   decimal result = 1;
   for (int i = 0; i < m; i++) //initialization; condition; updating the variable
   {
      result *= n;  // loop body
   }
   Console.WriteLine("n^m = " + result);
}

```

Firstly, we initialize the result (result = 1). We start the loop by setting an initial value for the variable-counter (int i = 0). We determine the condition for the execution of the loop i < m). This way the loop will be executed  from 0 to m-1 or exactly m times. Each time the code runs, we multiply the result by n and so n will be raised to the next degree(1, 2,… m) at each iteration. Finally, we print the result to see if the program is working properly. This is how the program output looks like about n = 2 and m = 10:

`n = 2,
m = 10,
n^m = 1024`

**Example 3:**

_Condition: Create an application that prints all whole numbers from n to 1:_

```
static void Main(string[] args)
{
   {
       Console.WriteLine("Enter number n that is greater than 1: ");
       int n = Convert.ToInt32(Console.ReadLine());

       for (int i = n; i >= 1; i--) // we start the initialization from n and continue in descending order
       {
          Console.WriteLine(i);
       }
       Console.ReadKey();
   }
}

```

**We need to use for loop when we know how many repetitions we will have or more accurately if we repeat all the elements inside a collection or have an end point for iterations.**

***

## Construction for loop Foreach

This construction serves to crawl **all** elements of an array, list, or other collection of elements. We will talk about the arrays in more detail later so that for the moment we can imagine an array as a ordered sequence of numbers or other elements. Here is what a foreach loop looks like:

```
foreach (variable in collection)
{
   statements;
}
```

As you can see, it is much simpler than the standard for loop, except that for loop executes an expression or block of expression **until the given condition becomes false**. However, the Foreach loop executes an expression or block of expression **for each element** presented in the array and it is not necessary to specify a minimum or maximum limit. Also in for loops, we iterate the array both in ascending and descending order, for example from index 0 to 9 and from index 9 to 0. But in the foreach loop, we iterate the array only in ascending order.

**Example 4:**

_Here is an example that shows how we can use Foreach loop:_

```
static void Main(string[] args)
{
   Console.WriteLine("Print array:");
   //we set the variable of type string, which is actually an array of type chars 
   string name = "Veselina";

   // foreach loop will be executed 
   // until reaching the last element in the array
   foreach (char items in name)
   {
      Console.WriteLine(items);
   }
}

```

In the example we set a variable of type string, which consists of an array of elements of type char, then they are crawled with a foreach loop and printed on the console.

***

## Nested loops

The nested loops are **a construction of several loops arranged in one another**. The innermost loop is performed most times and the outermost loop is performed at least. Let's look at two nested loops:

```
for (initialization; condition; updating)
{
   for (initialization; condition; updating)
   {
       loop body;
   }
}
```

After initialization of the first for loop, its body containing the second (nested) cycle will start executing. Its variable will be initialized, its condition will be checked and the code in its body will be executed, whereafter its variable will be updated and its execution will continue until the condition returns false. The second iteration of the first for loop will then continue, its variable will be updated and the entire second loop will be performed again. **The inner loop will begin its execution from its starting point as many times as the body of the outer loop is performed.**

**Example 5:**

_Condition:By given integer n we have to print on the console a triangle with n rows that looks like this:_


1

1 2

1 2 3

. . .

1 2 3 . . . n


```
static void Main(string[] args)
{
   int n = int.Parse(Console.ReadLine());
   for (int row = 1; row <= n; row++) //outer loop, crawling the rows
   {
       for (int col = 1; col <= row; col++) // inner(nested) loop, crawling the columns
       {
           Console.Write(col + " ");
       }
       Console.WriteLine();
   }
}

```

We solve the problem with two for-loops. The outer loop will crawl the rows and the inner loop will crawl the columns. When we are on the first line, we have to print "1" (1 element, 1 iteration of the inner loop). On the second line we have to print "1 2" (2 elements, 2 iterations of the inner loop). **In other words, we go through each row of the triangle by the outer loop and print with the nested loop as many numbers as the columns in each row must be.** We see that there is a dependency between the row we are at and the number of items we will print. This tells us how to organize the construction of the inner cycle:
- initialize its leading variable with 1: col = 1;
- the repetition condition depends on the order in which we are: col <= row;
- on each iteration of the inner loop, we increment the leading variable by one.

**Practically, we have to do one for loop (outer) from 1 to n (for rows) and in it another for-loop(inner) for the numbers in the current row, which will rotate from 1 to the number of the current row. The outer loop must go through the rows and the inner loop should go through the columns in the current row.**

***

## Break operator

The break statement **is used to exit a loop prematurely before it completes its natural way.** When a break operator appears, **the loop is terminated and program execution continues from the next row immediately after the loop body.** Terminating a loop with the break statement can only become **from its body** when executed in the next iteration of the loop. When break operator is executed, **the code after it in the loop body is skipped and not executed.**

**Example 6:**

```
static void Main(string[] args)
{
   for (int i = 0; i <= 10; i++)
   {
       if (i == 8) 
       {
          break; // check if the variable i = 8 , we terminate the loop with break and we get out of it
       }
       Console.WriteLine("value is: " + i);
    }
    Console.ReadLine();
}

```

_Изразът Break прекъсва цикъла в текущата точка или можем да кажем, че прекратява условието на цикъл._
На примера можете да видите, как се показват числата от 0 до 7 , докато не стигнем условието на if-конструкцията при i = 8,  когато състоянието на декларацията за прекъсване принуждава да се прекрати цикъла,
така че числата 8, 9 и 10 няма да се покажат.

_The Break statement interrupts the loop at the current point, or we can say that it terminates the loop condition._ For example, you can see how numbers from 0 to 7 are displayed until we reach the if-construction condition at i = 8 when the state of declaration for interrupting forces the loop to end so that numbers 8, 9 and 10 will not show.

***

## Continue operator

Continue operator stops the current iteration of the innermost loop without leaving it, ie skips the current iteration and goes to the next.

**Example 7:**

```
static void Main(string[] args)
{
   for (int i = 0; i <= 10; i++)
   {
      if (i == 5)
      {
         continue; // here when checking if i = 5, we skip printing it and continue to the next iteration
      }
      Console.WriteLine("value is: " + i);
   }
   Console.ReadLine();
}

```

You can now see the output. The condition continues to flow depending on the operator's work. **Here we just skip the iteration that satisfies the part with the if construct, continuing the loop of the next iteration.**

***

* [[In class exercises!|https://github.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/wiki/%D0%A1%D0%B5%D0%B4%D0%BC%D0%B8%D1%86%D0%B03-%D0%A3%D0%BF%D1%80%D0%B0%D0%B6%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F ]]
* [[Homework!|https://github.com/BaiGanio/PU-Intro-To-Programing-With-CSharp/wiki/%D0%A1%D0%B5%D0%B4%D0%BC%D0%B8%D1%86%D0%B03-%D0%94%D0%BE%D0%BC%D0%B0%D1%88%D0%BD%D0%B0-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0]] - deadline: 22-October-19 23:59 hour. Неактивен!!!
***
[Past Homework from 2018 year](https://github.com/BaiGanio/pu-intro-with-csharp/wiki/Homeworks2017#homework-3)
***

