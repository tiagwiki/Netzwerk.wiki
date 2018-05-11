<img width="948" alt="bild1" src="https://user-images.githubusercontent.com/39080801/39910364-3ca65d7a-54f7-11e8-9904-ca285e7d2fff.png">

<br>

##   [1.  Sonicwall registrieren](#there_you_go)
##   [2.  Lizenzen manuell importieren](#there_you_go2)
##   [3.  Grundkonfiguration Sonicwall](#there_you_go3)
##   [4.  Interfaces Zonen DHCP](#there_you_go4)
##   [5.  Objekte](#there_you_go5) 
##   [6.  SSL/VPN](#there_you_go6)
##   [7.  Sonicwall LDAP User Import von Mac Server](#there_you_go7)
##   [8.  Sonicwall mit Gemalto Radius verbinden](#there_you_go8)
##   [9.  Protokolle auswerten mit Netflow](#there_you_go9)
##   [10. Fernzugriff TIAG](#there_you_go10)
##   [11. Sonicwall Einstellungen für VoIP](#there_you_go11)
##   [12. NetExtender](#there_you_go12)

<br>

<img src="https://www.teleinformatik.ch/wp-content/uploads/2016/03/logo-h40.jpg">

Bild
![](https://i0.wp.com/edtechchris.com/wp-content/uploads/2017/02/firewall.png?resize=563%2C353)

<br>

<img width="948" alt="bild" src="https://user-images.githubusercontent.com/39080801/39910314-fd3667d4-54f6-11e8-800d-f0c8ddbadc09.png">

<br>
<br>
<br>

## <a name="there_you_go2"></a> 2.  Lizenzen manuell importieren <br>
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


## <a name="there_you_go3"></a>3.  Grundkonfiguration Sonicwall

<br>
<br>
<br>
<br>
<br>
<br>
<br>

## <a name="there_you_go4"></a>4.  Interfaces Zonen DHCP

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


## <a name="there_you_go5"></a>5.  Objekte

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

## <a name="there_you_go6"></a>6.  SSL/VPN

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

## <a name="there_you_go7"></a>7.  Sonicwall LDAP User Import von Mac Server

<br>

### Setup the SonicWALL for Open Directory 

<br>
* Go to Users > Settings. <br>
* Change the authentication method to “LDAP + Local Users” and click the Configure button. <br>
* Use the following settings:<br>
* * Settings tab<br>
* * Name or IP address: (your LDAP server’s IP)<br>
* * Port Number: (leave alone)<br>
* * Server Timeout: 10 seconds<br>
* * Anonymous login: checked<br>
* * Protocol version: LDAP version 3<br>
* * Use TLS (SSL): checked<br>
* * Send LDAP ‘Start TLS’ request: unchecked<br>
* * Require valid certificate from server: unchecked<br>
* * Local certificate for TLS: None (I tried importing a self-signed CA cert but it doesn’t show up, not sure why. 
    Actually nothing shows up here.)<br>
* * (Definitely you’ll want to import your self-signed cert. It’s in the main sidebar under Certificates.)<br>
* * Schema tab<br>
* * LDAP Schema: User defined<br>
* * User object class: posixAccount<br>
* * Login name attribute: uid<br>
* * Qualified login name attribute: uid<br>
* * User group membership attribute: (empty, only Active Directory uses this field)<br>
* * Framed IP address attribute: (empty, it has something to do with assigning a pre-defined IP address to VPN users)<br>
* * User group object class: posixGroup<br>
* * Member attribute: memberUid<br>
* * User ID radio button: checked<br>
* * Directory tab<br>
* * (NOTE: I’m going to use examples here.)<br>
* * Primary domain: dc=servername,dc=clientname,dc=com<br>
* * Example: dc=loopy,dc=limericks,dc=lan<br>
* * User tree for login to server: (empty, not needed for anonymous login)<br>
* * Trees containing users: cn=users,dc=servername,dc=clientname,dc=com<br>
* * Example: cn=users,dc=loopy,dc=limericks,dc=lan<br>
* * Trees containing user groups: cn=groups,dc=servername,dc=clientname,dc=com<br>
* * Example: cn=groups,dc=loopy,dc=limericks,dc=com<br>
* * ANOTHER NOTE: If you get an error about an LDAP schema mismatch, check the Primary Domain field. Either you should be 
    using all DN-style syntax (e.g. cn=groups,dc=limericks,dc=com) or all AD-style syntax (e.g. limericks.com/Groups). 
    Otherwise you’ll get this error if your fields are inconsistent.<br>
* * LDAP Users tab<br>
* * Allow only users listed locally: unchecked<br>
* * User group memberships can be set locally by duplicating LDAP user names: unchecked<br>
* * Default LDAP User Group: Everyone (but you can change depending on your security policy. I use Everyone because it’s 
    nice and restricted.)<br>
* * NOTE: At this point, assuming you’ve applied the previous settings, when you click the Import User Groups button, you 
    should see your OD groups.<br>
* * Import the desired groups. I made a group in Workgroup Manager called “VPN Users” (shortname: vpnusers) and imported 
    it, along with OD Admins (shortname: admin) with this box. Just the two groups.<br>
* * LDAP Relay tab<br>
* * We ignore this tab.<br>
* * Test tab<br>
* * Enter the shortname of a user in OD, as well as their OD password. When you hit Test, you should receive a response.<br>
* * If you’ve defined groups correctly you’ll get a “Member of:” line with the groups they’re a member of (if any). I 
    don’t think domain users will count.<br>
* Add privileged groups (e.g. vpnusers, admin) from your OD to your SonicWALL if you haven’t already. See the LDAP Users 
  tab instructions above.<br>
* Edit your Group VPN policy to allow users in group “vpnusers” access to the VPN.<br>
* * Open your Group VPN policy (VPN > Settings > edit Group VPN policy)<br>
* * Click the Advanced tab.<br>
* * Require Authentication of VPN Clients via XAUTH: checked<br>
* * User Group for XAUTH Users: vpnusers (this is the group I made in Workgroup Manager; obviously just choose the one 
    that will contain only people you want to have VPN access.)<br>
* * NOTE: What this basically does is only allow members of the group “vpnusers” to be seen by the SonicWALL’s XAUTH 
    system. If someone isn’t a member of “vpnusers,” and they try to connect with the right PSK and their OD credentials, 
    they’ll get a nice “XAUTH authentication failed” message, just as if you had deleted their local account on the 
    SonicWALL.<br>
* Verify the SonicWALL groups are fine.<br> 
* * Go to Users > Local Users and expand All LDAP Users. You’ll see two users: “Everyone” and “Trusted Users.” Edit each 
    one:<br>
* * “Everyone” > VPN Access tab. There should be no entries under the Access List.<br>
* * “Trusted Users” > VPN Access tab. The Access List should have Firewalled Subnets in it. (Or whatever you’d like to 
    restrict them to.)<br>
* Test.<br>

### VPN Client for OS X<br>

This is outside the scope of this article, but I have had very good luck with the freeware IPSecuritas client, from Lobotomo Software. It’s an IPSec VPN client that supports XAUTH, which the SonicWALL uses.<br>

### IPSecuritas Settings – just to get you started<br>


Life will be much easier if you use the following settings in IPSecuritas’ Options tab when connecting to the SonicWALL:
Checked: IPSec DOI, SIT_IDENTITY_ONLY, Initial Contact, Local IP in Remote Network, Generate Policy, Request Certificate, Verify Certificate, Send Certificate, Unique SAs, IKE Fragmentation
Unchecked: Verify Identifier, Enable MODE_CFG, Disable collision check, Support Proxy, Passive, Enable Connection Check
NAT-T should be set to Disable.
<br>
<br>
<br>

## <a name="there_you_go8"></a>8.  Sonicwall mit Gemalto Radius verbinden

<br>

### Radius Client im Gemalto Portal erfassen

<br>
Gehe im Gemalto Portal auf Virtual Servers -> COMMS -> Auth Nodes
<br>
BILD
<br>
Klicke auf ADD
<br>
BILD
<br>
und erstelle einen neuen Radius Client (Firewall, etc.) . Kopiere dir das generierte Passwort für später weg.
<br>
BILD
<br>
Anschliessend wird der eben hinzugefügte Node angezeigt. PS: In blau werden dir die zuständigen Radius Server angezeigt. Kopiere auch diese Informationen für später weg.
<br>
BILD
<br>

### Radius auf der Firewall erfassen

<br>
Erstelle zwei neue Adressobjekte
<br>
BILD
<br>
Erstelle nun eine neue Firewall Regel von WAN zu WAN
<br>
BILD
<br>
Anschliessend geht es bei den Benutzern weiter. Konfiguriere den Radius Server auf dem Security Gateway 😉. 
<br>
BILD
<br>
Gib anschliessend die Radius Server und das vorher wegkopierte Shared Secret ein
<br>
BILD
<br>
Und passe gegebenfalls die Gruppeneinstellungen an. 
<br>
BILD
<br>
Kontrolliere anschliessend, das die Radius Benutzer auch wirklich in der SSL-VPN Gruppe drin sind und Zugriff auf die entsprechenden Netzwerkressourcen haben.
<br>
BILD
<br>
<br>

## <a name="there_you_go9"></a>9.  Protokolle auswerten mit Netflow

<br>
Wichtig: NetFlow verbrauch auf der Firewall und auf der Remote Probe viel Rechenleistung und Bandbreite. Nich über VPN verwenden!!!
<br>

### Voraussetzung

* Sonicwall mit Lizenzierten AppFlow Service<br>
* Remote Probe mit Windows Firewall Port 2055 geöffnet
<br>

### 1. Sonicwall Konfiguration

<br>
Öffne den Verzeichnisbaum AppFlow -> Flow Reporting und gehe auf den Reiter External Collector. Aktiviere den Collector und gib die IP Adresse und den Port der Remote Probe an, die diese Daten empfängt. Protokoll: UDP!
<br>
BILD
<br>

### 2. Remote Probe <br>

Konfiguriere den NetFlow Connector auf der Remote Probe. Hier gehts zur Anleitung. <br>

### 3. Messen <br>

Der Netflow Sensor sammelt nun alle Daten ein, die die Firewall passieren.
<br>
<br>

## <a name="there_you_go10"></a>10. Fernzugriff TIAG

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## <a name="there_you_go11"></a>11. Sonicwall Einstellungen für VoIP

### Inhalt

<br>
1. Generelle Einstellungen
<br>
2. Ext. VoIP Provider
<br>
3. Intern VoIP oder separate VoIP Zone

<br>

### 1. Generelle Einstellungen

<br>
VoIP -> Settings konsistentes NAT aktivieren
<br>
BILD
<br>
Firewall Settings -> BWM -> Bandwith Management Type -> Advanced
<br>
BILD
<br>
Firewall -> Bandwith Objects erstelle ein neues Bandbreitenobjekt entsprechende der benötigten Bandbreite. Faustformel ist 200kbps pro Sprachkanal als Garantierte Bandbreite und x1.5 für den maximalen Durchsatz.
<br>
BILD
<br>
Network -> Address Objects erstelle Adressobjekte für die SIP Server gem. Liste der jeweiligen Anbieter.
<br>
BILD
<br>
Network -> Address Groups fasse die Adressobjekte in eine Gruppe zusammen
<br>
BILD
<br>
Network -> Service Objects erstelle Serviceobjekte für die SIP Server gem. Liste der jeweiligen Anbieter.
<br>
BILD
<br>
Network -> Service Groups fasse die Adressobjekte in eine Gruppe zusammen
<br>
BILD
<br>

### 2. Ext. Provider und Trunk

<br>
Firewall -> Access Roules erstelle eine WAN zu LAN  Firewallregel für den SIP Provider
<br>
BILD
<br>
BILD
<br>
BILD
<br>

### 3. Intern VoIP oder separate VoIP Zone

<br>
Firewall -> Access Rules erstelle eine VPN zu LAN  und LAN zu VPN Firewallregel auf beiden Seiten des VPNs!!
<br>
BILD
<br>
BILD
<br>
Bandbreiten Beschränkung nur auf einer Firewall Regel aktivieren!!!!
<br>
BILD
<br>
<br>

## <a name="there_you_go12"></a>12. NetExtender

### NetExtender 8.6.260 (Bug)

<br>

Mit der NetExtender-Version 8.6.260 kann es unter Windows 10 vorkommen, dass der NE nach der Installation beschädigt ist. Folgende meldung erscheint:<br>
"Damaged version of net extender detected on your system. Please re download net extender."

<br>

Dieses Problem wird wahrscheinlich durch ein fehlhaftes Zertifikat des Installationmediums verursacht. Dies verursacht, dass die Treiber für den virtuellen VPN Adapter nicht ordnungsgemäss installiert werden.

<br>

Ich hatte hier das Problem, dass nach der Beschädigung sich der NetExtender nicht deinstallieren lies. Der Support der SonicWall hat mir den NE Cleaner zur verfügung gestellt. Dieser soll angeblich alle Einträge & Verzeichnise von bereinigen. Bei mir hat dies jedoch nicht genützt. Während der Deinstallation via Systemsteureung -> Software hat sich der der Windows Explorer aughängt. Mit dem Task Manager musste dieser neugestartet werden. Dies hatte den Nachteil, dass die Deinstallation nie vollendet wurde. 

<br>

Lösung: 

<br>

Ich musste die Installation der Version 8.6.260 nochmals ausführen und danach die Option "Uninstall" ausführen. Dann war der NetExtender nicht mehr auf dem Computer installiert. 

<br>

Danach kann die Version 8.6.263 installiert werden. ACHTUNG: Dies ist keine offizeille Version, welche man im Moment unter my.sonicwall.com herunterladen kann. Deshalb sollte diese Version nur genutzt werden, wenn die obenstehende Fehlermeldung erscheint.

<br>
<br>
