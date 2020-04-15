Create a certificate by runing the following in linux bash (or GitBash)
```
openssl req -nodes -new -x509 -keyout server.key -out server.cert
```

follow the instructions like so...
```
Country Name (2 letter code) [AU]:PH
State or Province Name (full name) [Some-State]:NCR
Locality Name (eg, city) []:MANILA
Organization Name (eg, company) [Internet Widgits Pty Ltd]:3E GAMES DEVELOPMENT
Organizational Unit Name (eg, section) []:PRODUCTS
Common Name (e.g. server FQDN or YOUR name) []:ADONISV79
Email Address []:adonisv79@gmail.com
```

Create an https server in your expresjs code
```
var express = require('express')
var fs = require('fs')
var https = require('https')
var app = express()

app.get('/', function (req, res) {
  res.send('hello world')
})

https.createServer({
  key: fs.readFileSync('server.key'),
  cert: fs.readFileSync('server.cert')
}, app)
.listen(443, function () {
  console.log('Example app listening on port 3000! Go to https://localhost:3000/')
})
```
