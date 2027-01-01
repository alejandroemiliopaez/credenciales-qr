# Identifiants QR — manuel d’installation et d’utilisation
**Version 7.1-public — révision préliminaire — 1er janvier 2027**

## 1. Objet et architecture
Application Web de gestion des titres d’identification institutionnels et de vérification en ligne de leur validité. Les administrateurs gèrent les comptes et le registre ; les opérateurs gèrent les titres et les importations. Le public vérifie un QR sans connexion, avec des informations minimales par défaut. Ce n’est ni un système de contrôle d’accès physique ni un substitut à une vérification d’identité.

| Chemin | Fonction |
|---|---|
| index.php | Redirection vers l’administration |
| admin/ | Gestion, import, export, comptes |
| agente.html | Page de vérification publique |
| api/agente.php | API de validité |
| api/photo.php | Accès autorisé aux photos |
| data/ | JSON, comptes, audit et verrous privés |
| uploads/fotos/ | Photos privées |
| lib/, tools/ | Logique et outils CLI privés |

## 2. Première installation
1. Télécharger et extraire le ZIP de l’application dans un répertoire d’un serveur de test isolé, par exemple /agentes/. Ne pas déployer .git ni de données réelles.
2. Utiliser Apache 2.4 avec HTTPS et une version maintenue de PHP 8.2 ou supérieure, les extensions JSON, sessions et fileinfo. Autoriser l’écriture uniquement dans data/ et uploads/fotos/. Vérifier l’application des fichiers .htaccess, y compris les fichiers cachés. Ne pas utiliser les permissions 777. Nginx exige des règles équivalentes explicites et ne lit pas .htaccess.
3. Définir QR_SETUP_KEY dans l’environnement privé de PHP, générer une clé localement avec `openssl rand -hex 32`. Ne jamais la placer dans Git, HTML ou les journaux. Restreindre l’accès à l’installation initiale.
4. Ouvrir https://example.invalid/agentes/admin/setup.php (remplacer le domaine fictif). Saisir la clé et créer un administrateur avec un mot de passe unique et robuste. Il n’existe aucun compte prédéfini. Retirer QR_SETUP_KEY après la création du compte.
5. Se connecter via admin/login.php, générer le code de récupération à usage unique dans Usuarios y mi cuenta et le conserver dans un gestionnaire de mots de passe. Créer un opérateur si nécessaire.

## 3. Paramètres
| Variable | Par défaut | Fonction |
|---|---|---|
| QR_SETUP_KEY | Absente | Clé privée de première installation, 32 caractères minimum |
| QR_ALLOW_LEGACY | Désactivée | 1 autorise les anciens identifiants actifs, risque d’énumération ; migration supervisée uniquement |
| QR_PUBLIC_IDENTITY | Désactivée | 1 permet d’afficher le nom et la photo au porteur d’un QR valide |
Service, matricule et numéro de document d’identité sont exclus de la vérification publique. Le fuseau horaire hérité est America/Argentina/Mendoza ; adapter lib/common.php et les libellés/écrans horaires pour une autre organisation. Vérifier l’horloge du serveur.

## 4. Gestion des titres
- Création : ID numérique de 1 à 8 chiffres, prénom, nom, type, service, matricule et dates de validité facultatives. Enregistrer. Un jeton aléatoire de 128 bits (32 caractères hexadécimaux) est généré.
- Modification : modifier les données, ajouter une photo JPG, PNG ou WebP de 5 Mo maximum, ou la supprimer. L’ID et le jeton restent inchangés. Les URL directes des photos doivent être bloquées.
- Recherche par ID, nom, prénom, type ou service. État : VIGENTE (valide), NO_VALIDO (non valide), BLOQUEADO (bloqué temporairement).
- Désactivation : invalide le QR ; réactivation : conserve le jeton et retire la date de départ. Les autres conditions de validité demeurent.
- Blocage temporaire : choisir une date et une heure futures. À l’expiration, les autres critères restent applicables.
- QR individuel : bouton QR, téléchargement PNG. Sélection multiple : cocher les titres valides ou Seleccionar visibles, puis Imprimir QR seleccionados / PDF ; imprimer ou enregistrer en PDF via le navigateur. Scanner les QR imprimés avec un autre appareil. Conserver les fichiers de manière privée.
- Régénérer uniquement en cas de perte, compromission ou renouvellement autorisé ; l’ancien QR devient invalide. Jamais pour une simple mise à jour logicielle.

## 5. Importation et exportation
Importar Qubigo accepte un CSV RH avec les en-têtes Código, Nro. Legajo, Apellido y Nombre, délimité par virgule, point-virgule ou tabulation. Exemple fictif :
```csv
Código;Nro. Legajo;Apellido y Nombre;Rol;Estado
101;101;Exemple, Personne;Opérateur;Activo
```
Vérifier aperçu, ID uniques et séparation des noms avant confirmation. Le code interne identifie l’enregistrement ; les jetons existants sont conservés. La modification des états peut invalider des titres. Sauvegarder d’abord. Maximum 5 000 lignes par requête ; aperçu de 400. Les chiffres du document servent uniquement à rattacher des photos historiques ; ne pas les publier. Le CSV exclut les jetons et atténue l’injection de formules. Le JSON complet, réservé aux administrateurs, contient des informations sensibles ; conserver chiffré, jamais dans Git.

## 6. API publique
GET `api/agente.php?id=JETON_DE_TEST` avec un jeton valide créé dans l’installation de test. HTTP 200 valide ; 400 mal formé ; 403 bloqué temporairement ; 404 inconnu/non valide ; 503 indisponibilité temporaire ; 405 méthode non autorisée. Le JSON contient ok, estado, agente (type et identité selon configuration), verificado_en. api/photo.php utilise un jeton valide lorsque QR_PUBLIC_IDENTITY=1 ; agent_id interne nécessite une session autorisée. Masquer les jetons dans les journaux. Ne jamais interpréter une réponse 503 comme preuve de validité.

## 7. Comptes, sauvegarde et récupération
Les administrateurs gèrent rôles, comptes, blocage et récupération ; les opérateurs gèrent les titres. Cinq échecs sur un compte déclenchent un verrouillage de connexion de 15 minutes ; ajouter une limitation de requêtes côté serveur. Le code de récupération est à usage unique. Depuis SSH autorisé, exécuter `php tools/reset_admin.php` pour un administrateur existant. Ne jamais effacer les JSON des comptes ou du registre pour récupérer un accès. Sauvegarder application, data/ et uploads/fotos/ sur un stockage chiffré privé ; tester la restauration. Protéger et renouveler data/audit.log. L’export JSON n’est pas une sauvegarde complète.

## 8. Migration d’une installation existante
Ne pas écraser la production sans test préalable. Copier l’application et les données privées dans un environnement isolé, sauvegarder et comparer les versions. Conserver agentes.json, admin.json, usuarios.json, photos, ID et jetons. Fusionner code et .htaccess sans supprimer les répertoires. Tester les QR déjà émis. Les anciens identifiants sont désactivés par défaut ; planifier une migration autorisée avant de les désactiver sur une installation existante. Vérifier la compatibilité des dates de départ historiques. Restaurer code et données depuis la sauvegarde en cas d’échec.

## 9. Vérifications avant production
- Exécuter `find . -name '*.php' -print0 | xargs -0 -n1 php -l` et apachectl configtest.
- Sans session, demander data/agentes.json, data/usuarios.json, uploads/fotos/image-test.png, lib/common.php, tools/reset_admin.php, sauvegardes, journaux et index des répertoires. Réponse 403/404 attendue pour les ressources protégées, jamais 200. Vérifier HTTPS et cookies Secure, HttpOnly, SameSite.
- Installation sans clé : refus ; clé correcte : un seul administrateur initial. Vérifier connexion, CSRF, rôles, récupération et limitation de requêtes côté serveur.
- Avec des données fictives : création, édition, recherche, import conservant les jetons, désactivation, réactivation, blocage, expiration, dates invalides, autorisation des photos, exports CSV/JSON, PNG et impression/PDF. Scanner les QR de test ; après régénération l’ancien QR doit échouer.
- Par défaut, seules la validité et le type sont publics ; activer l’identité seulement après autorisation. Tester le retour arrière.
- Revue statique et test de génération de matrice QR avec Node réalisés. Tests PHP/Apache, lecture physique des QR et intégration restent à effectuer. Un audit indépendant est recommandé avant production. Interface en espagnol ; manuels en trois langues.
