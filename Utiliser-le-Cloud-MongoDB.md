Le but est de voir comment migrer une BDD au format MongoDB dans le cloud et y accéder à partir d'une application.<br>
Le site MongoDB propose un cloud gratuit pour des petites bases de données. <br>
<br>
<br>
<strong>Important</strong> <br>
Le site de MongoDB évolue très rapidement. Il est donc très possible que vous rencontriez des différences, parfois importantes. L'ordre des demandes peut aussi changer. Faites en sorte de vous adapter en parcourant tout le guide. Le plus important est de créer un compte "free" (gratuit). En cas de difficultés, posez des questions dans votre espace de formation, zone d'échanges de la matière.


<h1>1. Créer un compte sur le cloud MongoDB</h1>
Allez sur la page de connexion de MongoDB : <br>
<a href="https://account.mongodb.com/account/login">https://account.mongodb.com/account/login </a><br>
Cliquez sur "Sign Up" pour créer un compte. Vous pouvez créer un compte à partir d'un compte Google, un compte GitHub ou en remplissant le formulaire. Un mail va être envoyé avec un lien pour confirmer l'adresse et rediriger vers une page de bienvenue. Remplissez à votre convenance, excepté le langage (précisez C#) puis cliquez sur Finish.<br>
À la page qui propose plusieurs versions de déploiement, sélectionnez la version "FREE". Vous pouvez changer le nom du Cluster di vous voulez (par défaut "Cluser0") et cliquez sur "Create Deployement".<br>
<br>
Dans la nouvelle page, vous devez renseigner le username et le pwd de l'utilisateur de la BDD. Remplissez les champs avec les valeurs que vous voulez (par exemple user_pharmacie et ardez le pwd proposé en le copiant pour l'enregistrer ou mettez-en un autre) et cliquez sur "Create Database User".<br>
Passez à l'étape suivante (normalement en cliquant sur "Choose a connection method").<br>
<br>
Vous arrivez à une étape qui contient normalement plusieurs possibilités, dont "Drivers" et "Shell".


<h1>2. Transférer une BDD sur le cloud</h1>
Cliquez sur "Shell" puis cliquez sur "I have the MongoDB shell installed" (car normalement, vous avez déjà installé mongo sur votre ordinateur, sinon, vous devez l'installer) :<br>
<br>
Dans le point "1. Select your mongo shell version", laissez la version sélectionnée (a priori vous devez avoir la même installée) ou peut-être une version plus récente.<br>
Au niveau du point 2, vous avez la ligne de commande avec, à droite, le bouton qui permet de copier la ligne.<br>
Copiez la ligne, ouvrez une fenêtre d'invite de commande en mode admin, positionnez-vous dans le dossier de mongosh (le dossier dans lequel vous lancez normalement la console de mongodb, donc du genre "C:\Users\xxx\AppData\Local\mongodb\mongosh") et collez la ligne précédemment copiée puis validez.<br>
Normalement, après plusieurs lignes, vous devez obtenir l'invite de commande de MongoDB, mais cette fois, dans le cluster distant.<br>
<br>
À partir de là, il est possible de travailler comme en local, avec les commandes MongoDB. Tout sera transféré sur le cluster distant.<br>
Vous pouvez donc créer une base de données (avec la commande use), créer une collection, la remplir, etc.


<h1>3. Exploiter une BDD sur le cloud à partir d'une application</h1>
Sur le site, cliquez sur "Go Back" pour revenir à la fenêtre précédente.<br>
Cette fois, cliquez sur "Drivers".<br>
Dans cette fenêtre, partie "1. Select your driver and version", au niveau "DRIVER", sélectionnez "C# / .NET" et au niveau de la version, a priori c'est la plus récente. <br>
Dans la partie "3. Add your connection string into your application code" se trouve la chaîne de connexion.<br>
Copiez la chaîne de connexion (utilisez le bouton de copie à droite) et sauvegardez-la. Vous l'utiliserez dans votre application.<br>
Vous pouvez cliquer sur "Done".