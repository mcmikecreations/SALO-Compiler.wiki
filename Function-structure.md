# Function structure
Function in Salo language is a basic building block of any program. They can have different responsibilities, do different things by performing a set of specific tasks.
## Function header
Any function should start with an access modifier. There are two access modifiers in Salo language: **shared** and **private**. Shared functions may be called from any point in the project after a declaration of such function. Functions cannot be forward-declared. Private functions can be called only from inside the same file, so they are good to delegate some responsibilities or common tasks to.

After that comes the word **function**, which specifies the function start, followed by a function **name** in one word. To find out about accepted names, refer to **"Accepted function and variable names"** page, that can be accessed from **"Home"**.
So far you should have something like:

    shared function func1

## Parameters
Now we need to specify input parameters, that will be given to this function, a return type and a set of tasks to perform.
To specify input parameters, add a keyword **takes** to the function declaration. The compiler knows, where a block of data ends, if you put **ends** keyword there. Now we need to specify input parameters, that will be used by our function. To find out about data types, refer to the **"Data Types"** page, that can be accessed from **"Home"**. To mark the fact, that you don't want any parameters for a function, you can use **"void"** as parameter type and nothing as parameter name.

A parameter declaration is done in the form of a **data type**, followed by a **parameter name** and then by a **";"**. 
> As of 1 April 2019 the separator symbol is still "₴" instead of ";".

So far, you should have something like:

    shared function func1
    takes
    int8 par1;
    lpcstr par2;
    ends

## Return type
Defining a return type is similar to defining input parameters. It is done by adding together **gives** keyword, followed by a **return type** and a **semicolon**, then by **ends**.
So far, you should have something like:

    shared function func1
    takes
    int8 par1;
    lpcstr par2;
    ends
    gives
    int32;
    ends

## Function body
The body of a function consists of a set of different statements, separated by a semicolon. Its declaration starts with a **does** keyword. After a set of statements, to mark the end of a function body, you should use an **ends** keyword.
So far, you should have something like:

    shared function func1
    takes
    int8 par1;
    lpcstr par2;
    ends
    gives
    int32;
    ends
    does
    //...
    ends

## Function footer
To mark the end of a function, a function footer is used. It is made of an **ends** keyword, followed by the **function name**. The function name in the header and footer should exactly match, otherwise the project won't compile correctly.
So far, you should have something like:

    shared function func1
    takes
    int8 par1;
    lpcstr par2;
    ends
    gives
    int32;
    ends
    does
    //...
    ends
    ends func1

## Main function
Each project should have a main function. It is declared by using lowercase "main" as the function name. The parameter list should be empty (the only entry should be `void;`), the return type should be "int32".

## Program example
Here's the basic example, covering all of the above. It uses the **return** keyword to indicate, what value the function should return on completion. The code is presented in a bit more clamped formatting to preserve space. As you can see, line breaks are not necessary for function declarations.

    private function func1
    takes int32 par1; ends
    gives int32; ends
    does return par1; ends
    ends func1

    shared function main
    takes void; ends
    gives int32; ends
    does return func1(0); ends
    ends main

This program starts by calling **func1**, passing **0** as **par1**. **Func1** then returns execution back to **main** with a return value of **par1**, or **0** to be exact. Then **main** exits by returning execution back to **system** with return value of **0**.