[jQuery JavaScript Library v3.3.1](https://code.jquery.com/) <sup>[cdn google](https://developers.google.com/speed/libraries/)</sup>

jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. With a combination of versatility and extensibility, jQuery has changed the way that millions of people write JavaScript.

[jQAPI - Alternative jQuery Documentation Browser](http://jqapi.com/)

```javascript
(function(window, document, jQuery) {
  "use strict";
  console.log('Self Invoking : ', document);
})(window, document, jQuery);
```

```javascript
$(function( document ) {
  console.log('Self Invoking : ', document);
});
```

To get element «
```javascript
//var eleJS = window.document.getElementById('elementID');
var eleJQ = $('#elementID')
ele.val();
```

----

For adding listeners «
```javascript
//eleJS.addEventListener('click', saveObjects);
$('#elementID').on( "click", onClickFunction );

// tbody.appendChild(row); // JavaScript
// http://jqapi.com/#p=appendTo
var parentEle = $('#mainDiv')[0];
var childEle = $( $.parseHTML( '<div id="deleteRowId"></div>' ) );
childEle.appendTo( parentEle );

// mainDiv.removeChild( cancelDeleteTag ); // JavaScript
var parentEle2 = $('#mainDiv');
var cancelDeleteTag = $('#deleteRowId')[0];
//cancelDeleteTag.remove( parentEle );
cancelDeleteTag.remove( parentEle2 );

// mainDIV.children().last().remove();
```
----

JavaScript «

```javascript
document.getElementById("errorPanel").style.visibility = "visible";
document.getElementById("errorMessage").innerHTML = err;
```

JQ and JS mix so get exact value of JQ
```javascript
var errorPanel = $("#errorPanel");
var errorMessage = $("#errorMessage");
errorPanel[0].style.visibility = "visible";
errorMessage[0].innerHTML = 'err';
```

JQ with JQ not need get index Adds some html to each div. OWN [function VisibleEle, hideEle](https://stackoverflow.com/a/9753926/5081877) «
```javascript
errorPanel.css('visibility', 'visible');
errorMessage.html( err );
```

-----

jQuery: count number of rows in a table

```javascript
var rowCount_JS = document.getElementById('myTable').rows.length;

var rowCount_JSJQ = $('#myTable')[0].rows.length;

var rowCount_JQ = $('#myTable tr').length;

// > immediate child of same level, <space> any of its child of any level from tree.
var row = $('#myTable > tbody tr').length;

var count = document.getElementById("mytbody").getElementsByTagName("tr").length;
var count = $('#mytbody').children('tr').length;
```

Helper function that gets a count of all the rows &lt;TR&gt; in a table body &lt;TBODY&gt;
```javascript
$.fn.rowCount = function() {
  return $('tr', $(this).find('tbody')).length;
};
var rowCount = $('#myTable').rowCount();
```

----

Event Handling for list of Elements:
```javascript
var removeROW = document.querySelectorAll('#removeTbaleRecord');
Array.from( removeROW ).forEach(link => {
  link.addEventListener('click', deleteRow);
});

// JQuery applied for all element in dom with the class name
//$(document).on('click', '.removeRow', deleteRow);
var title = $('#firstRowData')[0]; // title.value.replace(/^\s+|\s+$/gm,'');
var cssPath = 'tr#'+title.value+ ' > td > button';
console.log('Path : ', cssPath );
$( cssPath ).on('click', deleteRow );

var tr = this.parentNode.parentNode;
var titleToDelete = tr.id;
var tbody = tr.parentNode;
tr.remove( tbody );
```

Clear Table Body data from sencond record onwords
```javascript
function clearCapturedData() {
  var tableBody = $('#tableBody');
  var bodyRowCount = tableBody.children('tr').length;
  console.log( bodyRowCount );

  for(var i =1 ; i < bodyRowCount ; i++) {
    tableBody.children().last().remove();
    console.log('I : ', i);
  }
}
```
----

jQuery.Ajax() [Examples](https://www.sitepoint.com/5-jquery-ajax-examples/):

> [Deprecation Notice](http://api.jquery.com/jquery.ajax/): The jqXHR.success(), jqXHR.error(), and jqXHR.complete() callbacks are removed as of jQuery 3.0. You can use jqXHR.done(), jqXHR.fail(), and jqXHR.always() instead.

```javascript

var endPointAddress = "https://yash.test.com:8443";
var saveObjectsPath = endPointAddress + "/ServerApp/SaveObjects";
var checkPageNamePath = endPointAddress + "/ServerApp/CheckPageName";
var myData;
function sendRequestJQuery( paramData, paramData2 ) {
  var jqxhr = $.ajax({
    url: checkPageNamePath,
    type : "POST",
    contentType: 'application/x-www-form-urlencoded; charset=UTF-8', //default
    //dataType: 'json',
    data: paramData
  })
  .done( function(data, textStatus, jqXHR) {
    myData = data;
    console.log("Done Success: " + data) ; })
  .fail( function(jqXHR, textStatus, errorThrown) {
    var contentType   = jqxhr.getResponseHeader("Content-Type");
    var responseBody  = jqxhr.responseText;
    console.log('responseBody : ', responseBody);
    if(jqxhr.status == 404) {
      console.log("page not found!");
    } else {
      console.log("Error");
    }
  })
  .always(function(jqXHROrData, textStatus, jqXHROrErrorThrown) {
    console.log('Always');
    if (textStatus == "success") {
      console.log("Success: " + myData);
      if( jqXHROrData == "notexists" ) {
        $.ajax({
          url: saveObjectsPath,
          type : "POST",
          data: paramData2
        })
        .always(function(jqXHROrData, textStatus, jqXHROrErrorThrown) {
          console.log('Always2');
          
          resetValues();
        });
      } else {
        console.log('Same Page Name found in data base.');
        setError('Page name alerady exist, Kindly give another name.');
        closeError;
        setTimeout(closeError, 2000);
      }
    } else {
       console.log("Error with status Code : " + jqXHROrData.statusText);
    }
  });
}
```

```javascript
function sendRequestXML( paramData, paramData2 ) {
  var xmlhttp = new XMLHttpRequest();
  xmlhttp.open("POST", checkPageNamePath ,true);
  xmlhttp.setRequestHeader("Content-type","application/x-www-form-urlencoded");
  xmlhttp.send( paramData );
  xmlhttp.onreadystatechange = function() {
    if (xmlhttp.readyState == 4 && xmlhttp.status == 200) {
      if(xmlhttp.responseText == "exists") {
        setError('Page name alerady exist, Kindly give another name.');
        closeError;
        setTimeout(closeError, 2000);
      } else if(xmlhttp.responseText == "notexists") {
        
        xmlhttp = new XMLHttpRequest();
        xmlhttp.onreadystatechange = function() {
          if (xmlhttp.readyState==4 && xmlhttp.status==200) {
            console.log("data uploaded successfully :: ");
          }
        };
      
        xmlhttp.open("POST", saveObjectsPath ,true);
        xmlhttp.setRequestHeader("Content-type","application/x-www-form-urlencoded");
        xmlhttp.send( paramData2 );
        
        resetValues();
      }
    }
  };
}
```