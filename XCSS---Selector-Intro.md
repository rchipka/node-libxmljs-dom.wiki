### CSS
Because libxmljs uses XPath for searching documents, libxmljs-dom internally converts CSS selectors to XPath.

```javascript
document.querySelector('body > a[href]:first-of-type');
// internally converted to .//body/a[@href][0]
```

### XPath

This means that libxmljs-dom supports XPath selectors for any function that expects a CSS selector.

```javascript
document.querySelector('.//body/a[@href][0]'); // same result
```

### Hybrid

Due to the relaxed nature of the CSS to XPath converter, libxmljs-dom also supports CSS/XPath hybrids in a single selector.

```javascript
document.querySelector('#pageContent > .description[count(following-sibling::footer) > 0]');
```

## Additional features

* Supports all CSS 3.0 and XPath 1.0 selectors, pseudo classes, and functions
* Provides many additional CSS shortcuts and functions
* Allows for unlimited chaining of CSS pseudo classes (`:nth-of-type`, `:has`, etc.) in any order