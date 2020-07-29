
Now there is also another way of getting access to local references or to any element actually directly Now there is also another way of getting access to local references or to any element actually directly
sometimes you want to get access before we call the method and there is a nice old decorator we sometimes you want to get access before we call the method and there is a nice old decorator.


html

```

<input 
	type="text"
	#serverNAmeInput>    // this will hold a reference to the element. not to the value. to the whole HTML element with all its properties.
						// We can see this if we pass this now as an argument once we click add server, onAddServer.

<button
	class="btn btn-primary"
	(click)="onAddServer(serverNAmeInput)"> // So this is the element we send here, that is what the local reference gives us, the element with all its properties.
	Add Server
	serverNAmeInput.value // you could also output serverNameInput value here or you can pass it on, like we do to use it in the TypeScript below
</button>


```

ts

```
...
@ViewChild('serverNAmeInput', {static: true}) serverContentInput : ElementRef;   // I added a property
// here we give access to the element through the local reference, but we could also if we want to select a component you could simply pass to component type: nameComponent (not like a string)
...

onAddServer(nameInput: HTMLInputElement){
	serverContent: this.serverContentInput.nativeElement.value; // And with this we get direct access to elements in our Dom in our template through at view child.
	...


```