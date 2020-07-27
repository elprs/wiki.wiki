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

Like that the selector is not selected in the html file like a 'css' selector, but as an attribute. The result is the same.  the <div app-name> </div> renders the component int he html where it is placed. 

