phpinfo.php Datei ausführen
alles kopieren

https://xdebug.org/wizard --> auf dieser Seite einfügen
danach ausführen
die dll installieren
dann dort hin kopieren wo es steht
alte dll datei löschen
neue umbenennen

ini datei updaten:
[XDebug]
xdebug.remote_enable=1
xdebug.remote_autostart=1
zend_extension = "C:\xampp\php\ext\php_xdebug.dll"

apache server neu starten

