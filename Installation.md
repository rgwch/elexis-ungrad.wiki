Wie auf der Eingangsseite beschrieben, können Sie die Elexis-Ungrad-Plugins in ihre bestehende Elexis-Installation installieren. Falls Sie aber ganz von null anfangen, oder eine "reine" Elexis-Ungrad Installation möchten, können Sie das auch tun:

(Ausführlichere Installationsanleitungen finden Sie auf [Elexis Ungrad](https://www.elexis.ch/ungrad/) und bei [Medelexis AG](https://www.medelexis.ch))

## Java installieren 
Installieren Sie Java 17 für Ihr Betriebssystem. Es genügt das JRE. Ich empfehle, die Version von [Adoptium](https://adoptium.net/de/temurin/releases/) zu verwenden, da die Originalversion von Oracle mit schwierig verständlichen Lizenzbedinungen belastet ist.
![grafik](https://github.com/user-attachments/assets/4d590aef-9797-49fc-aa4b-8141cef5128b)

## Textprogramm installieren
Zum Erstellen von Dokumenten bebötigen Sie ein externes Textprogramm. Ich empfehle [LibreOffice](https://de.libreoffice.org/download/download/).

## Elexis herunterladen und entpacken
* Gehen Sie zum [Elexis Ungrad Repository](https://www.elexis.ch/ungrad2024/3.12/products/) und laden Sie dort das Paket für Ihr Betriebssystem herunter.
* Entpacken Sie dieses Paket in ein Verzeichnis, von dem aus Elexis gestartet werden kann. 
* Starten Sie Elexis3.exe (Windows) resp. Elexis3 (Linux) resp. Elexis3.app (MacOS). Unter Windows werden Sie vermutlich eine Warnung des Defenders erhalten, da Elexis.exe keine von Microsoft bestätigte Signatur hat.
* Falls dies die erste Elexis-Version auf diesen Computer ist, werden Sie die Verbindung zur Datenbank herstellen müssen.

## Benötigte Plugins installieren
Sie können später jederzeit weitere Plugins nachinstallieren, hier sehen Sie die Grundausstattung.

Wählen Sie im Elexis-Menü "Hilfe->Neue Software installieren". Wählen Sie aus der Box "Verwenden" zunächst das "base"-Repository:
![grafik](https://github.com/user-attachments/assets/b4e242cf-32dc-48d4-80e7-44dcb3223ca1)

Wir empfehlen als minimalen Ausgangspunkt folgende Plugins: Basispakete/Elexis Swiss OpenSource Feature, Dokumentenverwaltung/Omnivore, Finanzen/PDF Rechnungsdrucker mit QR-Code,Organisation/Agenda Feature. Nach Kliock auf "weiter" müssen Sie bestätigen, dass Sie der Update-Site vertrauen. Nach der Installation sollten Sie Elexis neu starten. 

Danach erfolgt die Installation der Ungrad-Pluigins. Währen Sie erneut "Hilfe->Neue Software installieren", diesmal aber die "Ungrad" Site. Hier empfehle ich, aus "Befunde", "Document Manager" und "Ungrad Gemeinsames" alles auszuwählen, aus "Finanzen" die "Tarmed Bills with QR", und aus "Importer" nur, was Sie benötigen. Erneut nmüssen Sie der Update-Seite vertrauen und Elexis neu starten.
![grafik](https://github.com/user-attachments/assets/c3a8748a-4c18-46ae-a21e-685f30cecb6d)

Dann können Sie mit der [Konfiguration](Konfiguration) weiter machen.





 