# Welcome to the OpenXBL for XenForo wiki!

OpenXBL is an unofficial RESTful Xbox Live API for the masses.

****Installation
1) upload the contents of the 'upload' folder to the root directory of XenForo
2) modify 'openxbl.php' and change 'YOUR-XENFORO-URL.COM' with your web address
3) go to XenForo admin panel and install the XML file
4) go to Home > Options > OpenXBL and enter your Application Key

You're all set!

****Troubleshooting
This list is comprised of user-submitted issues that were since resolved. 

Missing 'App' key.
This means the claims request failed. It uses cURL and calls HTTPS using the latest certs. This means you need to make sure OpenSSL is up to date and PHP is using the most up to date cert. If you are using Windows and/or XAMPP try this quick fix here - http://stackoverflow.com/a/28869595.
