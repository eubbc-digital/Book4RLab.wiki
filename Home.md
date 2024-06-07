# Guide to Use Book4RLab

Book4RLab is a booking system that allows instructors to create and manage laboratories, equipments, and timeframes for their students. The following is a step-by-step guide to use the platform:

## 1. Sign Up

Every person can sign up and create an account for Book4RLab after verifying its email.
If you are a teacher, you can request an instructor account to the administrator via the support email address [upbremotelabs@gmail.com](upbremotelabs@gmail.com). An instructor account will let you manage your own remote laboratories.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/ea3b64fe-03d2-4485-a640-492edccfaaf1" alt="Sign Up Dialog"/>
</p>


## 2. Login

You can log in to the platform by accessing the [login page](https://eubbc-digital.upb.edu/booking/access) and entering their username and password.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/53ebb3c3-424b-4f2e-ad27-bbf58dfc130b" alt="Log In Dialog"/>
</p>

## 3. Create a Laboratory

Upon logging in, the instructor will have access to the main page that contains a navigation bar with several options, including the "Laboratories" button. 

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/150aaf07-bf11-4563-82ca-0494e83636e7" alt="Homepage"/>
</p>

Upon clicking on this button, the instructor will be taken to a table that displays a list of all its laboratories.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/4f83a303-845d-4d9d-a33a-fec8ed7457e7" alt="List of Laboratories"/>
</p>

To create a new remote laboratory, the instructor can click on the plus button and provide the necessary information, including:
* Name
* Instructor
* University
* Course
* Representative image (Optional)
* URL pointing to the remote laboratory
* Description
* Visibility of the laboratory
* Notification preference for booking placements
* List of allowed emails for session booking.

Laboratory Registration Dialog (Part 1)            | Laboratory Registration Dialog (Part 2)
:-------------------------:|:-------------------------:
![05_register_laboratory1](https://github.com/eubbc-digital/Book4RLab/assets/81981552/da8c5fc6-2466-4956-82ac-70537a2c6cc0)  |  ![05_register_laboratory2](https://github.com/eubbc-digital/Book4RLab/assets/81981552/0cdfec51-c3d0-4c08-9be5-8da2e10da288)

After saving the information, the table of laboratories will update to reflect the newly created laboratory.

The instructor can update laboratory information at any time and provide additional content specifically for the laboratory

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/57e131ca-7d15-4e69-8e13-7d947bbc426a" alt="Laboratory Content"/>
</p>

## 4. Create Equipments

An equipment represents an instance of the remote laboratory, allowing the instructor to replicate the laboratory multiple times.
The instructor can associate this laboratory with equipment by clicking on the association button that is in each row of the table of laboratories.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/957208a8-df79-4d58-b318-a09c24f82fd3" alt="Equipment Assignment"/>
</p>

This redirects to a new table of “Equipment” in which the instructor can create, update or delete an associated equipment.
All laboratories must have at least one equipment.

To create one, the instructor has to click on the plus button.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/84fd03ad-a1e4-494b-9792-25f167ce6a7a" alt="List of Equipments"/>
</p>

This will open a dialog where the instructor must specify details such as the equipment name, description, and the maximum number of bookings allowed per student.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/706982bc-19cf-46f3-b408-0f2cf0d78c0a" alt="Register Equipment"/>
</p>

After clicking on the button “Save”, this table will be updated.

## 5. Create Timeframes

A time frame allows instructors to create several booking slots in a range of dates and hours for their students. The time frame is assigned to equipment, and there is an assignment button on the table of equipment.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/e4b2c7a4-3493-4aed-9e9c-3d1ef80063cf" alt="Timeframe Assignment"/>
</p>

Upon clicking on this button, the instructor will be taken to a list of timeframes for the selected equipment.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/ece52806-1fa5-48e2-933f-917fedb0a51d" alt="List of Timeframes"/>
</p>

The instructor can then click on the plus button to specify the start date, end date, start hour, end hour, and duration of each slot to create bookings.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/af1e7f48-22b4-4b45-9577-ceba04a1526a" alt="Register Timeframe"/>
</p>

## 6. Booking a session

Once you have set up a timeframe, just click on "New Booking" and choose the laboratory associated with the timeframe.
Each laboratory is equipped with an indicator to denote the availability of timeframes.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/491b8173-a911-45dd-9514-127b03eb1c0c" alt="Laboratory Status"/>
</p>

After clicking in the "MORE INFO >>" the user can visualize the laboratory content. And can also book a session clicking in the "BOOK >>" button.

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/16ebf6f3-b613-4d1c-a4ca-2c29f0f962e2" alt="Laboratory Content"/>
</p>

Then, the available reservations will be displayed:

<p align="center">
  <img src="https://github.com/eubbc-digital/Book4RLab/assets/81981552/d3805bb1-60d8-478d-9124-12efe261e475" alt="Booking Page"/>
</p>

## 7. Booking Information

Once the laboratory and equipment are set up, students can book a session (booking) by selecting the desired date and time.

Each booking will have an associated URL with an ***access_key*** and ***pwd***, used to verify access.

Example of URL: 
```
https://www.your-remote-lab.edu/?access_key=06a6a38a-f5a0-47c6-864e-616c19994aad&pwd=95QtRzQuDIju3bx
``` 

A single booking object stores the following data:

```
Booking Model

[
    {
        "id": int,
        "start_date": datetime,
        "end_date": datetime,
        "available": boolean,
        "public": boolean,
        "access_key": uuid_field,
        "password": string,
        "reserved_by": {
            "name": string,
            "last_name": string,
            "email": string
        },
        "equipment": {
            "name": string
        }
    }
]
``` 

## 8. Book4RLab - Remote Laboratory Integration

Follow the instructions in the next [section](https://github.com/eubbc-digital/Book4RLab/wiki/How-to-Integrate-Book4RLab) of the wiki.

If you have some question, please contact us: [upbremotelabs@gmail.com](upbremotelabs@gmail.com)