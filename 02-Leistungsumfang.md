## Was kann das Programmsystem immer noch nicht?
- Zur hohen Schule im Gesundheitswesen gehört in Deutschland die elektronische Gesundheitskarte (eGK). Leider ist es mir bis heute nicht gelungen, die Karten der AOK zu lesen.
- Wegen Mangel an Zeitüberfluss habe ich es bis jetzt noch nicht geschafft, das System von "Frames" auf "Responsive" umzustellen. Als ich mit der Arbeit anfing, gab es gerade ein Jahr das IPhone und das war mir zu teuer ...
- Im Gegensatz zu anderen Projekten habe ich immer Wert auf die Anpassung und Integration von neuen nützlichen Funktionen gelegt, leider blieb dabei die Pflege aller Systemkomponenten etwas auf der Strecke. Ich bin eben im Moment allein und dann kann man nicht alles machen. Zum Glück ist aber quelloffene Software sehr nachhaltig und funktioniert lange ...
- Es gibt keine kalendergestützte Terminverwaltung! Dazu gibt es heute gute web-basierte Lösungen (Doctolib, für die die zahlen möchten oder nur als Beispiel https://easyappointments.org/ usw.)
- Viele Zeilen sind uralt und entsprechen nicht den heutigen Programmierstil. Pardon, bitte verbessert es :-)
- Bei der Nutzung fällt sicher noch viel auf ...

## Was kann es denn nun?
Das Programmsystem entstand mit Hilfe einer laufenden Praxis für Physiotherapie und hat sich natürlich an deren Bedürfnissen orientiert, es ist also "Nutzergetrieben" entwickelt worden. Folgende Aufgaben werden unterstützt:
- Allgemein
  - Verwaltung von Patientendaten (Einlesen der eGK bei gesetzlich Versicherten. E-Mail an den Patienten)
  - Verwalten der Rezeptdaten 
  - Verwalten von Daten der Krankenkassen auf der Basis der Kostenträgerdateien des GKV-Spitzenverbandes (siehe https://www.gkv-datenaustausch.de)
  - Verwaltung der bundeseinheitlichen (Behandlungs-) Positionen nach Maßgabe des GKV-Spitzenverbandes
  - Personalverwaltung (Mitarbeiter)
   - Abrechnung auf Provisionsbasis
  - Statistiken
   - Umsatzergebnisse pro Mitarbeiter/für die gesamte Praxis
   - Umsatz pro Arzt
   - Umsatz pro Rezeptposition
  - Ärzteveraltung
  - Kassenverwaltung einschließlich der "Sonderlocken" wie Beihilfe, Heilfürsorge usw.
  - Buchhaltung mit Kontenplan
- Philosopie: "Der Browser ist die Schnittstelle", alle Funktionen über Browser gesteuert 
  (winzige Ausnahme: eGK lesen, dabei ist das Kartenlesegerät am Server angeschlossen. Ist es an einem
   Client angeschlossen, muss man die gelesenen Daten einmal hochladen. Danach sind die gelesenen Daten sofort im Browser abrufbar)
- Besonderheiten
  - Elektronische Patientenakte, Ausgabe der Patienten-Notizen auf einem Tablet direkt beim Behandler
    - Ersterfassung der Patientendaten (bei gesetzlich Versicherten) mit der elektronischen Gesundheitskarte.
    - Erstellung von Behandlungsverträgen, Einscannen und Ablage der vom Patienten unterschriebenen Fassung
    - Verwaltung von .jpg und .odt Files pro Rezept und/oder Patient
    - Einscannen des Rezeptes zur Vermeidung von Papierkopien
    - Fotografieren von Rezepten und sonstigen Unterlagen auch mit Smartphone/Tablet möglich
    - Erfassen des PDF417 Codes auf den Rezepten und automatisches Anlegen dieser Rezepte (geht nur bei gesetzl. Versicherten)
  - Rechnung kann auch per Mail gesendet werden (sinnvoll bei nicht gesetzlich Versicherten, also den Selbstzahlern)
  - Behandlungsverträge per E-Mail zustellbar
  - Alle relvanten Patientenunterlagen (Behandlungsvertrag, Rechnung usw.) werden über Browser erstellt.
  - Berechung der Zuzahlungen für gesetzlich Versicherte, Ausgabe von Zuzahlungsquittung, Überwachung, ob Zuzahlung erfolgt ist.
  - Prüfung der Rezepte nach aktueller Heilmittelrichtlinie, Markierung im Ampelsystem (grün: ok, gelb: Warnung, rot: nicht abzurechnen)
  - Hochladen von Rezepten eines bekannten Web-Servers, falls die Praxis ein Interangebot hat. Damit ein Angebot für Patienten,
    ihr Rezept mit dem Smartphone zu fotografieren und hochzuladen. Vorteil: Diese Rezept können sehr schnell erfasst werden,
    falls zbarimg dann PDF17 lesen könnte, könnten sie noch automatisch angelegt werden.
    Es kann ein beliebiger Web-Server bei jedem Provider im Internet genutzt werden. Voraussetzungen: ssh-Zugang, Erlaubnis
    zum Ausführen von php-Scripts.
