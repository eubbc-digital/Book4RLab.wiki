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
GET https://eubbc-digital.upb.edu/booking/api/reservation/?access_key=06a6a38af5a0-47c6-864e-616c19994aad&pwd=95QtRzQuDIju3bx
```

## Handling the Response

The booking API will return a *response* to the GET request, which will indicate whether the user has access to the laboratory at the specified time slot.

|Access Granted|Access Refused  |
|--|--|
|If the booking API returns information, it means that the user has a valid reservation, and thus the remote laboratory should allow control and access.  |If the Booking API returns an empty request, it means that the user does not have access, and the remote laboratory should block access.  |

With this in mind the laboratory owner can apply specific logic for its laboratory depending on the validity of the reservation