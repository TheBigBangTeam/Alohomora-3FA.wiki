# General mechanism used by Alohomora-3FA
![security_chart.svg](https://cdn.rawgit.com/an4cr0n/8e15f76aaced4ad75a4b2fad241edb57/raw/c12879f96af6150a80b53c8df3e7eb351b558724/security_chart.svg)

Chart created using [mscgen.js]( https://mscgen.js.org/), code used to generate [here](https://gist.githubusercontent.com/an4cr0n/b0c571a60c713ac7ada27f208227db5f/raw/6cdb0a1f90c40760501cd954d3db5ec36a5c5600/gistfile1.txt).

# Explanation of the image
## General case
In this section it will be explained the normal behaviour of the system and how the user has to interact with it.
* The user will arrive in front of the port. 
* The user has to pass the card in front of the RFID card reader. 
* The data will be sent to the remote server, which will control the validity. 
* Before unlocking the PIN authentication mechanism, the server will check if the user is enabled to enter at that time and at that day (time control). 
* The user will now type his personal PIN.
* The server will receive the data and check the validity and integrity.
<br />
If everything has been done correctly, the door will open, but only for a certain amount of time (see the door page for more information).
<br />

## Secondary cases
In this section all the non-standard cases will be listed and explained.
* If the RFID is invalid or incorrect, the system will immediately stop the authentication procedure and reset the last one. The user has to do from the beginning all the actions for the standard authentication.
* If the PIN is invalid or incorrect, the system will immediately stop the authentication procedure and reset the last one. The user has to do from the beginning all the actions for the standard authentication.