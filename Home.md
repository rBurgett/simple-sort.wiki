<a name="Sorter"></a>

## Sorter
**Kind**: global class  

* [Sorter](#Sorter)
    * [new Sorter([locale])](#new_Sorter_new)
    * [.sortAsc(arr)](#Sorter+sortAsc) ⇒ <code>Array</code>
    * [.sortDes(arr)](#Sorter+sortDes) ⇒ <code>Array</code>
    * [.sortAscFunc()](#Sorter+sortAscFunc) ⇒ <code>function</code>
    * [.sortDesFunc()](#Sorter+sortDesFunc) ⇒ <code>function</code>
    * [.sortByPropAsc(arr, prop)](#Sorter+sortByPropAsc) ⇒ <code>Array</code>
    * [.sortByPropDes(arr, prop)](#Sorter+sortByPropDes) ⇒ <code>Array</code>
    * [.sortByPropAscFunc(prop)](#Sorter+sortByPropAscFunc) ⇒ <code>function</code>
    * [.sortByPropDesFunc(prop)](#Sorter+sortByPropDesFunc) ⇒ <code>function</code>
    * [.localeSortAsc(arr)](#Sorter+localeSortAsc) ⇒ <code>Array</code>
    * [.localeSortDes(arr)](#Sorter+localeSortDes) ⇒ <code>Array</code>
    * [.localeSortAscFunc()](#Sorter+localeSortAscFunc) ⇒ <code>function</code>
    * [.localeSortDesFunc()](#Sorter+localeSortDesFunc) ⇒ <code>function</code>
    * [.localeSortByPropAsc(arr, prop)](#Sorter+localeSortByPropAsc) ⇒ <code>Array</code>
    * [.localeSortByPropDes(arr, prop)](#Sorter+localeSortByPropDes) ⇒ <code>Array</code>
    * [.localeSortByPropAscFunc(prop)](#Sorter+localeSortByPropAscFunc) ⇒ <code>function</code>
    * [.localeSortByPropDesFunc(prop)](#Sorter+localeSortByPropDesFunc) ⇒ <code>function</code>

<a name="new_Sorter_new"></a>

### new Sorter([locale])
Constructs a sorter instance.


| Param | Type | Description |
| --- | --- | --- |
| [locale] | <code>string</code> | the locale to sort by (e.g. 'en-US') |

<a name="Sorter+sortAsc"></a>

### sorter.sortAsc(arr) ⇒ <code>Array</code>
Sorts values in ascending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of value to sort |

<a name="Sorter+sortDes"></a>

### sorter.sortDes(arr) ⇒ <code>Array</code>
Sorts values in descending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of value to sort |

<a name="Sorter+sortAscFunc"></a>

### sorter.sortAscFunc() ⇒ <code>function</code>
Constructs a function to sort values in ascending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
<a name="Sorter+sortDesFunc"></a>

### sorter.sortDesFunc() ⇒ <code>function</code>
Constructs a function to sort values in descending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
<a name="Sorter+sortByPropAsc"></a>

### sorter.sortByPropAsc(arr, prop) ⇒ <code>Array</code>
Sorts an Array of objects into ascending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of objects to sort |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+sortByPropDes"></a>

### sorter.sortByPropDes(arr, prop) ⇒ <code>Array</code>
Sorts an Array of objects into descending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of objects to sort |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+sortByPropAscFunc"></a>

### sorter.sortByPropAscFunc(prop) ⇒ <code>function</code>
Constructs a function to sort values in ascending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+sortByPropDesFunc"></a>

### sorter.sortByPropDesFunc(prop) ⇒ <code>function</code>
Constructs a function to sort values in descending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+localeSortAsc"></a>

### sorter.localeSortAsc(arr) ⇒ <code>Array</code>
Sorts values by locale in ascending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of value to sort |

<a name="Sorter+localeSortDes"></a>

### sorter.localeSortDes(arr) ⇒ <code>Array</code>
Sorts values by locale in descending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of value to sort |

<a name="Sorter+localeSortAscFunc"></a>

### sorter.localeSortAscFunc() ⇒ <code>function</code>
Constructs a function to sort values by locale in ascending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
<a name="Sorter+localeSortDesFunc"></a>

### sorter.localeSortDesFunc() ⇒ <code>function</code>
Constructs a function to sort values by locale in descending order.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
<a name="Sorter+localeSortByPropAsc"></a>

### sorter.localeSortByPropAsc(arr, prop) ⇒ <code>Array</code>
Sorts an Array of objects by locale into ascending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of objects to sort |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+localeSortByPropDes"></a>

### sorter.localeSortByPropDes(arr, prop) ⇒ <code>Array</code>
Sorts an Array of objects by locale into descending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  
**Returns**: <code>Array</code> - a new sorted Array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Array of objects to sort |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+localeSortByPropAscFunc"></a>

### sorter.localeSortByPropAscFunc(prop) ⇒ <code>function</code>
Constructs a function to sort values by locale in ascending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| prop | <code>string</code> | property to sort by |

<a name="Sorter+localeSortByPropDesFunc"></a>

### sorter.localeSortByPropDesFunc(prop) ⇒ <code>function</code>
Constructs a function to sort values by locale in descending order by a certain property.

**Kind**: instance method of <code>[Sorter](#Sorter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| prop | <code>string</code> | property to sort by |
