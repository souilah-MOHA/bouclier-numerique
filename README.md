# Bouclier numérique

Trois vérifications de sécurité, faites dans ton navigateur. **[Ouvrir l'application](https://souilah-moha.github.io/bouclier-numerique/)**

*Check a suspicious link, a password or a downloaded file. Nothing is sent anywhere.*

- **Lien** : repère les pièges courants (faux nom de marque, lettres remplacées, lien raccourci, signe @).
- **Mot de passe** : mesure sa solidité et peut en créer un.
- **Fichier** : compare le SHA-256 avec celui du site officiel.

## Limites

L'outil ne connaît pas la liste des sites dangereux : un résultat sans alerte ne prouve pas qu'un lien est sûr.

## Projet utilisé

Le test de mot de passe utilise [zxcvbn 4.4.2](https://github.com/dropbox/zxcvbn), de Dan Wheeler et Dropbox, sous licence MIT (`LICENSE-zxcvbn.txt`). Le reste du code est sous licence MIT (`LICENSE`).

## Auteur

Mohammed Souilah, étudiant en CPGE TSI à Oujda (Maroc). Projet réalisé avec l'aide de Claude (IA).
