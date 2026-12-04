## FUNCTIONS
Functions, as the word suggests, are syntax that performs a specific task in the code. Now here's the interesting part,

The function acts as a wrapper that wraps around a line of code and makes execution easier. Lemme give you an example

Assuming we have this code right here

```javascript
console.log(1)
console.log(2)
Console.log(3)
//Write a second one showing 1-3

```
Now this code here is printing out 1,2,3 and lets say you are to repeat the same thing like 4 times, tasking, right?

With functions, all you need to do is wrap and invoke them. So rather than typing the whole console.log again.

You can just call the function you wrap it in and viola you're done.

#### Example
```javascript
function countdown() {
console.log(1)
console.log(2)
console.log(3)
}

countdown()
```

so now every time you need to repeat a line of code, rather than typing the whole synthax, you can just wrap it in a function

and call said function. Easy peasy.
