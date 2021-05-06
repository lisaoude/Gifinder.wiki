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
