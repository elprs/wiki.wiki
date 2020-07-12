// data binding  = communication
// typeScript(business logic) <=======> template(what users sees)
// e.g.  :
* * * 1. * * //output data
* * * 1. * * //string interpolation : {{data}}
* * * 1. * * //prpperty binding :  [property] = "data"
* * * 1. * * // react to user events
* * * 1. * * //combine 2 way binding

// string interpolation VS property binding 
//but never mix them! 

//-- string intrpolation here: ... -->

`<p>{{allowNewServer}}</p>`

//... is the same as ... -->
// ...property binding here: -->

`<p [innerText] = "allowNewServer" ></p>`




//check for its title separately at the main menu 
