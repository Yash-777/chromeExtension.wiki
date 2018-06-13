#### Find Window Current Tab Count form Background Script

```javascript
var isCSPDisabled = false;
var tabIDs = new Array();
chrome.tabs.onSelectionChanged.addListener( function( tabId, selectInfo ) {
    curTabID = tabId+'';
    
    if( isCSPDisabled ) {
        if( tabIDs.filter( ele => ele.indexOf( curTabID ) >= 0 ).length != 0 ) {
            cosnole.log('Array contains this value.');
        } else {
            console.log('Inserting this value as it is not present in array.');
            tabIDs.push( curTabID );
        }
    }
});
chrome.browserAction.onClicked.addListener((tab) => {
    //... Initial Tab id get stored when you click on extension start.
    chrome.tabs.query({active: true, currentWindow: true}, function(tabs) {
        //openOptionsPanel( tabs[0] );
        
        tabIDs[0] = tabs[0].id+'';
    });
});
chrome.runtime.onMessage.addListener( function(request, sender, sendResponse){
    if( request.type == 'XPATH' ) {
        var windowID = tabIDs.findIndex( getIndexOfEle , curTabID )
        if( windowID != -1 && windowID != 0 ) {
            request.window = windowID;
        }
    } else if( request.inspector == "stopRecording" ) {
        tabIDs = []; // Clearing the stored tab id's.
        isCSPDisabled = false;
    } else if(request.inspector == "startRecording") {
        isCSPDisabled = true;
    }
});
```

----

Array.filter():

 * If not present returns empty array.
```javascript
tabsCollection.filter( ele => ele.indexOf( curTabID ) >= 0) // []
```
 * If present retrns array with the given element.
```javascript
tabsCollection.filter( ele => ele.indexOf( curTabID ) >= 0) // ['7']
```

Example:
```javascript
var a = '1';
console.log( ( parseInt(a) + 1 ) + '' ); // '2'

var tabsCollection = new Array();
tabsCollection[0] = 7+'';
tabsCollection.push( 8+'' );
var curTabID = 8+'';

var windowID = tabsCollection.findIndex( getIndexOfEle , curTabID )
if( windowID != -1 && windowID != 0 ) {
    console.log('Array element ['+curTabID+'] is at index position : '+ windowID);
    // request.window = ( parseInt( windowID ) + 1 ) + '';
} else {
    console.log('Single element is present at index position 0.');
    // request.window = '1';
}

// TypeError: ele.indexOf is not a function as ele is int, to overcome this err use String.
if( tabsCollection.filter( ele => ele.indexOf( curTabID ) >= 0).length != 0 ) {
    console.log('Array contains this value.');
} else {
    console.log('Inserting this value as it is not present in array.');
    tabsCollection.push( curTabID+'' );
}

function getIndexOfEle(element, index, array) {
    return (element == this);
}

// In background.js sendMessage("Integet", object, function)
chrome.tabs.sendMessage( parseInt(curTabID), request,
    function(response) {
        console.log(response);
    }
);
```