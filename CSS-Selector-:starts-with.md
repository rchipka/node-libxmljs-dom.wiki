The `:starts-with` selector filters nodes whose contents start with the string provided in the first argument. For case-insensitive searching, use `:istarts-with` instead. 

### Usage

```javascript
document.querySelector('div:starts-with("The")');

document.querySelector('div:istarts-with("the")');
```