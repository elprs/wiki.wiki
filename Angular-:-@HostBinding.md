### // DIRECTIVES:  @HostBinding 
:  great way for working with the element inside of a directive. you can bind to any property of the element you are sitting on.
```

import {Directive, Renderer2 , OnInit, ElementRef, HostBinding, HostListener } from '@angular/core';
// Now in @HostBinding, we can pass a string defining to which property of the hosting element we want to bind: 'style.backgroundColor'
// what we're telling Angular is on the element this directive sits, please access the style 
// property which pretty much any input has on other directives which access something like the value, 
// (you of course have to make sure that they are only added to inputs which have this property)
// and then there a sub-property, the backgroundColor and we set this equal to whatever backgroundColorPropertyThatICreate is set to here
@HostBinding('style.backgroundColor') backgroundColorPropertyThatICreate :string = 'transparent'; 

@Directive{{
	selector: '[appBasic]' // I gave it the [], so now it has the attribute style, and can be recognized in any element only by its name appBasic exactly as an attribute
}}
export class BasicDirective implements OnInit {

	constructor(private elementReference : ElementRef, private rendered : Renderer2 ) 
	{}

// takes the event name as ans argument-input. 
====>>>> @HostListener('mouseenter') mouseleave(eventData: Event) {
					// this.renderer.setStyle(this.elementReference.nativeElement, 'backgroundColor',  'blue', false, false); 
					this.backgroundColorPropertyThatICreate = 'blue';
}

```