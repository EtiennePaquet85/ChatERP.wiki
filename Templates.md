# Templates de création des Issues

Cette page explique les différents templates d’issues disponibles dans ChatERP ainsi que les catégories associées à chaque template.

**Objectif :** Guider les contributeurs à choisir le bon template et la bonne catégorie pour décrire leur demande ou problème.

---

## 1. Template Bug

Le template **Bug Report** doit être utilisé pour signaler un problème dans le système.

### Catégories de Bug

| Catégorie       | Description                                                     | Exemple                                      |
|-----------------|-----------------------------------------------------------------|----------------------------------------------|
| **Cosmetic**    | Problème d’apparence ou d’interface, sans impact fonctionnel.   | Mauvais alignement d’un bouton.              |
| **Crash**       | Problème critique provoquant une fermeture ou un arrêt brutal.  | L’application se ferme soudainement au démarrage. |
| **Error**       | Comportement erroné ou bug fonctionnel sans crash.              | Calcul incorrect dans un rapport.            |
| **Other**       | Bugs généraux non couverts par d'autres catégories spécifiques. | Comportement inattendu non classifiable.     |
| **Performance** | Problème affectant les performances ou la réactivité du système.| Temps de réponse trop long sur une requête.  |
| **Security**    | Vulnérabilité ou faille de sécurité détectée.                   | Injection SQL possible via un champ formulaire. |

---

## 2. Template Feature

Le template **Feature Request** est destiné à proposer de nouvelles fonctionnalités ou des améliorations.

### Catégories de Feature

| Catégorie          | Description                                                | Exemple                                      |
|--------------------|------------------------------------------------------------|----------------------------------------------|
| **functionality**  | Ajout ou amélioration majeure d’une fonctionnalité.        | Ajout d’un module de gestion des congés.     |
| **Infrastructure** | Changements liés à l’infrastructure, déploiement, CI/CD.   | Modification des pipelines CI/CD ou du fichier `render.yaml`. |
| **Integration**    | Ajout ou amélioration des intégrations externes ou API.    | Connexion avec un service tiers (ex: API).   |
| **Interface**      | Amélioration de l’expérience utilisateur ou de l’interface.| Refonte du formulaire d’entrée utilisateur.  |
| **Other**          | Nouvelles fonctionnalités générales non couvertes ailleurs.| Idée de fonctionnalité hors des catégories définies. |
| **Test**           | Ajout ou amélioration des tests automatisés.               | Nouveau test unitaire pour une fonction.     |

---

## 3. Template Task

Le template **Task Record** doit être utilisé pour des tâches diverses liées au développement ou à la maintenance.

### Catégories de Task

| Catégorie          | Description                                                     | Exemple                                                       |
|--------------------|-----------------------------------------------------------------|---------------------------------------------------------------|
| **Cleanup**        | Nettoyage, suppression de code ou fichiers obsolètes.           | Suppression de fichiers inutilisés ou refactoring léger.      |
| **Config**         | Modifications de configuration technique ou infrastructure.     | Mise à jour du fichier `.gitignore` ou Docker Compose.        |
| **Documentation**  | Rédaction, mise à jour ou correction de la documentation.       | Mise à jour du fichier `README.md`, de procédures ou guides.  |
| **Other**          | Tâches générales non couvertes par d’autres catégories.         | Organisation de fichiers divers.                              |
| **Script**         | Scripts ou automatisations liées au projet.                     | Script de migration de données.                               |
| **Workflow**       | Modifications des processus, automatisation, templates, règles. | Mise à jour des templates ou du fichier `CODEOWNERS`.         |

---

## 4. Labels associés

Chaque combinaison **Type - Catégorie** possède un label GitHub attitré, qui doit être ajouté à l’issue ou à la pull request pour faciliter la classification et le suivi.

| Type      | Catégorie          | Label GitHub              |
|-----------|--------------------|---------------------------|
| Bug       | Cosmetic           | `bug-cosmetic`            |
| Bug       | Crash              | `bug-crash`               |
| Bug       | Error              | `bug-error`               |
| Bug       | Other              | `bug-other`               |
| Bug       | Performance        | `bug-performance`         |
| Bug       | Security           | `bug-security`            |
| Feature   | Functionality      | `feature-functionality`   |
| Feature   | Infrastructure     | `feature-infrastructure`  |
| Feature   | Integration        | `feature-integration`     |
| Feature   | Interface          | `feature-interface`       |
| Feature   | Other              | `feature-other`           |
| Feature   | Test               | `feature-test`            |
| Task      | Cleanup            | `task-cleanup`            |
| Task      | Config             | `task-config`             |
| Task      | Documentation      | `task-documentation`      |
| Task      | Other              | `task-other`              |
| Task      | Script             | `task-script`             |
| Task      | Workflow           | `task-workflow`           |

---

## 5. Conseils pour bien utiliser les templates

* Choisissez le template correspondant au type général de votre demande (Bug, Feature, Task).  
* Sélectionnez la catégorie qui décrit le mieux la nature de votre issue ou demande.  
* Remplissez soigneusement toutes les sections du template pour fournir un maximum de détails.  
* Ajoutez un seul label correspondant pour faciliter le tri et le traitement.  
