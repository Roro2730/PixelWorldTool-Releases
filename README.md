# PixelWorldTool

Éditeur de contenu pour les jeux PixelWorld (Windows 10 / 11).

Installer ou mettre à jour : télécharge Installer-derniere-version.bat ci-dessous et double-clique dessus
(ou Installer-une-version.bat pour choisir une ancienne version). Windows 10 ou 11.

Si Windows bloque l'installation (« Contrôle intelligent des applications ») : installe la version navigateur.
Il faut Node.js (https://nodejs.org, version LTS), puis colle cette commande dans PowerShell ou l'invite de commandes :

node -e "fetch('https://github.com/Roro2730/PixelWorldTool-Releases/releases/latest/download/installer-navigateur.mjs').then(r=>r.text()).then(t=>import('data:text/javascript,'+encodeURIComponent(t)))"
