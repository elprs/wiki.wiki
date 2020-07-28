
name.directive.ts
```
import {Directive, Renderer2 , OnInit, ElementRef} from '@angular/core';


@Directive{{
	selector: '[appBasic]' // I gave it the [] , so now it has the attribute style, and can be recognised in any element only by its name appBasic exaclty as an attibute
}}
export class BasicDirective implements OnInit {
	
	constructor(private elementReference : ElementRef, private rendered : Renderer2 ) 
	{
		// I will not initialise it in the contstructor although is an option, but in the onInit as this is the best practise. 
	}

=====>>> ngOnInit(){
 		this.renderer.setStyle(this.elementReference.nativeElement, 'backgroundColor',  'blue'); 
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