# Welcome to the Photon-JS wiki!

## Why use Photon-JS ?
Photon-JS is lightweight and easy to use. Another thing is Photon-JS will highlight JavaScript 
code(i.e for loops: {{ for(let user of users) }}) embedded
into your template.

## Getting Started
#### Prerequisites
Basic Knowledge of JavaScript is essential in order to start using Photon-JS.

### Usage with Express
Photon-JS use double curly brace to render dynamic data. 

Below are two files Express server file _index.js_ and a template file _views/index.html_

```
                                                                                                            Template

<h1>{{ msg }}</h1>
```


```
            JavaScript

const Express = require("express");
const app = Express();
const photon = require("../src/Photon-JS");

app.get('/', (req, res) => {
    let template = photon.render(
            { srcFile: __dirname + "/views/main.html" }, 
            { user: "Hello World" });
    res.send(template)
}
                   )

app.listen(3000, (err) => { return err && console.err(err) || 
console.log("server started on port 3000") })
```
above code will display the following content on the web browser.
This is because msg was assigned to "Hello World" on the object that got passed to photon.render 
function in index.js

#### Hello World


As shown from the index.js file, You need to import photon into your Express application.
Photon will be having a function called render and this function accept two parameters first being the exact
URL to a template and the second being the data that will be used for replacement into you template. 
Both of these parameters
are passed as objects



***
## Looping

_For convenience we wont be including express server code_

```
             JavaScript

const photon = require("Photon-JS")

let template = photon.render( 
        { srcFile: __dirname + "/views/main.html" },
        { 
            users: [
                       { name: "User-1", lastname: "Last-N-1" },
                       { name: "User-2", lastname: "Last-N-2" }
                   ]
        });
```
```
                                                                                                            Template

<ul {{ for(let user of users) }}>
     <li>{{ user.name }}</li>
</ul>
```
This will outputs
* User-1
* User-1

As depicted from the above example, The usage of for loops is not quite different from how you do looping in JavaScript. 
All you have to do is to put your JavaScript syntax inside double curly braces e.g {{ for(let user of users) }}.

## Conditionals


```
             JavaScript

const photon = require("Photon-JS")

let template = photon.render( 
        { srcFile: __dirname + "/views/main.html" },
        { 
            users: [
                       { name: "User-1", lastname: "Last-N-1" },
                       { name: "User-2", lastname: "Last-N-2" }
                   ]
        });
```
```
                                                                                                            Template

<div {{ if(users[0].name === "Chriss") }}>
     <h1>IF BLOCK</h1>
</div>
<div {{ else if(users[0].name === "User-1") }}>
     <h1>ELSE IF BLOCK</h1>
</div>
<div {{ else }}>
     <h1>ELSE BLOCK</h1>
</div>
```
This will outputs  <h5> ELSE IF BLOCK </h5> since the condition in the else if block is correct 
i.e. users[0].name === "User-1"

## Calling functions on a Template

Photon-JS allows you to call a function on a template and the value returned from that function will be rendered and if the function does not return anything and nothing gets rendered from the template in place of that function expression.

```
              JavaScript

let template = photon.render(
            {
                srcFile: __dirname + "/views/main.html"
            },
            {
                concat: (param = "", param2 = "") => {
                            return param + " " + param2;
                        }
            });
```

```
              template


<div>{{ concat("hello", "world") }}</div>
```

This will display: hello world