# Ma Boutique — page de présentation et de téléchargement

Page indépendante de l'application. Elle se compose de quatre fichiers à publier tels quels, chez n'importe quel
hébergeur de pages statiques :

- `index.html` : la page ;
- `style.css` : sa feuille de style (même design que l'application) ;
- `logo.png` : le logo ;
- rien d'autre n'est nécessaire.

## Modifier la page

- **Textes, liens de téléchargement, contacts** : modifier `index.html` (rechercher le texte ou l'adresse à changer).
  Quand une nouvelle version des applications est publiée, mettre à jour les liens `.../v1.0.0/...`, les tailles
  (« environ 16,8 Mo »…) et la mention « version 1.0.0 ».
- **Si vous ajoutez de nouveaux styles** (nouvelles classes) : régénérer `style.css` :

      npx tailwindcss@3.4.17 -c outils/tailwind.config.cjs -i outils/input.css -o style.css --minify

## Tester

    node --test tests/page.test.mjs

Vérifie les liens et les contacts, l'absence de jargon, l'accessibilité de base (onglets au clavier, mouvement réduit),
la présence de toutes les classes de style et des animations, la mise en avant de la version adaptée à l'appareil et
l'ouverture de Facebook (voir ci-dessous).

## Facebook sur Android

Le profil est désigné par son identifiant numérique (`100006783000271`). Sur Android (hors navigateurs intégrés à Facebook,
WhatsApp, Instagram…), un appui lance une séquence : Facebook Lite d'abord (adresse `fb://profile/<identifiant>` visant
`com.facebook.lite`), sinon Facebook (`com.facebook.katana`), sinon le profil dans le navigateur
(`https://www.facebook.com/profile.php?id=<identifiant>`). Si une application s'ouvre, la séquence s'arrête. Ailleurs
(ordinateur, iPhone, navigateurs intégrés), le lien est un lien ordinaire.

Pour changer de profil : modifier l'identifiant (`FACEBOOK.id`) et l'adresse du lien dans `index.html`.

## Aperçus animés

Cinq aperçus (en-tête et les quatre onglets), chacun en version ordinateur et téléphone. Les étapes sont données par les attributs `data-on` et `data-tap` dans `index.html`. Ils reprennent les libellés réels de l’application : les mettre à jour si ceux-ci changent.
