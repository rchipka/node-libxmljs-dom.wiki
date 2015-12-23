The `:first` selector is a shortcut for the CSS selector `:first-of-type`, which is a shortcut for the XPath filter `[1]`.

If given a numeric argument, the selector will filter the first _n_  results

### Usage

```javascript
document.querySelector('a:first'); // get the first <a>

document.querySelectorAll('a:first(3)'); // get the first 3 <a> elements

document.querySelector('a:first-of-type'); // same result

document.querySelector('a[0]'); // same result
```