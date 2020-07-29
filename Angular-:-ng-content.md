// Projecting Content into Components with 

Everything you place between the opening and closing tag of your own component is lost by default, is
simply removed from the DOM, Angular will not take care about it
But
There is a special directive and it is a directive, even though it looks like a component but
it doesn't have its own template,
a special directive you can add in the server-element components template here, in the place where I
want to render the content, I can add ng-content, opening and closing again.
It still is a directive, just using this element like selector and this serves as a hook you can place
in your component to mark the place for Angular where it should add any content it finds between the
opening and closing tag here,


ts : 

```

<div>  
	<ng-content></ng-content> // here i want to render the content it finds between the opening and closing tag
</div>

```
html

```
<app-componentName> 
	<p> some content </p>
</app-componentName>

```

Now we add this via the ng-content hook, we add it between the opening and closing tags and therefore
it will be projected into your component. A nice feature, especially if you think about building re-usable widgets, like a tab widget where each
tab will have a content which probably comes from some other source and which you don't want to pass
through property binding which always would be an alternative
