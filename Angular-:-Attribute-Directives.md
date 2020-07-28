css : 

```
.odd{
	coor: red;
}

```


html:

```

			<li
				*ngFor="let number of oddNumbers " 
				[ngClass]="{odd: number % 2 !== 0}" 
				[ngStyle]="{backgroundColor: number % 2 !== 0 ? 'yellow' : 'transparent' }"

				{{number}}

			</li>
				
</div>


```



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
