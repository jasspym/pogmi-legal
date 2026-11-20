# Pages légales — POGMI

Ces pages sont publiées par GitHub Pages pour l'application POGMI (Jasspym Studio LLC,
`com.jasspym.pogmigame` sur iOS, `com.jasspym.pogmi` sur Android).

| Page | Adresse | Usage |
|---|---|---|
| Politique de confidentialité | https://jasspym.github.io/pogmi-legal/ | App Store, Google Play, message RGPD AdMob, lien du jeu |
| Assistance | https://jasspym.github.io/pogmi-legal/support.html | URL d'assistance App Store, site Web Play |
| Conditions d'utilisation | https://jasspym.github.io/pogmi-legal/conditions.html | lien du jeu |
| Mentions légales | https://jasspym.github.io/pogmi-legal/mentions.html | lien du jeu |

**Ces adresses ne doivent pas changer** : les magasins les vérifient, et un
lien mort est un motif de rejet.

Le contenu décrit ce que le code fait réellement, relu le 15 septembre 2026 :

- ce qui est enregistré : `lib/data/schema.dart` (profil, réglages, partie) ;
- la publicité : `lib/state/pubs_providers.dart` — aucune requête avant la
  première offre de vidéo, consentement UMP puis suivi d'Apple, vidéo
  récompensée seule (fin de partie et bilan de niveau), jamais sur le secteur
  du jour ;
- les rappels : `lib/state/notifications_providers.dart` (locaux uniquement) ;
- l'achat : `lib/state/achats_providers.dart`.

Les déclarations des magasins (étiquettes App Privacy, sécurité des données
Play) doivent rester cohérentes avec la section Publicité : identifiant
publicitaire, position approximative, interactions et diagnostics collectés
par le SDK Google Mobile Ads.

**Toute évolution de l'un de ces fichiers demande de relire ces pages.**
