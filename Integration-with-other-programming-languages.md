# Integration with other programming languages

In this section we provide code for the validation HTTP request in different programming languages.

## Python

Example:

```
import requests

url = 'https://eubbc-digital.upb.edu/booking/api/reservation/'

headers = {'Content-Type': 'application/json'}

data = {'access_key': access_key, 'pwd': pwd}

response = requests.get(url, headers=headers, json=data)

if response.status_code == 200:
    print(response.json())
```

## JavaScript


Example:

```
const request = new XMLHttpRequest();
const url = 'https://eubbc-digital.upb.edu/booking/api/reservation/';

request.open('GET', url, true);
request.setRequestHeader('Content-Type', 'application/json');

request.onreadystatechange = function() {
  if (this.readyState === XMLHttpRequest.DONE && this.status === 200) {
    console.log(this.responseText);
  }
};

request.send(JSON.stringify({ access_key, pwd }));
```


## NodeJS 


Example:

```
const https = require('https');

const options = {
  hostname: 'eubbc-digital.upb.edu',
  path: '/booking/api/reservation/',
  method: 'GET',
  headers: {
    'Content-Type': 'application/json'
  }
};

const access_key = '<your_access_key_here>';
const pwd = '<your_password_here>';

const req = https.request(options, (res) => {
  res.setEncoding('utf8');
  let response = '';

  res.on('data', (chunk) => {
    response += chunk;
  });

  res.on('end', () => {
    console.log(JSON.parse(response));
  });
});

req.write(JSON.stringify({ access_key, pwd }));
req.end();
```

## Bash

Example:

```
#!/bin/bash

url='https://eubbc-digital.upb.edu/booking/api/reservation/'

access_key='<your_access_key_here>'
pwd='<your_password_here>'

response=$(curl -X GET -H "Content-Type: application/json" -d "{\"access_key\":\"$access_key\",\"pwd\":\"$pwd\"
```

## PowerShell 


Example:

```
$url = 'https://eubbc-digital.upb.edu/booking/api/reservation/'

$access_key = '<your_access_key_here>'
$pwd = '<your_password_here>'

$body = @{
    access_key = $access_key
    pwd = $pwd
} | ConvertTo-Json

$response = Invoke-WebRequest -Method Get -Uri $url -ContentType 'application/json' -Body $body

$response.Content | ConvertFrom-Json
```
