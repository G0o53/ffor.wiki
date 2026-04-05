# How to use

```ffor``` is a lightning fast primitive counter, utilizing a bring-your-own-loop (BYOL) philosophy, and since it's just a counter 
<br>
It can be called in many different types of loops.

The main function structure of all the ffor functions (```ffor8```, ```ffor16```, ```ffor32```, ```ffor64```, ```ffor128```) is basically the same, its just:
- if the total wanted (cnt) is more than the current (c) then
- add 1 to c (current) and return c (current)

If the above condition is false, it instead returns -1 (the end of loop indicator)
<br>
An example of use with ffor8:

```rust
fn main() {
    let mut i: i8 = 0;
    loop {
        let result = ffor::ffor8(10, i);
        
        if result > -1 {
            i = result;
            println!("{i}")
        } else if result == -1 {
            break;
        } else {
            i += 1;
            println!("{i}")
        }
    }
}
```
## What that does
First, the loop keeps looping as we want it to (remember, it's ***BYOL***)
<br>
It also then sets ```result``` to the ```ffor``` function we want (in this case, ```ffor8```), with the parameters we want (loops 10 times, and the current number is i, which is set to 0 at the start)
<br>
Then it checks if ```result``` is **larger** than -1 (the exit value), if that is true, it changes ```i``` to result, prints the number and keeps going.
<br>
<br>
The next thing it does, is check if the result is equal to the exit value, if this is true, it exits the loop via break
<br>
<br>
then the ```else``` statement is just for demonstrational purposes, you can really just increment ```i``` manually, or set it to ```result```
<br>
<br>
this should now output:
```
1
2
3
4
5
6
7
8
9
10
```