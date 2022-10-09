## An introduction to Voxel

**Here you will learn the bases of Voxel**

<br>
<br>
<br>

## Functions

Functions in Voxel are pretty easy, but just remember few things:
- `Main()` **Function** need to be in `Main()` **Class**

     .  .  .  .    _Without a `Main()` Class and a `Main()` Function in the `Main()` Class the interpreter won't work_

### Mods

Voxel Function Decorations are the same as Python but with Voxel you can use the `static` keyword in front of `function` to make it static

The keyword `self` has been changed in `this`


### Example
```voxel
function add(x: int, y:int) {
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

