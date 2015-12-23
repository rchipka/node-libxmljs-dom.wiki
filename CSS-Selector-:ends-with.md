The `:ends-with` selector filters nodes whose contents end with the string provided in the first argument. For case-insensitive searching, use `:iends-with` instead. 

### Usage

```javascript
document.querySelector('div:ends-with("The")');

document.querySelector('div:iends-with("the")');
```