```html
<span class="icon" :class="classMap[seller.supports[0].type]"></span>
```

```javascript
created () {
  this.classMap = ['decrease', 'discount', 'guarantee', 'invoice', 'special'];
}
```