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