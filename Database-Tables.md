DataBase

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

</head>

<body lang=EN-US style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->



UserAccount|  
-- | --
Id | Non-null,   unique, long
Primary Name | String,   non-null
Phone Number | String, non-null
Password | bcrypt format
Email | unique,  String containing “@”

Reservation |  
-- | --
Id | Non-null, unique,   long
ReservationHolder | long (UserAccount by Id)
Time/Date | String,   non-null
Number of   Guests | Non-null, int
Status | enum {Pending, Confirmed, Arrived, Cancelled, Completed}
ReservationName | String, non-null
ReservationNumber | String, non-null



<!--EndFragment-->
</body>

</html>


<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<!--EndFragment-->
</body>

</html>
