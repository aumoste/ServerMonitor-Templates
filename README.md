# Serveur Monitor – modèles Unraid

Dépôt public de distribution des modèles Docker/Unraid de Serveur Monitor.

- Dépôt source privé : [aumoste/ServerMonitor](https://github.com/aumoste/ServerMonitor)
- Image Docker : `ghcr.io/aumoste/serveur-monitor:0.3.5`
- Modèle Unraid : [templates/my-ServeurMonitor.xml](templates/my-ServeurMonitor.xml)

## Installation manuelle

Dans Unraid, ouvrir **Docker** → **Add Container** et importer le modèle avec cette URL brute :

`https://raw.githubusercontent.com/aumoste/ServerMonitor-Templates/main/templates/my-ServeurMonitor.xml`

Le modèle utilise le port hôte 8186, un stockage persistant sous `/mnt/user/appdata/ServeurMonitor/data`, et demande de définir un mot de passe d'administration.

Le réseau est réglé sur `bridge` par défaut. Si l'installation utilise un reverse proxy Traefik connecté à un réseau Docker personnalisé, sélectionner ce réseau (par exemple `aumoste`) dans le champ Network et configurer le proxy en conséquence.

## Données et mises à jour

Conserver le mapping `/data` lors des mises à jour. Ne pas remplacer ce répertoire par un volume vide si l'on souhaite garder les données de l'agent et les associations mobiles.

L'image est publiée sur GitHub Container Registry. La version 0.3.5 est épinglée dans le modèle pour éviter une mise à jour non souhaitée.

## Sécurité

Définir un mot de passe administrateur personnel dans `ADMIN_PASSWORD`. Ne jamais réutiliser ni publier le mot de passe d'un autre service.
