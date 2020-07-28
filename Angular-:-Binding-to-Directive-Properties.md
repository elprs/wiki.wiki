// Binding to Directive Properties

```
import {Directive, Renderer2 , OnInit, ElementRef, HostBinding, HostListener, Input } from '@angular/core';


@Directive{{
	selector: '[appBasic]' 
}}
export class BasicDirective implements OnInit {
====>>>> 
@Input() defaultColor: string = 'transparent;'
@Input() basicColor: string = 'blue;'
@HostBinding('style.backgroundColor') backgroundColorPropertyThatICreate :string = this.defaultColor; 

	constructor(private elementReference : ElementRef, private rendered : Renderer2 ) 
	{}

// takes the event name as ans argument-input. 
====>>>> @HostListener('mouseenter') mouseleave(eventData: Event) {
					// this.renderer.setStyle(this.elementReference.nativeElement, 'backgroundColor',  'blue', false, false); 
					this.backgroundColorPropertyThatICreate = this.basicColor;
}




```

html: 

```
<p appBasic [defaultColor]="'yellow'" [basicColor]="'red'"> Style with me </p>
```


