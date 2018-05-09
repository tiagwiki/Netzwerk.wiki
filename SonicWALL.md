###   [1.  Sonicwall registrieren](#there_you_go)
###   [2.  Lizenzen manuell importieren](#there_you_go2)
###   [3.  Grundkonfiguration Sonicwall](#there_you_go3)
###   [4.  Interfaces Zonen DHCP](#there_you_go4)
###   [5.  Objekte](#there_you_go5) 
###   [6.  SSL/VPN](#there_you_go6)
###   [7.  Sonicwall LDAP User Import von Mac Server](#there_you_go7)
###   [8.  Sonicwall mit Gemalto Radius verbinden](#there_you_go_8)
###   [9.  Protokolle auswerten mit Netflow](#there_you_go9)
###   [10. Fernzugriff TIAG](#there_you_go10)
###   [11. Sonicwall Einstellungen für VoIP](#there_you_go11)
###   [12. NetExtender](#there_you_go12)

<br>
<br>
<br>

### <a name="there_you_go"></a>1.  Sonicwall registrieren 

<br>
<br>
<br>

### <a name="there_you_go2"></a> 2.  Lizenzen manuell importieren <br>
Es kann vorkommen, dass Lizenzen auf der Sonicwall nicht korrekt mit dem Portal synchronisiert werden. In diesem Fall müssen die Lizenzschlüssel manuell importiert werden. 
<br>
Gehe dazu ins mysonicwall Portal und öffne die Detailansicht der entsprechenden Firewall. Klicke anschliessend auf das Schlüsselsymbol bei der manuellen Lizenzenverwaltung.
<br>
BILD
<br>
Die Lizenzschlüssel werden in einem Hashwert angezeigt, der alle Lizenzen dieser Firewall enthält. Kopiere diesen Schlüssel.
<br>
BILD
<br>
Gehe anschliessend in der Sonicwall under System -> Licenses und kopiere den Schlüssel unten in das grosse Feld.
<br>
BILD
<br>
Kontrolliere anschliessend unter System -> Status ob die Lizenzen korrekt übernommen wurden.
<br>
BILD
<br>
<br>
<br>
<br>


### <a name="there_you_go3"></a>3.  Grundkonfiguration Sonicwall

<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go4"></a>4.  Interfaces Zonen DHCP

<br>
Neue Zonen konfigurieren/Regeln setzen.
Network -> Zone
<br>
![](C:\Users\hdz\Desktop\wikii\Bild.JPG)
BILD
<br>

Die Einstellungen Übernehmen.

Network -> Interfaces

<br>
BILD
<br>

Netzwerk deaktiviere dein WLAN und lasse Dir über DHCP UBS ETH. eine entsprechende IP zuweisen


Add Interface-> Gaeste_Wlan

<br>
BILD
<br>
BILD
<br>


<br>
<br>


### <a name="there_you_go5"></a>5.  Objekte

<br>
Network -> Adress Objects -> Add
<br>
Wähle die nun benenende Zone aus und denTyp/bennen den Host.
<br>
BILD
<br>
Test Übung für Objekte einer Gruppe hinzuzufügen.
Erstelle zuerst ein Objekt : network -> services ....Maske ausfüllen mit den gewünschten Anforderungen
 - ,mit ok bestätigen

<br>
BILD
<br>
Erstellen einer Service Group.
Network -> Services -> Service Groups.....Maske Ausfüllen.....Service Objekte Auswählen(hier z.B ->FTP ->)
,mit ->ok Bestätigen

<br>
BILD
<br>
<br>

### <a name="there_you_go6"></a>6.  SSL/VPN

<br>
Network -> Adress Objects -> Add <br>

Erstelle DHCP/SSL/VPN  <br>

Zone Auswählen <br>

Type = Range <br>

Start und Stop IP Angeben <br>
<br>
BILD
<br>
DHCP/SSL/VPN Menue Anpassen
<br>
BILD
<br>
BILD
<br>

DNS Server kann zusätzlich Angegeben <br>
Einstellungen Anpassen siehe Bild <br>
<br>
BILD
<br>
<br>

### <a name="there_you_go7"></a>7.  Sonicwall LDAP User Import von Mac Server

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go8"></a>8.  Sonicwall mit Gemalto Radius verbinden

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go9"></a>9.  Protokolle auswerten mit Netflow

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go10"></a>10. Fernzugriff TIAG

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go11"></a>11. Sonicwall Einstellungen für VoIP

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### <a name="there_you_go12"></a>12. NetExtender

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
