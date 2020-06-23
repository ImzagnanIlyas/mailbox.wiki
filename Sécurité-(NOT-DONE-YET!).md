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

* Les mot de passe sont haché (hachage) par le mécanisme ou le type **Bcrypt**. Par exemple :

` 'azerty0000' ` ce mot de passe est stocké sous cette forme : ` '$2y$10$gxbotqJ/m5MikercuMGBf.GpcqLDXBOpmLiIkpdHmSTesPdl/s4hm'`

* Le contenu des e-mails est crypté par la **AES** (Advanced Encryption Standard | norme de chiffrement avancé). Par exemple : 

` 'Bonjour ou bonsoir tout le monde,
Je porte à votre connaissance que la date limite de dépôt des rapports de stage est le 20 juin 2020 à 12h. Les soutenances seront programmées à distance à partir du 24 juin 2020.' ` 

ce message est stocké sous cette forme :

`'eyJpdiI6Ild1eDBNTis2eVNJakFzb1B2V3FlQkE9PSIsInZhbHVlIjoiaFlxT2xaVitSSnVHRjVMc1RwdUNWdERZa1loWElmMkxGUHEyZWpkRExMSjdhb3RHUUZxajdzak11UGZ4bE9tNmszWXltZTdVOXgrT3hxOXdtOE5TSlhsODRPMjQxRWpoTjV1M3lDNlZ3c25SMXA1d0RMYzFCTWhJbUhGdDE2VTErZlJUOHk2Z25LY0JFQTBzVDZCREE4UEM1Q2Zsb3RXMU5zRWxCR1VBKzNRdmZNcTVXN0VDeGJyOVR5MHc0YnZoNDQwM2VMVUNRR1ByRUNEMUxrcGpYSVZvS1FYYWtleU5WZktrOGxkU0dlMEpueTdtMmJRZzBQODkzZ3l4N25RYjdTbFowcGd5M2NBR0tiTmZvM2JZcnhRK2tTRHNQRGt2RWhkWjcyQUMwZ1JLOUlCeWxocG1Cc0V0RzB5V0FOQ0UiLCJtYWMiOiIxNGJhYWE0NDFjMzg2YjRjNGEwMjg1ZDZlYjM1ZjdlYjFhMTBiOTkyOWE3ZDNkOGM2YWI3NjEwNDFmZjRlYjE1In0='`
