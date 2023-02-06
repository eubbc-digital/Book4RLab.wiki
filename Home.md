# Guide to Use Book4RLab

Book4RLab is a booking system that allows instructors to create and manage laboratories, kits, and time frames for their students. The following is a step-by-step guide to use the platform:

## 1. Invitation

The instructor is invited to the Book4RLab platform through an email that contains the login credentials, including a username and password. The email serves as an invitation to access the platform and manage their virtual laboratories and kits for their students.

## 2. Login

Once instructors have received their login credentials, they can log in to the platform by accessing the [login page](https://eubbc-digital.upb.edu/booking/access) and entering their username and password.

![Login](https://user-images.githubusercontent.com/38376066/217105933-f67f5bb3-5d5e-4244-9b3e-e4050730e63e.png)

## 3. Create a Laboratory

Upon logging in, the instructor will have access to the main page that contains a side navigation bar with several options, including the "Laboratories" button. 

![Main page](https://user-images.githubusercontent.com/38376066/217112128-c3306437-eaab-4fa7-8fd1-05057c83c2a7.png)

Upon clicking on this button, the instructor will be taken to a table that displays a list of all the laboratories that they have previously created.

![Laboratories](https://user-images.githubusercontent.com/38376066/217112159-5c273699-616f-47b1-9803-eebc48821b50.png)

To create a new laboratory, the instructor can click on the plus button and fill in the necessary information such as the laboratory name and description. URL field is your own remote lab URL. After saving the information, the table of laboratories will update to reflect the newly created laboratory.

![Register lab](https://user-images.githubusercontent.com/38376066/217112246-31ff8d4c-e775-49da-88a5-9b39c19cb2b1.png)

## 4. Create a Kit

After creating the laboratory, the instructor can associate this with a kit by clicking on the association button that is in each row of the table of laboratories. This redirects to a new table of “Kits” in which the tutor can create, update or delete an associated kit.

![Kits](https://user-images.githubusercontent.com/38376066/217112965-8c2e954b-33e9-4820-ad6c-3a635cd54eef.png)

A kit represents an instance of the remote lab, allowing the instructor to replicate the laboratory multiple times. To create one, the instructor has to click on the plus button and specify the details such as the kit name and its description. After clicking on the button “Save”, this table will update.

![Kits 2](https://user-images.githubusercontent.com/38376066/217113027-db1ff3f3-25d7-4cb5-a113-42542f1690ba.png)

![Kit list](https://user-images.githubusercontent.com/38376066/217113061-ce265a9b-784e-4c30-920f-2bc999899c4f.png)

## 5. Add a time frame

A time frame allows instructors to create several booking slots in a range of dates and hours for their students. The time frame is assigned to a kit, and there is an assignment button on the table of kits. 

![Kit list](https://user-images.githubusercontent.com/38376066/217113653-3275646c-414f-4622-b56b-f40260efb4b4.png)

Upon clicking on this button, the instructor will be taken to a list of time frames for the selected kit.

![Time frames](https://user-images.githubusercontent.com/38376066/217113153-3c8bdbe2-c702-443b-986d-6baaef2de0c5.png)

The instructor can then click on the plus button to specify the start date, end date, start hour, end hour, and duration of each slot to create bookings.

![Time frame 2](https://user-images.githubusercontent.com/38376066/217113412-bfcb0413-217a-480f-ae74-a59b3be4c29d.png)
![Time frames list](https://user-images.githubusercontent.com/38376066/217113452-041a45b6-14c4-4656-9466-8dc8643a32fb.png)

## 6. Privacy Setting

The instructor can choose whether the laboratory is private or not by selecting the privacy setting option.

## 7. Booking

Once the laboratory and kit are set up, students can book a session (booking) by selecting the desired date and time.

Each booking will have an associated URL with an access_key and pwd, used to verify access.

Example of URL: 
```
https://www.remote-lab.edu/access_key=06a6a38a-f5a0-47c6-864e-616c19994aad&pwd=95QtRzQuDIju3bx
``` 

A single booking object stores the following data:

```
Booking Model
start_date: datetime
end_date: datetime
available: boolean
public: boolean
access_id: UUIDField
password: string
owner: int
reserved_by: int
kit: int
timeframe: int
registration_date: datetime
last_modification_date: datetime
``` 

## 8. Integrate verification with Booking API in your remote lab implementation

Follow the instructions in the next [section](https://github.com/eubbc-digital/Book4RLab/wiki/How-to-integrate-Book4RLab) of the wiki.

If you have some question, please contact us: booking.lab.upb@gmail.com