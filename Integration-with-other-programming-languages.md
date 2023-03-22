# Integration with other programming languages

In this section we provide code for the validation HTTP request in different programming languages.

## Python

Example:

```
import requests

url = 'https://eubbc-digital.upb.edu/booking/api/reservation/?access_key={}&pwd={}'.format(access_key, pwd)

headers = {'Content-Type': 'application/json'}

response = requests.get(url, headers=headers)

if response.status_code == 200:
    print(response.json())
```

## JavaScript


Example:

```
const request = new XMLHttpRequest();
const url = `https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=${access_key}&pwd=${pwd}`;

request.open('GET', url, true);
request.setRequestHeader('Content-Type', 'application/json');

request.onreadystatechange = function() {
  if (this.readyState === XMLHttpRequest.DONE && this.status === 200) {
    console.log(this.responseText);
  }
};

request.send();
```


## NodeJS 


Example:

```
const https = require('https');

const access_key = '<your_access_key_here>';
const pwd = '<your_password_here>';

const options = {
  hostname: 'eubbc-digital.upb.edu',
  path: `/booking/api/reservation/?access_key=${access_key}&pwd=${pwd}`,
  method: 'GET',
  headers: {
    'Content-Type': 'application/json'
  }
};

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

req.end();
```

## Bash

Example:

```
#!/bin/bash

url="https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=${access_key}&pwd=${pwd}"

response=$(curl -X GET -H "Content-Type: application/json" "$url")

echo $response
```

## PowerShell 


Example:

```
$url = "https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=$access_key&pwd=$pwd"

$response = Invoke-WebRequest -Method Get -Uri $url -ContentType 'application/json'

$response.Content | ConvertFrom-Json
```

## PHP

Example:

```
$url = 'https://eubbc-digital.upb.edu/booking/api/reservation/';
$access_key = '<your_access_key_here>';
$pwd = '<your_password_here>';

$url .= '?access_key=' . $access_key . '&pwd=' . $pwd;

$options = array(
    'http' => array(
        'header'  => "Content-Type: application/json",
        'method'  => 'GET',
    ),
);

$context = stream_context_create($options);
$response = file_get_contents($url, false, $context);

$data = json_decode($response);

var_dump($data);
```
