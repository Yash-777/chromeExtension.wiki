#### [Javascript Array Methods: Unshift(), Shift(), Push(), And Pop()](https://www.bennadel.com/blog/1796-javascript-array-methods-unshift-shift-push-and-pop.htm)

Javascript arrays have native support for these two methods. Javascript also has support for parallel methods that work on the beginning of the array, where the index is smallest. Unshift() and shift() are basically the same as push() and pop(), only, at the other end of the array.

#### Push() Method

The push() method can take multiple arguments, each of which will be appended to the array in the order it was passed-in (left-to-right); if you pass push() an array value, however, the array simply gets appended as a single element (a nested array). If you want to append an array to another array, take a look at the concat() method.

```javascript
var data = [ "X" ];

// Push data onto the array. Push() appends elements to the end of the given array.
data.push( "A" );
data.push( "B", "C" );

// The unshift() method is like the push() method, only it works at the beginning of the array. 
data.unshift( "A" );

// Output resultant array.
console.log( data );

// Pop the element off of the end of the array.
console.log( data.pop() );
// The shift() method is like the pop() method, only it works at the beginning of the array.
console.log( data.shift() );

console.log( data );
```

Out-Put:
```
(5) ["A", "X", "A", "B", "C"]
C
A
(3) ["X", "A", "B"]
```
-----

##### [Array.prototype.includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)

In ES2016, there is Array.prototype.includes(). The includes() method determines whether an array contains a specified element. This method returns true if the array contains the  element, and false if not.

```
data.includes( "A" );

var array1 = [1, 2, 3];
console.log(array1.includes(2)); // expected output: true
console.log(array1.includes(5)); // expected output: false
```

The indexOf() method searches the array for the specified item, and returns its position. Returns -1 if the item is not found.

```
data.indexOf( "A" ); // 1 [Avaliable in array.]
```
----

 * JSON Array contains value

[**Array.filter()**]() « The filter() method creates a new array with all elements that pass the test implemented by the provided function.
```javascript
var words = ['spray', 'limit', 'elite', 'exuberant', 'destruction', 'present'];

const result = words.filter(word => word.length > 6);

console.log(result);
// expected output: Array ["exuberant", "destruction", "present"]
```

[Example](https://stackoverflow.com/a/47247054/5081877):
```javascript
var arr = new Array();
arr[0] = 'Yash';
arr[1] = '777';

console.log( arr );
var testValue = 'Yash';
if( arr.filter( ele => ele.indexOf( testValue ) >= 0) ) {
    console.log('Array contains this value.');
} else {
    console.log('Array doesnot contin this value.');
	arr.push( testValue );
}
```


 * JSON Objects contains Key & Key with specified value.

```javascript
var json = new Object();
json['Key'] = 'key_val';
json.property = 'property_Val';


if( json.property ) { 
    console.log('Object contains this key');
    if( json.property == 'property_Val' ) {
	    console.log('Key Contains with this value');
	}
} else {
    console.log('Object doesnot contain this key.');
}
```

----
[Array.findIndex()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex) Method « It returns index of the first element in a given array that satisfies the provided testing function. Otherwise -1 is returned.<br />
 « It does not execute the function once it finds an element satisfying the testing function.<br />
 « It does not change the original array.

Syntax:
```javascript
array.findIndex(function(currentValue, index, arr), thisValue)
```

Example to find index of the given value
```javascript
var arr = new Array();
arr[0] = 'Yash';
arr[1] = '777';

function getIndexOfEle(element, index, array) {
  return (element == this);
}

console.log( arr.findIndex( getIndexOfEle , '777' )); // 1
```
----

Since ECMAScript6, one can use [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set): The Set object lets you store unique values of any type, whether primitive values or object references.

Example: <sup>[Reference](https://stackoverflow.com/a/34655940/5081877)</sup>
```javascript
var myArray = ['A', 'B', 'C'];
var mySet = new Set(myArray);
var hasB = mySet.has('B'); // true
var hasZ = mySet.has('Z'); // false
```
