I have decided to explain how map, filter & reduce can be used instead of implementing them in to my own code. I'm a JavaScript beginner and I'm so glad I got everything to work and 90% of it works the way I'd like it to work. To implement these methods in to my own code would've made it much hard and more confusing for me to write my code. To make sure I could just focus on writing actually working & clean code, I decided not to implement these three methods right away, and see if I wanted to add them later on. I have done my research and with help of my notes I should be able to implment them in to my code that I write in the future.

## Map()
Map() creates a new array. You could, for example, use map() after fetching your data to only send the data you're actually going to use.

### Example of Map()
```js
var numbers = [2, 6, 11];
var doubles = numbers.map(function(num) {
  return num * 2;
});

// doubles is now [4, 12, 22]
// numbers is still [2, 6, 11]
```

<br/>

## Filter()
Filter() creates a new array, containing only elements that meet the requirements of a function.

### Example of Filter()
```js
function valueFilter(value) {
  return value >= 20;
}

var filtered = [23, 7, 15, 142, 32].filter(valueFilter);
// values that met the requirements and got filtered: [23, 142, 32]
```

<br/>

## Reduce()
Reduce() executes a 'reducer function' to each element of the array. This results in a single value as the output. 

### Example of Reduce()
```js
let sum = [0, 3, 7, 8].reduce(function (accumulator, currentValue) {
  return accumulator + currentValue
}, 0)
// sum is 18
```
