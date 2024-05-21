#### [Defining variables in scripts](https://learning.postman.com/docs/sending-requests/variables/variables/#defining-variables-in-scripts)

| [Variable scopes](https://learning.postman.com/docs/sending-requests/variables/variables/#variable-scopes) |  |
| :--: | :--: |
| <image src="https://github.com/Yash-777/MyWorld/assets/17373064/08d44d31-1f51-4afb-a0ea-eb608d220e8b" width=1500 height=300 /> | Postman supports variables at different scopes, allowing you to tailor your processing to a variety of development, testing, and collaboration tasks. Scopes in Postman relate to the different contexts that your requests run in, and different variable scopes are suited to different tasks. |

<!--StartFragment-->

You can set variables programmatically in your request scripts.

Method | Use-case | Example
-- | -- | --
**`pm.globals`** | Use to define a global variable. | `pm.globals.set("variable_key", "variable_value");`
**`pm.collectionVariables`** | Use to define a collection variable. | `pm.collectionVariables.set("variable_key", "variable_value");`
**`pm.environment`** | Use to define an environment variable <br/>in the currently selected environment. | `pm.environment.set("variable_key", "variable_value");`
**`pm.variables`** | Use to define a local variable. | `pm.variables.set("variable_key", "variable_value");`
**`unset`** | You can use unset to remove a variable. | `pm.environment.unset("variable_key");`

<!--EndFragment-->


#### Pre-request Script <sup>[Add variable to JSON body](https://www.postman.com/postman/workspace/postman-answers/request/9215231-c85a1e86-f643-4648-b125-ebea1c5d782b)</sup> [`stackoverflow post`](https://stackoverflow.com/a/77182495/5081877)

By using `pre-request scripts` we can change the variable values, parameters, headers, and body data before a request runs by execting JavaScript. 

> Post URL : `http://postman-echo.com/post`  <sup>Code tested in [Postman-win64-8.12.4-Setup](https://quickstarts.postman.com/)</sup>

> Request Body - raw 

<table>
  <tr>
    <th>Writing pre-request scripts</th>
    <th>Images</th>
  </tr>

  <tr>
    <td>
<pre><code>
{
    "locale": "en_US",
    "key"   : "{{dynamic_key}}",
    "value" : "{{dynamic_val}}"
}
</code></pre>
</td>
    <td> <image src="https://i.stack.imgur.com/H5mdL.png" /></td>
  </tr>
  <tr>
    <td>
<pre><code>
pm.collectionVariables.set("dynamic_key", "key1");
pm.collectionVariables.set("dynamic_val", "val1");

console.log('Add variable to JSON body', pm.request.body);
</code></pre>
</td>
    <td> <image src="https://i.stack.imgur.com/nHd1E.png" /></td>
  </tr>
</table>

#### [Re-using pre-request scripts](https://learning.postman.com/docs/writing-scripts/pre-request-scripts/#re-using-pre-request-scripts)

> [!IMPORTANT]
> pre-request script in Postman that removes comments (`uses a regular expression to remove both single-line (//) and multi-line (/* */)`) from a JSON payload:

You can _**add pre-request scripts to entire collections and folders within collections**_. In both cases, your pre-request script will run before every request in the collection or direct child request in the folder. This allows you to define commonly used pre-processing or debugging steps you need to execute for multiple requests.

<details>
  <summary><b>pre-request scripts</b>: to entire collections and folders within collections. <b>Remove Comments in payload</b></summary>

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

</details>


<details>
  <summary><b>pre-request scripts</b>: <b>Remove Comments in payload and update payload with by adding properties</b></summary>

```javascript
// Parse the JSON string from the request body
let jsonStr_withoutComments = removeCommentsFromJSON(pm.request.body.raw);
let jsonObj = JSON.parse( jsonStr_withoutComments );

// Add or update the property
jsonObj["companyId"] = "VorwerkTMPL";

// Convert the JSON object back to a string
pm.request.body.raw = JSON.stringify(jsonObj);

 // Function to remove comments from JSON
function removeCommentsFromJSON(jsonString) {
    // Use regular expression to remove single-line and multi-line comments
    var sanitizedJSON = jsonString.replace(/\/\/.*|\/\*[\s\S]*?\*\//g, '');

    return sanitizedJSON;
}
```

</details>

----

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

------

#### TESTS - EnvironmentVariable

```
postman.setEnvironmentVariable("token", postman.getResponseHeader("authorization"));

Header:
Authorization: {{token))
```

<table>
  <tr>
    <th>Request</th>
    <th>Authorization</th>
    <th>Headers</th>
    <th>Body Formdata</th>
	<th>Tests</th>
  </tr>
  <tr>
  <td>POST</td>
  <td>No Auth</td>
  <td><pre><code>
content-type 
: 
application/x-www-form-urlencoded
  </code></pre></td>
    <td><pre><code>
    User Name: XXXXX
    Password:  XXXXX
</code></pre></td>
    <td><pre><code>
var a = pm.response.headers.get("Set-Cookie");
pm.environment.set("session ID", a);
pm.test("response is ok", function () {
    pm.response.to.have.status(200);
});

postman.setEnvironmentVariable("token", postman.getResponseHeader("authorization"));
</code></pre></td>
  </tr>

  <tr>
  <td>GET | POST</td>
  <td>Inherit Auth from parent</td>
  <td><pre><code>
content-type : application/json
Cookie : {{session ID}}

Authorization : {{token}}
</code></pre></td>
  <td>-</td>
    <td>-</td>

  </tr>
</table>

-----

 * [Sending parameters](https://learning.postman.com/docs/sending-requests/requests/#sending-parameters) [*Query parameters*(`?id=1&type=new`), *Path parameters* (`/customer/:id`)]

    ![](https://assets.postman.com/postman-docs/v10/path-param-v10.jpg)

-----




[Defining variables in scripts](https://learning.postman.com/docs/sending-requests/variables/variables/#defining-variables-in-scripts)
You can set variables programmatically in your request scripts.

Method	Use-case	Example
pm.globals	Use to define a global variable.	pm.globals.set("variable_key", "variable_value");
pm.collectionVariables	Use to define a collection variable.	pm.collectionVariables.set("variable_key", "variable_value");
pm.environment	Use to define an environment variable in the currently selected environment.	pm.environment.set("variable_key", "variable_value");
pm.variables	Use to define a local variable.	pm.variables.set("variable_key", "variable_value");
unset	You can use unset to remove a variable.	pm.environment.unset("variable_key");