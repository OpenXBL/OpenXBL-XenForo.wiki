# Troubleshooting
This list is comprised of user-submitted issues that were since resolved. 

**Missing 'App' key.**

This means the claims request failed. It uses cURL and calls HTTPS using the latest certs. This means you need to make sure OpenSSL is up to date and PHP is using the most up to date cert. If you are using Windows and/or XAMPP try this quick fix here - http://stackoverflow.com/a/28869595. You will need to edit the curl call in library/OpenXBL/ControllerPublic/Register.php at line 320.