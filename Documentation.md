## An introduction to Voxel

**Here you will learn the bases of Voxel**

<br>
<br>
<br>

## Functions

Functions in Voxel are pretty easy, but just remember few things:
- `Main()` **Function** need to be in `Main()` **Class**

     .  .  .  .    _Without a `Main()` Function in the `Main()` Class, the interpreter won't work_

<br>
<br>

### Mods

Voxel Function Decorations are the same as Python but with Voxel you can use the `static` keyword in front of `function` to make it static

the static modifier can be used only in Main() class

The keyword `self` has been changed to `this`


<br>
<br>

### Cons

In voxel the braces `{ }` needs to be in a empty newline or the intepreter won't read it

This makes voxel easier to read

<br>
<br>

### Example
```voxel
function add(x: int, y:int) is int
{
    return x+y;
}
```
```voxel
class Main() 
{
    function Main(this)
    {
       prints("Hello World!");
    }
}
```


<br>
<br>
<br>


## Class

Classes in voxel are easy too, it's like Python

When running voxel the interpreter will automatically run `Main().Main()`   so make sure to have class and function `Main()` in your code even if you're not going to use them

```
class Main() 
{
   var name = "Unity"
{
```


<br>
<br>
<br>


## Pseudo Namespace

Voxel namespaces are just like classes but with different identifiers to make code more readable


C++
```cpp
custom_namespace::add << 42 << 50
```
Voxel
```voxel
custom_namespace::add-->42-->50
```

<br>
<br>

### Declaring a Namespace

As i said namespaces are like classes, so

```voxel
namespace custom_namespace 
{
   function add(x: int, y: int) is int
   {
      return x+y;
   }
}
```



<br>
<br>
<br>


## Pointers

you're probably wondering "how did he put pointers in python" well I didn't, i used an existing python library called pointers.py by ZeroIntensity.

By the way, using pointers in Voxel is just like using them in C++ but you need to add an underscore before the Macro

```voxel
var name = "Unity";                           // declare var
var name_pointer = _&name;                    // declare pointer
var retrieved_name = _*name_pointer;          // retrieve var from pointer
var ptr = malloc(retrieved_name);             // malloc the name
```


<br>
<br>


### Some cool stuff

Thanks to pointers.py you can use other C++ functionalities

```voxel
var ptr = malloc(5);       // Malloc int
strcpy(ptr, "hi");         // Copy var 
```


<br>
<br>
<br>

## Structs

Like pointers, structs in python can be used thanks to pointers.py

```voxel
struct NAME {
    age: int;
}
```


<br>
<br>
<br>

## Importing 

With voxel you can import Python libs but you can't import python files

The `import` keyword has been replaced with `#include`

```voxel
#include os
#include sys
```


<br>
<br>
<br>


## Print

Python print has been replace by prints

but C printf is avaianble

```voxel
prints("hello world!");
printf("%s\n", variable);
```


<br>
<br>
<br>

## Declaring Variables

Voxel variable declaration is different from Python.

Voxel uses `var` keyword for variables

```voxel
var name = "Unity";
var number:int = 23;
```


<br>
<br>
<br>

## Garbage Collector

Voxel can easly free your vars by using `free` and `freev`

```voxel
free(ptr);       // free pointer
freev(name);     // free variable
```

<br>
<br>
<br>

## Comments

Same as C++    [  `//` = single line  ]     [  `*/  */`  = multi line  ]


<br>
<br>
<br>

## Keywords

Python:   `self`       `True`       `False`        `None`      `elif`

 .Voxel:   `this`       `true`       `false`        `null`      `else if`

<br>
<br>
<br>

## Conditions

Pretty like python but with parentheses and braces

```voxel
if(name=="Unity")
{
   prints("yeee!");
}
else if(name=="Daze")
{
   prints("oke!");
}
else
{
   return false;
}
```