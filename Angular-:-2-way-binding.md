
## // DATA BINDING : TWO WAY BINDING 

html: 

```
// 1 way event binding : 
<input
	type="text"
	(input)="onUpdateServerName($event)"> // use in the template when using event binding, so here, $event will simply capture and be the data emitted with that event.
// use od 2wb: 
<input
	type="text"
	[(ngModel)]="serverName">  // it will trigger on the input event and update the value of server name in our component automatically.
							   // On the other hand, since it is two-way binding, it will also update the value of the input element if we change server name somewhere 

```

ts:

```
export class ServerComponent {
	...
	serverName=''; 

	...
	onUpdateServerName(event: any){
		this.serverName = (<HTMLInputElement>event.target).value; 
	}
}

```