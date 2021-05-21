# How does it work?

- Image-URL:  http://localhost:5000/plugin/SpoolManager/generateQRCode/6
- Generate Image via: https://note.nkmk.me/en/python-pillow-qrcode/
- QR-Code include this url: http://localhost:5000/plugin/SpoolManager/selectSpoolByQRCode/6
- ScanQR --> /selectSpoolByQRCode/6 is called --> 
- Spool is selected -> redirection to http://localhost:5000/#tab_plugin_SpoolManager-spoolId6
- SpoolEditDialog is shown

