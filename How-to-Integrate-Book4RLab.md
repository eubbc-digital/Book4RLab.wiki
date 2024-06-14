
# Validating reservations using the Booking API
The Booking API is an essential tool for remote laboratory owners to verify whether students have access to the laboratory during a specific time slot. Each booking is associated with a unique ***access_key*** and password (***pwd***).

This guide will detail the necessary steps for validating a booking in your remote laboratory setup through the Booking API. We'll include practical examples in various programming languages to ensure thorough comprehension.

Before continuing, make sure you have already configured your laboratory information and created a valid timeframe.
For this tutorial, we assume your remote laboratory is running on a web server, this code should be implemented on your **BACKEND** in order to validate bookings and grant or deny access.

## Extracting the access_key and pwd query parameters

The first step in validating a booking is to extract the ***access_key*** and ***pwd*** from the URL provided to the user.
The URL will typically have the following format:

`
https://<your-remote-laboratory>/?access_key=06a6a38a f5a0-47c6-864e-616c19994aad&pwd=95QtRzQuDIju3bx
`

The remote laboratory owner needs to extract the ***access_key*** and ***pwd*** query parameters from the URL and store them for subsequent use in the process.

## Making a GET HTTP Request

The next step is to make a GET HTTP request to the Booking API endpoint:

`
https://eubbc-digital.upb.edu/booking/api/reservation/
`

The  ***access_key*** and ***pwd*** previously extracted must be in the URL parameters. The GET request should be structured as follows:

```
GET https://eubbc-digital.upb.edu/booking/api/reservation/
?access_key=06a6a38af5a0-47c6-864e-616c19994aad
&pwd=95QtRzQuDIju3bx
```

## Handling the Response

The booking API will return a *response* to the GET request, which will indicate whether the user has access to the laboratory at the specified time slot.

|Valid Booking|Invalid Booking|
|--|--|
|If the booking API returns [a non-empty response](https://github.com/eubbc-digital/Book4RLab/wiki#7-booking-information), it means that the user has a valid reservation, and thus the remote laboratory should allow control and access. | If the Booking API returns an empty response ([]), it means that the user does not have access, and the remote laboratory should block access.|

With this in mind the laboratory owner can apply specific logic for its laboratory depending on the validity of the reservation.

## Integration With Widely-Used Programming Languages

In this section we provide code for the validation HTTP request in different well-known programming languages.
> As previously stated, the ***access_key*** and ***pwd*** values must be previously extracted and stored in variables or constants.

### Python

Example:
```
import requests

access_key = '<your_access_key_here>'
pwd = '<your_password_here>'

url = 'https://eubbc-digital.upb.edu/booking/api/reservation/?access_key={}&pwd={}'.format(access_key, pwd)

headers = {'Content-Type': 'application/json'}

response = requests.get(url, headers=headers)

if response.status_code == 200:
    print(response.json())
```

### JavaScript

Example:
```
const access_key = '<your_access_key_here>'
const pwd = '<your_password_here>'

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

### NodeJS 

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

### Bash

Example:

```
#!/bin/bash

access_key = "<your_access_key_here>"
pwd = "<your_password_here>"
url="https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=${access_key}&pwd=${pwd}"

response=$(curl -X GET -H "Content-Type: application/json" "$url")

echo $response
```

### PowerShell 

Example:

```
$access_key = "<your_access_key_here>"
$pwd = "<your_password_here>"
$url = "https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=${access_key}&pwd=${pwd}"

$response = Invoke-WebRequest -Method Get -Uri $url -ContentType 'application/json'

$response.Content | ConvertFrom-Json
```

### PHP

Example:

```
$access_key = '<your_access_key_here>';
$pwd = '<your_password_here>';
$url = 'https://eubbc-digital.upb.edu/booking/api/reservation/';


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