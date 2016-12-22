#Hallo und Herzlich willkommen im Wiki für den deutschen Compiler

Du hast dich sicherlich auf meinem Projekt-verlaufen, weil du programmieren lernen willst.
Ich werde dir helfen, programmieren zu lernen, davor muss ich aber ein bisschen 
Theorie mit dir durchmachen. (Ich bin selber Schüler, ich weiß, wie blöd das ist, aber ein 
Minimum ist notwendig!)

##Installation

Zuerst musst du Linux installieren! ACHTUNG! DABEI KANNST DU DEINEM COMPUTER (bei falscher behandlung) SCHADEN!!
Ich übernehme KEINE Haftung bei Sachschäden!
Willst du keine Risiken eingehen, probiere das ganze in einer Virtuellen Maschine 
So installierst du Linux in der Virtuellen maschine http://www.linux-community.de/Internal/Artikel/Print-Artikel/EasyLinux/2012/01/Linux-unter-Windows-mit-VirtualBox-nutzen

###Download

Willst du Linux auf deinem Computer installieren, muss du dir erst einmal unter http://www.ubuntu.com ein Abbild von Linux herunterladen! Lade die dazu die version x64 herunter. Sollte dein Computer-processor unter 32-BIT laufen, kann ich dir leider nicht helfen :(

###Stick bootfähig machen

Nun musst du dieses Abbild (ISO-Image) auf einen Stick brennen (brennen ist metaphorisch). Dafür benutzt du am besten das Programm YUMI. https://www.pendrivelinux.com/yumi-multiboot-usb-creator/

Lade es dir das Programm herunter, und führe es aus.

Am Anfang wirst du gefragt werden, ob du mit der Lizezs einverstanden bist 

![Die Lizenz wird abgefragt](http://1.bp.blogspot.com/-FAFtfkYupYU/UXg8MhBDpZI/AAAAAAAACGI/G_HEHzgzEM0/s1600/install1.PNG)

 Wähle bei dem Menu, wo du das Laufwerk einstellen kannst deinen USB-Stick (wähle den richtigen, im schlimmsten Fall sind alle deine Dateien weg!!!). Aktiviere den Haken mit 'USB-Laufwerk formatieren', damit dein USB-Stick geleert wird. 

Wähle bei Step 2 Ubuntu, und bei Step 3 die Datei, die du heruntergeladen hast. 

![Das Setup](http://1.bp.blogspot.com/-CzzxITgyY-M/VYyusENmwyI/AAAAAAAABNQ/lEX6h_9_Xh4/s1600/2015-06-26_084453.png)

Clicke nun auf 'Create'. 

HERZLICHEN GLÜCKWUNSCH! Du hast soeben zum ersten mal in deinem Leben einen USB-Stick bootfähig gemacht.

![](http://www.notebookcheck.com/fileadmin/Notebooks/News/_nc3/Tux.svg.png)

###Linux installieren

Nun heißt es, Linux zu installieren. Mit Linux installieren meine ich auf den Computer. 
Dazu musst du herausfinden, wie du in das Bootmedienmenu deines PC's reinkommst. Häufige Möglichkeiten (beim Hochfahren, bevor die Meldung "Windows wird gestartet")
sind: 

2x esc drücken, 2x f8, 2x f9, 2x f10, 2x f11 drücken.

Im Menü kannst du dann auswählen von welchem USB-Stick du starten willst. 

![Das Bootauswahlmenu](https://i.stack.imgur.com/xSqQs.jpg)

Wähle hier den USB-Stick aus, den du vorbereitet hast (Wenn du ihn nicht findest, probiere alle Geräte durch).
Hast du ihn richtig ausgewählt, sollte dich diese Bild (nach einem bisschen warten) begrüßen

![Ubuntu startup](http://i.stack.imgur.com/URzAF.png)

Bewege dich mit den Pfeiltasten durch das Menu, wähle den Eintrag 'Install Ubuntu', und drücke enter.

WOW! DU HAST ZUM ERSTEN MAL LINUX SELBST BENUTZT!

![](https://assets.ubuntu.com/v1/49a92ce6-install_1.jpg)

Dieses Fenster begrüßt dich nun Clicke (wenn nötig) auf Install Ubuntu. Folge die Schritte bis zu diesem Fenster:

![](http://pad2.whstatic.com/images/thumb/3/30/Install-Ubuntu-Linux-Step-7Bullet2.jpg/aid247048-728px-Install-Ubuntu-Linux-Step-7Bullet2.jpg)

Hier clickst 'du Linux neber Windows installieren'. 
Dadurch hast du die Möglichkeit Linux UND Windows nebeneinander zu benutzen (möchtest du Linux entfernen, was nicht erstrebenswert ist, kannst du dich nach diesem Tutorial richten! http://lifehacker.com/how-to-uninstall-windows-or-linux-after-dual-booting-508710422)

Nun wird alles heruntergeladen. Der Prozess dauert um die 30-50 Minuten. Danach hast du ein Linux neber deinem Windows. Fahre den PC herunter, und ziehe den USB-Stick heraus. Nun wird Windows automatisch Linux erkennen und dich beim Hochfahren fragen, welches Betriebssystem denn gestartet werden soll.

ACHTUNG: Dein USB-Stick mit Linux darf NICHT entfernt werden, bis der Computer heruntergefahren ist, da er sonst kaputt gehen kann (BZW die Dateien inkonsistent werden können.)

#Compiler startklar machen

Jetzt willst du natürlich sofort loslegen. Aber: da gibt es noch zwei Dinge:

##1 Den Compiler ausführbar machen 

Der Compiler und die Start-Datei muss ausführbar gemacht werden,  damit Linux sie als Programme erkennt... 
Dazu kannst du auf der Datei 'Compiler' rechtsklicken,  und 'Eigenschaften'  anklicken. Hier gehst du auf die Schaltfläche 'Rechte'. Hake den Punkt 'als Programm ausführen'  an,  und schliesse das Fenster.  Mache das gleiche für die Datei 'startCompiler. Sh'. 

##den Compiler starten

Damit der Compiler richtig startet,  musst du ihn mit der Datei 'startCompiler. Sh'  starten,  sonst wird nicht alles benötigte hecuntergeladen.   