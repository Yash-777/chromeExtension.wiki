### [`JavaScript Object Notation`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/JSON) used as a Hash map

_[JSON](http://www.json.org/) is built on two structures:_
* _A collection of name/value pairs. In various languages, this is realized as an object, record, struct, dictionary, hash table, keyed list, or associative array. An object is an UN-ordered set of name/value pairs. An object begins with { (left brace) and ends with } (right brace). Each name is followed by : (colon) and the name/value pairs are separated by , (comma)._

![JSON Object](http://www.json.org/object.gif)

* _An ordered list of values. In most languages, this is realized as an array, vector, list, or sequence. An array is an ordered collection of values. An array begins with [ (left bracket) and ends with ] (right bracket). Values are separated by , (comma)._

![JSON Array](http://www.json.org/array.gif)

### JSON syntax for storing and exchanging data.

_`Example` to create a string equivalent to an object by listing all attributes and values._
```
var arr = new Array();
arr[0] = 'Yash';
arr[1] = '777';

var obj = { 'app' : 'github' };

var json = new Object();
json['Key'] = 'key_val';
json.property = 'property_Val';
json['array'] = arr;
json['obj'] = obj;

console.log('JSON :', json);

O/P: JSON : Object {Key: "key_val", property: "property_Val", array: Array[2], obj: Object}
```


### Converting [`Javascript Object to a simple JSON-string`](http://stackoverflow.com/questions/8294088/javascript-object-vs-json)
_The JSON.[stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)() method converts a JavaScript value to a JSON string._

_The jsonString is a serialized version of the input object, JSON is literally a string representation. It is just a string._
```
var jsonString = JSON.stringify( json );
console.log('JSON String: ', jsonString );

O/P: JSON String: {"Key":"key_val","property":"property_Val","array":["Yash","777"],"obj":{"app":"github"}}
```

### Converting jsonString to JavaScript Object

_The JSON.[parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)() method parses a JSON string, constructing the JavaScript value or object described by the string._

_The jsonString is de-serialized to an identical looking object using JSON.parse()_

```
var jsonObject = JSON.parse( jsonString );
console.log('JSON Object : ', jsonObject );

O/P: JSON Object : Object {Key: "key_val", property: "property_Val", array: Array[2], obj: Object}
```

### [`Swap`](http://stackoverflow.com/a/1970193/5081877) keys and values of a JSON Obejct:

_[Example JOSN Format:](http://stackoverflow.com/q/23013573/5081877)_ `{A : 1, B : 2, C : 3, D : 4}`.

_To a swapJsonKeyValues() method We’ll pass an object as a parameter, We then create a new empty object with [`interchanging keys and values`](http://nelsonwells.net/2011/10/swap-object-key-and-values-in-javascript/) and then return it._
```
var jsonObj    = {A : 1, B : 2, C : 3, D : 4};
var jsonString = '{A : 1, B : 2, C : 3, D : 4}';

function swapJsonKeyValues( object  ) {
    var newobj = {};
    for (var key in object ) {
        if ( object.hasOwnProperty( key )) {
            newobj[ object[key]] = key;
        }
    }
    return newobj;
}

var jsonObject = swapJsonKeyValues( jsonObj );
console.log('JSON Object: ', stateAbbrs );
console.log('JSON String: ', JSON.stringify( jsonObject ) );
```

### JSON [`keys count`](http://stackoverflow.com/a/6283527/5081877)
```
function count( obj ) { return Object.keys( obj ).length; }
```
### HTML Special Characters & its [`ESCAPE CODES`](http://www.escapecodes.info/)

_Reserved Characters must be escaped by HTML: We can use a character escape to represent any Unicode character [Ex: & - U+00026] in HTML, XHTML or XML using only ASCII characters. [Numeric character references](https://www.w3.org/International/questions/qa-escapes) [[Ex:](http://www.w3schools.com/html/html_entities.asp) ampersand(&) - `&#38;`] & [Named character references](https://www.w3.org/TR/html5/syntax.html#named-character-references) [Ex: `&amp;`] are types of [`character escape used in markup`](https://www.w3.org/TR/2008/REC-xml-20081126/#syntax)._

-----------------------------------------------------------------------------------------------------------------------
### [Predefined Entities](https://www.w3.org/TR/xml11/#sec-predefined-ent)

> <kbd>&nbsp;&nbsp;&nbsp;**Original Character**&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;**XML entity replacement**&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;**XML numeric replacement**&nbsp;&nbsp;</kbd><br/><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;lt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;#60;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><br/><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;#62;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><br/><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;quot; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;#34;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><br/><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;amp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;#38;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><br/><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;apos;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><kbd>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&amp;#39;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</kbd><br/>

_To display HTML Tags as a normal form in web page we use `<pre>`, `<code>` tags or we can escape them. Escaping the string by replacing with any occurrence of the "&" character by the string "&amp;" and any occurrences of the ">" character by the string "&gt;". Ex: [`stackoverflow post`](http://stackoverflow.com/q/1091945/5081877)_

```
function escapeCharEntities() {
	var map = {
		"&": "&amp;",
		"<": "&lt;",
		">": "&gt;",
		"\"": "&quot;",
		"'": "&apos;"
	};
	return map;
}

var mapkeys = '', mapvalues = '';
var html = {
	encodeRex : function () {
		return  new RegExp(mapkeys, 'gm');
	}, 
	decodeRex : function () {
		return  new RegExp(mapvalues, 'gm');
	},
	encodeMap : JSON.parse( JSON.stringify( escapeCharEntities () ) ),
	decodeMap : JSON.parse( JSON.stringify( swapJsonKeyValues( escapeCharEntities () ) ) ),
	encode : function ( str ) {
		return str.replace(html.encodeRex(), function(m) { return html.encodeMap[m]; });
	},
	decode : function ( str ) {
		return str.replace(html.decodeRex(), function(m) { return html.decodeMap[m]; });
	}
};

function swapJsonKeyValues ( json ) {
	var count = Object.keys( json ).length;
	var obj = {};
	var keys = '[', val = '(', keysCount = 1;
	for(var key in json) {
		if ( json.hasOwnProperty( key ) ) {
			obj[ json[ key ] ] = key;
			keys += key;
			if( keysCount < count ) {
				val += json[ key ]+'|';
			} else {
				val += json[ key ];
			}
			keysCount++;
		}
	}
	keys += ']';	val  += ')';
	console.log( keys, ' == ', val);
	mapkeys = keys;
	mapvalues = val;
	return obj;
}

console.log('Encode: ', html.encode('<input type="password" name="password" value=""/>') ); 
console.log('Decode: ', html.decode(html.encode('<input type="password" name="password" value=""/>')) );

O/P:
Encode:  &lt;input type=&quot;password&quot; name=&quot;password&quot; value=&quot;&quot;/&gt;
Decode:  <input type="password" name="password" value=""/>
```

