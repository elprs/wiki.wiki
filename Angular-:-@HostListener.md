

### We need to react to some events occurring on the element the directive sits on
from the user or any event

```

import {Directive, Renderer2 , OnInit, ElementRef, HostListener } from '@angular/core';


@Directive{{
	selector: '[appBasic]' // I gave it the [], so now it has the attribute style, and can be recognized in any element only by its name appBasic exactly as an attribute
}}
export class BasicDirective implements OnInit {
	constructor(private elementReference : ElementRef, private rendered : Renderer2 ) 
	{}

// takes the event name as ans argument-input. 
====>>>> 	@HostListener('mouseenter') mouseenter(eventData: Event) {
					this.renderer.setStyle(this.elementReference.nativeElement, 'backgroundColor',  'green', false, false); 
}

====>>>> @HostListener('mouseleave') mouseleave(eventData: Event) {
					this.renderer.setStyle(this.elementReference.nativeElement, 'backgroundColor',  'blue', false, false); 
}

```
