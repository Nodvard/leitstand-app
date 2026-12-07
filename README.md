# Nodvard Leitstand: Prüfsummen für App-Updates

Der Leitstand ist ein internes Werkzeug, mit dem das Nodvard-Projekt seine Entwicklung steuert. Er ist kein Produkt und nicht zur Installation durch Dritte gedacht.

Dieses Repository enthält nur zwei Dateien, die die Leitstand-App beim Update abfragt:

- `update.json`: aktuelle Version der App und die SHA-256-Prüfsumme ihres Pakets (`app.asar`). Die App lädt das Paket vom eigenen Server und übernimmt es nur, wenn die Prüfsumme mit diesem Eintrag übereinstimmt.
- `installer.json`: Version, Größe und SHA-256-Prüfsumme des Windows-Installers. Der Installer ist nicht signiert und wird nicht öffentlich verteilt.

Die Prüfsummen liegen absichtlich getrennt vom Update-Server, damit beide Angaben aus verschiedenen Quellen kommen.

Mehr über Nodvard: https://nodvard.com
