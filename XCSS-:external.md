The `:external` selector filters elements whose `href` or `src` attribute is an external link (same domain or relative path).

The domain for relative paths is determined by `Document.location`.

```javascript
document.querySelectorAll('a:external'); // get all external links
```