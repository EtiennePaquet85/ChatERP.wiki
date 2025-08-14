# Workflow de gestion des Issues

## 1. Création et nommage de l’Issue (en français)  
**Objectif :** Formaliser une correction de bug, une demande de fonctionnalité, une exécution de tâche ou un ajout de test.

**Nommage :** Utiliser un format clair et structuré pour faciliter le suivi et la traçabilité des demandes. Ce format doit être utilisé comme titre de l’issue, sans crochets, avec un espace avant et après les deux-points.

- **Format :**  
~~~
CHRP-<numéro> : <Résumé descriptif court en français>
~~~

- **Exemples :**  
~~~
CHRP-11 : Corriger l'erreur à la connexion sur saisie invalide
CHRP-15 : Ajouter le flux d’authentification utilisateur
CHRP-19 : Mettre à jour la documentation du projet
CHRP-23 : Ajouter des tests d'intégration
~~~

**Type d’issue :** Sélectionner le template approprié (Bug Report, Feature Request, Task Record, Test Review).

**Contenu :** Fournir une description détaillée, un objectif clair, les étapes pour reproduire ou implémenter, et les critères d’acceptation selon le template.

---

## 2. Création et nommage de la branche  
**Objectif :** Corriger un bug, développer une fonctionnalité, exécuter une tâche ou implémenter un test de manière isolée.

**Nommage :** Le nom de la branche reprend l’identifiant de l’issue (en anglais, sans espaces ni deux-points), suivi d’un suffixe décrivant la tâche, en minuscules avec tirets. Un préfixe type (bugfix/, feature/, task/, test/) est optionnel mais recommandé, pour indiquer clairement le type d'issue.

- **Format :**  
~~~
git checkout -b CHRP-<numéro>-<description-courte>
~~~

- **Exemples :**  
~~~
git checkout -b CHRP-11-login-crash
git checkout -b CHRP-15-authentication-flow
git checkout -b CHRP-19-update-projet-doc
git checkout -b CHRP-23-add-integration-tests
~~~

- **Exemples avec préfixe (optionnel) :**  
~~~
git checkout -b bugfix/CHRP-11-login-crash
git checkout -b feature/CHRP-15-authentication-flow
git checkout -b task/CHRP-19-update-projet-doc
git checkout -b test/CHRP-23-add-integration-tests
~~~

---

## 3. Travail sur la branche  
**Objectif :** Documenter les modifications de manière claire et concise.

**Bonnes pratiques :**  
  - Un commit = une modification logique unique
  - Utiliser l’impératif et l’anglais pour le message
  - Éviter d’inclure l’ID de l’issue sauf en option pour faciliter le suivi

**Nommage :** Rédiger les messages de commit en anglais, en décrivant uniquement la modification effectuée, sans l’ID de l’issue. Un ID de l’issue au début du message [entre crochets] est optionnel mais recommandé, pour faciliter le suivi dans certains outils d’intégration.

- **Format :**  
~~~
git commit -m "<résumé descriptif court en anglais>"
~~~

- **Exemples :**  
~~~
git commit -m "fix login crash on invalid input"
git commit -m "add user authentication flow"
git commit -m "update project documentation"
git commit -m "add integration tests"
~~~

- **Exemples avec ID (optionnel) :**  
~~~
git commit -m "CHRP-11 : fix login crash on invalid input"
git commit -m "CHRP-15 : add user authentication flow"
git commit -m "CHRP-19 : update project documentation"
git commit -m "CHRP-23 : add integration tests"
~~~

---

## 4. Push de la branche vers le dépôt distant  
**Objectif :** Rendre le travail disponible sur le dépôt distant afin de permettre l’ouverture d’une Pull Request.

**Nommage :** Le nom de la branche utilisé dans la commande doit être identique à celui défini à l’étape 2.

- **Format :**  
~~~
git push -u origin <nom-de-branche>   # Première fois (nouvelle branche)
git push                              # Mises à jour ultérieures
~~~

- **Exemple :**  
~~~
git push -u origin feature/CHRP-15-authentication-flow
git push
~~~

---

## 5. Création de la Pull Request (PR)  
**Objectif :** Soumettre les changements pour revue et validation avant fusion dans la branche principale.

**Nommage :** Utiliser l’identifiant de l’issue [entre crochets] pour différencier la PR de l’issue et faciliter la reconnaissance, suivi d'un court résumé en anglais.

- **Format :**  
~~~
[CHRP-<numéro>] : <résumé descriptif court en anglais>
~~~

- **Exemples :**  
~~~
[CHRP-11] : fix login crash on invalid input
[CHRP-15] : add user authentication flow
[CHRP-19] : update project documentation
[CHRP-23] : add integration tests
~~~

**Contenu :**  
  - Fournir un résumé des changements apportés  
  - Fournir une checklist minimale :  
    - Code compiles without errors
    - All tests pass successfully
    - Test coverage maintained or improved
    - Documentation updated where applicable
    - Changes comply with coding standards
  - Fournir des références (# de l'issue associée, etc.)

---

## 6. Revue et fusion  
**Objectif :** Valider et fusionner les changements dans la branche principale, soit main ou dev selon la convention du projet.

**Étapes :**  
  - Réviser via GitHub ou outil équivalent  
  - Appliquer des commentaires clairs et pertinents  
  - Fusionner les changements dans la branche principale (main ou dev)

---

## 7. Nettoyage  
**Objectif :** Supprimer les branches de fonctionnalité pour garder le dépôt propre.

**Nommage :** Supprimer la branche créée à l’étape 2, en utilisant le même nom de branche.

- **Format :**  
~~~
git branch -d <nom-de-branche>              # Supprimer localement
git push origin --delete <nom-de-branche>   # Supprimer sur le dépôt distant (si la suppression automatique n’est pas activée)
~~~

- **Exemple :**  
~~~
git branch -d feature/CHRP-15-authentication-flow
git push origin --delete feature/CHRP-15-authentication-flow
~~~

---

## 8. Fermeture de l’Issue dans le Kanban  
**Objectif :** Valider que la tâche est complètement terminée avant de fermer l’Issue.

**Étapes :**  
  - Une fois la PR validée et fusionnée, faire toutes les vérifications (tests, documentation, déploiement) avant de fermer l’Issue.  
  - Ensuite, fermer l'Issue en déplaçant manuellement l'item correspondant dans la colonne **Done** du tableau Kanban.

---

## Résumé visuel du workflow
~~~
Issue créée (CHRP-15 : Ajouter le flux d’authentification utilisateur)
       ↓
Branche créée (git checkout -b feature/CHRP-15-authentication-flow)
       ↓
Travail et commits (git commit -m "add user authentication flow")
       ↓
Push vers dépôt distant (git push -u origin feature/CHRP-15-authentication-flow)
       ↓
PR ouverte ("[CHRP-15] : add user authentication flow")
       ↓
Revue, validation, fusion (merge PR via GitHub ou ligne de commande)
       ↓
Branche supprimée (git branch -d feature/CHRP-15-authentication-flow)
       ↓
Issue fermée manuellement dans Kanban (section Done)
~~~
