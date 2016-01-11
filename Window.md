The libxmljs-dom `Window` object represents a browser [Window](https://developer.mozilla.org/en-US/docs/Web/API/Window)

### Creating a new window

Here we initiate a new Window object. This will automatically create a new [Document](https://developer.mozilla.org/en-US/docs/Web/API/Document) in `Window.document`, but we can replace that if we want to.

```javascript
var window = new dom.Window();

window.alert("hello world");

window.alert(window.document);
```


### Get a Document's window object

To retrieve the Window object for an existing document, we use [Document.defaultView](https://developer.mozilla.org/en-US/docs/Web/API/Document/defaultView)

```javascript
var document = new dom.Document(); // create a new document

var window = document.defaultView; // get the Window object

window.alert("hello world")
```

Note: The `Document.defaultView` Window object is initialized only when it is accessed. This increases performance in cases where a Window object is not needed.

### Scripts

As soon as a Window object has a Document (or as soon as a Document creates a Window via `Document.defaultView`), the Window object will find any `<scripts>` and automatically run them (including remote scripts).

External scripts are requested and ran asynchronously, but only one script will run at a time.

### Run a script

To run a script in the context of the Window object you can use `Window.eval()`. 