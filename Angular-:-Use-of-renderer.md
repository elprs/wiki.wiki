Now why is it a better approach? Angular is not limited to running in the browser here,
 it for example also works with service workers and these are environments where you might not have access to the DOM.
So if you try to change the DOM  by directly accessing the native element and the style of this element, you might get an error in some circumstances.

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