// data binding  = communication

* [Angular : Binding to Custom properties](https://github.com/elprs/wiki/wiki/Angular-:-Binding-to-Custom-properties)
* [Angular : 2 way binding](https://github.com/elprs/wiki/wiki/Angular-:-2-way-binding)
* [Angular : string interpolation](https://github.com/elprs/wiki/wiki/Angular-:-string-interpolation)
* [Angular : property binding](https://github.com/elprs/wiki/wiki/Angular-:-property-binding)
* [Angular : Binding to Custom Events](https://github.com/elprs/wiki/wiki/Angular-:-Binding-to-Custom-Events)
* [Angular : Using local reference in templates](https://github.com/elprs/wiki/wiki/Angular-:-Using-local-reference-in-templates)
* [Angular : @ViewChild](https://github.com/elprs/wiki/wiki/Angular-:-@ViewChild)
* [Angular : @ViewContent](https://github.com/elprs/wiki/wiki/Angular-:-@ViewContent)
* [Angular : ng-content](https://github.com/elprs/wiki/wiki/Angular-:-ng-content)

ng-content
// typeScript(business logic) <=======> template(what users sees)
// e.g.  :
output data
string interpolation : {{data}}
prpperty binding :  [property] = "data"
react to user events
combine 2 way binding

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



### // DATA BINDING : all 4 forms working together

html: 
```
<input
	type="text"
	[(ngModel)]="serverName"> 
<button
	[disabled]="!allowNewServer";
	(click)="onCreateServer()"> Add server </button>
	<p> {{ serverCreationStatus }} </p> 

```


