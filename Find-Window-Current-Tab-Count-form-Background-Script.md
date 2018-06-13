#### Find Window Current Tab Count form Background Script

```javascript
var isCSPDisabled = false;
var tabIDs = new Array();
chrome.tabs.onSelectionChanged.addListener( function( tabId, selectInfo ) {
    curTabID = tabId;
    
    if( isCSPDisabled ) {
        if( tabIDs.filter( ele => ele.indexOf( curTabID ) >= 0 ) ) {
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
        
        tabIDs[0] = tabs[0].id;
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