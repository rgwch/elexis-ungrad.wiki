## Wozu?

Der Tardoc-Tarif bringt seine eigenen Herausforderungen: Neue Tarifpositionen, minutengenaue Abrechnung bei Zeitleistungen, Vorgaben bei Handlungsleistungen.

Dieses Plugin erleichtert die korrekte Abrechnung.

## Für wen?

Im Moment funktioniert das Plugin nur für Inhaber der Dignität 3010 (Fachärzte für Allgemeine Innere Medizin). Es funktioniert mit Opensource Elexis 3.13 und Elexis-Ungrad-2026 (und vermutlich auch mit Medelexis in der entsprechenden Version, nicht getestet).

## Installation

Bevor Sie dieses Plugin benutzen können, müssen Sie auf Elexis 3.13/Ungrad-2026 updaten, falls noch nicht geschehen. Lesen Sie dazu [hier](/ungrad/reference/upgrade2026)

Fügen Sie Elexis-Ungrad zu Ihren Software-Sites zu, wenn noch nicht geschehen, und installieren Sie von dort die Tardoc-Konsview:

<img width="600" height="601" alt="grafik" src="https://github.com/user-attachments/assets/f82a936f-47a1-4ace-b51a-359d55e10ca0" />

Sie finden die View dann unter "Tardoc":

<img width="533" height="472" alt="grafik" src="https://github.com/user-attachments/assets/ef29e0fc-df1f-4008-990a-bbb79545b362" />

## Übersicht

Die Tardoc-View ist sehr ähnlich der bekannten Konsultations-View. Sie besteht aus einem Kopfteil, einem Teil zur Freitext-Eingabe und einem ein/ausblendbaren Teil zur Verwalting der Verrechnung und der Diagnosecodes dieser Konsultation.

<img width="804" height="376" alt="grafik" src="https://github.com/user-attachments/assets/fbf8b6b2-accc-4ef2-9f79-3bca3f838793" />
## Bedienung:

Wenn Sie eine neue Konsultation beginnen, klicken Sie auf den "Start"-Button. Damit wird automatisch die Position CA.00.0010 verrechnet und die Stoppuhr beginnt zu laufen. 

Nach 5 Minuten wird zusätzlich die Position CA.00.0030 verrechnet und jede Minute eins hochgezählt, bis maximal 15 Minuten.

<img width="741" height="740" alt="grafik" src="https://github.com/user-attachments/assets/81b770a1-fe6e-4cf1-8693-b8b5d8c452af" />

Sie können natürlich auch manuell Positionen verrechnen. Im unteren Feld können Sie Suchbegriffe eingeben und die gewünschten Leistungen in die Verrechnung ziehen oder durch Doppelklick auswählen. Die Stoppuhr und das automatische Verrechnen werden allerdings gestoppt, sobald Sie manuell Positionen einfügen.

Wenn Sie eine Handlungsposition verrechnen, werden ausserdem im Konsultationstext die für diese Handlungsleistung vorgeschriebenen Untersuchungen vorgegeben und müssen dann noch von Hand ergänzt werden.

Falls Sie nach einer Handlungsleistung wieder Zeitleistungen erbringen, können Sie den Timer wieder manuell starten.

Um die Diagnosen einer Behandlung einzutragen, können Sie oben auf den Umschalt-Button klicken:

<img width="741" height="740" alt="grafik" src="https://github.com/user-attachments/assets/f7c2e32a-0d3c-4b73-8754-a2d5b704fe26" />

Sie können hier entweder ICD-10 oder TI-Code Diagnosen wählen, oder über beide Codesystemtypen suchen. Auch hier können Sie die gewählten Elemente entweder ins obere Fenster ziehen oder durch Doppelklick auswählen.



## Bitte beachten

Die Stoppuhr, die automatische Verrechnung und die Textvorgaben sind nur als Assistenz gedacht. Letztlich bleibt es Ihre Verantwortung, Zeiten und Leistungen korrekt abzurechnen und die zu jeder Handlungsleistung vorgeschriebenen Untersuchungen auch korrekt vorzunehmen.  

Sie können auf die Automatik auch problemlos verzichten: Wenn Sie nicht auf den start-Knopf drücken, wird nichts automatisch erstellt. Mit ein wenig technischem Verständnis können Sie auch die Konfiguration anpassen (im  .jar in rsc/config.json).

## Konfiguration

```json
{
	"3010":{
		"autobilling_enabled": true,
		"initial_billing": "CA.00.0010",
		"followup_billing": {
			"code": "CA.00.0030",	
			"after": "5",
			"every": "1",
			"max": "15"
		},
		"stop_timer": {
            "AA.05.0010":"Blutdruck/Puls: \nGewicht: \nperiphere Pulse: oB\nZirkulation: oB\nVenenverhältnisse: oB",
            "AA.05.0020":"Lider: unauff\nKonjunktiven: unauff\nCornea: unauff\nBrechende Medien: unaauff\n,Kammerwinkel: normal\nPupillenmotilitöt: normal\nAugenmbeweglichkeit: normal\n",
			"AA.05.0030":"Ohrmuscheln: unauff\nGehörgang: unauff\nTrommelfell: unauff\nMastoid: unauff\nRegionale LK: unauff\n",
			"AA.05.0040":"Atmung: unauff\nMund: unauff\nTonsillen: bland\nRachen: unauff\nSinus: indolent\nAuskultation: unauff\nPerkussion: unauff\n",
			"AA.05.0050":"",
			"AA.05.0070":"",
			"AA.05.0080":"",
			"AA.05.0090":"",
			"AA.05.0100":"",
			"AA.05.0110":"",
			"AA.05.0120":"",
			"AA.05.0130":"",
			"AA.05.0140":""
        },
	"continue_timer":{
		"AA.00.0060":"Besprechung: \n",
		"AA.00.0070":"Instruktion: \n",
		"AA.00.0080":"Konsilium: \n",
        "AA.00.0090":"Impfberatung: \n"
		}
	}
}
```
