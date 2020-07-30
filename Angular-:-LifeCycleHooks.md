
* [Angular : lifecycle hooks in action](https://github.com/elprs/wiki/wiki/Angular-:-lifecycle-hooks-in-action)

###  ngOnChanges : CAlled after a bound input property changes. 
The first phase, the first hook we can hook into is ngOnChanges and this may actually be executed
multiple times, it's executed right at the start when a new component is created but thereafter, it's
also always called whenever one of our bound input properties changes
and with that, I mean properties decorated with @input,
so whenever these properties received new values.

### ngOnInit : this method gets executed once the component has been initialized.
it has not been added to the DOM yet so to say, it has not been displayed yet but Angular finished the basic
initialization, our properties can now be accessed and initialized for example,
our properties can now be accessed and initialized for example.
ngOnInit will run after the constructor. 

### ngDoCheck : called duringg every change detection run 
is a great method to use if you want to do something on every change detection cycle,
this method will be executed a lot because this will run whenever change detection runs.
Now change detection simply is the system by which Angular determines whether something changed on the
template of a component or inside of a component.
\So whether some property value changed from 1 to 2 for example. of course Angular needs to re-render that part of the template and ngDoCheck is a hook 
on every check Angular makes. works pretty great and doesn't cost a lot of performance. 

### ngAfterContentInit : this is called whenever the content which is projected via ng-content has been initialized.
So not the view of the component itself but instead you could say the view of the parent component,
especially the part which will get added to our component through ng-content. 

### ngAfterContentCheck : whenever change detection checked this content we're projecting into our component.


### ngAfterViewInit : is then reached once the view of our own component has been finished initializing,
so once our view has been rendered you could say.

### ngAfterViewChecked :  well that is called whenever our view has been checked
so once we are sure that either all changes which had to be done were displayed in the view or no changes were detected by Angular.

### ngOnDestroy : is called right before the object itself will be destroyed by Angular.
to do some clean up work 
if you destroy a component, for example if you placed ngIf on it and this gets then set to false and therefore it removes it from the DOM, ngOnDestroy is called