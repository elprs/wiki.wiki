

// Error handling : throw statement

function checkValue(value) {

    try {
        if (value <= 6) {
            throw new Error("...")
        }
        if (value >= 100) {
            throw new Error("...")
        }
    }
    catch (e) {

        // determine whether or not the browser is IE on Firefox

        if (e.description == null) {
            alert("Error \n " + e.message)
        }
        else {
            alert("Error \n " + e.description)
        };
    }
}