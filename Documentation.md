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
function add(x: int, y:int) 
{
    return x+y;
}
```
```voxel
class Main() 
{
    function Main(this) 
    {
       printf("Hello World!");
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


## Namespace


