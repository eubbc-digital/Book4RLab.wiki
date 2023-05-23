# Validating reservations using the Booking API
The Booking API is an essential tool for remote laboratory owners to verify whether students have access to the laboratory during a specific time slot. Each booking is associated with a unique access_key and password (pwd).

In this guide, we will describe the steps required to validate a booking in your remote lab implementation using the Booking API with JavaScript, examples in other languages are also available in this [page](https://github.com/eubbc-digital/Book4RLab/wiki/Integration-with-other-programming-languages). Before continuing, make sure you have already configured your lab info and created a valid timeframe. For this tutorial, we assume your remote lab is running on a web server, this code should be implemented on your backend in order to validate bookings and grant or deny access.

## Extracting the access_key and pwd

The first step in validating a booking is to extract the access_key and pwd from the URL provided to the user. The URL will typically have the following format:

`
https://www.your-remote-lab.edu/?access_key=06a6a38a-f5a0-47c6-864e-616c19994aad&pwd=95QtRzQuDIju3bx
`

The remote laboratory owner should extract the access_key and pwd from the URL and store them for use in the next step.

Example:
```
const urlParams = new URLSearchParams(window.location.search);
const accessKey = urlParams.get('access_key');
const pwd = urlParams.get('pwd');
```

## Making a GET HTTP Request

The next step is to make a GET HTTP request to the Booking API endpoint, https://eubbc-digital.upb.edu/booking/api/reservation/, with the access_key and pwd as parameters in the URL parameters. The GET request should be structured as follows:

```
GET https://eubbc-digital.upb.edu/booking/api/reservation/
access_key=06a6a38a-f5a0-47c6-864e-616c19994aad
pwd=95QtRzQuDIju3bx
```

Example
```
const url = `https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=${accessKey}&pwd=${pwd}`;

const data = await fetch(url, {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json'
  }
});

const data = await response.json();
```

## Handling the Response

The booking API will return a response to the GET request, which will indicate whether the user has access to the laboratory at the specified time slot. If the booking API returns information, it means that the user has access, and thus the remote laboratory should allow control and access. If the Booking API returns an empty request, it means that the user does not have access, and the remote laboratory should block access.

```
if (!data.length) {
  console.log('Access Denied');
  // your remote lab logic to deny access
} else {
  console.log('Access Granted');
  // your remote lab logic to grant access
  // don't forget to also check your Kit ID
}
```