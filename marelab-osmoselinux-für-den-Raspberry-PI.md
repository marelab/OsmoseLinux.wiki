**!Achtung!**
**Bei der Steuerung handelt es sich um ein kritische Komponente, da im Fehlerfalle ggf. Wohnung unter Wasser gesetzt werden kann oder in einem Meerwasser Aquarium zur kritischen Verschiebung der Dichte führen kann. Daher bitte das Kapitel Sensoren und Schutzmechanismen durchlesen!!!**

# Was kann & macht osmoselinux
OsmoseLinux besteht aus zwei Komponenten einem Server mit integriertem HTTP & Websocket Server und einer HTML WebGui. Die Server Anwendung überwacht permament die drei Sensoren die benötigt werden. Aufgrund dieser Sensor Daten werden zwei Prozesse gesteuert, einmal die Osmoseanlage um Osmose Wasser zu produzieren und zum anderen der Refill Vorgang der Wasser aus dem Osmose Tank in das Aquarium pumpt. 
_1. Die Laufzeiten der Prozesse überwacht um ggf. Fehlfunktionen zu erkennen und die Anlage abzuschalten bevor ein Schaden entsteht._
_1. Statistiken über Refill & Osmoseproduktionszeiten werden erstellt und grafisch dargestellt._
_1. Sensoren können über Zeit Schwellwerte entprellt werden._
_1. Email benachrichtigung bei jedem durchgeführten Prozesse (Refill/Osmose)_

# Sensoren
Prinzipiell lassen sich alle Arten von Sensoren zur Wasserstandserkennung verwenden die einen 5V Ausgang anbieten. Im Gegensatz zu den billiegen Versionen der kommerziellen Hersteller die einen einfachen Schwimmschalter einsetzten haben wir einen eigenen preisgünstigen Infrarot Sensor entworfen. 

## Was sind die Probleme bei einfachen Schwimmschaltern:
* Diese können durch Ablagerungen verklemmen dadurch schließt der Reed Kontakt nicht oder öffnet sich nicht mehr. Die Steuerung enthällt dadurch falsche Wasserstands Informationen
* Verbraucher über den Reed Kontakt der Schwimmschalter zu schalten ist fahrlässig da durch den hohen Strom die Schalter schnell verbacken / verbrennen können.

## Was ist mit Kapazitiven Sensoren
Industrielle kapazitive Sensoren sind hervorragend geeignet bei Wandstärken bis zu 1cm und PVC Wänden. Diese werden ausserhalb des Wassers angbracht. Der Nachteil ist das diese recht teuer sind.

## Was ist mit professionellen Schwimmschaltern
Industrielle Schwimmschalter sind prinzipell geeignet. Der Nachteil beteht meist im hohen Preis und der Größe der Bauform.

## Was ist mit Infrarot (IR) Sensoren.
Diese werden im Wasser angebracht und dedektieren optisch durch unterschiedliche Lichtbrechung Wasser. Die Bauform ist meist klein. Bei Industriellen Sensoren sollte immer darauf geachtet werden das diese nicht nur Meerwasserfest sondern auch Lebensmittel verträglich sind. Das bedeutet Gehäuse und vorallem Kabelzuführung sollten aus Seewasser festem und Lebensmittel tauglichen Material sein. Nur so werden garantiert keine Kunstoff Weichmacher die eigentlich in allen billigen PVC Kabel vorhanden sind in das Becken induziert. Wir haben einen OpenSource IR Sensor Schaltung und Bauanleitung veröffentlicht incl. Material & Bezugsquellen.
 

