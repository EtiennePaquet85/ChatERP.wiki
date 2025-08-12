# Templates de création des Issues

Cette page explique les différents templates d’issues disponibles dans ChatERP ainsi que les catégories associées à chaque template.

**Objectif :** Guider les contributeurs à choisir le bon template et la bonne catégorie pour décrire leur demande ou problème.

---

## 1. Template Bug

Le template **Bug Report** doit être utilisé pour signaler un problème dans le système.

### Catégories de Bug

| **Catégorie**       | Description                                                     | Exemple                                      |
|---------------------|-----------------------------------------------------------------|----------------------------------------------|
| **Cosmetic**        | Problème d’apparence ou d’interface, sans impact fonctionnel.   | Mauvais alignement d’un bouton.              |
| **Crash**           | Problème critique provoquant une fermeture ou un arrêt brutal.  | L’application se ferme soudainement au démarrage. |
| **Error**           | Comportement erroné ou bug fonctionnel sans crash.              | Calcul incorrect dans un rapport.            |
| **Other**           | Bugs généraux non couverts par d'autres catégories spécifiques. | Comportement inattendu non classifiable.     |
| **Performance**     | Problème affectant les performances ou la réactivité du système.| Temps de réponse trop long sur une requête.  |
| **Security**        | Vulnérabilité ou faille de sécurité détectée.                   | Injection SQL possible via un champ formulaire. |

---

## 2. Template Feature

Le template **Feature Request** est destiné à proposer de nouvelles fonctionnalités ou des améliorations.

### Catégories de Feature

| **Catégorie**        | Description                                                | Exemple                                      |
|----------------------|------------------------------------------------------------|----------------------------------------------|
| **Compatibility**    | Support ou amélioration de la compatibilité avec plateformes, navigateurs, versions, appareils. | Adaptation à un nouveau navigateur ou OS.    |
| **Functionality**    | Ajout ou amélioration majeure d’une fonctionnalité.        | Ajout d’un module de gestion des congés.     |
| **Infrastructure**   | Changements liés à l’infrastructure, déploiement, CI/CD.   | Modification des pipelines CI/CD ou du fichier `render.yaml`. |
| **Interface**        | Amélioration de l’expérience utilisateur ou de l’interface.| Refonte du formulaire d’entrée utilisateur.  |
| **Optimization**     | Amélioration des processus ou de la performance fonctionnelle| Optimisation du temps de chargement d’une page. |
| **Other**            | Nouvelles fonctionnalités générales non couvertes ailleurs.| Idée de fonctionnalité hors des catégories définies. |

---

## 3. Template Task

Le template **Task Record** doit être utilisé pour des tâches diverses liées au développement ou à la maintenance.

### Catégories de Task

| **Catégorie**        | Description                                                     | Exemple                                                       |
|----------------------|-----------------------------------------------------------------|---------------------------------------------------------------|
| **Cleanup**          | Nettoyage, suppression de code ou fichiers obsolètes.           | Suppression de fichiers inutilisés ou refactoring léger.      |
| **Config**           | Modifications de configuration technique ou environnementale.   | Mise à jour du fichier `.gitignore` ou Docker Compose.        |
| **Documentation**    | Rédaction, mise à jour ou correction de la documentation.       | Mise à jour du fichier `README.md`, de procédures ou guides.  |
| **Other**            | Tâches générales non couvertes par d’autres catégories.         | Organisation de fichiers divers.                              |
| **Tools**            | Outils, scripts ou programmes utilitaires liés au projet.       | Scripts de migration de données ou générateurs de fichiers.                          |
| **Workflow**         | Modifications des processus, automatisation, templates, règles. | Mise à jour des templates ou du fichier `CODEOWNERS`.         |

---

## 4. Template Test

Le template **Test Review** est utilisé pour les demandes liées à la qualité, la couverture et la maintenance des tests automatisés dans le projet ChatERP.

### Catégories de Test

| **Catégorie**   | Description                                                           | Exemple                                                    |
|-----------------|-----------------------------------------------------------------------|------------------------------------------------------------|
| **Automation**  | Mise en place ou amélioration des automatismes de tests               | Automatisation des suites de tests, CI des tests.          |
| **Integration** | Tests d’intégration entre composants, contribuant à la couverture     | Test API + base de données.                                |
| **Maintenance** | Maintenance des tests automatisés                                     | Correction de tests cassés, suppression de tests obsolètes.|
| **Other**       | Autres demandes liées aux tests                                       | Stabilisation des tests intermittents.                     |
| **System**      | Tests système ou bout en bout intégrés                                | Scénario complet dans l’interface utilisateur.             |
| **Unit**        | Tests unitaires sur fonctions ou classes, contribuant à la couverture | Tests sur la validation d'un modèle.                       |

---

## 5. Labels associés

Chaque combinaison **Type** - **Catégorie** possède un label GitHub attitré, qui doit être ajouté à l’issue ou à la pull request pour faciliter la classification et le suivi.

| **Type**      | **Catégorie**          | **Label GitHub**           |
|---------------|------------------------|----------------------------|
| **Bug**       | **Cosmetic**           | `bug-cosmetic`             |
| **Bug**       | **Crash**              | `bug-crash`                |
| **Bug**       | **Error**              | `bug-error`                |
| **Bug**       | **Other**              | `bug-other`                |
| **Bug**       | **Performance**        | `bug-performance`          |
| **Bug**       | **Security**           | `bug-security`             |
| **Feature**   | **Compatibility**      | `feature-compatibility`    |
| **Feature**   | **Functionality**      | `feature-functionality`    |
| **Feature**   | **Infrastructure**     | `feature-infrastructure`   |
| **Feature**   | **Interface**          | `feature-interface`        |
| **Feature**   | **Optimization**       | `feature-optimization`     |
| **Feature**   | **Other**              | `feature-other`            |
| **Task**      | **Cleanup**            | `task-cleanup`             |
| **Task**      | **Config**             | `task-config`              |
| **Task**      | **Documentation**      | `task-documentation`       |
| **Task**      | **Other**              | `task-other`               |
| **Task**      | **Tools**              | `task-tools`               |
| **Task**      | **Workflow**           | `task-workflow`            |
| **Test**      | **Automation**         | `test-automation`          |
| **Test**      | **Integration**        | `test-integration`         |
| **Test**      | **Maintenance**        | `test-maintenance`         |
| **Test**      | **Other**              | `test-other`               |
| **Test**      | **System**             | `test-system`              |
| **Test**      | **Unit**               | `test-unit`                |

---

## 6. Conseils pour bien utiliser les templates

* Choisissez le template correspondant au type général de votre demande (**Bug**, **Feature**, **Task**, **Test**).  
* Sélectionnez la catégorie qui décrit le mieux la nature de votre situation (si aucune ne convient, choisir **Other**).  
* Remplissez soigneusement toutes les sections du template pour fournir un maximum de détails.  
* Ajoutez un seul label correspondant à votre demande pour faciliter le tri et le traitement.
