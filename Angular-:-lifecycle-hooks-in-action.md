```
import { OnChanges, OnInit ... } ...

export class ... OnInit, OnChanges{ //implement the interfaces 
...

1 ====> constructor(){}

2 ====> ngOnChanges(arg){
...
}

3 ====> ngOnInit(){
...
}
4 ====> ngDoCheck(){
}
5 ====>
6 ====>
...

```




```
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css'],
  encapsulation: ViewEncapsulation.Emulated
})


export class AppComponent {
  title = 'angular-dataBinding';
  serverElements = [{type: 'server', name: 'TestServer', content: 'Just a test'}];




  onServerAdded(serverData: {serverName: string, serverContent: string}) {

    this.serverElements.push({
      type: 'server',
      name: serverData.serverName,
      content: serverData.serverContent
    });

  }

  onBlueprintAdded(blueprintData: {serverName: string, serverContent: string}) {

    this.serverElements.push({
      type: 'blueprint',
      name: blueprintData.serverName,
      content: blueprintData.serverContent
    });
  }

  onChangeFirst(){
    this.serverElements[0].name = 'changed';
  }

  onDestroyFirst(){
    this.serverElements.splice(0, 1 );
  }

}
```
CONSOLE
```
server-element.component.ts:20 ctor called
server-element.component.ts:28 ngOnChanges called
server-element.component.ts:29 {name: SimpleChange}
server-element.component.ts:34 ngOnInit called
server-element.component.ts:45 ngDoCheck called
server-element.component.ts:50 ngafterContent called
server-element.component.ts:54 ngAfterContentChecked called
server-element.component.ts:59 ngAfterViewInit called
server-element.component.ts:63 ngAfterViewChecked called
core.js:26545 Angular is running in development mode. Call enableProdMode() to enable production mode.
server-element.component.ts:45 ngDoCheck called
server-element.component.ts:54 ngAfterContentChecked called
server-element.component.ts:63 ngAfterViewChecked called
Grammarly.js:2 [DEFAULT]: WARN : Using DEFAULT root logger
```