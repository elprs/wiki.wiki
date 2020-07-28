//  @Input decorator here allow this property to be exposed to its parent who implements this component in html through the selector 

```
export class ChildElementComponent ...
	@Input('aliasName') element : { type: string, name: string };

```

// From the outside, I target this property with the name **aliasName**