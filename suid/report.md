System byl napaden kvuli tomu, ze /usr/bin byl writeable directory (mohly se tam pridat binarky)
Prikaz sysreport uzival absolutni cestu /usr/bin/id, takze byl vpohode
Vymenila jsem tedy /usr/bin/id za C soubor, ktery mi precetl file /home/spravce/.flag
Rozdil mezi UID a EUID je, ze UID je id uzivatele, a EUID je nastavitelny id, typicky pouzivany na spousteni priviliged binarek jako mount, umount, passwd, su, ...
Ja bych zakazala write permission na /usr/bin :>
