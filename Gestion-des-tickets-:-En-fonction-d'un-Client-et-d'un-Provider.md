# Changement sur l'affichage des tickets

Nous avons crée des permissions pour tout ce qui concerne le ticketing. Voir le lien  : [Lien à intégrer]
Nous allons voir à présent quels sont les changements au niveau du code pour que chaque entité de l'application (Client / Provider / Admin) puisse ne voir que ce qui les concerne

## Autoriser tout les utilisateurs à accèder à l'api /tickets

Par défault, seul les admin ont accès à la page de tickets. Ils peuvent alors voir la liste de toute ls tickets confondus.
Dans notre approche, nous avons 3 entités qui ont chacun des droits différents.
Celà tombe bien que Django soit un framework qui séparé la vue du modèle. Nous avons donc besoin de nous occuper du code entre la vue et le modèle.

### Decorateur
Nous avons donc créer pour commencer un décorateur afin de vérifier si l'utilisateur qui veut accèder à notre api est connecté
```python
def user_connected_required(view_func):
    """
    Decorator for views checking if the user is authenticated and active,
    redirecting to the log-in page if necessary or returning 403
    """
    @wraps(view_func)
    def _wrapped_view(request, *args, **kwargs):
        if not request.user.is_authenticated or not request.user.is_active:
            return redirect('helpdesk:login')
        return view_func(request, *args, **kwargs)

    return _wrapped_view
```
L'on va utiliser ce décorateur au niveau de l'appel de l'API :
```python
@user_connected_required
def ticket_list(request):
    context = {}
    huser = HelpdeskUser(request.user)
    [...]
```
## Ajouter le filtrage par permission au niveau de la requête vers la base de données
```python
@user_connected_required
@api_view(['GET'])
def datatables_ticket_list(request, query):
    """
    Datatable on ticket_list.html uses this view from to get objects to display
    on the table. query_tickets_by_args is at lib.py, DatatablesTicketSerializer is in
    serializers.py. The serializers and this view use django-rest_framework methods
    """
    query = Query(HelpdeskUser(request.user), base64query=query)
    result = query.get_datatables_context(**request.query_params)
    return JsonResponse(result, status=status.HTTP_200_OK)
```
Cette fonction est appellée par la page en ajax afin de récupérer tout les tickets de la base de données. Notez que j'ai rajouer un ```@user_connected_required```
On va a présent ajouter une notion de filtrage, car par défault tout les tickets sont renvoyés

```python
@user_connected_required
@api_view(['GET'])
def datatables_ticket_list(request, query):
    """
    Datatable on ticket_list.html uses this view from to get objects to display
    on the table. query_tickets_by_args is at lib.py, DatatablesTicketSerializer is in
    serializers.py. The serializers and this view use django-rest_framework methods
    """
    can_view_own_tickets = request.user.has_perm('helpdesk.user_can_view_own_tickets')
    can_view_all_tickets = request.user.has_perm('helpdesk.user_can_view_all_tickets')
    can_view_assigned_ticket = request.user.has_perm('helpdesk.user_can_view_tickets_where_assigned')

    ticket_filter = {}
    if can_view_own_tickets:
        ticket_filter['owner'] = request.user

    if can_view_assigned_ticket:
        ticket_filter['assigned_to'] = request.user
    
    if can_view_all_tickets:
        tickets = Ticket.objects.all()
    else:
        tickets = Ticket.objects.filter(**ticket_filter)
    
    serializer = DatatablesTicketSerializer(tickets, many=True)
    
    return JsonResponse({'data' :serializer.data }, status=status.HTTP_200_OK, safe=False)
```
A présent les tickets sont filtrés. On commence par récupérer les permissions de l'utilisateur, et en fonction de celle qui l'a, on lui montre ou non certains tickets grâce à la variable ```ticket_filter```.

**Nous avons donc maintenant un système avec des entités qui ont le droit ou non d'accèder à certains tickets grâce à ces changements.**

## Assigner un ticket à son créateur
Dans l'application de base, lorsqu'un utilisateur crée un ticket, celui çi est stocké de manière anonyme.
La seule façon pour ce dernier de retrouver son ticket est de noté l'ID du ticket qui a été généré.

### Stockage de l'id dans la base de données
Il a fallu donc en premier lieu ajouter une persistance sur cette donnée. Nous avons commencé par étendre le modèle ```Ticket``` afin qu'il puisse avoir un nouveau champ : **owner_id**

```python
class Ticket(models.Model):
    [...]
    owner = models.ForeignKey(
            settings.AUTH_USER_MODEL,
            on_delete=models.CASCADE,
            related_name='owner',
            blank=True,
            null=True,
            verbose_name=_('Owner'),
        )
```
### Assignation du ticket à l'utilisateur lors de la création

A présent, lorsque l'utilisateur créer son ticket, il faut qu'on puisse ajouter dans la base de donnée la bonne valeur à **owner_id**

La classe ```PublicTicketForm(AbstractTicketForm):``` est l'intermédiaire entre le formulaire et la base de données.
On agit donc au niveau du controlleur.
```python
def save(self, user):
        """
        Writes and returns a Ticket() object
        """
        owner_id = user.id if user.is_authenticated else None
        ticket, queue = self._create_ticket(owner_id=owner_id)
```
Ici l'on peut récupérer facilement l'id de l'utilisateur qui essaye de créer le ticket, grâce à tout le système d'authentification Django déja intégré.

**A présent lorsqu'un utilisateur créer un ticket, si il est connecté, alors il pourra le retrouver très facilement**
