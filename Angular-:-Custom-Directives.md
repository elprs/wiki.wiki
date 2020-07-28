// MAKING CUSTOM DIRECTIVES

name.directive.ts
```
import {Directive} from '@angular/core';


@Directive{{
	selector: '[appBasic]' // I gave it the [] , so now it has the attribute style, and can be recognised in any element only by its name appBasic exaclty as an attibute
}}
export class BasicDirective implements OnInit {
	
	constructor(private elementReference : ElementRef ) // list a couple of arguments we want to get whenever an instance of this class here is created. 
				  // Well this thing we need in this case simply is a reference to the element the directive was placed on
	{
		// I will not include it in the contstructor although is an optionm, but in the onInit. 
	}

	ngOnInit(){
		this.elementRef.nativeElement.style.backgroundColor = 'green';    <==not a good practice. Use a 'renderer' 
	}

```

	we need to let angular know we have a new directive: 
	app.module.ts: 

```
	import {BasicDirective} ... 
	...
	declarations: [
		BasicDirective
		...
	]

```

	html: 

```
	...
	<p appBasic> Styling with basic directive </p> 
```