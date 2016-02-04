The `:before` selector filters nodes that appear in the document before another node. The first argument is a selector representing a node that appears **after**.

### Usage
```javascript
document.querySelectorAll('.heading:before(.content)')
```