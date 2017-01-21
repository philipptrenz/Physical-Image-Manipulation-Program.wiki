# 1. Einleitung
Die im Laufe des fünften Semesters gestellte Aufgabe im Seminar_ Digitale Bildverarbeitung_ beinhaltete die Implementierung einer Software zur graphischen Kreiserkennung in Python mithilfe der Scikit-image Bibliothek sowie die Dokumentation selbiger als Hausarbeit.

Die Mindesterwartung lag bei der Erkennung von Kreisen auf vorbestimmten Graphiken oder Photografien. Der Bestrebsamkeit, beziehungsweise Langeweile der Verfasser geschuldetet, wurde sich allerdings dafür entschieden, eine interaktive, auf einer Kreiserkennung basierende Anwendung zu erstellen, die sich zur Vorführung am Tag der offenen Tür eignet.


## 1.1 Idee 1: Physisches Damespiel gegen eine AI
Das erste Ziel, auf welches mehrere Monate hingearbeitet wurde, war die Entwicklung eines Damespiels auf einem Raspberry Pi.
Es war angedacht, den Computer, mit der Kamera nach unten, über ein Damefeld zu hängen und Zug für Zug das Spielfeld visuell auslesen zu lassen.
Das Spielbrett sollte auf einem, an den Pi angeschlossenen Bildschirm projiziert werden. Der menschliche Spieler würde per Hand runde Spielsteine auf dem Bildschirm plazieren und der Computer seine Spielsteine direkt über dem Feld einblenden. Nach jedem Zug des Menschen würde der Computer den aktuellen Spielstand einlesen, also die Kreispositionen und (durch die verschiedene Färbung der Steine) ihre Zugehörigkeit analysieren, und darauf aufbauen seinen nächsten Zug planen.
Dazu war die Verwendung des Minimax Algorithmus angedacht.

Diese Idee ist nicht nur durch die Aspekte der digitalen Bildverarbeitung, sondern auch durch den Spieleaspekt interessant, sowie durch die Leistungseinbußen, die der Pi im Vergleich zu herkömmlichen Desktop-PCs mit sich bringt.
Sowohl die Bildanalyse, als auch das intelligente Planen eines Spielzuges müssten rasch geschehen und würden es dem Minimax Algorithmus nicht erlauben, sehr viele Züge im Voraus zu planen.entscheidungsbaum

## 1.2 Idee 2: Physical Image Manipulation Program
Im Dezember wurde, trotz des großen Interesses und Enthusiasmus, von der Idee des Damespiels Abstand genommen, da allein schon die Farbkalibrierung sich als deutlich größere Herausforderung entpuppte als erwartet und mit einsetzendem Zeitdruck und dem sich nähernden Abgabetermin der Druck allmählich stieg. Die noch aufzutretenden Schwierigkeiten waren nicht genau einzuschätzen und so wurde entschieden, statt eines komplexen Damespiels eine kurzweiligere und auf der bereits erarbeiteten Kreis- und Farberkennung basierende Anwendung zu erstellen.

Die Interaktivität sollte beibehalten werden und da bereits vier verschiedenfarbige Spielsteine (unter guter Beleuchtung) identifiziert und voneinander unterschieden werden konnten, war die naheliegende Idee, ein projiziertes Bild durch Verschiebung der vier Ecken zu transformieren (eine Technik, wie sie in der Projektion von Bildern auf Flächen angewandt wir. ![](https://i.stack.imgur.com/5Cceq.gif) (Fußnote oder link zu: https://i.stack.imgur.com/5Cceq.gif).
Zunächst selbst implementiert, haben wir in der (später näher erläuterten) Scikit-image Bibliothek einen fertigen Algorithmus gefunden.

Letztlich war das Endziel (hier finden wir noch ein weniger nazi-esques wort), ein Bild mittels der Verschiebens von gefärbten Spielsteinen auf einem Tisch, über dem eine Webcam plaziert wird, ein auf dem Bildschirm dargstelltes Bild zu transformieren, wie man es auch von dem Verformungstoll aus Adobe Photoshop kennt.

# 2. Projektideen

## 2.1 Computergestütztes Damespiel

Raspberry Pi ...

## 2.2 Physical Image Manipulation Program

...

# 3 Software-Umgebung

Im Laufe dieses Projektes wurde sich mit verschiedenen Softwaretechnologien und -Paketen beschäftigt. Hier wird ein Überblick und die Auswahl zur Implementierung des Projektes gegeben

## 3.1 Python 3.X

## 3.2 Jupiter Notebooks

## 3.3 skimage

## 3.4 Pillow

## 3.5 pyQT

## 3.6 pygame

# 3. Software-Aufbau

## 3.1 Grundsätzliche Funktionsweise

(Programmablauf Schritt für Schritt)

## 3.2 Kreiserkennung

## 3.3 Selektion der Kreise anhand der Farbe

### 3.3.1 HSV-Farbmodell

### 3.3.2 Kalibrierungsalgorithmus

# 4. Bedienung

## 4.1 Installation

## 4.2 Rahmenbedingungen

# 5. Fazit