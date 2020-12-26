# Welcome to the Photon-JS wiki!

## Get Started

### Template File
Your template file will be having a .html file extension e.g index.html

### Data Binding
Photon-JS use double curly brace to render dynamic content. 

Below are two files Express server file _index.js_ and a template file _index.html_

```
file : index.html

<h1>{{msg### }}</h1>
```


```
file : index.js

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

***

#### Hello World
***


As shown from the index.js file, You need to import photon into your Express application.
Photon will be having a function called render and this function accept two parameters first being the exact
URL to a template and the second being the data that will be used for replacement into you template. Both of these parameters
are passed as objects



***
