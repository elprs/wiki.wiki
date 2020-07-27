// form: filling with data

```
function formIt() {
    var elem = document.forms[0];
    alert(elem.length);

    elem[3].value = "555-555-5555";
    elem[3].type = "number";

    for (var i = 0; i < elem.length; i++) {
        var formDAta = new Array;
        formDAta[i] = elem[i].value + "<br>";
        document.getElementById("output").innerHTML += formDAta[i];
    }
}
```
// creating a form with JS
```
function createElements() {
    var btn = document.createElement("button");
    btn.innerHTML = "new btn";
    document.body.appendChild(document.createElement('br'));
    document.body.appendChild(btn);
    var forms = new Array;
    for (var i = 0; i < 4; i++) {
        document.body.appendChild(document.createElement('br'));
        forms[i] = document.createElement("input");
        forms[i].type = "text"; 
        forms[i].value = "form field";
        document.body.appendChild(forms[i]);
    }
}
```