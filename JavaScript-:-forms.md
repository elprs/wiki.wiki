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

// Capture data

```

HTML:

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title></title>
</head>
<body>

    <div id="outputDiv" style="height: 100px; border: 1px solid;"></div>
    <form action="/" method="post"
          id="input"
          name="myForm"
          enctype="multipart/form-data"
          onsubmit="return false">
        <p>Name: 
            <input type="text" name="fname" id="fname" />
        </p>
        <p>Color: 
            <input type="color" name="color" id="color" />
        </p>
        <p>IceCream: 
            <select  name="IceCream" id="iceCream">
                <option>Vanilla</option>
                <option>Chocolate</option>
                <option>Strawberry</option>
            </select>
        </p>
        <p>Call me?
            <label>
                <input type="radio" name="callme" value="Yes" id="callme_0" />
                Yes
            </label>
            <label>
                <input type="radio" name="callme" value="No" id="callme_1" />
                No
            </label>
            <br />
            <br />
            <input type="submit" name="name" value="OK" 
                   onclick="formProcess()"/>
        </p>
    </form>
    <script src="Script7.js"></script>
</body>
</html>





JS: 


function formProcess() {
    var capture = document.forms["input"]["fname"].value + '<br>';
    capture += document.forms["input"]["color"].value + '<br>';
    capture += document.forms["input"]["iceCream"].value + '<br>';
    if (document.forms["input"]["callme_0"].checked) {
        capture += document.forms["input"]["callme_0"].value + '<br>';
    }
    else {
        capture += document.forms["input"]["callme_1"].value + '<br>';
    }

    document.getElementById("outputDiv").innerHTML = capture; 
    }

}

```