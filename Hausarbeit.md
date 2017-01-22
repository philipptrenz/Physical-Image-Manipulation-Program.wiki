# 1. Einleitung

Die im Laufe des fünften Semesters gestellte Aufgabe im Seminar _Digitale Bildverarbeitung_ beinhaltete die Implementierung einer Software zur graphischen Kreiserkennung in Python mithilfe der Scikit-Image Bibliothek, sowie die Dokumentation der Arbeit als Hausarbeit.

Die Mindesterwartung lag bei der Erkennung von Kreisen auf vorbestimmten Graphiken oder Fotografien. Der Bestrebsamkeit, beziehungsweise Langeweile der Verfasser geschuldet, wurde sich allerdings dafür entschieden, eine interaktive, auf einer Kreiserkennung basierende Anwendung zu erstellen, die sich zur Vorführung am Tag der offenen Tür der Hochschule Harz eignet.


## 1.1 Idee 1: Physisches Damespiel gegen eine AI

Das erste Ziel, auf welches mehrere Monate hingearbeitet wurde, war die Entwicklung eines Damespiels auf einem Raspberry Pi.
Es war angedacht, den Einplatinen-Computer, mit der eingebauten Kamera nach unten, über ein Damefeld zu platzieren und Zug für Zug das Spielfeld anhand von Bildmaterial auslesen zu lassen.
Das Spielbrett sollte auf einem, an den Pi angeschlossenen und unter der Kamera positionierten Bildschirm projiziert werden. Der menschliche Spieler würde per Hand runde Spielsteine auf dem Bildschirm platzieren, welche von der Software registriert würden, und der Computer seine Spielsteine direkt auf dem Feld einblenden. Nach jedem Zug des Menschen würde der Computer den aktuellen Spielstand einlesen, also die Kreispositionen und (durch die verschiedene Färbung der Steine) ihre Zugehörigkeit analysieren, und darauf aufbauend seinen nächsten Zug planen.
Dazu war die Verwendung des Minimax-Algorithmus angedacht.

Diese Idee ist nicht nur durch die Aspekte der digitalen Bildverarbeitung, sondern auch durch den Spieleaspekt interessant, sowie durch die Leistungseinbußen, die der Pi im Vergleich zu herkömmlichen Desktop-PCs mit sich bringt.
Sowohl die Bildanalyse, als auch das intelligente Planen eines Spielzuges müssten rasch geschehen und würden es dem Minimax-Algorithmus nicht erlauben, sehr viele Züge im Voraus zu planen.

Die ersten Monate wurde sich damit beschäftigt, einen Algorithmus zur Kalibrierung des sich unter der Kamera befindlichen Bildschirms zu entwickeln. Das Ziel war es, vier verschiedenfarbige auf dem Bildschirm angezeigte Kreise in einer Bilddatei mit Hilfe der Kamera des Raspberry Pis festzuhalten und anschließend die abgebildeten Kreise wiederzufinden, um daraus die Koordinaten ableiten zu können, in welchen schließlich das Damebrett auf dem Monitor angezeigt wird. 

Nach einigen Schwierigkeiten, wie etwas sich verändernde Lichtsituationen und Licht-Spiegelungen am Monitor, war es schließlich gelungen, aus einem aufgenommenen Bild des Monitors anhand der dargestellten Kreise, die Bilddaten auf den Ausschnitt des angezeigten Spielbretts zu reduzieren. Daraus hätten in einem weiteren Schritt die Feldpositionen der Spielsteine abgeleitet werden können. Dieser Algorithmus hätte vermutlich die Aufgabenstellung ausreichend erfüllt, jedoch wollten die Verfasser ein System entwickeln, welches anschaulicher die Funktionsweise erläutert. An diesem Punkt entschieden wir uns schließlich, die Idee des Damespiels aufzugeben, da bereits die Kernaufgabe erfüllt war und die Implementierung eines Spielealgorithmus viel Zeit in Anspruch genommen hätte. Daher kamen wir zu unserer zweiten Idee, welche näher auf der Aufgabenstellung basiert.

## 1.2 Idee 2: Physical Image Manipulation Program

(Doppelt sich leicht mit meinem Schluss von 1.1)
Im Dezember wurde, trotz des großen Interesses und Enthusiasmus, von der Idee des Damespiels Abstand genommen, da allein schon die Farbkalibrierung (auf welche in Abschnitt 3.3.2 näher eingegangen wird) sich als deutlich größere Herausforderung entpuppte als erwartet und mit einsetzendem Zeitdruck und dem sich nähernden Abgabetermin der Druck allmählich stieg. Die noch aufzutretenden Schwierigkeiten waren nicht genau einzuschätzen und so wurde entschieden, statt eines komplexen Damespiels eine kurzweiligere und auf der bereits erarbeiteten Kreis- und Farberkennung basierende Anwendung zu erstellen.

Die Interaktivität sollte beibehalten werden und da bereits vier verschiedenfarbige Spielsteine (unter guter Beleuchtung) identifiziert und voneinander unterschieden werden konnten, war die naheliegende Idee, ein projiziertes Bild durch Verschiebung der vier Ecken zu transformieren (eine Technik, wie sie in der Projektion von Bildern oder Videos auf Flächen in der Werbung angewandt wird). ![](https://i.stack.imgur.com/5Cceq.gif) (Fußnote oder link zu: https://i.stack.imgur.com/5Cceq.gif).
Zunächst selbst implementiert, haben wir in der (später näher erläuterten) Scikit-image Bibliothek einen fertigen Projektionsalgorithmus gefunden.

Letztlich war das finale ziel, ein Bild mittels des Verschiebens von gefärbten Spielsteinen auf einem Tisch, über dem eine Webcam plaziert wird, ein auf dem Bildschirm dargstelltes Bild zu transformieren, wie man es auch von dem Verformungstool aus Adobe Photoshop kennt. Durch die Verarbeitung eines Videostreams sollte eine kontinuierliche Verarbeitung der Bilddaten ermöglicht werden.

# 2. Software-Umgebung

Im Laufe dieses Projektes wurde sich mit verschiedenen Softwaretechnologien und -Paketen beschäftigt. Hier wird ein Überblick und die Auswahl zur Implementierung des Projektes gegeben

## 2.1 Python 3.X

## 2.2 Jupiter Notebooks & matplotlib

## 2.3 skimage

## 2.4 Pillow

## 2.5 pyQT

## 2.6 pygame

# 3. Software-Aufbau

## 3.1 Grundsätzliche Funktionsweise

(Programmablauf Schritt für Schritt)

## 3.2 Kreiserkennung

## 3.3 Selektion der Kreise anhand der Größe & Farbe

### 3.3.1 HSV-Farbmodell

### 3.3.2 Kalibrierungsalgorithmus

# 4. Bedienung

## 4.1 Installation

## 4.2 Rahmenbedingungen

# 5. Fazit