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
### Create basic RESt API server
```javascript
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => res.send('Hello World!'))
app.listen(port, 
    () => console.log(`Simple Express app listening on port ${port}!`))
```
![Run node server](Run node server.png)

### Add endpoints

### Generate JWT

### Create Authentication Middleware

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/wwDmAJsWMYM/0.jpg)](https://www.youtube.com/watch?v=wwDmAJsWMYM)

# References
1. [NodeJS JWT Authentication Tutorial](https://tutorialedge.net/nodejs/nodejs-jwt-authentication-tutorial/)
2. [NodeJS JWT Authentication Source Code](https://github.com/TutorialEdge/node-jwt-authentication-tutorial)