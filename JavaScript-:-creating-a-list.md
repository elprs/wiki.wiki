```
var listItem = 0;
function addToList() {
    if (listItem >= 4) {
        listItem = 0; 
    }
    if (listItem == 0) {
        var travelMode = "planes"; 
    }
    if (listItem == 1) {
        var travelMode = "trains"; 

    }
    if (listItem == 2) {
        var travelMode = "planes"; 

    }
    if (listItem == 3 ) {
        var travelMode = "boats"; 
 
    }
    listItem++;
    var newNode = document.createElement("li");
    var textNode = document.createTextNode(travelMode);
    newNode.appendChild(textNode);
    document.getElementById("transportation").appendChild(newNode);
}

function removeFromList() {
    var list = document.getElementById("transportation");
    list.removeChild(list.childNodes[list.childElementCount]);
}
```