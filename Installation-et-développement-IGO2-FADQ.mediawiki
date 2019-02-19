
<p>Cette procédure permet à un programmeur de développer dans IGO2 à partir de son poste de travail.</p>


== Installation ==

Création d'un répertoire local de développement. (Exemple: C:\FADQ\)

Ouvrir Gitbash (C:\Program Files\Git\git-bash.exe)

Se positionner dans le répertoire crée. 
<syntaxhighlight lang="bash">cd /c/FADQ</syntaxhighlight>

Toujours dans Git Bash, cloner le projet ''igo2-fadq'' disponible sur Github.<syntaxhighlight lang="bash">
git clone https://github.com/FADQ/igo2.git
</syntaxhighlight>
Le clonage de projet nous amène dans les versions master. Pour développer, il faut plutôt se placer dans la branche dev
<syntaxhighlight lang="bash">
cd igo2
git fetch
git checkout dev

</syntaxhighlight>
La ligne suivante doit être faite via CMD et non Git Bash. 
Dans le répertoire de ''igo2-fadq'', installer le projet avec NPM''.''<br>
'''Par contre, lors de l'installation faite en janvier 2019, une dépendance au projet Gulp a été identifée. Pour que l'installation de notre projet fonctionne bien, le projet Gulp doit être préalablement installé.'''
<syntaxhighlight lang="bash">
npm install gulp
npm install
</syntaxhighlight>

'''L'installation va chercher les dépendances au projet, cela exige que le proxy soit débarré sur nos adresses IP, le temps de la tâche ou d'identifier les adresses à débarrer (par Éric)'''<br>

<br>Une fois le projet igo2 installé et prêt, faire de même avec le projet ''igo2-lib''

Création d'un répertoire local de développement. Exemple: C:\FADQ\<br>
Ouvrir Gitbash (C:\Program Files\Git\git-bash.exe)

Se positionner dans le répertoire crée. 
<syntaxhighlight lang="bash">cd /c/FADQ</syntaxhighlight>

Toujours dans Git Bash, cloner le projet ''igo2-lib'' disponible sur Github.<syntaxhighlight lang="bash">
git clone https://github.com/infra-geo-ouverte/igo2-lib.git
</syntaxhighlight>
Le clonage de projet nous amène dans les versions master. Pour développer, il faut plutôt se placer dans la branche fadq-varia
<syntaxhighlight lang="bash">
cd igo2-lib
git fetch
git checkout fadq-varia

</syntaxhighlight>
Les lignes suivantes doivent être faites via CMD et non Git Bash. 
Dans le répertoire de ''igo2-lib'', installer le projet avec NPM''.''<br>
'''Par contre, lors de l'installation faite en janvier 2019, une dépendance au projet Gulp a été identifée. Pour que l'installation de notre projet fonctionne bien, le projet Gulp doit être préalablement installé.'''
<syntaxhighlight lang="bash">
npm install gulp
npm install
</syntaxhighlight>

'''La commande précédente va chercher les dépendances aux projet, cela exige que le proxy soit débarré sur nos adresses IP, le temps de la tâche ou d'identifier les adresses à débarrer (par Éric)'''<br>

La ligne suivante permet de builder les sources du projet igo2-lib de FADQ pour pouvoir utiliser les fonctionnalités développés par Charles-Éric.
<syntaxhighlight lang="bash">
npm run build.libs
</syntaxhighlight>

Les sources ainsi builder doivent être déposées dans le répertoire applicatif
<syntaxhighlight lang="bash">
C:\FADQ\igo2-lib\dist
vers
C:\FADQ\igo2\node_modules\@igo2
</syntaxhighlight>

La dernière opération peut être réalisée en ligne de commandes.
<syntaxhighlight lang="bash">
RMDIR "C:\FADQ\igo2\node_modules\@igo2" /s /q
xcopy /s "C:\FADQ\igo2-lib\dist\*.*" "C:\FADQ\igo2\node_modules\@igo2\*.*"
</syntaxhighlight>

== Développement ==

=== Préparation ===
'''* Cette partie n'a pas dû être faite pour installer les postes développeurs (Daniel et Frédérik) en janvier 2019.'''
Afin de pouvoir utiliser l'API de la FADQ, il faut ajouter les lignes suivantes au fichier /mnt/svn_dev_100g/{code_utilisateur}/''.htaccess'' dans son espace personnel SVN.<syntaxhighlight>
<IfModule mod_headers.c>
Header set Access-Control-Allow-Origin "http://127.0.0.1:4200"
Header set Access-Control-Allow-Credentials "true"
</IfModule>

</syntaxhighlight>L'authentification Kerberos doit aussi être désactivée.

=== Lancer l'application ===
À partir du répertoire ''igo2-fadq'', surveiller les fichiers et lancer une instance pour le développement, dans CMD.<syntaxhighlight lang="bash">
npm start
</syntaxhighlight>Accéder à l'adresse suivante dans votre navigateur web: <nowiki>http://127.0.0.1:4200/</nowiki>[http://127.0.0.1:4200/]. Toute modification à un fichier source entraînera un rafraîchissement de la page et les changements seront immédiatement visibles.

Pour plus d'informations, consulter: https://github.com/cbourget/igo2-fadq

=== Livrer l'application après essai unitaire pour essai analyste ===
'''(Par le développeur)'''
À partir du poste du développeur, compiler les sources, livrer le code dans l'environnement Netphp.

'''(Par les testeurs)'''
Pour effectuer les essais, il est nécessaire de se connecter dans l'environnement via le menu d'authentification applicatif (http://netphp.fadq.qc/gofa/9.outils/4_1_MENW/50_941_MenuGeneral.php)
avant d'accéder à http://netphp.fadq.qc/igo2/
Des essais préliminaires peuvent être réalisées à l'occasion dans l'environnement du développeur (http://chabou01-svn.fadq.qc/igo2/) avant de livrer.

== Compilation et mise en production ==

Pour faire un ''build'' prêt pour la production, exécuter la commande suivante:<syntaxhighlight lang="bash">
npm run build.prod -- --base-href=/igo2/
</syntaxhighlight>Tester ensuite que le ''build'' est fonctionnel en exécutant la commande suivante et en accédant encore une fois à <nowiki>http://localhost:4200</nowiki><syntaxhighlight lang="bash">
npm run serve.prod
</syntaxhighlight>Le contenu de dossier ''dist'' peut ensuite être envoyé dans SVN puis la mise en production peut être faire suivant la procédure normale.<br>