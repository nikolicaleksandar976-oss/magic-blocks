MAGIC BLOCKS — Build Your World
Android source package v1.3

ŠTA JE U PAKETU
- Igriva mobilna web igra: gradnja kuća, zgrada, prodavnica, drveća i blokova.
- Kretanje avatara, izbor avatara, novčići, dnevna nagrada i čuvanje sveta na uređaju.
- Opcioni WebSocket multiplayer server sa unapred zadatim porukama i čuvanjem zajedničkih građevina u JSON fajlu na serveru.
- PWA manifest i service worker.
- Capacitor konfiguracija za Android projekat.
- Nacrti opisa aplikacije i šablon politike privatnosti.

VAŽNO — ŠTA NIJE GOTOVO
Ovaj ZIP je izvorni projekat, nije potpisani Android App Bundle (.aab) i nije objavljena aplikacija. U ovom okruženju nije instaliran Android SDK/Gradle build alat, pa AAB nije moguće napraviti niti testirati ovde. Nije postavljen javni multiplayer server, domen, baza naloga, oglasi niti kupovine. Ne postoji garancija zarade.

ANDROID BUILD (potrebni su računar ili cloud build okruženje sa Node.js, Java i Android SDK):
1. Raspakuj ZIP.
2. U folderu projekta pokreni: npm install
3. Pokreni: npx cap add android
4. Pokreni: npx cap sync android
5. U Android Studio otvori folder android.
6. Podesi release signing key (čuvaj privatno; nikad ga ne šalji drugima).
7. Build > Generate Signed Bundle / APK > Android App Bundle.
8. Testiraj AAB na fizičkom Android telefonu pre slanja na Play Console.

MULTIPLAYER
Server je opcioni. Na Node.js hostingu pokreni npm install pa npm start. Hosting mora podržavati WebSocket; za javnu igru koristi WSS/HTTPS i trajni disk ili bazu. U igri unesi WSS adresu servera. Trenutni server čuva samo zajedničke postavljene objekte u world-state.json; nema naloge, moderaciju, zaštitu od varanja ni skaliranje za veliki broj igrača. Ne reklamirati kao globalno multiplayer iskustvo dok se ne uvede i testira produkcioni backend.

PRE GOOGLE PLAY OBJAVE
- Potrebni su Play Console nalog, potpisivanje, testiranje, ikona/snimci/feature graphic, privacy policy URL, Data safety obrazac, content rating i target audience.
- Popuni store/PRIVACY_POLICY_TEMPLATE_SR_EN.txt stvarnim podacima i objavi politiku na javnom URL-u.
- Pregledaj Google Play Families i pravila privatnosti ako igru namenjuješ deci.
- Oglasi i kupovine nisu implementirani u ovom paketu.
