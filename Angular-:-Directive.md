
* [Angular : attribute-Directives](https://github.com/elprs/wiki/wiki/Angular-:-Attribute-Directives)
* [Angular : Custom Directives](https://github.com/elprs/wiki/wiki/Angular-:-custom-Directives)
* [Angular : structural-Directives](https://github.com/elprs/wiki/wiki/Angular-:-Structural-directives)

Great ways to bind inside a directive: 

* [Angular : @HostBinding](https://github.com/elprs/wiki/wiki/Angular-:-@HostBinding)
* [Angular : Use of renderer](https://github.com/elprs/wiki/wiki/Angular-:-Use-of-renderer)
* [Angular : @HostListener](https://github.com/elprs/wiki/wiki/Angular-:-@HostListener)
* [Angular : Binding to Directive Properties](https://github.com/elprs/wiki/wiki/Angular-:-Binding-to-Directive-Properties)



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

