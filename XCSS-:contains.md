The `:contains` selector filters nodes whose contents contain the string provided in the first argument. For case-insensitive searching, use `:icontains` instead. 

### Usage

```javascript
document.querySelector('a:contains("Home")');

document.querySelector('a:icontains("hOMe")');
```