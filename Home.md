# Bienvenue sur le wiki d'ODP !

## Guide d'installation

Double cliquer sur le fichier exe ou msi pour lancer le processus d'installation

![Setup files](wiki1.png)

Cliquer sur le bouton `Suivant`  

![Step 1](wiki2.png)

Choisir le dossier d'installation, puis cliquer sur le bouton `Suivant`  

![Step 2](wiki3.png)

Cliquer sur le bouton `Suivant` pour démarrer l'installation

![Step 3](wiki4.png)

Cliquer sur le bouton `Fermer` button pour terminer l'installation  

![Step 4](wiki5.png)

## Guide d'utilisation

### Barre d'outils

La barre d'outils vous donne accès aux fonctionalités de l'outils:
1. Créer un nouveau projet vide
2. Ouvrir un projet existant
3. Sauvegarde le projet actif
4. Sauvegarde le projet actif sous un autre nom
5. Fermer le projet actif
6. Ajouter un fichier syslog au projet actif
7. Rechercher une session ou un appel
8. Ouvrir la fenêtre d'aide

![Barre d'outils](wiki6.png)

### Créer un nouveau projet et ajouter un fichier syslog  
---  

Cliquer sur le bouton `New project` afin de créer un nouveau projet vide  

![Nouveau projet](wiki7.png)

Le nouveau projet et maintenant actif, cliquer sur le bouton  `Add file` afin d'importer un fichier syslog  

![Importer fichier syslog](wiki8.png)

Naviguer jusqu'au fichier syslog à importer. Cliquer sur le bouton `Ouvrir` pour valider votre selection
  
```
Note: Il est possible d'importer plusieurs fichiers simultanément
```

![Choisir un fichier syslog](wiki9.png)

### Diagnostic des sessions SIP
---  

Vous pouvez voir les sessions SIP dans l'onglet principal. Toutes les sessions ont un ID unique qui peut être corrélé dans syslog viewer.
Dans la colonne de gauche, la puce colorée indique la qualité globale de cette session.  

![Liste des sessions ODP](wiki10.png)
![Liste des sessions syslog viewer](wiki11.png)

En selectionnant une session SIP, il est possible de voir les dialogues SIP dans le volet du bas. Dans cet exemple il y a deux dialogues:
- Le premier avec le Call-ID 3c0209ae60a04a42 est de mauvaise qualité (puce rouge)
- Le second avec le Call-ID 38252215110122022225754@10.0.2.11 est de bonne qualité (puce verte)

```
Note: Il est possible de corréler les Calls-ID avec ceux trouvés dans syslog viewer ou bien les traces du PABX
```

![Liste de dialogues](wiki12.png)

On peut donc conclure que l'incident est situé du côté LAN (grâce à colonne qui indique l'interface SIP, et l'IP group du SBC). Il faut alors selectionner le premier dialog pour inspecter les rapports media associés.
```
Note: La qualité de l'appel est déterminée selon les critères ci dessous:
- Si les pertes de paquets >= 1%: Mauvaise qualité
- Si la gigue >= 30ms: Mauvaise qualité
- Si le délai >= 250ms: Mauvaise qualité
- Si la gigue >= 20ms: Qualité moyenne
- Si le délai >= 150ms: Qualité moyenne
- Sinon: Bonne qualité
```
Un dialogue SIP peut contenir un ou plusieurs rapports media. Dans l'exemple suivant, on peut voir que l'incident est dû au pourcentage de perte de paquets. Il est aussi possible de vérifier les adresses IP utilisées, les ports, ou bien les codecs de chaque rapport.

![Rapports media](wiki13.png)

### Rechercher un appel ou une session
---  

Le bouton de recherche vous permet de retrouver un appel en fonction de différents critères (ex l'ID de la session, du Call-Id, le numéro composé...) 

Cliquer sur le bouton `Find`

![Recherche](wiki19.png)

Dans l'exemple ci dessous, on désire trouver l'appel avec le Call-ID 3c0209ae60a04a42
![Recherche](wiki18.png)

Vous pouvez cliquer sur les boutons `Find previous` et `Find next` pour naviguer entre les différents résultats de recherche.

### Filter les sessions
---

L'outils vous permet de filtrer les sessions affichées en fonction de certains critères:
- La qualité globale de la session
- L'IP Group de l'appel
- L'interface SIP utilisée dans l'appel
- Les métriques de l'appel

Par exemple, pour filtrer les sessions par leur qualité globale, cliquer sur les différentes options pour les activer ou les désactiver.
Le lien `All` et `None` permettent respectivement de tout activer ou tout désactiver.

![Filtrer](wiki26.png)

Pour filtrer en fonction des métriques de l'appel, il faut choisir les valeurs désirées dans les menus déroulants.

![Filtrer](wiki28.png)

Il faut ensuite cliquer sur le bouton `Apply` pour mettre à jour l'affichage.

![Filtrer](wiki27.png)

### Sauvegarder le projet
---  

Il est possible de sauvegarder le projet au format XML pour pouvoir l'utiliser plus tard. Cliquer sur le bouton `Save` or `Save as`

![Sauver le projet](wiki14.png)

Naviguer jusqu'à l'emplacement de sauvegarde, spécifier un nom, puis cliquer sur le bouton `Save`

![Sauver le projet](wiki15.png)

### Statistiques basées sur les CDR
---

L'outils propose des statiques basées sur les CDR. Cela peut être utile pour identifier si les appels dégradés sont toujours associés à une interface particulière, ou la nature générale des incidents. Les informations sont visibles dans l'onglet `Charts`

![Statistiques](wiki16.png)

![Statistiques](wiki17.png)

Si le graphique est trop petit, il est possible de cliquer sur le bouton dans le coin en haut à droite pour l'agrandir

![Statistiques](wiki29.png)

### Statistiques basées sur les pertes de paquet
---

L'outils propose des statiques globales basées sur les pertes de paquet. Ces statistiques ne peuvent pas êtres associées à un appel en particulier. Les informations sont visibles dans l'onglet `Packet loss reports->Charts`

![Statistiques](wiki30.png)



## Configuration du SBC

Voici comment configurer le SBC afin de collecter les rapports de media.

Naviguer dans le menu `Troubleshoot`, puis `Logging Settings`. Il faut alors renseigner les paramètre ci dessous (remplacer l'IP par votre serveur syslog).

![Configuration du SBC](wiki20.png)

Naviguer ensuite dans le menu `Troubleshoot`, puis `Call Detail Record Settings`. Il faut alors renseigner les paramètre ci dessous (utiliser la même IP que précédemment).

![Configuration du SBC](wiki21.png)

![Configuration du SBC](wiki22.png)

Penser à sauvegarder la configuration en cliquant sur le bouton `Save`.

![Configuration SBC](wiki23.png)

## Support

> Attention, avant la version 7.40A.250.908 un bug impacte les statistiques de latence. N'oubliez pas de mettre à jour le SBC en cas de soucis.

Si vous rencontrez un bug sur l'outils, merci de m'envoyer:

1. Une capture d'écran de l'erreur rencontrée (si applicable)
2. Le(s) fichier(s) syslog utilisé(s)
3. Une description des étapes réalisées pour reproduire l'incident
4. Le fichier de log présent dans le dossier `%appdata%\ODP`

![Support](wiki24.png)

![Support](wiki25.png)