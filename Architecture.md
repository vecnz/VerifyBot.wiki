# Architecture of the Verification system.

This system was built with privacy and security in mind so if you have any suggestions or issues please raise a github issue so we can improve the service.

## Username Storage
Usernames are stored in a mySQL database linked to a single Discord ID. The username is encrypted using a provided public key with the corresponding private key stored offline by VEC.

## Duplication Detection
A seperate table is used for duplication detection. A one way hash of the student username is stored which can then be used to compare for future verification attempts to stop duplicate or alt accounts.


![Security Overview](https://cdn.discordapp.com/attachments/869365712299364363/951729317820395520/Untitled_Diagram.drawio.png)