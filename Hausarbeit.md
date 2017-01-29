# 1. Einleitung (P)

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


# 2. Software-Aufbau (D bis 2.5)

## 2.1 Grundsätzliche Funktionsweise

Nachfolgend wird der Ablauf der Software des Physical Image Manipulation Programs in einem Ablaufdiagramm dargestellt.

![](https://github.com/philipptrenz/Physical-Image-Manipulation-Program/blob/master/doku/Physical%20Image%20Manipulation%20Program.jpg?raw=true)

## 2.2 Kreiserkennung

Als erster Schritt wird ein RGB-Bild aufgenommen und in Graustufen gewandelt. 

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/033d02d477132d1fb0efd74f601a127fd9f48c9d/img/0_photo.jpg)

Anschließend werden mit Hilfe des Canny-Algorithmus aus dem Scikit-Image Python-Paket alle Kanten im Bild erkannt.


![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/033d02d477132d1fb0efd74f601a127fd9f48c9d/img/1_edges.jpg)

Der Canny-Filter ist ein mehrstufiger Kantendetektor. Es verwendet einen Filter, welcher auf der Ableitung eines Gauss-Filters basiert, um die Intensität der Gradienten zu berechnen. Der Gauss-Filter verringert die Wirkung des in dem Bild vorhandenen Rauschens. Dann werden mögliche Kanten auf 1-Pixel-Kurven verdünnt, indem nicht-maximale Pixel der Gradientengröße entfernt werden. Schließlich werden Randpixel unter Verwendung einer Hystereseschwellwertbildung auf der Gradientengröße gehalten oder entfernt. (Quelle: scikit-image - Canny edge detector, URL: http://scikit-image.org/docs/dev/auto_examples/plot_canny.html, 22.01.2017)
Im Vergleich mit anderen Kantenerkennungsalgorithmen fiel auf, dass der Canny-Algorithmus mit zunehmender Auflösung in der Laufzeit deutlich hinter den anderen zurückfällt, jedoch, durch das mehrstufige Verfahren, mit Abstand die besten Ergebnisse erzielt.
Bei einer geringen Auflösung (wie der von uns verwendeten Auflösung von 640x480 Pixeln) jedoch fällt dieser Unterschied nicht mehr ins Gewicht.
Unter anderem wurde mit folgenden Algorithmen zur Kantenerkennung verglichen:
* Kitchen-Rosenfeld
* Roberts
* Sobel
* Prewitt
* Scharr

*Kitchen-Rosenfeld:*

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/1_edges_corner_kitchen_rosenfeld.jpg)


*Roberts:*

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/1_edges_roberts.jpg)

*Sobel:*

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/1_edges_sobel.jpg)

*Prewitt:*

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/1_edges_prewitt.jpg)

*Scharr:*

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/1_edges_scharr.jpg)

Anschließend werden mit Hilfe der Hough-Transformation anhand des vom Canny-Filter gelieferten binären Gradientenbilds Kreise innerhalb einer definierten Bandbreite von Radii erkannt.  
> die Eingabedaten werden mittels einer geeigneten Transformation in einem Parameterraum (Houghraum) abgebildet, in dem lokale Maxima auf das Auftreten des mit dieser Parameterkombination assoziierten Musters hinweisen.
(Quelle: Tanja Kämpfe - Houghtransformation, URL: https://www.techfak.uni-bielefeld.de/~tkaempfe/lehre/UWvision/UWausarbeitungen/Hough_Transformation_Ausarbeitung.pdf, 26.01.2017)

Für jeden Radius wird mithilfe der Hough-Transformation eine Grafik erzeugt, in welcher bestimmte Bildpunkte als Kreiszentren markiert sind. Je intensiver (also heller) die Markierung, desto "besser" wurde der Kreis erkannt. Anschließend wird die Anzahl der Kreise reduziert, indem je Radius nur eine feste Anzahl von Kreisen, in Qualität absteigend, akzeptiert werden.
Diese Koordinaten, jeweilige Qualität und die Radii der besten Kreise pro Radius werden je einer Liste hinzugefügt, sodass sie passend ausgewertet werden können. In diesem Fall ist es das Erkennen von runden, farbigen Spielsteinen.

![](https://raw.githubusercontent.com/philipptrenz/Physical-Image-Manipulation-Program/5c6441f2d1d2b928ed0cb2be415a26ff155233d1/img/2_detected_circles_canny.jpg)

## 2.3 Farbselektion

Mit einem folgendem Verfahren werden die aus der Kamera-Aufnahme erkannten Kreise anhand ihrer Füllfarbe den Positionen der Spielsteine zugeordnet oder, bei farblicher Nicht-Übereinstimmung, verworfen.
Nach Qualität sortiert wird pro erkanntem Kreiszentrum die Pixelfarbe als RGB-Wert aus dem Originalbild (von der Kamera) ausgelesen und in das HSV-Farbmodell konvertiert (Begründung s. 3.3.1). Jeder Kanal der HSV-Farbe wird mit den vordefinierten (s. 3.4) Minimal- und Maximalwerten der gesuchten Farben verglichen. Gilt für alle drei Kanäle, dass sich der Kanalwert zwischen Minimum und Maximum befindet, gilt die Farbe als zugeordnet und die Koordinate des Kreismittelpunkts wird in einer Liste mit den Koordinaten der gleichen Farbe gespeichert.
Somit werden nur Kreise, deren Mittelpunkte einem der vordefinierten Farbbereichen entsprechen weiterverarbeitet. Aus der Bilddatei erkannte Kreise, welche sich nicht aus den Spielsteinen ergeben, sondern aus Lichtreflexionen oder ähnlichem resultieren, können so bei genügender Farbabweichung des Untergrunds zuverlässig aussortiert werden.
Für jede Farbe wird die Position des entsprechenden Spielsteins aus den Kreismittelpunkten gemittelt, womit die Spielsteine geortet wurden.

### 2.3.1 HSV-Farbmodell
Bei der Farbauswertung und Kalibrierung wurde nach einigem Ausprobieren vom RGB-Farbschema, in welchem die Kamerabilder aufgenommen werden, zum HSV-Farbmodell (Hue, Saturation, Value) gewechselt.
Dies hat den Grund, dass das Vergleichen von Farben mit dem RGB-Modell sich als sehr unzuverlässig erwies, da, anders als beim HSV-Modell, unterschiedliche Farben nicht zwangsläufig den selben Farbabstand haben.
Visualisiert werden kann das HSV-Modell als Kegel.
Anders als beim additiven RGB-Modell, bei welchem Farben durch die Mischung der drei Farbkanäle entsteht, werden Farben allein im ersten Kanal (H) als Vektor in einem Farbkreis angegeben, der zweite Kanal (S) bestimmt die Sättigung dieser Farbe und der dritte (V) die Helligkeit.
So können sowohl Nichtfarben (Schwarz und Weiß), wie auch Farbvariationen gut von einander abgegrenzt werden (linearer Farbabstand).
Ein weiterer Vorteil ist die hohe Unabhängigkeit des Farbwertes (H) von der Lichtsituation. Während sich bei einer helleren Bildausleuchtung im RGB-Raum sämtliche Werte verändern, ist der Kanal H davon wenig beeinflusst.

![](https://upload.wikimedia.org/wikipedia/commons/e/ea/HSV_cone.png)
(Quelle: (3ucky(3all - HSV Cone, URL: https://de.wikipedia.org/wiki/HSV-Farbraum#/media/File:HSV_cone.png, 26.01.2017)

## 2.4 Kalibrierungsalgorithmus
Für die Farbselektion ist die vorherige Definition der jeweiligen Farbbereiche notwendig, also das Anlegen der Minimal- und Maximalwerte pro zu erkennender Farbe.
Dies wurde als iterativer Prozess implementiert, indem der Nutzer mit der Maus in den Mittelpunkt der auf dem Kamerabild dargestellten Spielsteine klickt, womit deren Positionen auf dem Bild gespeichert werden.
Dies wird mehrfach wiederholt, wobei nach jeder Iteration die Spielsteine bewegt werden und der Nutzer aufgefordert wird, sie in derselben Reihenfolge erneut auszuwählen. Somit werden Bildrauschen und Lichtveränderungen innerhalb der aufgenommenen Bilder kompensiert.
Wie in 3.2 erläutert werden in erster Stufe anhand des Kamerabildes Kreisformen erkannt.
Die erkannten Kreise werden anhand der Reihenfolge den Spielsteinen zugeordnet. Zusätzlich erkannte Kreise werden nicht weiter berücksichtigt.
Im nächsten Schritt wird für die Farbe eines jeden Spielsteins ein erlaubter HSV-Wertebereich definiert.
Da mehrere Kreise pro Stein erkannt wurden, kann aus deren Minimal- und Maximalwerten je Kanal eine Spanne zulässiger Kanalwerte gebildet werden.

## 2.5 Verwendete Technologien (bis 3 P)

Im Laufe dieses Projektes wurde sich mit verschiedenen Softwaretechnologien und -Paketen beschäftigt. Hier wird ein Überblick und die Auswahl zur Implementierung des Projektes gegeben.

### Python 3

Als Vorgabe zu diesem Projekt wurde die Programmiersprache Python in Version 3 verwendet.

> Python ist eine einfach zu lernende, aber mächtige Programmiersprache mit effizienten abstrakten Datenstrukturen und einem einfachen, aber effektiven Ansatz zur objektorientierten Programmierung. Durch die elegante Syntax und die dynamische Typisierung ist Python als interpretierte Sprache sowohl für Skripte als auch für schnelle Anwendungsentwicklung (Rapid Application Development) hervorragend geeignet.
(Quelle: Michael Markert et al. - Das Python-Tutorial, URL: https://py-tutorial-de.readthedocs.io/de/python-3.3/, 26.01.2017)

Durch einfache und gut lesbare Syntax, ist Python in der Basis eine leicht zu erlernende Programmiersprache. Dadurch, dass der Programmcode meist interpretiert wird, wird Python häufig als Skriptsprache verwendet. Auch in der Wissenschaft erfreut sich Python steigender Beliebtheit. Komplexe Zahlen sind zum Beispiel direkt in die Sprache integriert und es existieren viele Module zur Erweiterung der Grundfunktionalität. Als frei verfübare Open Source-Software bietet Python eine Alternative zu etablierten Programmen wie matlab.
(Quelle: Carsten Knoll - Python + Wissenschaft, URL: http://wwwpub.zih.tu-dresden.de/~knoll/python/material/2008_knoll_dlit.pdf, 26.01.2017)

Es ergaben sich in diesem Projekt jedoch auch einige Schwierigkeiten beim Einstieg in diese Sprache. Durch die Strukturierung durch Einrückung und den Verzicht auf Klammern hierfür, kam es mehrfach zu Problemen aufgrund von falschen Leerzeichen oder der Vermischung von Leerzeichen und Tabs, welche sich aus der Verwendung unterschiedlicher Texteditoren ergab.
Zudem fiel der Einstieg in Python besonders daher schwer, da für die Vorlesung einige Zusatzpakete erlernt werden mussten, welche verschiedene Programmierparadigmen verwenden. Diese werden im Nachfolgenden kurz vorgestellt. 

### NumPy

NumPy versteht sich als das Grundsatz-Paket zur wissenschaftlichen Arbeit in Python. Die Programmbibliothek für Python ermöglicht es, große multidimensionale Arrays zu bearbeiten und mit Vektoren und Matrizen umzugehen. Zudem verfügt NumPy über Funktionen für effiziente numerische Berechnungen, da ein Großteil der Funktionalität in kompiliertem C-Code ausgeführt wird. (Quelle: http://www.numpy.org, 26.01.2017)

Diese Bibliothek bot die größte Hürde in diesem Projekt, da NumPy häufig Funktionsaufrufe und eigenwillige Python-Syntax verwendet, um iterative Prozesse umzusetzen. Daher war der Einstieg in diesem Bereich relativ hoch.

### scikit-image

scikit-image ist eine quelloffene Sammlung von Algorithmen zur Bildverarbeitung in Python. scikit-image wird häufig in Verbindung mit NumPy verwendet und ist dadurch sehr effizient. (Quelle: scikit-image - Image processing in Python, URL: http://scikit-image.org, 26.01.2017)

Die Algorithmen von scikit-image wurde in diesem Projekt verwendet, um die geforderte Aufgabenstellung der Bildverarbeitung zu leisten.

### pygame

pygame ist eine freie Bibliothek für Python zur Erstellung von Multimedia-Anwendung, wie Spiele. (Quelle: http://www.pygame.org/lofi.html, 26.01.2017)
Diese Bibliothek wurde sowohl zur Ansteuerung der Webcam, als auch als User Interface verwendet.
Ein wieder auftretender Stolperstein war das Umrechnen von X-Y-Koordinaten (wie in pygame) zu Y-X-Arrays wie in Numpy.

### Verworfene Technologien

Im Laufe des Projektes wurden einige Technologien verwendet, die nicht im Endergebnis auftauchen.
So wurde zu Beginn mit den Jupiter Notebooks programmiert und matplotlib zur Visualisierung verwendet, wie es im Seminar gezeigt wurde.
Nach dem Wechsel zum Raspberry Pi jedoch fand die Programmierung ohne die Notebooks statt und als grafische Nutzerschnittstelle wurde, nach kurzen Ausprobieren von Tkinter (dem standard Python UI-Toolkit) und Kivy, PyQt verwendet.
PyQt ist eine Schnittstelle zur populären Qt Bibliothek, einer der umfangreichsten Interface Bibliotheken überhaupt.
Der Vorteil an PyQt ist, dass es quasi nichts gibt, was sich nicht umsetzen ließe, zudem war die Bedienung, dank einer gewissen Ähnlichkeit zu Java Swing, relativ einfach.
Letztlich jedoch wich PyQt der Pygame Bilbiothek, da sie es einfacher gestaltete, die Bilder der laufenden Kamera direkt anzuzeigen, statt sie (wie unter Qt) zunächst verarbeiten und in eine QPixmap (dem Standard Qt-Image Container) einpflegen zu müssen.

Auch die Python Imageing Library (PIL) fand nicht ihren Weg in die Endabgabe, da sie nur zum Laden und Speichern von Bildern verwendet wurde, eine Aufgabe, die auch mit scikit-image erfüllt werden konnte.



# 4. Bedienung (PD)




## 4.1 Rahmenbedingungen

*Systemvoraussetzungen:*
* Video4Linux (V4L)-kompatible Kamera (Logitech B525 HD Webcam in der Abgabe enthalten, wir empfehlen sie zur Nutzung, da mit ihr getestet wurde, wir brauchen sie aber nach der Notenvergabe wieder, es ist nicht unsere)
* Linux-Betriebssystem mit grafischer Oberfläche
* Vier farbige Spielsteine mit 30mm Durchmesser (in der Abgabe enthalten, wir brauchen sie aber nach der Notenvergabe wieder, es sind nicht unsere)


*Äußere Umstände:*
* Ausgewogene Lichtsituation
* Eine ebene, leere und nicht-spiegelnde Fläche mit genügend farblichem Kontrast zu den Spielsteinen
* Platzierung der Kamera wie folgt:
![](https://github.com/philipptrenz/Physical-Image-Manipulation-Program/blob/master/doku/setup.jpg?raw=true)

## 4.2 Installation

```
# Benötigte Dependencies installieren
sudo apt-get install git python3 python3-pip python3-matplotlib

# Github-Repository clonen
git clone https://github.com/philipptrenz/Physical-Image-Manipulation-Program
cd Physical-Image-Manipulation-Program

# scikit-image installieren
pip3 install scikit-image scipy

# Dependencies für pygame
sudo apt-get install mercurial python3-dev python3-setuptools python3-numpy python3-opengl \
    libav-tools libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsmpeg-dev \
    libsdl1.2-dev libportmidi-dev libswscale-dev libavformat-dev libavcodec-dev \
    libtiff5-dev libx11-6 libx11-dev fluid-soundfont-gm timgm6mb-soundfont \
    xfonts-base xfonts-100dpi xfonts-75dpi xfonts-cyrillic fontconfig fonts-freefont-ttf

# pygame repository clonen
hg clone https://bitbucket.org/pygame/pygame
 
# pygame installieren
cd pygame
python3 setup.py build
sudo python3 setup.py install
 
# Testen der Installation
python3 -m pygame.tests

cd ../

# Physical-Image-Manipulation-Program starten
python3 start.py

```

Wir schließen nicht aus, dass sich die Installation als schwierig gestalten kann.
Schwierige Lichtsituationen, falsche Abstände zwischen der Kamera und den Spielsteinen oder ein problematischer Untergrund können das Programm beeinflussen.
Aus diesem Grund geschah sowohl die Entwicklung im Motion Capture Labor, als auch die Vorführung des Prototypen unter sorgfältig kontrollierten Umständen.
Sollte die Installation daher nicht glücken, können wir die getestete Umgebung im Motion Capture Labor erneut aufbauen.

## 4.3 Nutzung

Vorweg: Es ist zu beachten, dass Tastatureingaben, um die der Nutzer in der Kommandozeile gebeten wird, nur erkannt werden, wenn das Pygame Fenster (also die grafische Anzeige des Kamerastreams) im Fokus liegt, da sämtlicher Input von Pygame registriert wird.

Grundsätzlich wird der Nutzer vom Programm selbst in die Bedienung eingeführt, in der Kommandozeile werden beispielsweise Hinweise ausgegeben, wie eine Kamera auszuwählen ist (falls mehrere Kameras an den Rechner angeschlossen sind), oder wie die Spielsteine kalibriert werden.

Sobald das Programm beginnt, die Steine zu erkennen und das projizierte Bild entsprechend zu transformieren, werden eine Menge Daten in der Konsole ausgegeben, ahand derer sich die Anzahl gefundener Kreise, Informationen zur Performance und die HSV-Werte der einzelnen Steine ablesen lassen.


# 5. Fazit (PD)

## 5.1 Zu verbessern wäre ...
Durch den Umschwung von der Idee des Damespiels auf das Bildmanipulierungprogramm ging zu Beginn der Arbeitsphase viel Zeit verloren, weswegen auch nach der Implementierung und Abgabe der Arbeit einige verbesserungswürdige Aspekte verbleiben.

So wurde zwar viel Zeit damit verbracht, Farben zu konvertieren und kalibrieren, die zu akzeptierenden Kreisdurchmesser sind hingegen fest gesetzt, weswegen die Kamera sehr genau auf den Untergrund ausgerichtet werden muss. Eine automatische Erkennung passender Kreisradii oder eine Kalibrierungsfunktion wäre hier wünschenswert, um abweichenden Testaufbauten nachzukommen.

Ein grafisches Nutzerinterface wurde (mit Außnahme der Projektion) nicht implementiert, Anweisungen an den Nutzer werden auf der Kommandozeile ausgegeben und die Steuerung findet durch das Klicken der Maus auf den Video-Output oder das Drücken einer Taste mit Fokus auf das Anzeigefenster statt. Dass die Textanweisungen außerhalb der UI im Terminal erfolgen, ist nicht intuitiv. Aufforderungen zu Nutzereingaben sollten besser im pygame-Fenster erfolgen, das Terminal ausschließlich für Debug-Meldungen genutzt werden.

Zuletzt könnte auch die Performance sicherlich verbessert werden, beispielsweise durch die Vermeidung von FileIO-Operationen und eine ausgeklügeltere Aufgabenverteilung auf mehrere Threads.

## 5.2 Fazit von David Rosenbusch

Spannend war die Arbeit sowohl durch den Einsatz einer neuen (und etwas fremdartigen) Programmiersprache, durch Performanceherausforderungen und die sehr umfangreichen, wie auch inkonsistenten Bibliotheken.
Die Skriptsprache Python und Grundlagen der Digitalen Bildverarbeitung sind ohne Zweifel eine wertvolle Erweiterung unserer Kompetenzen, wie auch das erneute Auseinandersetzen mit verschiedenen Farbmodellen.

Darüber hinaus wurde ein Eindruck gewonnen, welch komplexe Systeme und Algorithmen in moderner Bildverarbeitung zusammenspielen und wie ihre Verknüpfung in den verschiedensten Bereichen, von den vielfältigen Möglichkeiten der Bildanalyse, Videoüberwachung, bis hin zur Mediengestaltung, zu spannenden und innovativen Softwarelösungen führen.

Aus diesen Gründen ziehe ich, trotz und zugleich wegen vielen aufgetretenen Schwierigkeiten und dem hohen Arbeitsaufwand, ein positives Fazit und bin mit der Hausarbeit zufrieden.

Ein Wehrmutstropfen ist, dass die ursprüngliche Idee eines auf visueller Erkennung basierenden Damespiels nicht umgesetzt, sondern aus Zeitgründen auf die kurzweiligere, dafür weniger anspruchsvolle Idee der Bildverzerrung umgeschwenkt wurde.

## 5.3 Fazit von Philipp Trenz

Mit einiger Vorerfahrung in Python für kleine Programme und Skripte, wurde mit der Erwartung an das Projekt gegangen, dass die Programmiersprache das kleinste Problem sei. Durch die Verwendung der Module, vor allem von numPy wurde jedoch klar, dass Python weit mehr Programmierparadigmen beherrscht, als bisher angenommen und die Vermischung jener stellte neue Herausforderungen dar.

Was die Algorithmen der digitalen Bildverarbeitung betrifft, wurden zwei Punkte deutlich. Zum einen ist bei komplexen Themen meist nicht die Implementierung von Algorithmen erforderlich, da verschiedene Wege zur Problemlösung bereits wissenschaftlich beschrieben wurden und genutzt werden. Jedoch ist dadurch die Komplexität nicht wesentlich geringer, da das Verständnis des Vorgehens zur korrekten Anwendung der Algorithmen zwingend erforderlich ist. Zum anderen wurde klar, dass die Implementierung eigener Algorithmen meist wesentlich ineffizienter ist als die Verwendung von optimierten Implementierungen aus etablierten Modulen oder Bibliotheken. Von der Fehleranfälligkeit des eigenen Codes ganz zu schweigen.

Das Projekt hat einen guten Eindruck über die Komplexität des Feldes der digitalen Bildverarbeitung gegeben, obwohl zur Implementierung nur ein sehr kleiner Teil dieses Bereiches beleuchtet wurde. Dabei wurde ebenfalls deutlich, welche hohen Anforderungen an heutige bildverarbeitende Hard- und Software gestellt werden. Für zeitkritische Anwendungen, wie dem autonomen Fahren von Fahrzeugen, in welchen häufig kameragestützte Anwendungen als primäre oder sekundäre Einrichtungen genutzt werden, werden die hohen Anforderungen besonders deutlich.