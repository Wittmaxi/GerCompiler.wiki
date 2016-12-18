#Teile und herrsche! (Divide et Impera)

-Dieser Spruch ist in der Informatik genauso wichtig, wie "Daten sind erst existent, wenn sie dreimal gespeichert wurden".

Aber was bedeutet er nur? Stelle dir vor, du musst einen Therm lösen. 

was kannst du besser verstehen?

3+5*8+(-3) = ?

oder

3+40-3 = 40 = ?

Genau HIER setzt der Spruch von oben an. Indem wir Funktionen kreiren, die uns ein Ergebniss liefern, können wir viel einfacher solche Berechnungen durchführen. 


##Aller Anfang ist schwer, Funktionen sind leicht
Funktionen zu verstehen ist sehr einfach. Momentan befinde ich mich ironischer Weise in der Vorbereitungsphase zu 
einer Mathearbeit zu genau diesem Thema. 
Doch wie geht mein Compiler damit um?

Zuerst müssen wir ihm sagen, dass diese Funktion irgenwo auftreten wird. Dazu müssen wir (zusammen mit den Variablen
ganz oben im Programm-code) einen Prototypen definieren. 

 Das geht so:

```

prototyp (hallowelt)

```


Jetzt weiß unser Compiler, dass es diese Funktion geben wird. 
Einen unterschied zu den meisten Programmiersprachen bildet meine darin, dass
Variablen von überallher verändert und abgerufen werden. Deshalb gibt es keine Parameter zu Funktionen in meinem Compiler.

Jetzt, wo wir die Funktion angekündigt haben, müssen wir sie nun auch in dem Programmcode auch erfüllen. 

Dazu müssen wir erstmal den Rückgabewert der Funktion definiert. 
Momentan sind nur Funktionen ohne Rückgabewert möglich, geplant sind aber zahl-typen und text-typen.

```

leer hallowelt
anfang

ende

```

Funktionen dürfen NICHT ineinander stehen. 

Wollen wir unsere Funktion nun aufrufen benutzen wir den aufrufen ()-Befehl

```

aufrufen (hallowelt)

```

(Ab hier bitte alles ignorieren, ist ein Plan für die Zukunft)

Der Rückgabewert von Funktionen kann ganz einfach einer Variable zugewiesen werden:

```

variable = aufrufen (hallowelt)

```