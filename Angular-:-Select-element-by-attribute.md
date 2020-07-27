### select by attribute

// in app.component.html 
```
<div app-name> </div> 

```

// in name.component.ts

```
...
@Component({
selector : '[app-name]',
...
})

```

Like that angular knows that the selector is not selected in the html file like a 'css' selector, but as an attribute. The result is the same as if it would have been the element-style selector.  the <div app-name> </div> renders the component in the html where it is placed. 


### Another example is to select by class: 
// in app.component.html 
```
<div class="app-name"> </div> 

```

// in name.component.ts

```
...
@Component({
selector : '.app-name',
...
})

```


