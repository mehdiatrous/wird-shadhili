# الورد الشاذلي — Application Android (Play Store)

Projet prêt à compiler : application web (`www/`) emballée avec Capacitor 8, rappels natifs (notification quotidienne + rappel du vendredi pour la Maghara), polices hors ligne, données 100 % sur le téléphone.

- Identifiant : `tn.atrous.wirdshadhili` (définitif une fois publié : à changer **avant** le premier envoi si tu veux)
- Icône, splash, icône 512 px et bannière 1024×500 : déjà générés (`store/`)
- Politique de confidentialité : `privacy.html` (remplace `VOTRE_EMAIL`)

## Étape 1 — Compiler sans rien installer (GitHub Actions)

1. Crée un dépôt **privé** sur github.com (ex. `wird-shadhili`).
2. Depuis un PC : « Add file → Upload files », glisse **tout le contenu** de ce dossier (y compris le dossier caché `.github`). Si `.github` ne passe pas, crée le fichier `.github/workflows/build.yml` à la main et colle son contenu.
3. Dans le dépôt : **Settings → Secrets and variables → Actions → New repository secret**, crée les 4 secrets avec les valeurs du fichier `KEYSTORE-SECRET.txt` :
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
4. Onglet **Actions → Build Android → Run workflow**. Après ~5 min, télécharge l'artefact `wird-shadhili` :
   - `app-debug.apk` → à installer directement sur ton téléphone pour tester
   - `app-release.aab` → le fichier à envoyer sur Play Console

Chaque nouveau lancement augmente automatiquement le numéro de version.

⚠️ Garde `upload-wird.jks` et `KEYSTORE-SECRET.txt` en lieu sûr (hors du dépôt). Avec la « signature d'application Play » activée, Google peut réinitialiser cette clé si tu la perds, mais c'est une procédure lente.

## Étape 2 — Play Console

1. Crée un compte développeur **personnel** sur play.google.com/console (25 $ une seule fois, vérification d'identité).
2. **Créer une application** → nom « الورد الشاذلي », gratuite.
3. Remplis : fiche du Store (textes ci-dessous, `store/icon-512.png`, `store/feature-graphic-1024x500.png`, 2 à 8 captures d'écran du téléphone), classification du contenu, public cible (adultes), sécurité des données (**aucune donnée collectée ni partagée**), URL de la politique de confidentialité.
4. **Test fermé** : envoie le `.aab`, ajoute au moins **12 testeurs** (adresses Gmail : famille, frères de la tariqa) qui acceptent le lien et gardent l'app installée **14 jours d'affilée**. Obligatoire pour les nouveaux comptes personnels.
5. Après 14 jours : « Demander l'accès à la production », réponds aux questions, puis publie.

### URL de la politique de confidentialité
Le plus simple : dans le dépôt, **Settings → Pages → Branch : main → Save**. L'adresse sera `https://<ton-pseudo>.github.io/wird-shadhili/privacy.html`. (Pour GitHub Pages gratuit le dépôt doit être public ; sinon, mets `privacy.html` dans un petit dépôt public séparé.)

## Textes de la fiche Play Store

**Titre (30 car. max)** : الورد الشاذلي – أربعون يومًا

**Description courte (80 car. max)** :
رفيقك اليومي في الورد الشاذلي: حزب البحر، الأذكار، الصلاة والحفظ في ٤٠ يومًا

**Description longue** :
تطبيق بسيط وهادئ يرافقك أربعين يومًا لتجديد العهد والالتزام بالطريق الشاذلي.
• عدّاد للورد اليومي: الاستغفار، الصلاة على النبي ﷺ، التهليل
• متابعة الصلاة (حاضرة أو قضاء)، أذكار الصباح والمساء، حزب البحر وحفظ صفحة من القرآن
• حلقة الأربعين يومًا ترى فيها تقدّمك
• نص حزب البحر ودعاء الإمام الشاذلي داخل التطبيق
• تذكير يومي، وتذكير بالمغارة يوم الجمعة
• مواعيد الوظائف السنوية
• يعمل بدون إنترنت، بلا إعلانات، وبياناتك تبقى على هاتفك فقط

## Monétisation (plus tard)
Version 1 gratuite pour passer le test et obtenir des avis. Ensuite : bouton de don (sadaqa) ou option premium (audio, statistiques, sauvegarde) via la facturation Google Play — à ajouter dans une version 2.

## Modifier l'application
Le contenu est dans `www/index.html`. Après une modification, relance simplement le workflow GitHub.
