# Le site sonaptic.fr

Le site complet, prêt à publier : l'accueil (à partir de la maquette de Robin, animé) et toutes les pages qu'Apple demande.

- **Aperçu** : https://claude.ai/artifact/A6mdzwjxs5cJoBcXpCg3xn (privé).
- **Ne pas modifier ces fichiers à la main** : ils sont générés. Les sources sont `scripts/site/accueil.html` (l'accueil), `scripts/site/aide.md` (l'aide) et les textes de l'app, `HapticHub/Legal/*.md`. Pour tout refaire :

```bash
python3 scripts/site/generer-site.py
```

## Les pages

| Adresse | Page | Champ d'App Store Connect |
|---|---|---|
| `/` | Accueil | URL marketing |
| `/aide/` | Aide : contact, questions courantes, abonnement, données, sécurité | URL d'assistance (obligatoire) |
| `/confidentialite/` | Politique de confidentialité (le texte de l'app) | URL de la politique de confidentialité (obligatoire) |
| `/conditions/` | Conditions d'utilisation et de vente (le texte de l'app) | Lien « Conditions d'utilisation » de la description (abonnements) |
| `/mentions-legales/` | Mentions légales (le texte de l'app) | — |
| `/licences/` | Licences des composants tiers et des polices | — |
| `/.well-known/security.txt` | Où signaler une faille ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) | — |
| `/404.html` | Page introuvable | — |

## Ce qui bouge (sur ordinateur)

- **Un seul iPhone traverse la page.** Il glisse, tourne et change d'écran d'une section à l'autre. Il se pose toujours à la place que la mise en page lui garde : jamais sur un texte.
- **Chaque section reste à l'écran le temps qu'il faut.** On continue de défiler et le contenu arrive au fil du défilement : il faut défiler davantage pour avancer, sans que la molette soit freinée.
- **Autour de moi** : les sous-titres arrivent un par un et s'écrivent mot à mot derrière leur curseur, comme dans l'app.
- **Musique** : l'iPhone vibre en rythme, les barres dansent, les sensations arrivent une à une.
- **Veille** : les sons reconnus arrivent, puis la notification « On sonne à la porte » descend et l'iPhone vibre.
- **Souvenirs** : « Votre contenu. Des sous-titres. Des vibrations. » arrive ligne par ligne.
- **Sur téléphone**, chaque section garde son propre iPhone, et les sous-titres s'écrivent quand ils arrivent à l'écran.
- **Si « Réduire les animations » est activé**, rien ne bouge et tout est visible tout de suite.

## Sécurité et vie privée

- **Aucun cookie, aucune mesure d'audience, rien qui vienne d'un autre site** : les polices (`fonts/`) et les images sont servies par le site lui-même. Pas de bandeau cookies à prévoir.
- **Une politique de sécurité du contenu (CSP)** dans chaque page : seul le script de l'accueil, reconnu par son empreinte, peut s'exécuter ; aucune ressource extérieure ne peut être chargée.
- **Les liens vers d'autres sites** ne transmettent pas l'adresse de la page (`no-referrer`).
- **security.txt expire** : relancer le générateur et republier au moins une fois par an.

## L'ergonomie

- Une barre en haut, toujours visible : le logo, les sections (celle où l'on est est surlignée) et « Rejoindre la bêta ». Des repères colorés à droite (ordinateur).
- Sur téléphone, un bouton « Rejoindre la bêta » à portée du pouce. Les adresses e-mail se copient d'un bouton.
- Pages de documents : sommaire, titres numérotés comme dans l'app, encadrés, impression propre (sans menus).
- Accessibilité : lien « Aller au contenu », titres dans l'ordre, textes alternatifs, contrastes vérifiés, cibles d'au moins 44 px, langue anglaise signalée pour les textes de licence.

## Pour le mettre en ligne

Le dépôt de l'app est privé. Le site va dans un **dépôt public à part** (voir « À faire », partie 1.6) : copier **tout le contenu de ce dossier** à sa racine, y compris les fichiers cachés `.nojekyll` et `.well-known/` (dans le Finder : Cmd + Maj + point pour les voir). Ce fichier LISEZMOI peut rester ou non.
