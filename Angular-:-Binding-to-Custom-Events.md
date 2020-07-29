we have a component and something changes in there and we want to inform our parent component, so the component which implements the other component.

we have a parent component and a child component. and sth changes in the child. we want to inform the parent: Event binding is the solution!

Child html
```
...
button...
(click)="onMethod1()"
...
button...
(click)="onMethod2()"
...

```

child ts 

```

export class...{
...
@Output() child1Created = new EventEmitter<{type: string, name: string }>();
@Output() child2Created = new EventEmitter<{type: string, name: string }>();
}
newChild1Name = ''; 
...
onMethod1(){child1Created.emit({ name: this.newChild1Name})  ;}
onMethod2(){child2Created.emit({ name: this.newChild2Name})  ;}

```


parent html

```
<childApp (child1Created)="onMethod1_Added($event)"
		 (child2Created)="onMethod2_Added($event)">
</childApp>

```

parent ts

```
arrayOfElements = [{data1}, {data2}];

onMethod1_Added(eventData: {data_JSobject}){this.arrayOfElements.push({type: 'egSomeType', name: eventData.name })  ;}
onMethod2_Added(eventData: {data_JSobject}){this.arrayOfElements.push({type: 'egSomeType', name: eventData.name )  ;}

```
