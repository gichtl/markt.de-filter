# markt.de-filter
Dieses Userscript dient der Fein-Filterung von Anzeigen auf Markt.de. Zusammen mit dem Webblocker uBlock Origin lassen sich damit komfortabel die Suchergebnisse den eigenen Bedürfnissen anpassen und deutlich entschlacken. Übrig bleiben dann nur noch die wenigen Anzeigen die einen wirklich interessieren.

Getestet auf Firefox. Funktioniert aber ebenso in Chrome.


## Einrichtung
### 1) Zuerst den Adblocker uBlock Origin installieren.
https://github.com/gorhill/uBlock
   
Danach in die Einstellungen und unter "Meine Filter" fügt man folgende Zeilen als Grundstock hinzu:

```
! Highlight Galerie und Top Anzeigen
markt.de##.clsy-c-search__carousel
markt.de##.clsy-c-search-topads

! pushup und vip ausblenden (optional)
!markt.de##.markt_upselling_pushup
!markt.de##.clsy-indicator-vip:upward(li)

! *** KI Bilder ***
markt.de##.clsy-indicator-aigen:upward(li)

! Länder Filter
markt.de##.clsy-c-result-list-item:has-text(/Asia|\bAsien|Viet|Thai/i)
```
Die Zeilen die mit einem Ausrufezeichen beginnen sind Kommentare.

Die Checkbox "Eigene Filter aktivieren" nicht vergessen zu aktivieren.



### 2) Danach Violentmonkey installieren.
https://violentmonkey.github.io/
   
Violentmonkey bietet eine Umgebung um komfortabel Userscripte im Browser laufen zu lassen.


### 3) Nun das markt.de-filter-script installieren.
Dazu einfach das Script von dieser seite hier laden oder auf https://github.com/gichtl/markt.de-filter/raw/refs/heads/main/markt.de-filter.user.js klicken.\
Dann öffnet sich Vilentmonkey und fragt ob das Skript installiert werden soll. Das bestätigen.

## Benutzung
Fortan wird bei allen Anzeigen rechts unten "❌" angezeigt.

<img width="562" height="200" alt="Filterskript" src="https://github.com/user-attachments/assets/ece31af4-c545-49b2-a2f6-339b49e76cf0" />

Klickt man darauf so verschwindet die Anzeige auf Nimmerwiedersehen. So kann man ähnlich wie bei Tinder die lästigen Anzeigen alle wegswipen.\
Gleichzeitig erscheint ganz rechts unten auf der Seite "Anzeigen Verwalten". Dort kann man die gelöschten Anzeigen wieder rückgängig machen.

## Datenhaltung
Die Filter sind nur innerhalb vom Browser gespeichert. Um die dauerhaft zu behalten kann man die entweder unter "Anzeigen Verwalten" per "uBlock-Export" in die Zwischenablage kopieren und bei uBlock unter "Meine Filter" anfügen. Oder man verwendet "uBlock Sync (Download)", was die Filter in eine Datei schreibt. Diese kann man anschließend im uBlock per "Importieren und ergänzen ..." anfügen.

Im Anschluß löscht man mit "alle Filter löschen" die übertragenen Filter und hält damit die Liste klein.
