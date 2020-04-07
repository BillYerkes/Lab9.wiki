* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
* Create ExpressJS REST API server
* Create middleware to wrap endpoints
* Add JWT Authentication to middleware

# Steps
### Create basic REST API server
The first step is to create a simple REST API  

```javascript
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => res.send('Hello World!'))
app.listen(port, 
    () => console.log(`Simple Express app listening on port ${port}!`))
```

![Run node server](https://github.com/BillYerkes/Lab9/blob/master/Documentation/Run%20node%20server.png)

### Add endpoints
Next the endpoints, /secret to return a secret message that will require jwt authentication to retrieve, and /readme to retrieve a message without needing authentication.  

```javascript
app.get('/secret', (req, res) => {
    res.json({ "message" : "THIS IS SUPER SECRET, DO NOT SHARE!" })
})

app.get('/readme', (req, res) => {
    res.json({ "message" : "This is open to the world!" })
})
```
![Readme message](https://github.com/BillYerkes/Lab9/blob/master/Documentation/Server%20readme.png)

### Generate JWT
First we created a private.pem file to hold the private key to generate the jwt token. Then we create an endpoint to pass on a jwt token.  

```javascript
const jwt = require('jsonwebtoken');
const fs = require('fs')

app.get('/jwt', (req, res) => {
    let privateKey = fs.readFileSync('./private.pem', 'utf8');
    let token = jwt.sign({ "body": "stuff" }, "MySuperSecretPassPhrase", { algorithm: 'HS256'});
    res.send(token);
})
```

![Get jwt token](https://github.com/BillYerkes/Lab9/blob/master/Documentation/Server%20jwt.png)

### Create Authentication Middleware
Now we create a function to authenticate incoming messages.  

```javascript
function isAuthenticated(req, res, next) {
    if (typeof req.headers.authorization !== "undefined") {
        let token = req.headers.authorization.split(" ")[1];
        let privateKey = fs.readFileSync('./private.pem', 'utf8');
        jwt.verify(token, privateKey, { algorithm: "HS256" }, (err, user) => {
            
            if (err) {  
                res.status(500).json({ error: "Not Authorized" });
                throw new Error("Not Authorized");
            }
            return next();
        });
    } else {
        res.status(500).json({ error: "Not Authorized" });
        throw new Error("Not Authorized");
    }
}
```

Then we use the isAuthorized middleware function to authorize incoming messages

```javascript
app.get('/secret', isAuthorized, (req, res) => {
    res.json({ "message" : "THIS IS SUPER SECRET, DO NOT SHARE!" })
})
```

![Test endpoints](https://github.com/BillYerkes/Lab9/blob/master/Documentation/Testing%20jwt%20tokens.png)

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/wwDmAJsWMYM/0.jpg)](https://www.youtube.com/watch?v=wwDmAJsWMYM)

# References
1. [NodeJS JWT Authentication Tutorial](https://tutorialedge.net/nodejs/nodejs-jwt-authentication-tutorial/)
2. [NodeJS JWT Authentication Source Code](https://github.com/TutorialEdge/node-jwt-authentication-tutorial)