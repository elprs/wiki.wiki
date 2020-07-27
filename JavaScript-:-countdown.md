```

setInterval(function () { countDown(); }, 1000);
function countDown() {
    var count = document.getElementById("counter");
    if (parseInt(count.innerHTML) <=  1 ) {
        location.href = "homepage.html";
    }
    count.innerHTML = parseInt(count.innerHTML) - 1; 
}

```