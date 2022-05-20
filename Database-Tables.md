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
Secondary Name   1 | String
Secondary Name   2 | String
Phone Number | String, non-null
Password | Non-null, Encrypted   password (String?), length > 8, < 256
Username | Non-null,   String
Email | Non-null,   String containing “@”
Salt | Non-null, Salt   (String?)

Reservation |  
-- | --
Id | Non-null, unique,   long
ReservationHolder | UserAccount
Time/Date | LocalDate,   non-null
Number of   Guests | Non-null, int
Status | enum {Pending, Confirmed, Arrived, Cancelled, Completed}



<!--EndFragment-->
</body>

</html>


<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<!--EndFragment-->
</body>

</html>
