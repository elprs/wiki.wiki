### //Binding to Custom properties
Here we are passing data from a component down to a component that is implementing the first. 

ts child component

```
// @Input decorator here allow this property to be exposed to its parent who implements this component in html through the selector 
export class ChildElementComponent ...
	@Input() element : { type: string, name: string };

```

HTML child

```
// using the variable **element** in here

```

HTML parent

```
// child selector called in parent html
<app-child-component
	*ngFor = "let childElement of childElements"
	[element] = "childElement">
</app-child-compoment> 
...

```