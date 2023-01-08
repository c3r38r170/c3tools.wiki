## Logical module
`Fetching`

## Functions

### `superFetch(url, data, { method='GET' , format , credentials='include' }={})`

A cute wrapper around `fetch` to send a legitimate HTTP request.

Returns a Promise.

`format` specifies the method to call on the response, like `text` or `json`, for example. This should still return a Promise.
```js
superFetch(url,data,{format:'text'});
//is equivalent to:
superFetch(url,data).then(res=>res.text());
```

`data` may be a regular object, a FormData object, or a string or other simple value. The Content-Type of the request depends on the data type of `data`, it'll be either application/json, application/x-www-form-urlencoded or text/plain.

Using PHP, the application/json option allows to send lighter requests and catch the contents with `php://input`. If you have a JSON object and want to send an application/x-www-form-urlencoded request, use [`JSONAsFormData`](#jsonasformdataobj).

`method` is the HTTP verb to use and 

## Helper Functions

This functions are used by superFetch. They're not pretty useful themselves but you can use them if you ever need them.

### `JSONAsURLEncodedStringIterator(obj, prefix=null)`

This is an iterator that turns the JSON object into pairs of URL encoded keys and values, term by term.

It's used to turn regular objects into FormData in the `sendPOST` function.
```js
let testObj={
  number:1
  ,nested:{
    array:[1,2]
    string:'texto'
  }
};
let iterator=JSONAsURLEncodedStringIterator(testObj);
for(let pair of JSONAsURLEncodedStringIterator(testObj))
  console.log(pair)
// ['number',1]
// ['nested[array][]',1]
// ['nested[array][]',2]
// ['nested[string]','texto']
```

`prefix` is just for the recursive nature of it.

### `JSONAsFormData(obj)`

Turns an object (or array) into a FormData object.

## Deprecated functions

You can find them in v1.

### `sendPOST(url, data, { returnType , otherOptions }={})`
Uses `fetch` to send a legitimate POST request. The `data` parameter may be a FormData object or a regular object, that will be internally turned into a FormData.

Returns a Promise.

The returnTypes specifies the method to call on the response, like `text` or `json`, for example. This still returns a Promise.
```js
sendPOST(url,data,{returnType:'text'});
//is equivalent to:
sendPost(url,data).then(res=>res.text());
```
This is, however, experimental for now. Haven't tested it intensively.
### `sendJSON(url, JSONdata, otherOptions=null)`
Uses `fetch` to send a POST request with the JSON data passed stringified in the body of the request.

Returns a Promise. I may add the returnType once it's tested to work well.

The default options for the fetch request are:
```js
{
  credentials:'include'
  ,method:'POST'
  ,headers:{'Content-Type':'application/json'}
  ,body:JSON.stringify(JSONdata)
}
```
You can specify any other property or override this ones with the `otherOptions` parameter.

As I mainly work with PHP in the backend, this allows me to send lighter requests and catch the contents with `php://input`.

### `fetchConCredentials(url,options={},...rest)`
Just a `fetch` wrapper that does `options.credentials='include'`.

Not useful at all, is just here because I didn't delete it. Will disappear anytime.