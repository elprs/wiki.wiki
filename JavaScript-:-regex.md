// learn about regex

var str = 'this is a sample string';

// Case 1: Use of literal string
var regex = /Sample/i; 
// /i means that it will be case insensitive, Thus in this example will look both for 'sample' and 'Sample' in the string

// Case 2: Use of the regex object

var regex = new RegExp("sample", "i");

var check = regex.exec(str);
if (check) {
    alert('found a match');
    alert(check);
}
else {
    alert('no match was found');
}



var checkAlternatively = regex.test(str);

// the test methods simply return a T/F result

alert(checkAlternatively);