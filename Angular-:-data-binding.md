// data binding  = communication
// typeScript(business logic) <=======> template(what users sees)
// e.g.  :
* * * 1. * * //output data
* * * 1. * * //string interpolation : {{data}}
* * * 1. * * //prpperty binding :  [property] = "data"
* * * 1. * * // react to user events
* * * 1. * * //combine 2 way binding

// string interpolation VS property binding 
//but never mix them! 

//-- string intrpolation here: ... -->

`<p>{{allowNewServer}}</p>`

//... is the same as ... -->
// ...property binding here: -->

`<p [innerText] = "allowNewServer" ></p>`




//check for its title separately at the main menu 




// DATA BINDING 
Data binding: communication ts-html 

Output data: string interpolation ( {{data}} ) 
			 property binding     ( [property] = "data" ) 

React to user events: e.g. user clicks button => we trigger sth in ts code

// =====================================


// declare variables in ts class
// let't  say that serverStatus is returned through a function 


```
export class ServerComponent {
	serverID : number = 10; 
	serverStatus: string = 'offline'; 
	allowNewServer = false; 

	getServerStatus(){
	return this.serverStatus; 
	}
}

```
```

String insterpollation in html: <p> {{ 'server'}} with ID {{serverID }} is {{ getServerStatus () }} </ p> 

```
property binding

```

html: 

<button
	class="btn btn-primary"
	[disabled]="!allowNewServer"> Add server
</button> 
<p>
[innerText]= "allowNewServer"
</p>
```
// =====================================





// DATA BINDING : EVENT BINDING



```
export class ServerComponent {
	serverID : number = 10; 
	serverCreationStatus = ' No server was created '; 
	serverStatus: string = 'offline'; 
	allowNewServer = false; 

	getServerStatus(){
	return this.serverStatus; 
	}

	onCreateServer(){
		this.serverCreationStatus = 'Server was created'; 
	}
}

```

html: 

```

<button
	class="btn btn-primart"
	[disabled]="!allowNewServer"
	(click)="onCreateServer()"> 
	Add server
</button> 
<p>
{{ serverCreationStatus }}
</p>

```


// =====================================


