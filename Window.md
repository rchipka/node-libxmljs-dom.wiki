The libxmljs-dom `Window` object represents a browser [Window](https://developer.mozilla.org/en-US/docs/Web/API/Document)

### Creating a new window

Here we initiate a new Window object. This will automatically create a new Document in `Window.document`, but we can replace that if we want to.

```javascript
var window = new dom.Window();
window.alert("hello world");
```


### Get a Document's window object

```javascript
var document = new dom.Document();
var window = document.defaultView;
window.alert("hello world")
```