## Contenu

1. <a href="#Auth"> Authentification </a>
2. <a href="#Cryptage"> Cryptage des données</a>
3. <a href="#url"> L'URL </a>

<a name="Auth" />

## Authentification

+ Accéder à la messagerie électronique : L'utilisateur doit saisir son E-mail* et son mot de passe, il peut cocher l'option «se souvenir de moi» pour éviter de s'authentifier à chaque fois.

[![image.png](https://i.postimg.cc/XNQrZNbd/Login.png)](https://i.postimg.cc/XNQrZNbd/Login.png)


+ Accéder à l'espace Administrateur: **L'application dispose d'un système qui vérifie si l'utilisateur est un administrateur ou un modérateur**, si c'est le cas, le système affiche une petite section pour accéder à cet espace, seuls les utilisateurs qui ont "administrateur" ou "modérateur" comme rôle ont le droit d’accéder à cet espace. si un autre utilisateur tente de d’accéder à cet espace à partir de l'url, **un message d’erreur s’affiche**:

[![image.png](https://i.postimg.cc/6q9zMWjC/Screenshot-2020-06-23-Forbidden.png)](https://i.postimg.cc/6q9zMWjC/Screenshot-2020-06-23-Forbidden.png)

---

<a name="Cryptage" />

## Cryptage des données

Certaines des données enregistrées dans la base de données comme les mots de passe sont cryptés par le mécanisme de cryptage de Laravel. Par exemple le mot de passe ci-dessous : 

`http://MILAFI.test/medecin/consultation/informations/17`

Est stockés comme suit:

`http://MILAFI.test/medecin/consultation/informations/eyJpdiI6IkxKRXZtS0Z2Y1wvelhJMlB4UjJoOENRPT0iLCJ2YWx1ZSI6IjFZYUpTeVQ2TFdHNkt4ZGpHUFlVWkE9PSIsIm1hYyI6ImM2MzEwYTU4NzQxOWE2N2M4MTJmNDQ0MGI3Zjc4MTUyMmE4MzY2NWVjZjZlNzBhNzE5NWU0ZGUxY2Q5Yzc2MDgifQ==`

---

<a name="url" />

## L'URL

Les données qui sont passés par les contrôleurs de la messagerie électronique ne sont pas affichés dans les URLs (Uniform Resource Locator). Pareil pour l'espace administrateur mais la seule différence est que nous avons adopté la technologie SPA (Single Page Application) <br>