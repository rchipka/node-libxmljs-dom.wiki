The `:first` selector is a shortcut for the CSS selector `:first-of-type`, which is a shortcut for the XPath filter `[1]`.


### Usage

```javascript
document.querySelector('a:first'); // get the first <a>

document.querySelector('a:first-of-type'); // same result

document.querySelector('a[0]'); // same result
```