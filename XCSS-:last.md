The `:last` selector is a shortcut for the CSS selector `:last-of-type`, which is a shortcut for the XPath filter `[last()]`.

If given a numeric argument, the selector will filter the last _n_  results.


### Usage

```javascript
document.querySelector('a:last'); // get the last <a>

document.querySelectorAll('a:last(3)'); // get the last 3 <a> elements

document.querySelector('a:last-of-type'); // same result

document.querySelector('a:last-of-type'); // same result

document.querySelector('a[last()]'); // same result
```