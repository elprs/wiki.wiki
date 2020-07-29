// 
instead for 2 way binding 


local references : 
you can use them everywhere in your template but important, only there, not inside your TypeScript code, only in the template.

 local reference in templates === is Template Reference Variable. The template reference variable is referred to as a DOM element within a template i.e. same as a local reference.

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
onAddServer(nameInput){
	console.log(nameInput.value); // you'll see we now print the value because we access the value of this input element to which we got access through the local reference.
	...
}

or we could do it such: 

...
onAddServer(nameInput: HTMLInputElement){
	serverName: nameInput.value; 
	...
}


```