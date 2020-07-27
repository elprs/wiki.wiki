
// create thumbnails to a web page

```
var counter = 1;
function selectFile(e) {
    var selFile = e.target.files[0];
    var readFile = new FileReader();

    var container = "image" + counter;
    var imgLoc = document.getElementById(container);
    imgLoc.title = selFile.name;
    readFile.onload = function (event) {
        imgLoc.src = event.target.result;
    }
    readFile.readAsDataURL(selFile);
    counter++; 
}
function iceCream(icecream){

    document.getElementById("showme").value = icecream; 


}

```
