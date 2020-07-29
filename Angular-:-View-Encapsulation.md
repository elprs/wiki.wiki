css

```
[_ngContent-ejo-2] {
     color: blue;
} 
```

Angular enforce this style encapsulation and it can't do that magically, so the way it does it is it simply gives the same attribute to all elements in a component.  it does this for each component with different unique attribute names, ejo-1 and ejo-0 and ejo-2 and with that, it can make sure that once it changed your style selector, it automatically adds this attribute selector to all your styles defined for a component, that these styles get only applied to elements of that component.
it emulated the shadow DOM 

### override the encapsulation 
ts

```
@Component({
encapsulation: ViewEncapsulation.emulated (the "shadow DOM " behaviour as described above)
                                .None (now css will act as css, not as angular-css, meaning that it gives style globally to the app)
                                .native ( This should give you the same result as before with emulated but only in browsers which support it)
                                


})
```

