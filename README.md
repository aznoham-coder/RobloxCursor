# RobloxCursor

Popup stylé pour remplacer **uniquement les curseurs de Roblox** par ceux du pack Windows 11 Dark.
Le curseur de Windows n'est pas modifié.

## IMPORTANT

- Ça ne touche **pas** le curseur Windows, ni le registre, ni les fichiers système.
- Ça écrit seulement dans :
  `%LOCALAPPDATA%\Roblox\Versions\<version>\content\textures`
- Une sauvegarde des fichiers d'origine est créée dans :
  `Mes documents\RobloxCursorBackup\<version>\`
- Si Roblox est ouvert, l'outil demande Oui/Non, ferme Roblox, installe les curseurs, puis relance Roblox.

## Utilisation

1. Télécharge `RobloxCursor.exe` depuis la release.
2. Lance-le.
3. Clique sur **Appliquer**.
4. Si Roblox est ouvert, réponds **Oui** pour le fermer, installer les curseurs puis le relancer.

Le popup affiche les versions modifiées.

## Accès refusé

Si un message « accès refusé » apparaît :

1. Ferme complètement Roblox dans le Gestionnaire des tâches.
2. Relance l'outil.
3. Si ça continue : clic droit sur l'EXE → **Exécuter en tant qu'administrateur**.

## Restauration

Les curseurs d'origine sont dans `Mes documents\RobloxCursorBackup\<version>\`.
Pour revenir en arrière, recopie le contenu de ce dossier dans :
`%LOCALAPPDATA%\Roblox\Versions\<version>\content\textures`.

## Release

Téléchargement : https://github.com/aznoham-coder/RobloxCursor/releases/latest

## Source

`MODIFIER CURSEUR ROBLOX.cs` est le code C# complet. Aucun token, compte ou chemin utilisateur n'est codé en dur.
L'EXE n'a pas été lancé pendant la préparation du dépôt.
