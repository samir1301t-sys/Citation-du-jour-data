# Consignes pour Claude : Citation du jour : données

## Contexte
Données publiques du projet « Une citation par jour » (référentiel de citations publié pour les applications). Le code et le journal sont dans le dépôt `samir1301t-sys/Citation-du-jour`.

## 🧠 Cerveau partagé : à lire ET à mettre à jour

Le dépôt privé **`samir1301t-sys/cerveau`** est la mémoire commune de tous les projets de Samir. Claude s'appuie dessus et le tient à jour, dans chaque session de ce projet.

1. **En début de session** : `git pull` du cerveau, puis lire son `CLAUDE.md`, la fiche de ce projet (`projets/citation-du-jour.md`) et le registre des skills (`connaissances/registre-skills.md`) pour utiliser le bon skill.
2. **Pendant le travail** : avant de décider ou de chercher, vérifier si le cerveau a déjà la réponse (préférences, décisions transverses, connaissances, skills).
3. **En fin d'échange qui fait avancer le projet** : mettre à jour le cerveau, puis commit et push **dans le cerveau aussi** :
   - la fiche `projets/citation-du-jour.md` (état, décisions clés, questions ouvertes ; la créer si elle manque, et l'ajouter à `projets/README.md`) ;
   - toute décision ou connaissance utile à d'autres projets (dans `decisions/` ou `connaissances/`) ;
   - tout skill installé, créé ou retiré (fiche, paquet, registre) ;
   - une entrée datée en haut de `JOURNAL.md` du cerveau.
4. Ce qui ne concerne que ce projet (code, documents, journal détaillé) reste dans ce dépôt. Jamais de secret dans le cerveau.

## Règles de travail
1. Langue : français.
2. **Git** : la branche `main` fait foi. En début de session : `git pull`. En fin d'échange qui modifie des fichiers : commit en français (terminé par la ligne `Co-Authored-By` de Claude), puis `git push origin main`. Jamais de `--force`.
3. Jamais de clé API, de mot de passe ni de donnée personnelle dans les fichiers.
