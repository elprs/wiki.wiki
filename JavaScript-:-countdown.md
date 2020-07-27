// down from 10 

```

HTML: 
REDIRECT in <span id="counter">10</span> second(s)


JS: 
setInterval(function () { countDown(); }, 1000);
function countDown() {
    var count = document.getElementById("counter");
    if (parseInt(count.innerHTML) <=  1 ) {
        location.href = "homepage.html";
    }
    count.innerHTML = parseInt(count.innerHTML) - 1; 
}

```

// date countdown 

```
setInterval('howManySleeps()', 500);
function howManySleeps() {
    thePresent = new Date();
    xmas = Date.parse("December 24, 2021 17:00:00");
    dayLeft = xmas - thePresent;
    days = Math.floor(dayLeft / (1000 * 60 * 60 * 24));
    hours = Math.floor(dayLeft / (1000 * 60 * 60));
    minutes = Math.floor(dayLeft / (1000 * 60));
    secs = Math.floor(dayLeft / (1000));
    dd = days;
    hh = hours - days * 24;
    mm = minutes - hours * 60;
    ss = secs - minutes * 60;
    document.getElementById('countdown').innerHTML =
        dd + " dd " + hh + " hh " + mm  + " mm " + ss +" ss " ; 
}

```