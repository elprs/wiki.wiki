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