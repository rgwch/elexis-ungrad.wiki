## Wozu?

Auch Privatrechnungen müssen seit September 2022 natürlich dem QR-Standard entsprechen. Näheres dazu s. unter [QR-Rechnung](https://github.com/rgwch/elexis-ungrad/wiki/QR%E2%80%90Rechnung)

Das Plugin Privatrechnung QR ist eine Weiterentwicklung des früheren Plugins "Privatrechnung Berchtold" und benutzt dessen Tarifsystem. Es kann daher auch alte Leistungen dieses Systems lesen und verrechnen.

Installieren Sie das Plugin über "Hilfe->Neue Software installieren" Ihrer Ungrad-2023 Installation. Beachten Sie, dass auch "Privatrechnung Berchtold" installiert sein muss. Die Einstellungen finden Sie wie üblich unter Datei-Einstellungen:

![Einstellungen privatrechnung QR](https://elexis.ch/ungrad/images/settings_privatrechnung_qr.png)

Wählen Sie zuerst im obersten Feld den Mandanten, für den die Einstellungen gelten sollen.

Wählen Sie Ihre Bank aus den Kontakten aus und geben Sie die QR-IBAN ein (Achtung, das ist nicht dasselbe, wie die normale Bank-IBAN. Fragen Sie ggf. speziell nach der QR-IBAN. Die Bank-Kundennummer ist nicht immer notwendig; sie wird Teil der Referenzzeile auf der Rechnung.

Die Rechnungsvorlage können Sie frei gestalten. Lediglich der Zahlungsabschnitt mit dem QR-Code ist exakt vorgeschrieben. Nehmen Sie als Ausgangspunkt zum Beispiel die [Beispielsvorlage](https://github.com/rgwch/elexis-ungrad/blob/ungrad2022/ch.elexis.ungrad.privatrechnung_qr/rsc/qrbill_template_p1.html) aus dem Plugin. Setzen Sie den Platzhalter [LEISTUNGEN] an die Stelle, an der Sie dann die tabellarische Auflistung der Leistungen haben wollen.

Für die Rechnungsausgabe wählen Sie einfach "Privatrechnung QR PDF":

![Ausdrucken](https://elexis.ch/ungrad/images/print_privatrechnung_qr.png)

Die Bedeutung der einzelnen Felder ist gleich, wie beim Plugin [QR-Rechnung](https://github.com/rgwch/elexis-ungrad/wiki/QR%E2%80%90Rechnung).
