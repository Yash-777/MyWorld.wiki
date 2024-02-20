
#### Pre-request Script <sup>[Add variable to JSON body](https://www.postman.com/postman/workspace/postman-answers/request/9215231-c85a1e86-f643-4648-b125-ebea1c5d782b)</sup> [`stackoverflow post`](https://stackoverflow.com/a/77182495/5081877)

By using `pre-request scripts` we can change the variable values, parameters, headers, and body data before a request runs by execting JavaScript. 

> Post URL : `http://postman-echo.com/post`  <sup>Code tested in [Postman-win64-8.12.4-Setup](https://quickstarts.postman.com/)</sup>

> Request Body - raw 

 ![](https://i.stack.imgur.com/H5mdL.png)

```json
{
	"locale": "en_US",
	"key"   : "{{dynamic_key}}",
	"value" : "{{dynamic_val}}"
}
```

------
------

#### `Writing pre-request scripts`

  ![](https://i.stack.imgur.com/nHd1E.png)

```javascript
pm.collectionVariables.set("dynamic_key", "key1");
pm.collectionVariables.set("dynamic_val", "val1");

console.log('Add variable to JSON body', pm.request.body);
```

> [postman - how to generate random number in specific range?](https://stackoverflow.com/questions/48750493/postman-how-to-generate-random-number-in-specific-range)

```javascript
Pre-req
pm.collectionVariables.set ("random_Number_per_Request", _.random (1,1000));

Body
"randomNumber": "{{random_Number_per_Request}}",
```

> Add Query Params `GET: ps://postman-echo.com/get`

```javascript
pm.request.addQueryParams("foo=bar");
```

> Adding Variable to JOSN Body `POST: http://postman-echo.com/post`

```javascript
// Setting the "Signature" collection variable to "encryption"
pm.collectionVariables.set("Signature", "encryption");
```

> pre-request script in Postman that removes comments (`uses a regular expression to remove both single-line (//) and multi-line (/* */)`) from a JSON payload:

```javascript
// Get the Content-Type header value
var contentTypeHeader = pm.request.headers.get('Content-Type');

// Check if the Content-Type is JSON
if (contentTypeHeader && contentTypeHeader.includes('application/json')) {
    // Get the current request body
    var requestBody = pm.request.body;

    // Check if the request body is in raw mode
    if (requestBody && requestBody.mode === 'raw') {
        // Remove comments from JSON payload
        var sanitizedBody = removeCommentsFromJSON(requestBody.raw);

        // Set the modified payload back to the request body
        pm.request.body.raw = sanitizedBody;
    }
}

// Function to remove comments from JSON
function removeCommentsFromJSON(jsonString) {
    // Use regular expression to remove single-line and multi-line comments
    var sanitizedJSON = jsonString.replace(/\/\/.*|\/\*[\s\S]*?\*\//g, '');

    return sanitizedJSON;
}
```

------
------

#### TESTS - EnvironmentVariable

```
postman.setEnvironmentVariable("token", postman.getResponseHeader("authorization"));


Header:
Authorization: {{token))
```

```
Auth: Basic
    User Name: XXXXX
    Password:  XXXXX

Tests:
var a = pm.response.headers.get("Set-Cookie");
pm.environment.set("session ID", a);
pm.test("response is ok", function () {
    pm.response.to.have.status(200);
});

Header:
Cookie : {{session ID}}
```

-----

 * [Sending parameters](https://learning.postman.com/docs/sending-requests/requests/#sending-parameters) [*Query parameters*(`?id=1&type=new`), *Path parameters* (`/customer/:id`)]

    ![](https://assets.postman.com/postman-docs/v10/path-param-v10.jpg)

-----



