# FauxClavier — Cahier des charges (v0.10)

> Document de référence du projet **FauxClavier** : programme **multi-OS** (Windows 10,
> Windows 11 et Linux) permettant de gérer
> plusieurs claviers connectés à la machine, dont un seul est le « clavier principal ».
> Les touches des claviers secondaires peuvent être interceptées et remplacées par des
> opérations définies dans un tableau d'apprentissage.

## 1. Vue générale

FauxClavier identifie les claviers connectés à l'ordinateur, laisse l'utilisateur
sélectionner le clavier principal, et gère les touches des claviers secondaires selon
deux modes : **Apprentissage** et **Fonctionnement**.

- En mode **Apprentissage**, l'utilisateur construit un tableau associant chaque touche
  d'un clavier secondaire à une opération.
- En mode **Fonctionnement**, ce tableau est en lecture seule et chaque touche
  interceptée d'un clavier secondaire déclenche l'opération associée.

Toutes les données de configuration (définition du clavier principal, mode actif,
contenu du tableau d'apprentissage) sont **sauvegardées dans un fichier de configuration**
et **rechargées au démarrage** du programme.

## 2. Étapes du projet

### Étape 1 — Détection des claviers et interface

- Le programme identifie les différents claviers **USB** connectés à la machine
  (seuls les claviers physiques USB sont pris en compte ; les claviers virtuels
  sont exclus).
- Une fenêtre principale affiche :
  - une **ListBox** : liste des claviers détectés ;
  - une **ComboBox** : reprend la même liste et permet de **sélectionner le clavier principal**.

### Étape 2 — Interception des touches

- Toute touche pressée sur n'importe quel clavier est interceptée par le programme.
- **Touche du clavier principal** : la touche traverse le programme sans rien faire ;
  le système la traite normalement.
- **Touche d'un autre clavier (secondaire)** : la touche est interceptée, **n'est plus
  traitée par le système**, et (dans une première version) son affichage se fait dans
  une **zone de texte**. *(Cet affichage sera remplacé à l'étape 4.)*

### Étape 3 — Sauvegarde de la configuration

- Un **fichier de configuration au format JSON** sauvegarde la **définition du
  clavier principal**.
- Cette définition est **rechargée au démarrage** et utilisée pour redéfinir le clavier
  principal.

### Étape 4 — Toggle Apprentissage / Fonctionnement

- La zone de texte de l'étape 2 est **supprimée**.
- À la place, un **toggle** (bouton bascule) permet de passer entre les modes
  **Apprentissage** et **Fonctionnement**.
- L'état du toggle est **sauvegardé dans la configuration** et **rechargé au démarrage**.

### Étape 5 — Tableau d'apprentissage (mode Apprentissage)

- Sous le toggle se trouve une **zone de tableau** dont le fonctionnement dépend du mode.
- Le tableau d'apprentissage est **commun à tous les claviers secondaires** ; son
  contenu peut être trié (voir bouton « Trier » de l'étape 7). Pour faciliter le tri,
  la première colonne est **scindée en deux** : une colonne « Clavier » et une colonne
  « Touche » (voir étape 7).
- En mode **Apprentissage**, quand une touche d'un clavier secondaire est pressée :
  - le programme **ajoute une ligne au tableau** avec le clavier et la touche pressés ;
  - si la combinaison **clavier + touche existe déjà** dans le tableau, aucune nouvelle
    ligne n'est créée : le programme **sélectionne la ligne correspondante**.

### Étape 6 — Tableau en mode Fonctionnement

- En mode **Fonctionnement**, le tableau d'apprentissage est **en lecture seule**.
- Les appuis sur les touches des claviers secondaires **utilisent le contenu du tableau**
  pour effectuer les opérations à réaliser. *(Les opérations seront définies ultérieurement.)*
- Le **contenu du tableau** est **sauvegardé dans la configuration** et **rechargé au
  démarrage**.

### Étape 7 — Structure du tableau et boutons de gestion

**Colonnes du tableau :** *(la colonne « Opération » avec combo box a été supprimée :
elle n'est pas utile ; le tableau et la configuration ne la contiennent plus.)*

| Colonne | Nom | Contenu |
|---|---|---|
| 1 | **Clavier** | Le clavier secondaire d'origine (découpé pour faciliter le tri) |
| 2 | **Touche** | La touche appuyée sur ce clavier |
| 3 | **Opérations** | La dernière colonne : son contenu est défini au retour de la configuration de la ligne par le bouton « Éditer » |

**Boutons à droite du tableau** (empilés verticalement, sur toute la hauteur du tableau) :

1. **Trier** — trie les lignes du tableau selon le clavier d'origine puis la touche.
2. **Supprimer** — supprime la ligne du tableau sélectionnée.
3. **Éditer** — édite la ligne sélectionnée en ouvrant la **boîte de configuration**
   (voir section 10) ; c'est le retour de cette boîte de configuration qui définit le
   contenu de la colonne « Opérations » de la ligne.

### Étape 8 — Fenêtre de configuration

- **Création de la fenêtre de configuration** (voir section 10 pour son contenu :
  trois zones collapsibles — fire and forget, on-off, touche maintenue).
- **Au retour de cette fenêtre**, l'**objet de configuration** (celui qui a été passé
  à la fenêtre et qui est sauvegardé dans la configuration) est utilisé pour **définir
  le texte de la dernière colonne du tableau** (« Opérations »).
- Ce texte est lui aussi **sauvegardé dans la configuration**, de manière à pouvoir
  être **rechargé au démarrage**.

## 3. Éléments à définir (en attente)

- La **structure exacte du fichier JSON** de configuration (champs et format).
- La gestion des claviers **branchés/débranchés à chaud** (re-détection automatique) :
  à confirmer.

## 4. Questions résolues (réponses de l'utilisateur)

1. **Langage** : **C++** (compatible avec la compilation conditionnelle
   Windows/Linux et l'interception bas niveau des touches).
2. **Détection des claviers** : uniquement les **claviers USB** (physiques). Les
   claviers virtuels sont exclus.
3. **Format de configuration** : fichier **JSON**.
4. **Portée du tableau d'apprentissage** : **commun à tous les claviers secondaires**,
   avec la possibilité de le trier. Pour faciliter le tri, la première colonne est
   scindée en deux : « Clavier » et « Touche ».
5. **Identification des claviers** : le **nom produit** (ex. « Logitech K120 ») est
   utilisé pour l'**affichage** ; l'**identité stable** du clavier (pour suivre un
   clavier d'une prise USB à l'autre et distinguer deux claviers du même modèle)
   repose sur un identifiant matériel — voir la section 7.
6. **Localisation du fichier de configuration** : **à côté de l'exécutable**
   (`config.json` dans le dossier du programme).
7. **Mode d'exécution** : le programme tourne avec une **icône dans la zone de
   notification** (tray icon), en tâche de fond.
8. **Bibliothèque UI** : **Qt 6**.

## 5. Décisions techniques actées

- Langage : **C++**.
- Claviers cibles : **USB uniquement**.
- Configuration : **JSON** `config.json` **à côté de l'exécutable** (sauvegarde du
  clavier principal, du mode Apprentissage / Fonctionnement et du tableau d'apprentissage ;
  rechargement au démarrage).
- Compatibilité : **Windows 10, Windows 11 et Linux** (voir section 6).
- Exécution : application avec **icône dans la zone de notification**.
- Bibliothèque UI : **Qt 6**.

## 6. Contrainte transversale — compatibilité multi-OS

Le programme doit fonctionner à la fois sous **Windows 10**, **Windows 11** et **Linux**.
Pour ce faire :

- Le code est **structuré en deux parties** :
  - le code **commun** aux deux systèmes d'exploitation ;
  - le code **spécifique** à Windows d'un côté, à Linux de l'autre
    (détection des claviers USB, interception des touches, interface…).
- La **compilation est conditionnelle** : elle n'inclut que le code source correspondant
  au système d'exploitation cible (cibles : Windows / Linux).

## 7. Identification des claviers USB

Contraintes à satisfaire :

- Deux claviers **du même modèle** doivent être identifiables **séparément**.
- Un clavier peut être **rebranché sur une autre prise USB** : sa configuration doit
  **suivre le clavier**, pas la prise.

**Stratégie retenue (identification à plusieurs niveaux) :**

1. **Numéro de série USB** (si le clavier en possède un) : c'est l'identifiant le plus
   fiable — il est propre au device physique et **suit le clavier quel que soit la prise
   USB** utilisée. C'est la clé principale de la configuration.
2. **Sinon, combinaison VID/PID + chemin physique du port** :
   - Windows : `DEVPKEY_Device_InstanceId` (chemin incluant l'emplacement du port,
     ex. `HID\VID_xxxx&PID_yyyy\5&…`).
   - Linux : propriété udev `ID_PATH` (ex. `pci-0000:00:14.0-usb-0:3:1.0`).
   Le chemin du port permet de **distinguer deux claviers identiques** branchés sur
   des prises différentes.
3. **Nom produit** : conservé pour l'**affichage** (ListBox, ComboBox, colonne
   « Clavier » du tableau) et pour le tri.

**Migration de configuration lors d'un changement de port :**

- Au démarrage (ou à chaud), si un clavier connu (même VID/PID, éventuellement même
  numéro de série) est détecté sur un **nouveau chemin de port** alors que son ancien
  chemin est vide, son entrée de configuration est **migrée** vers le nouveau port :
  la configuration suit le clavier, pas la prise.
- Si un clavier du même modèle apparaît sur une prise jamais vue, une entrée de
  configuration distincte lui est créée (les deux claviers restent séparés).

## 8. Débranchement / rebranchement des claviers

Règles actées par l'utilisateur :

1. **Persistance malgré le débranchement** : les configurations enregistrées pour un
   clavier **restent enregistrées même si le clavier est débranché**, y compris hors
   du mode Apprentissage.
2. **Rebranchement sur le même type de clavier** : si un clavier ayant le même
   **numéro de série USB**, ou le même **VID/PID**, ou le même **nom de produit** est
   rebranché, alors la configuration existante pour ce type de clavier — celle du
   clavier qui avait disparu — est **redirigée vers ce nouveau périphérique**.
3. **Nouveau clavier inconnu** : si un nouveau clavier est branché et qu'il n'y a pas
   de clavier débranché connu correspondant, ses touches sont **bien interceptées**
   mais **ne sont pas traitées** (aucune opération n'est appliquée, car aucune
   configuration n'existe pour ce clavier).

## 9. Comportement au démarrage et à la fermeture

- **Au démarrage**, le programme :
  - **ouvre la fenêtre principale** ;
  - **ajoute une icône dans la zone de notification** (tray icon).
- **Fermeture de la fenêtre** : l'application **ne se quitte pas** ; l'icône de la
  zone de notification **reste**. Un **clic droit** sur l'icône ouvre un **menu
  contextuel** permettant soit de :
  - **rouvrir la fenêtre** principale ;
  - **fermer l'application**.
- La **fenêtre principale** :
  - **n'a pas de barre de menu** ;
  - **n'a pas de bouton « Quitter »** ;
  - à la place, elle contient un **bouton « Sauvegarder »** (sauvegarde de la
    configuration).

## 10. Boîte de configuration (bouton « Éditer »)

- Le bouton « Éditer » ouvre la **fenêtre de configuration** en lui passant **l'objet
  correspondant à la ligne du tableau**. Cet objet est **ce qui est sauvegardé dans la
  configuration** : il contient l'entièreté des informations permettant de traiter la
  touche et le clavier.
- La fenêtre de configuration est divisée en **trois zones collapsibles**, chacune
  correspondant à une fonction différente :
  1. **Opération « fire and forget »** ;
  2. **Opération « on-off »** ;
  3. **Opération « touche maintenue »**.

### Zones « fire and forget » et « touche maintenue »

Chacune contient :

- une **combo box « opération »** ;
- une **zone de texte « détail »**.

Les opérations proposées :

- **Appui d'une touche** : la zone de texte correspond à la touche devant être
  appuyée, avec les touches de modification possibles sous le format
  `<Modificateur>+touche` ; il peut y avoir **plusieurs modificateurs**.
- **Cmdline** : le texte correspond à la **ligne de commande à exécuter**.

Spécificité de la zone **« touche maintenue »** : en plus, une **zone de texte
« délai »** indique **tous les combien de temps l'opération est répétée**.

### Zone « on-off »

Elle contient **deux combo box « opération »** et **deux zones de texte**, ayant
respectivement les **mêmes propriétés** que les zones des autres cas
(appui d'une touche avec modificateurs, ou cmdline).

---
*Cahier des charges v0.10 — à compléter au fil des explications de l'utilisateur.*