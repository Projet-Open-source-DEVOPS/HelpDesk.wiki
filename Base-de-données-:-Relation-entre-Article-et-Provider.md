# Modifications requises dans la base de données pour gérer la relation entre Article et Provider

![image](https://github.com/Projet-Open-source-DEVOPS/HelpDesk/assets/23268707/16f4aa1b-7578-4eb7-a84e-eea40b91b74e)

Pour permettre à un article d'être lié à un seul fournisseur (Provider) tout en autorisant plusieurs articles par fournisseur dans la base de données, voici comment procéder: 

## 1. Créer une clé étrangère dans le modèle Article
Ajoutez une clé étrangère (ForeignKey) dans la table Article pour lier chaque article à un fournisseur unique. Cette relation "many-to-one" permettra à chaque article d'être associé à un seul fournisseur. Cela se fait en ajoutant un champ provider dans le modèle Article qui pointe vers le modèle Provider
```python
# Bloc de code 
class Article(models.Model):
    provider = models.ForeignKey(Provider, on_delete=models.CASCADE)  # Clé étrangère pour lier l'article à un fournisseur unique#
```

## 2. Définir une relation inverse pour accéder aux articles associés à un fournisseur
### Methode 1:
Pour permettre à un fournisseur d'avoir plusieurs articles, utilisez la méthode **related_name** pour créer une référence inverse dans le modèle Provider, permettant d'accéder à tous les articles liés à ce fournisseur.

En ajoutant related_name='articles' à votre champ ForeignKey dans Article, cela permettra d'accéder aux articles associés à un fournisseur donné via le modèle Provider en utilisant provider.articles.all().

```python
class Provider(models.Model):
    # Autres champs du fournisseur

class Article(models.Model):
    # Autres champs de l'article
    provider = models.ForeignKey(Provider, on_delete=models.CASCADE, related_name='articles')
```



Pour récupérer tous les articles associés à ce fournisseur spécifique.

provider_instance est une instance existante de Provider
```python
articles_associated_with_provider = provider_instance.articles.all()

for article in articles_associated_with_provider:
    print(article.title)  #  title est un champ de l'article que vous souhaitez afficher
```
Cette commande interrogera la base de données pour récupérer tous les articles qui ont le fournisseur spécifique associé à eux


### Methode 2:
utiliser une relation de plusieurs à plusieurs :
```python 
class Provider(models.Model):
    # ... autres champs du fournisseur ...

class Article(models.Model):
    # ... autres champs de l'article ...
    providers = models.ManyToManyField(Provider, related_name='articles')
```

## 3.Migrations Django pour mettre à jour la base de données

Une fois les modifications portées aux  modèles Django, 
on  génére et applique des migrations pour mettre à jour la base de données correspondante.

1.Générer les migrations :

La commande: **python manage.py makemigrations**
 crée des fichiers de migration basés sur les changements apportés aux modèles Django.

2.Appliquer les migrations :
La commande **python manage.py migrate**  applique les migrations générées à la base de données, mettant à jour sa structure conformément aux modifications des modèles.