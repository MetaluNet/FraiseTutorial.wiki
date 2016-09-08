Le système Fraise s'appuie sur la programmation de micro-processeurs. La plate-forme logicielle est mise à votre disposition sur GitHub. Pour utiliser Fraise, vous devez avoir installé le logiciel Pure Data (et le compilateur C???). 

##Environnement Pure-Data
Si ce n'est pas déjà fait, il faut créer un dossier `pd-externals` à la racine de votre compte et un sous-dossier `deken-plugin` dans le dossier `pd-externals`.

Récupérez le fichier `deken-plugin.tcl` sur le site [https://github.com/pure-data/deken](https://github.com/pure-data/deken)
 et placez-le dans le dossier `deken-plugin`. Cet outil vous permettra de rechercher et d'installer les bibliothèques externes utiles.
 
Une fois cet outil installé, l'option `Find externals` apparaît dans le menu d'`Aide` du logiciel Pure-Data. Il suffit de taper le nom de la bibliothèque, puis de choisir parmi les différentes versions de la bibliothèque qui vous seront proposées. La bibliothèque sera installée dans le dossier `pd-externals`. Cherchez et installez les bibliothèques `moonlib`, `hcs`, `ggee`, `comport` et `zexy`.

Le logiciel Pd-extended trouvera les bibliothèques dans le dossier  `pd-externals` et les déclarera lui-même mais, pour le logiciel Pure Data, il faut indiquer qu'on utilise ces bibliothèques. 

Première possibilité, on le fait une seule fois pour tous les patchs que l'on écrira, dans les préférences de l'application. 

* `Édition-Préférences-Path` pour les bibliothèques `moonlib`, `hcs`, `ggee` et `comport` en indiquant le chemin, par exemple `/home/monCompte/pd-externals/moonlib`
* `Édition-Préférences-Startup` pour la bibliothèque `zexy`

Deuxième possibilité, on le fait dans chaque patch où cela est nécessaire ; on ajoute dans le patch des boîtes objet de déclaration de bibliothèques

`declare -path /home/monCompte/pd-externals/ggee`

`declare -path /home/monCompte/pd-externals/hcs`

`declare -path /home/monCompte/pd-externals/comport`

`declare -path /home/monCompte/pd-externals/moonlib`

`declare -lib /home/monCompte/pd-externals/zexy`

Cette deuxième possibilité présente l'avantage de montrer explicitement les librairies utilisées et surtout de ne charger que les librairies nécessaires pour un patch donné.
Enfin, pour les ordinateurs dotés d'un processeur 64 bits, il faut installer les bibliothèques 32 bits en exécutant dans un terminal, les commandes

	sudo apt-get install libc6-i386
	
	sudo apt-get install lib32stdc++6

##Environnement Fraise
Il vous faut ensuite installer le dossier Fraise. Vous pourriez mémoriser le dossier Fraise à un endroit quelconque de votre espace mémoire mais nous conseillons de l'installer dans le dossier `pd-externals`. Pour installer le dossier Fraise, plusieurs solutions :

* première possibilité : vous téléchargez le fichier [https://github.com/MetaluNet/Fraise/archive/master.zip](https://github.com/MetaluNet/Fraise/archive/master.zip) et vous le décompressez ; 
* deuxième possibilité : vous ouvrez un terminal, vous vous placez dans le dossier `pd-externals` et vous tapez la commande    
            `git clone https://github.com/MetaluNet/Fraise.git`

Sur le site [https://github.com/MetaluNet/Fraise](https://github.com/MetaluNet/Fraise), vous pouvez voir si les différents dossiers et documents de Fraise ont été modifiés. Pour mettre à jour votre dossier Fraise, il suffit d'ouvrir un terminal, de vous placer dans le dossier qui contient Fraise et de taper la commande     
		`git pull `    
Si vous aviez un problème, il est toujours possible de simplement supprimer le dossier Fraise et de le recharger entièrement, mais c'est un peu plus long.

Pour que vous puissiez utiliser les objets de Fraise dans les patchs de Pure Data, il faut préciser le chemin d'accès à ces objets. Cela se fait dans les préférences de l'application. 

* dans Pure Data :    
		`Édition-Préférences-Path`
* dans Pd-extended :   
		`Édition-Préférences`
		
et créer un nouveau chemin (dans notre cas)    
		`~/pd-externals/Fraise`
		
Il vaut mieux quitter Pure Data et relancer l'application pour être sûr que le chemin soit pris en compte.



Avec le système Linux, vous devez donner à l'utilisateur le droit de lire et d'écrire sur les ports USB. Dans un terminal, tapez la commande   
		`sudo adduser [votre compte] dialout`    
puis redémarrez votre session de travail.
