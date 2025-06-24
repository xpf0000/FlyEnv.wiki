## Questions and Answers

### Where is the application installed?

Windows:
* %ProgramFiles%\PhpWebStudy
* %ProgramFiles%\PhpWebStudy-Data
* %AppData%\PhpWebStudy
* %LocalAppData%\phpwebstudy-updater

### What directories can I add for backups?

Windows:
* %ProgramFiles%\PhpWebStudy-Data
* %AppData%\PhpWebStudy

### What is the default passwords for logging in to MariaDb and MySQL?

* Username: root
* Password: root

### Why can't PHP connect to remote machines using secure connections?
This is a commonly a problem with new PHP installations. Set that path to your CA certificates in php.ini:

Windows:
```ini
openssl.cafile=C:/Program Files/PhpWebStudy-Data/server/CA/cacert.pem
```