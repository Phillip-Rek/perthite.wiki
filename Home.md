# Welcome to the Photon-JS wiki!

## Getting Started
#### Prerequisites
Basic Knowledge of JavaScript is essential in order to start using Photon-JS.

### Data Binding
Photon-JS use double curly brace to render dynamic data. 

Below are two files Express server file _index.js_ and a template file _index.html_

```
                                                              Template

<h1>{{ msg }}</h1>
```


```
                                                               JavaScript

const express = require("express");
const app = express();
const photon = require("../src/photon")

app.get('/', (req, res) => {
    let template = photon.render({srcFile: __dirname + "/View/main.html"}, {user: "Hello World"});
    res.send(template)
})

app.listen(3000, (err) => { return err && console.err(err) || console.log("server started on port 3000") })
```
above code will display the following content on the web browser.
This is because msg was assigned to "Hello World" on the object that got passed to photon.render 
function in index.js

#### Hello World


As shown from the index.js file, You need to import photon into your Express application.
Photon will be having a function called render and this function accept two parameters first being the exact
URL to a template and the second being the data that will be used for replacement into you template. Both of these parameters
are passed as objects



***
## Looping

_For convenience we wont be including express server code_

* forOf loop usage

```
 
                                                              JavaScript
const photon = require("Photon-JS")

let template = photon.render( {srcFile: __dirname + "/View/main.html"},
                              { 
                                 users: [
                                           { name: "User-1", lastname: "Last-N-1" },
                                           { name: "User-2", lastname: "Last-N-2" }
                                        ]
                               }
                            );
res.send(template)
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

As depicted from the above example, The usage of for loops is not quite different from how you do looping in JavaScript. All you have to do is to put your JavaScript syntax inside double curly braces e.g {{ for(let user of users) }}.

## Conditionals

