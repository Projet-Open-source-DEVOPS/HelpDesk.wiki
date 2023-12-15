Nous avons automatisé la création de 2 utilisateurs en plus de l'administrateur :
- Un client
- Un Provider

Ces 2 Users doivent avoir des droits qui différent lors de l'accès à la page des tickets par exemple. (voir la [documentation](https://github.com/Projet-Open-source-DEVOPS/HelpDesk/wiki/Permissions-et-Groupes-de-permissions) à ce sujet)

## Utilisation des BaseCommand

Il est possible d'executer des commandes depuis le manager.py **personnalisé**.
C'est pratique après une migration de la base de données, pour remplir cette dernière avec des données de suite, et ainsi automatiser notre application avec un jeu de données déja prêt afin que vous puissez la tester.

Ainsi, nous avons deux commandes personnalisés :
```bash
python manage.py create_permissions_group
```
Permet de créer les groupes de permissions Client et Provider et associé des permissions avec

```bash
python manage.py create_client_and_provider
```
Crée des utilisateurs, client et provider, et leur associe les groupes de permissions crée au préalable

![image](https://github.com/Projet-Open-source-DEVOPS/HelpDesk/assets/23268707/6d7f053a-f957-4dfa-9a8c-5253d17b6eff)

Comme vous pouvez voir, afin que le manager.py puisse détecter ces scripts personnalisés, il faut les mettre spécifiquement dans **management/commands**

N'hésitez pas à aller jeter un coup d'oeil au code si ça vous intéresse ! 