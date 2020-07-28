// DATA BINDING: EVENT BINDING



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

