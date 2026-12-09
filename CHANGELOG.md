# Journal des versions

## 3.4.0

- Réglages d'instruction propres à chaque PMG, saisis dans « Gérer les PMG » (section « Réglages d'instruction de la PMG », avec choix de la PMG) : cérémonie (invités, âge, tenue), effets à commander, fiche d'évaluation (formations administratives), statistiques (attrition de référence), hébergement et repos, consommations, règlement par Wero.
- Ces sections disparaissent du back office (Page Instruction). Une PMG sans réglage enregistré reprend les valeurs communes précédentes.

## 3.3.8
- Instruction › Cadres : nouveau champ facultatif « Email professionnel (@gendarmerie.interieur.gouv.fr) » à l'ajout et à la modification d'un cadre. L'adresse doit se terminer par @gendarmerie.interieur.gouv.fr. Elle s'affiche dans la fiche du cadre (groupe Contact) et est reconnue à l'import d'un fichier de cadres. La colonne « Email professionnel » est créée automatiquement dans la table des cadres à la première saisie. Le « Courriel » reste l'adresse du compte Grist.

## 3.3.7
- Cadres, ajout ou modification : listes à choix précisées. Fonction : Chef, Adjoint, MIP, AMIP, PSE1, PSE2. Groupe : Commandement (CDT), Adjudant d'escadron (AE), Armurier (ARM), Secrétariat (SECR), Soutien sanitaire (SAN), pelotons Px, Pôle IP, Pôle Secourisme, Renforts Mess. Les pelotons Px proposés sont ceux renseignés dans les réglages de la PMG choisie (page « Gérer les PMG ») et la liste se met à jour quand on change de PMG dans le formulaire. La valeur enregistrée du groupe reste le code (CDT, AE, P1…).

## 3.3.6
- Instruction › Cadres, ajout ou modification d'un cadre : « Fonction dans la PMG » et « Groupe » deviennent des listes à choix (fonctions usuelles et groupes CDT, AE, ARM, SECR, SAN, P1 à P5, Pôle IP, Pôle Secourisme, Renforts Mess). Les valeurs déjà utilisées par les autres cadres, ou par le cadre modifié, y figurent aussi.

## 3.3.5
- Page Candidats : correction de l'affichage des noms longs (ex. « ABESSOLO-THEVENIN PAUL-ANTOINE ») : le nom passe à la ligne proprement, le soulignement suit chaque ligne et la pastille CIV/VCA reste à côté du nom au lieu de se retrouver en dessous.

## 3.3.4
- Lien de réservation (VEMI, tests psy) : après l'envoi, la pastille de la page Candidats et la ligne de la liste « à réaliser » passent à « Lien envoyé » même quand la colonne « Lien … envoyé le » ne peut pas être créée dans la table des candidats (droits Grist insuffisants) : la date est alors mémorisée dans les réglages du widget. Si rien ne peut être enregistré, un message d'erreur s'affiche (y compris sur la page Candidats) au lieu de rester silencieux.

## 3.3.3
- Page « Gérer les PMG » : elle regroupe maintenant tous les réglages d'affichage de l'Instruction : PMG, activation du menu et nouveau bloc « Modules de la page Instruction » (calques Incorporation et eTuteur, onglets Cérémonie, Ressources, Documents, réservations de véhicules et de matériel, gestion des repos). Les cases s'enregistrent immédiatement. La section « Fonctionnalités » du back office est supprimée.

## 3.3.2
- Réservations (VEMI, Tests psy, VMP) : en sélection multiple, la confirmation du candidat et celle de l'antenne médicale sont dissociées : deux boutons, « Confirmer les rendez-vous aux candidats » (un message par personne) et « Confirmer les rendez-vous à l'antenne médicale » (brouillon groupé avec tableau et fiches), au lieu d'un seul bouton qui faisait les deux.

## 3.3.1
- Instruction : l'activation du menu se règle désormais sur la page « Gérer les PMG » (case « Menu Instruction actif », enregistrée immédiatement) et non plus dans le back office.

## 3.3.0
- Activités et cours : nouvelle colonne « Durée » (colonne « Durée (h) » créée automatiquement dans la table des activités). Elle se saisit en cliquant dans la cellule (« 1,5 », « 1h30 », « 90 min ») et dans le formulaire « Nouvelle activité ».
- Ajout en lot depuis un fichier : bouton « Importer depuis un fichier » (CSV ou Excel) avec les colonnes Code, Numéro (facultatif ; sinon « APJA1 » est séparé en APJA + 1), Intitulé, Type, Durée, Consignes. Un aperçu indique les activités à ajouter, à mettre à jour (même code) et les lignes ignorées (type inconnu, durée illisible, doublon…) avant de valider.

## 3.2.5
- Page Candidats : le bouton « Demandes BPRO » du bandeau est retiré ; les demandes se font depuis la colonne « Accès BPRO demandé ? » (individuel ou en lot).

## 3.2.4
- Date de fin des contrats : elle n'est plus calculée, elle se saisit. Au passage à la signature d'un renouvellement, un champ obligatoire « Date de fin du contrat » s'ajoute au N° chrono et à la date du contrat (contrôle : postérieure au début). Elle est enregistrée dans la demande ou, à défaut, dans « Exp. contrat » de la fiche, et alimente `{{DATE_FIN}}`.
- Génération d'un PPE : la date de fin devient un champ à saisir (obligatoire, postérieure au début) au lieu de « début + 1 an - 1 jour ».
## 3.2.3
- Réservations (VEMI, Tests psy, VMP) : les filtres prévus dans la barre de recherche sont ajoutés : par PMG (VEMI et Tests psy), par affectation, par antenne médicale (VEMI, VMP) et par dates de rendez-vous (du… au…), en plus de Doublons et Conflits de créneau. Ils s'appliquent aussi à la liste « à réaliser ». « Réinitialiser les filtres » les efface.

## 3.2.2
- Page Candidats : la vue « Suivi par PMG » devient la seule vue (le bouton « Liste » est retiré). La barre de recherche reconnaît aussi la PMG (ex. « 2027/3 »), en plus de la rubrique « Par PMG » du panneau de filtres.

## 3.2.1
- Réservations VMP : mêmes cartes que VEMI et Tests psy (« RDV à confirmer », « RDV confirmés à venir », « RDV échus sans résultat », « Absents », « Créneaux »), avec le bouton « Réserviste » / « Antenne » par ligne.
- Les cinq cartes tiennent maintenant sur une seule ligne (leur style était écrasé par celui d'une autre fenêtre).
- Tests psy : quand la colonne « Date » de la réservation est vide, la date est reprise du créneau (« Créneau (complet) » ou « Créneau choisi ») ; elle sert aussi à classer les rendez-vous (à venir, échus).

## 3.2.0
- Page Candidats : nouvelle vue « Suivi par PMG » (bouton à côté de « Liste »). Les candidats sont groupés par PMG souhaitée, les moins avancés en tête, avec une pastille par étape (pièces, tests psychométriques, VEMI) cliquable selon l'état : envoyer ou relancer le lien de réservation, ou ouvrir la carte correspondante de la page Réservations. Badges Déjà ESR, proche limite d'âge, depuis Agorh@, doublon.
- Accès BPRO : colonne « Accès BPRO demandé ? » (tests psy, EAD) avec bouton « Demander » (ouvre la fenêtre « Demandes BPRO » avec le candidat présélectionné), boutons de demande en lot dans la barre de sélection, filtres « demandé » en plus de « à demander ». La demande EAD n'est pas encore paramétrée.
- Demandes de renouvellement et d'avenants : sélection de plusieurs demandes, relance de la signature en lot, changement d'état en lot ; bouton Relance sur les lignes « À la signature du réserviste ».

## 3.1.0
- Réservations VEMI et Tests psy : la liste « Afficher » est remplacée par des cartes avec compteurs : « VEMI (ou Tests psychométriques) à réaliser », « RDV à confirmer », « RDV confirmés à venir », « RDV échus sans résultat » et « Créneaux » (ouvre la gestion des créneaux). Les doublons et conflits de créneau restent filtrables depuis la barre de recherche.
- « À réaliser » : candidats sans réservation, avec le bouton « Envoyer le lien » (individuel ou en lot) qui prépare le message et enregistre la date d'envoi dans une colonne créée automatiquement (« Lien VEMI envoyé le » / « Lien tests psy envoyé le »).
- Confirmations : un bouton « Candidat » et un bouton « Antenne » par ligne, qui passent au vert une fois le message préparé. Dates relatives (« demain », « il y a 12 j »).
- Contrat de renouvellement : la date de fin était vide quand la colonne « Date de fin nouveau contrat » manquait ou n'était pas renseignée ; elle est maintenant calculée (début + 1 an - 1 jour).

## 3.0.9
- Contrats et avenants des réservistes : la variable `{{N_CHRONO}}` est maintenant remplacée. Elle prend le numéro saisi au passage à la signature : N° ESR pour un renouvellement, N° avenant pour un avenant (dans la demande, sinon dans la fiche du réserviste). Dans les autres documents de la page Réservistes (PPE…), `{{N_CHRONO}}` reprend le N° ESR de la fiche. Auparavant elle restait affichée telle quelle.

## 3.0.8
- Bouton « Réponses Agorh@ » : message d'attente reformulé (« Les réglages du widget ne sont pas encore chargés… »), sans référence à la page Réservations.

## 3.0.7
- Bouton « Réponses Agorh@ » : le message « Les réglages de la page Réservations ne sont pas encore chargés » s'affichait en permanence dans Grist, car les réglages reçus au chargement du widget n'étaient pas pris en compte par le module Réservations. L'intégration automatique des réponses en souffrait aussi.

## 3.0.6
- Fiche candidat et formulaire de création : la liste déroulante « PMG souhaitée » propose maintenant toutes les PMG (celles de « Gérer les PMG » et celles déjà utilisées par des candidats), et plus seulement les choix déclarés dans la colonne Grist. Une PMG présente dans les données mais absente de la colonne (ex. « 2027/1 - Février ») n'était pas proposée.

## 3.0.5
- « Admettre comme réserviste » (fiche) et « Admettre dans la réserve » (en lots) : le contrat signé (ESR) est facultatif. Sans fichier, la fiche réserviste est créée sans pièce jointe ; avec fichier, il est versé dans les documents comme avant.

## 3.0.4
- Confirmation des rendez-vous VEMI / VMP : le message du candidat ou du réserviste est préparé en même temps que celui de l'antenne médicale. Une ligne : les deux brouillons sont annoncés et téléchargeables ensemble. Plusieurs lignes : le message de la première personne s'ouvre d'office, les autres restent à lancer avec « Écrire ».
- Filtre « PMG souhaitée » de la liste des candidats : liste aussi les PMG sans candidat.

## 3.0.3
- Dans Grist, une colonne ou une liste de choix modifiée par le widget (nouvelle PMG créée dans « Gérer les PMG », colonnes ajoutées automatiquement) n'apparaissait qu'après environ 45 secondes : la mémoire des métadonnées des colonnes n'était pas vidée après la modification. Elle est maintenant vidée après chaque modification de structure.

## 3.0.2
- Affichage rétabli : des règles de style perdues lors de la fusion de la version 3.0.0 sont restaurées (barre « Actions » des fiches, boutons des barres d'outils, ordre des boutons de validation, barre de progression d'envoi des courriels, étape de confirmation de l'admission groupée, crayon d'édition sur écran tactile).

## 3.0.1
- Modèles de documents des pages Réservistes (PPE, contrats) : les variables à une seule accolade, par exemple `{N_ESR}`, `{Date_contrat}`, `{Identite_complete}`, `{Date_debut}` et `{Fin_PPE}`, sont maintenant remplacées comme celles à double accolade. Une variable inconnue reste telle quelle.

## 3.0.0
Version fusionnée de trois lignées de travail.
- Réglages configurables en back office (nom du service, états de signature, références d'actes…).
- Page « Gérer les PMG » (cartes par PMG), seuils de stock, formations administratives.
- Création de candidatures depuis un PDF Agorh@ et intégration des réponses du formulaire d'affectation.
- Barre d'actions dans les fiches candidat et réserviste.
- Règles VCA / AM (VMP au lieu de VEMI), filigranes de liste (VCA/AM, limite d'âge, Agorh@).
- Recherche de doublons par NID ou N° candidature.
- Champs employeur, N° chrono employeur et lettre d'information employeur.
- Données de démonstration et exemples neutralisés.
