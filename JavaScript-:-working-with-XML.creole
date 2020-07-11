// working with xml 

   var xmlhttp = new XMLHttpRequest();
   var url = "xml/invoice.xml";
   xmlhttp.open("GET", url, false);
   xmlhttp.send();

   if (xmlhttp.readyState == 4 && xmlhttp.status == 200) {
       var xmlDoc = xmlhttp.responseXML;
 
       var number = xmlDoc.getElementsByTagName("Number")[0].childNodes[0].nodeValue;

   }