 ### what are pipes? Pipes are a feature built into Angular 2 which basically allows you to transform output in your template.


```
{{ name | uppercase }}
{{ myDate | date:'fullDate' }} //parametarizing the pipes 

```

### Chain pipes
// additional parameters:  you could pass it by adding another ':' colon and then the second parameter.



### Custom pipe

 3 steps: 

a)add this pipe decorator,
b) make sure you have the transform method possibly enforced by adding the PipeTransform interface.
c) by adding your pipe to the declarations array in your app module





shorten.pipe.ts:

```
@Pipe({
	name: 'shorten'  // This is the name of the pipe
})

import { PipeTransform } from "@angular/core"; 

export class ShortenPipe implements PipeTransform { // A good practice to implement the PipeTransform interface
	transform(value: any) {
	if(value.lenth > 10){
		return value.substr(0, 10) + ' ...'; 
	}
	else{
		return value.substr(0, 10); 
	}
	}
}

```
app.module.ts


```
import { ShortenPipe } from './shorten.pipe';
...

declarations: [
ShortenPipe,
...]
```

app.component.html:

```
{{server.propertyExample | shorten }}

```



### Parametrizing the pipe

shorten.pipe.ts:

```


@Pipe({
	name: 'shorten'  // This is the name of the pipe
})

import { PipeTransform } from "@angular/core"; 

export class ShortenPipe implements PipeTransform { // A good practice to implement the PipeTransform interface
	transform(value: any, limit: number) {
	if(value.lenth > limit){
		return value.substr(0, 10) + ' ...'; 
	}
	else{
		return value.substr(0, 10); 
	}
	}
}
```

app.component.html:

```
{{server.propertyExample | shorten: 10 }} //and of course I could chain more arguments if needed with more ':' 

```


