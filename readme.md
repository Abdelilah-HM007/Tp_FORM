# Rapport de TP 3 : Les Formulaires Symfony

##  Objectif du TP
Ce projet vise a convertir une interface HTML statique en une application Symfony dynamique. L'approche s'appuie sur les composants fondamentaux du framework pour garantir une separation des responsabilites :
* **Twig** : Pour le rendu et l'affichage des vues.
* **Form Types** : Pour la definition structuree des champs de formulaire.
* **Contrôleur Symfony** : Pour la gestion de la logique metier et du traitement des requêtes.

---

##  Realisation Technique

### 1. Integration de la Vue
Mise en place du design via le framework CSS **Bootstrap 5** pour assurer une mise en page responsive et moderne.
* **Fichier concerne** : `templates/product/show.html.twig`

### 2. Developpement du Formulaire (Form Type)
Creation d'une classe `ProductType` heritant d' `AbstractType`. Cette approche permet de centraliser la configuration des champs et de faciliter la maintenance.
* **Champs configures** : Quantite (Integer), Couleur (Choice).
* **Fichier concerne** : `src/Form/Type/ProductType.php`



### 3. Traitement Metier (Contrôleur)
Implementation de la logique de gestion du cycle de vie du formulaire :
1. **Instanciation** : Utilisation de `createForm()`.
2. **Interception** : Capture des donnees POST via `handleRequest()`.
3. **Validation** : Verification de la conformite des donnees avant traitement.
* **Fichier concerne** : `src/Controller/ProductController.php`



### 4. Personnalisation de l'Affichage
Utilisation des fonctions specifiques de Twig pour un contrôle granulaire du HTML :
* `form_widget()` et `form_label()` : Pour injecter les classes CSS de Bootstrap.
* `form_start()` et `form_end()` : Pour la gestion automatique des balises et de la protection **CSRF**.

---

## ✅ Resultat Fonctionnel
Le système est pleinement operationnel. L'utilisateur peut interagir avec les elements suivants :
* **Quantite** : Selection numerique validee.





