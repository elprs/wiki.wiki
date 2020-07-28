### ngIf

ts:

```
export class ParentComponent{
	numbers = [1,2, 3, 4, 5, 6]; /
	oddNumbers = [1, 3, 5];
	evenNumbers = [2, 4, 6];
	onlyOdd = false; 
}

```


html:

```

<div &ngIf="onlyOdd">
			<li
				*ngFor="let number of oddNumbers " </li>
				------  *ngIf="number % 2 == 0">  TIP: cannot have 2 or more structural directives in the same element ------ 
				{{number}}
</div>
 
	<div &ngIf="!onlyOdd">
			<li
				*ngFor="let number of evenNumbers " </li>
				{{number}} 
	</div>

```


### // DIrectives: build-in structural directive : ngIf - else

ts:


```
...
serverCreated = false ; 
...

onCreateSErver(){
	this.serverCreated = true;
	...
}
```

html:

```

<p *ngIf="serverCreated; else noServer"> Server Created{{serverName }}</p>
// we want to show this paragraph only if ngIf is not true: 
<ng-template #noServer >
 <p *ngIf="serverCreated"> No Server Created</p>
 </ng-template>


```

// in inspector  you see kind of the hook which Angular created to know where this should be entered.
// But the important thing is it's really added or removed to or from the DOM. 

### //  ngSwitch

html 

```
<div [ngSwitch]="value">
	<p *ngSwitchCase="5"> Value is 5 </p>
	<p *ngSwitchCase="6"> Value is 6 </p>
	<p *ngSwitchCase="7"> Value is 7 </p>
	<p *ngSwitchDefault> Value is default </p>
</div>


```
app.component.ts: 

```
export clas...
value = 5; 

```



### // // DIRECTIVES:  structural directive  : ngFor
### // WITH the INDEX functionality

changing the DOM as a for looop 



ts:

```
export class SErverComponents...
servers = ['test1', 'test2']; 

	...
		onCreateServer(){
		...
		this.servers.push(this.serverName);

```

html:
app.component.html 
```
<button...></button>
<app-server *ngFor="let server of servers;  " ></app-server> 

```

app.component.html with index use


```

 <div
 	*ngFor="let logItem of log; let i = index;"
 	[ngStyle]= "{backgroundColor: i >= 4 ? 'blue' : 'transparent' } "
 	[ngCLass]="{'white-text': logItem >= 5 } "
 	>
 	{{logItem }} 
 </div>

//servers here is the property we defined in the TypeScript file and this will now loop through all elements in this array and assign the individual element 
// to this dynamic server variable. 
// i starts from 0 ++ 
```


