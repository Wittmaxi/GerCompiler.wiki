#Variablen. Kann man das essen?
Grundsätzlich NEIN: Variablen können mit Kontainern gleichgesetzt werdenn, die einen Wert enthalten, der später aufgerufen wird.   

Wichtig ist zu wissen, daß es in meiner Programmiersprache zwei Arten von Variablen gibt. 

1) Text-Variablen, enthalten Texte und dürfen nicht länger als 255 Zeichen sein.
2) Zahl-Variablen, enthalten Zahlen und dürfen nur MAXIMAL 9-Stellige Ziffern enthalten. 

Wie kann ich jetzt eine Variable anlegen?
Nun, erstmal muss ich den Befehl 

```
neuevariable ()
``` 

aufrufen. In diesen schreibe ich zuerst den Namen der Variable und dann den Wert. 

Text müssen in Hochstrichen stehen und können nicht durch '+' verbunden werden. 
Zahlen, dagegen, dürfen NICHT in Hochstrichen stehen.

```
neuevariable (Hallo = "HALLO, WELT")
neuevariable (pi = 3)
```
Zahlvariablen dürfen keine Kommata enthalten!

Variablen schreiben geht einfach. Es muss einfach nur der Name der Variable in den Befehl schreiben ()
geschrieben werden. 

```
schreiben (Hallo + nzeile)
```

ACHTUNG: Wegen eines ASCII-Bugs können Zahl-Variablen NICHT ausgegeben werden :(