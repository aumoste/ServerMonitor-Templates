# Serveur Monitor – Unraid templates

Dépôt public des modèles Docker Unraid de Serveur Monitor.

## Installation

Ajoutez ce dépôt dans les dépôts de templates Unraid / Community Applications :

`https://github.com/aumoste/ServerMonitor-Templates`

Le modèle utilisera l'image publiée sur GHCR : `ghcr.io/aumoste/serveur-monitor:latest`.

> L'installation ne fonctionnera qu'une fois l'image publiée dans GHCR. La publication automatisée sera configurée dans le dépôt source privé.

## Données persistantes

Le répertoire hôte `/mnt/user/appdata/ServeurMonitor/data` est monté dans `/data`. Conservez ce répertoire lors des mises à jour pour garder la base de données et les associations des appareils.

Les chemins hôtes pour les données système et SMART sont configurables dans le modèle.

## Sécurité

Définissez un mot de passe administrateur unique dans `ADMIN_USERNAME` et `ADMIN_PASSWORD`. Ne publiez jamais ce mot de passe.
