DataBase

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

</head>

<body lang=EN-US style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->



User|  
-- | --
Id | Non-null,   unique,   Auto-Generated,   long
Primary Name | String,   non-null
Password | bcrypt format
Email | unique,  String containing “@”
Reservation | Reservations(... ... ... ... ... ...)

Reservation |  
-- | --
Id | Non-null,   unique,   Auto-Generated,   long
Time/Date | String,   non-null
Number of   Guests | Non-null, int
Status | enum {Pending, Confirmed, Arrived, Cancelled, Completed}
ReservationName | String, non-null
ReservationNumber | String, non-null

Role |
-- | --
ROLE_USER | Non-null, unique, enum
ROLE_ADMIN | Non-null, unique, enum

<!--EndFragment-->
</body>

</html>


<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<!--EndFragment-->
</body>

</html>
