#Was ist eigentlich ein Compiler?
 
Bevor wir anfangen zu programmieren, solltest du wissen, was ein Compiler ist. 
Solltest du das schon aus anderen Büchern kennen, kannst du diese Etappe getrost überspringen :)

##Wer hat den ersten Compiler programmiert?

Der Legende nach hat Bill Gates sein Unternehmen mit einem Compiler gegründet. Damals noch BASIC. 
Davor musst man seinen Computer mit Stromsignalen programmieren. Das war natürlich sehr anstrengend, weshalb schnell die Assemblersprache establiert wurde, die allerdings immernoch ungünstig war. Letztendlich sind Compiler (High-Level-Sprachen) viel komfortabler, weshalb sie fast ausschließlich in der Softwareindustre eingesetzt werden.

##Gibt es noch etwas anderes ausser Compiler?
Klar gibt es das! Eine Liste davon:

1) Binär (sehr unleserlich)
2) Assembler (basiert auf Assembler)
3) Interpretiert Sprachen (ist, gerade bei Graphikausführungen, langsamer. Java ist ein Beispiel für eine 
interpretierte Sprache)

Solltest du lieber einen Interpreter benutzen wollen, der auch auf deutsch programmierbar ist (das Projekt, das ich letztes Jahr geführt habe), kannst du die Seite http://www.sites.google.com/site/gerInterpreter

##Wie funktioniert denn mein Compiler?

Ich habe meinen Compiler auf Assembler basiert. Das bedeutet: der herausgegebene Code ist Assembler, also Binär-basiert. Danach benutze ich die Linux Standartwerkzeuge, um das ganze in ausführbaren Code umzuwandeln.

Hier ist also die Schwierigkeit, bei Assembler die Speicheradressen im RAM (Read-Only-Memory) richtig anzusprechen und 
dementsprechend zu verarbeiten. 

Im Fenster kannst du unten rechts ein Textfeld sehen. Dieses gibt den Assemblercode aus, falls du dich fragst, wie das Funktioniert :)

#Warum kannst du das ganze nicht für Windows 'freischalten'?

Windows und Linux haben eine grundsätzlich andere System-architektur (Kernel-Architektur)
Linux verwendet die System-call Methode, bei der bestimmte Werte in den Ram geschoben werden, und das 
System praktisch einen 'Anruf' kriegt. 
Windows benutzt die progStart Methode, bei der ganz bestimmte Programme gestartet werden. 

Assembler unter Windows ist grundsätzlich schwerer, da diese Programme seit langem nicht mehr optimiert wurden. Warum auch? Unter Windows wird das Konsolenfenster fast nie benutzt.

#Darf ich mitprogrammieren an deinem Compiler?

Falls du dir diese Frage gestellt hast: JA, du darfst. Allerdings erst, wenn ich den Jugend-Forscht wettbewerb beendet habe, da die anderen sonst einen unfairen Nachteil hätten. Bis dahin werden ALLE (!!!) eingeschickten Änderungen direkt gelöscht. 

Über Beispielprogramme unter wittmaxi@outlook.de und Fehlermeldungen freue ich mich grundsätzlich aber immer :)