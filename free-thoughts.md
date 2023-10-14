_część tych przemyśleń zostanie urzeczywistniona_

kernel framebuffer:
* pierwszy proces, który poprosi o właściwości zostanie jego właścicielem
* właściciel może zawnioskować o modyfikację:
  * zmiana rozdzielczości
  * ustanowienie nowego właściciela

window manager:
* będzie się komunikował tylko z pierwszym właścicielem żądania,
* wszelkie inne żądania utworzenia okna będą przekierowywane do właściciela pierwszego okna
