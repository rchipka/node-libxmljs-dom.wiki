The `:range` selector inclusively selects results with a range defined by two numeric arguments. The first argument is the starting position and the last argument is the last node position.


###Usage

```javascript
document.querySelectorAll('a:range(3, 5)'); // select the 3rd through 5th <a> element
```