The `:internal` selector filters elements whose `href` or `src` attribute is an internal link (same domain or relative path).

The domain for relative paths is determined by `Document.location`.

```javascript
document.querySelectorAll('a:internal'); // get all internal links
```