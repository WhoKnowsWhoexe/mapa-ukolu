# Mapa úkolů

Myšlenková mapa pro rozklad velkých úkolů na menší. Bubliny se dají přetahovat, barvit, sbalovat, propojovat a odškrtávat.

- Běží v prohlížeči na počítači i na telefonu (lze přidat na plochu jako aplikaci).
- Po přihlášení účtem Google se mapy synchronizují přes Firebase (Firestore). Funguje i offline.
- Data každého uživatele jsou chráněná pravidly Firestore – číst a měnit je může jen jejich vlastník.

Konfigurace Firebase je v `index.html` (`window.FIREBASE_CONFIG`). Tyto údaje nejsou tajné, bezpečnost zajišťují pravidla databáze.
