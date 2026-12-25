# Datenschutzerklärung TVDev

TVDev wird von Jan Sallads bereitgestellt. Diese Erklärung beschreibt den Umgang der App mit Informationen.

TVDev verbindet sich mit einem ausdrücklich ausgewählten Fernseher im lokalen Netzwerk. Die optionale Netzwerkdiagnose liest die öffentlich angebotene Gerätebeschreibung und prüft die offiziellen Entwicklermodus-Anschlüsse der gewählten privaten Adresse. Die Ergebnisse bleiben lokal. Andere Geräte werden nicht per Broadcast gesucht und Verbindungsdaten werden nicht an den Entwickler geschickt.

Gerätenamen, Adressen, gepinnte SSH-Fingerabdrücke, Verbindungsmodus, Port/Benutzername eines bestehenden SSH-Zugangs und das zuletzt bestätigte Ablaufdatum bleiben in lokalen Einstellungen. Der Entwicklerschlüssel samt Passphrase bzw. das eingegebene SSH-Passwort werden im gerätegebundenen Apple-Schlüsselbund gespeichert. Sie dienen nur zur Anmeldung am gekoppelten TV. Beim Entfernen eines TVs werden seine Zugangsdaten und Erinnerungen gelöscht. Diagnosewerte und App-Liste werden lokal angezeigt.

Bei ausdrücklicher Abfrage des Sitzungslimits wird die bestehende Sitzungskennung vom TV gelesen und per HTTPS ausschließlich an den offiziellen Entwicklermodus-Dienst von LG übermittelt. TVDev speichert oder protokolliert diese Kennung nicht. LG verarbeitet die Anfrage nach den eigenen Datenschutzregeln. Optionale lokale Benachrichtigungen basieren auf dem zuletzt bestätigten Ablaufdatum; es findet keine dauerhafte Hintergrundüberwachung statt.

Wenn der Nutzer ausdrücklich ein autorisiertes Entwicklerpaket per HTTPS-Link importiert, ruft TVDev die ausgewählte URL ab (dabei erhält der Quellserver übliche Verbindungsdaten), prüft das Paket lokal und ermittelt dessen SHA-256-Prüfsumme. Paketdaten werden nicht an den Entwickler gesendet und erst nach Bestätigung der Installation an den ausgewählten TV übertragen. Der Modus für bestehende SSH-Zugänge ist auf lesende Diagnose beschränkt.

TVDev nutzt keine Werbung, Analyse oder einen eigenen Server. Apple wickelt Vertrieb und Zahlung nach den eigenen Datenschutzregeln ab. TVDev erhebt keine Daten zu Marketingzwecken. Meldungen auf GitHub werden durch GitHub verarbeitet; veröffentliche dort keine sensiblen Angaben.

Bei Fragen: [Support](https://github.com/LilaQ/TVDev-issues). Stand: 25. Dezember 2026.
