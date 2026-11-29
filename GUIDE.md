# Mettre Remboursé ! en ligne puis sur le Play Store, pas à pas

Ce dossier contient l'application complète, prête à mettre en ligne.

| Fichier | À quoi il sert |
|---|---|
| `index.html` | l'application |
| `confidentialite.html` | la politique de confidentialité exigée par Google |
| `manifest.webmanifest`, `sw.js`, `icons/` | ce qui permet de l'installer comme une application et de l'utiliser sans internet |
| `jspdf.umd.min.js` | l'outil qui fabrique le PDF de la lettre |
| `play-store/` | icône, bannière, captures d'écran et textes de la fiche Play Store |

**Avant tout :** ouvrez `confidentialite.html` avec un éditeur de texte (le Bloc-notes, par exemple) et remplacez `VOTRE-ADRESSE-EMAIL` par une adresse e-mail de contact. Google l'exige. Ou envoyez-la-moi et je le fais.

---

## Étape 1 : mettre l'application sur internet (gratuit, faisable depuis un téléphone)

On utilise **GitHub Pages** : hébergement gratuit, sans pièce d'identité.

1. Créez un compte sur **github.com/signup**, avec le nom d'utilisateur **rembourse-app**.
2. Sur GitHub : **+** → **New repository** → nom `rembourse-app.github.io` → **Public** → **Create repository**.
3. Ouvrez **claude.ai/connect-github** et autorisez l'accès à ce dépôt.
4. Dites à Claude « c'est fait » : il dépose lui-même tous les fichiers.
5. L'application est en ligne à l'adresse **https://lodab440-lang.github.io/rembourse-/** (activation : dans le dépôt, **Settings** → **Pages** → Branch **main** → **Save**, si elle n'est pas déjà active).

Plus tard, on pourra brancher un nom de domaine à vous (par ex. `rembourse.fr`).

---

## Étape 2 : fabriquer le fichier Android (≈ 15 minutes, gratuit)

1. Allez sur **www.pwabuilder.com**.
2. Collez l'adresse de votre site et cliquez **Start**.
3. Cliquez **Package for stores**, puis **Android** → **Generate package**.
4. Dans les options :
   - **Package ID** : `app.rembourse` (ou ce que vous voulez, mais **on ne pourra plus jamais le changer**)
   - **App name** : `Remboursé !`
   - laissez le reste par défaut.
5. Téléchargez le fichier .zip. Il contient :
   - un fichier **.aab** : c'est l'application à envoyer à Google ;
   - un fichier **assetlinks.json** ;
   - un fichier **signing.keystore** et un texte avec ses mots de passe.

⚠️ **Le fichier `signing.keystore` et ses mots de passe sont précieux.** Sans eux, vous ne pourrez jamais mettre à jour l'application. Gardez-les à deux endroits (clé USB + Google Drive par exemple).

6. Mettez le fichier `assetlinks.json` dans un dossier `.well-known` à l'intérieur de `rembourse-app`, puis envoyez-le à Claude, qui le dépose sur le site. Cela prouve à Google que l'application et le site vous appartiennent tous les deux. Si ça vous paraît compliqué, envoyez-moi le fichier et je prépare le dossier.

---

## Étape 3 : créer votre compte développeur Google (≈ 30 minutes + quelques jours d'attente, 25 $)

1. Allez sur **play.google.com/console/signup** avec votre compte Google (Gmail).
2. Choisissez **« Vous-même »** (compte personnel), pas « Une organisation ».
3. Remplissez les infos : nom du développeur (le nom affiché sous l'application, par exemple « Remboursé ! » ou votre nom), e-mail et téléphone de contact.
4. Payez les **25 $** (une seule fois, à vie) par carte bancaire.
5. **Vérification d'identité** : Google demande une photo de votre carte d'identité ou de votre passeport. Ça prend de quelques heures à quelques jours.
6. **Vérification du téléphone Android** : Google demande d'installer l'application **« Google Play Console »** sur un téléphone Android et de vous y connecter. Suivez simplement ce qui s'affiche.

👉 Quand le compte est validé, dites-le-moi et on passe à la suite ensemble.

---

## Étape 4 : le test obligatoire (14 jours, 12 testeurs, gratuit)

Google exige que tout nouveau compte personnel fasse tester son application par **au moins 12 personnes pendant au moins 14 jours d'affilée** avant de pouvoir la publier pour tout le monde.

**Pendant que votre compte est vérifié, commencez déjà à trouver vos 12 testeurs** (prévoyez-en 15 au cas où certains se désinscrivent). Il leur faut :
- un téléphone **Android** (pas d'iPhone) ;
- une adresse **Gmail**.

Famille, amis, collègues, voisins, un groupe Facebook ou WhatsApp… Notez leurs adresses Gmail.

Ensuite, dans la Play Console :
1. **Créer une application** → nom `Remboursé !`, langue **Français**, type **Application**, **Gratuite**. Cochez les déclarations.
2. Menu de gauche **Tester et publier** → **Tests** → **Test fermé** → **Créer un canal** (ou utilisez le canal « Alpha » proposé).
3. Onglet **Testeurs** → **Créer une liste d'adresses e-mail** → collez les adresses Gmail de vos testeurs → enregistrez.
4. **Créer une release** → envoyez le fichier **.aab** de l'étape 2 → notes de version : « Première version » → **Enregistrer** puis **Envoyer pour examen**.
5. Copiez le **lien d'inscription** affiché dans l'onglet Testeurs et envoyez-le à vos testeurs. Chacun doit :
   - ouvrir le lien sur son téléphone Android ;
   - cliquer **« Devenir testeur »** ;
   - installer l'application depuis le Play Store ;
   - **ne pas se désinscrire pendant 14 jours** et l'ouvrir de temps en temps.

Message à envoyer aux testeurs :
> Salut ! Je lance une appli gratuite pour récupérer l'argent qu'on te doit (vol en retard, colis perdu, caution…). Google m'oblige à la faire tester 14 jours. Tu peux m'aider ? 1) Ouvre ce lien sur ton téléphone Android : [LIEN] 2) Clique « Devenir testeur » 3) Installe l'appli et garde-la 14 jours. Merci 🙏

---

## Étape 5 : la publication (≈ 1 heure + quelques jours d'examen)

Pendant les 14 jours de test, remplissez la fiche. Tout le texte est prêt dans `play-store/fiche-play-store.md`.

1. **Tableau de bord** de l'application → section **« Configurer votre application »** : répondez à chaque questionnaire avec les réponses du fichier `fiche-play-store.md` (confidentialité, annonces, classification, public cible, sécurité des données…).
2. **Accroître le nombre d'utilisateurs** → **Présence sur le Play Store** → **Fiche principale** : copiez le nom, la description courte et la description longue, puis envoyez l'icône, la bannière et les 4 captures du dossier `play-store/`.
3. Après les 14 jours : **Tableau de bord** → **Demander l'accès à la production**. Google pose quelques questions sur votre test. Répondez honnêtement : combien de testeurs, ce qu'ils en ont pensé, ce que vous avez amélioré.
4. Une fois l'accès accordé : **Production** → **Créer une release** → réutilisez le fichier .aab → **Envoyer pour examen**.
5. Google examine l'application, en général en quelques jours. Ensuite, elle est sur le Play Store, visible de tous. 🎉

---

## Coût total
- Nom de domaine : ≈ 10 €/an
- Compte Google Play : 25 $ une fois
- Tout le reste : gratuit

## Si vous bloquez
Faites une capture d'écran de ce que vous voyez et envoyez-la-moi. Je vous dirai exactement où cliquer.
