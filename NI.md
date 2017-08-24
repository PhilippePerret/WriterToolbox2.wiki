# Notes d'implémentation

### N0002

### N0001

On utilise deux variables sessions `flash` et `next_flash` pour faire passer des messages d'une page à l'autre, lors de redirection. Les deux variables sont nécessaires car la première fois qu'on définit `session['flash']`, c'est après que le programme passe par `all_messages` pour voir les messages à afficher (fin de processus) et si on utilisait qu'une variable, le message serait effacé juste avant la redirection.

Ici, au contraire, on met (dans `all_messages`) le message `session['flash']` dans `session['next_flash']` en fin de processus, sachant que la prochaine fois qu'on passer par `all_messages` ce sera à la redirection.