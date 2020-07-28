
* [Angular : attribute-Directives](https://github.com/elprs/wiki/wiki/Angular-:-Attribute-Directives)
* [Angular : Custom Directives](https://github.com/elprs/wiki/wiki/Angular-:-custom-Directives)
* [Angular : structural-Directives](https://github.com/elprs/wiki/wiki/Angular-:-Structural-directives)



# // DIRECTIVES

components: are directives with a template ( added by the use of their selector <selector-name></selector-name> )
directives have no templates. 
We typically add directives with an attributes selector 
ngIf
structural directive: <p *ngIF="serverCreated"></p>
						*ngFor

eg:

html

```
<p appTurnGreen> green bacakground on ! </p>
```

```
@Directive({
	selector:'[appTurnGreen]'
})

```
```

export class ServerComponent {
	...
	serverCreated = 'false';

	...
		onCreateServer(){
		...
		this.serverCreated = 'true'; 
	}}
}
```

==> Check the inspector to see how angular adds a hook to indicate where the if results will be entered.  
==> It is really added or removed to or from the DOM. when it is removed it is just not there. 


### // // DIRECTIVES: STYLING ELEMENTS DYNAMICALLY : ngStyle 

Attribute directives don't add or remove elements. they only change the element they were placed on. 
ngStyle build in directory : we need to give it some configuration to do something, that is why we will use property binding on this
the square brackets indicate that we want to bind to some property on this directive and this property the square brackets indicate that we want to bind to some property on this directive and this property.

we are binding to a property o f   t h e directive. [] => binding & ngStyle => directive 
 This ngStyle property expects to get a Javascript object [ngStyle] = "{}"

 examples:
 <div
 	*ngFor="let logItem of log"
 	[ngStyle]= "{backgroundColor: logItem >= 5 ? 'blue' : 'transparent' } "
 	[ngCLass]="{'white-text': logItem >= 5 } "
 	>
 	{{logItem }} 
 </div>


html: 

```
<p [ngStyle] = "{ backgroundColor: getColor() }" 
//So that's ngStyle, an attribute directive added like an attribute and in this case, also using property binding to configure it.

```

ts:

```
...
getColor(){
	return this.serverStatus === 'online' ? 'green' : 'red'; 
	//the serverStatus is  responsible for choosing the right color changes, it updates the style/ 
}
```



### // // DIRECTIVES:  add or remove CSS classes DYNAMICALLY : ngClass

ngClass allows us to dynamically add or remove CSS classes.
it is a build-in attribute directive


ts:

```
...
@Component({
	...,
	styles: [`
		.online{
			color: white;
		}
	`] 
})
...
getColor(){
	return this.serverStatus === 'online' ? 'green' : 'red'; 
	//the serverStatus is  responsible for choosing the right color changes, it updates the style/ 
}
```

html:

```
<p [ngClass] = "{online: "serverStatus === 'online'" }" ====>  the : means that otherwise this should not get attached.) 
```
