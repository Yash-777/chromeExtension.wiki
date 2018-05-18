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

// http://jqapi.com/#p=appendTo
var parentEle = $('#mainDiv')[0];
var childEle = $( $.parseHTML( '<div></div>' ) );

childEle.appendTo( parentEle );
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

// Check not working
$('#removeTbaleRecord').on( "click", deleteRow);
```