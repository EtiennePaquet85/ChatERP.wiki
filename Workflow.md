# Workflow de gestion des Issues

## 1. Création et nommage de l’Issue (en français)  
**Objectif :** Formaliser une demande de fonctionnalité, de correction de bug ou d'exécution de tâche.

**Nommage :** Utiliser un format clair et structuré pour faciliter le suivi et la traçabilité des demandes. Ce format doit être utilisé comme titre de l’issue, sans crochets, avec un espace avant et après les deux-points.

- **Format :**

~~~
CHRP-<numéro> : <Résumé descriptif court en français>
~~~

- **Exemples :**

~~~
CHRP-8 : Ajouter le flux d’authentification utilisateur
CHRP-42 : Corriger l'erreur à la connexion sur saisie invalide
CHRP-15 : Mettre à jour la documentation du projet
CHRP-23 : Ajouter des tests d'intégration
~~~

**Type d’issue :** Sélectionner le template approprié (Feature Request, Bug Report, Task Record, Test Review).

**Contenu :** Fournir une description détaillée, un objectif clair, les étapes pour reproduire ou implémenter, et les critères d’acceptation selon le template.

---

## 2. Création et nommage de la branche  
**Objectif :** Développer la fonctionnalité, corriger un bug ou effectuer une tâche de manière isolée.

**Nommage :** Le nom de la branche reprend l’identifiant de l’issue (en anglais, sans espaces ni deux-points), suivi d’un suffixe décrivant la tâche, en minuscules avec tirets. Un préfixe type (feature/, bugfix/, task/, test/) est optionnel mais recommandé.

- **Format :**

~~~
CHRP-<numéro>-<description-courte>
~~~

- **Exemples :**

~~~
CHRP-8-authentication-flow
CHRP-42-login-crash
CHRP-15-update-doc
CHRP-23-add-integration-tests
~~~

- **Avec préfixe optionnel :**

~~~
feature/CHRP-8-authentication-flow
bugfix/CHRP-42-login-crash
task/CHRP-15-update-doc
test/CHRP-23-add-integration-tests
~~~

---

## 3. Travail sur la branche  
**Nommage :** Rédiger les messages de commit en anglais, en décrivant uniquement la modification effectuée, sans l’ID de l’issue.

- **Format :**

~~~
git commit -m "<résumé descriptif court en anglais>"
~~~

- **Exemples :**

~~~
git commit -m "add user authentication flow"
git commit -m "fix login crash on invalid input"
git commit -m "update project documentation"
git commit -m "add integration tests"
~~~

- **Avec ID optionnel :**  
Il est possible, si nécessaire, d’inclure l’ID de l’issue au début du message, entre crochets, pour faciliter le suivi dans certains outils d’intégration.

~~~
git commit -m "CHRP-8 : add user authentication flow"
git commit -m "CHRP-42 : fix login crash on invalid input"
git commit -m "CHRP-15 : update project documentation"
git commit -m "CHRP-23 : add integration tests"
~~~

Pousser ensuite la branche vers le dépôt distant.

---

## 4. Création de la Pull Request (PR)  
**Nommage :** Utiliser un format avec crochets autour de l’identifiant, en anglais, pour différencier la PR de l’issue et faciliter la reconnaissance.

- **Format :**

~~~
[CHRP-<numéro>] : <résumé descriptif court en anglais>
~~~

- **Exemples :**

~~~
[CHRP-8] : add user authentication flow
[CHRP-42] : fix login crash on invalid input
[CHRP-15] : update project documentation
[CHRP-23] : add integration tests
~~~

**Description :**  
- Résumer les changements apportés.  
- Ajouter une checklist minimale :  
  - Code compiles  
  - All tests pass  
  - Test coverage maintained  
  - Documentation updated if necessary  
- Ajouter des captures d’écran, GIF ou vidéo de démonstration si pertinent.  
- Assigner les reviewers selon les règles du projet.

---

## 5. Revue et fusion  
- La PR est revue, les commentaires sont pris en compte.  
- Les modifications sont appliquées.  
- Une fois validée, la PR est fusionnée dans la branche principale (main ou dev).  

---

## 6. Nettoyage  
Supprimer la branche de fonctionnalité une fois fusionnée (si la suppression automatique n’est pas activée) :

~~~
git branch -d feature/CHRP-8-authentication-flow
git push origin --delete feature/CHRP-8-authentication-flow
~~~

---

## 7. Fermeture de l’Issue dans le Kanban (section Done)  
- Une fois la PR validée et fusionnée, faire toutes les vérifications (tests, documentation, déploiement) avant de fermer l’Issue.  
- Ensuite, fermer l'Issue en déplaçant manuellement l'item correspondant dans la colonne **Done** du tableau Kanban.

---

## Résumé visuel du workflow

~~~
Issue créée (CHRP-8 : Ajouter le flux d’authentification utilisateur)
       ↓
Branche créée (feature/CHRP-8-authentication-flow)
       ↓
Travail + commits ("add user authentication flow")
       ↓
PR ouverte ("[CHRP-8] : add user authentication flow")
       ↓
Revue, validation, fusion
       ↓
Branche supprimée
       ↓
Issue fermée manuellement dans Kanban (section Done)
~~~
