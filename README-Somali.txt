AL-MISBAAX ACADEMY — Online starter

Faylasha:
- index.html: web app-ka Firebase ku xiran
- firestore.rules: xeerarka amniga Firestore

MUHIIM: ZIP-kan ma aha APK mana aha in la yiraahdo waa online ilaa la daabaco (deploy) oo roles-ka la dejiyo.

TALLAABOOYINKA LAGU DHAMMEYSTIRAYO:
1. Firebase Console > Firestore Database > Rules: ku dheji firestore.rules, kadib Publish.
2. Authentication > Users: samee user-ka maamulaha iyo 4 user oo macallimiin ah. Email kasta waa inuu shaqaynayo; password u samee qofka, hana la wadaagin.
3. Firestore > Data: samee collection la yiraahdo users.
4. User kasta u samee document ID-ga UID-ga uu ka helay Authentication > Users.
   Fields:
   admin user: role (string) = admin
   teacher users: role (string) = teacher
5. Deploy index.html adigoo adeegsanaya Firebase Hosting (waxaa loo baahan yahay terminal/CLI ama adeeg hosting kale oo HTTPS ah). Kaliya furitaanka file-ka telefoonka kuma filna.
6. Ka hor isticmaalka dhabta ah, tijaabi akoon kasta iyo xeerarka amniga.

App-kan wuxuu adeegsadaa Firebase Web SDK CDN. Firebase config apiKey waa client config, ma aha password; ha wadaagin service account private key.
Maamulka wuxuu arkaa activity log. Macallimiintu waxay arkaan xogta dugsiga; maamulka keliya ayaa akhriya activity log iyo tirtirid/updates xaddidan.
