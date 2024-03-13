# Tests unitaires

Nos tests unitaires couvrent les parties suivante du code : 

## Gestion d'activations des événements HVAC
**Validation de l'activation du heater:** Nous forçons la température maximal et minimal à des valeurs qui devrait activé le heater. Puis on appelle la fonction d'action. On s'attend à ce que la fonctionne nous retourne la confirmation que l'événement d'activation du heater.

**Validation de l'activation de l'AC:** Nous forçons la température maximal et minimal à des valeurs qui devrait activé l'AC. Puis on appelle la fonction d'action. On s'attend à ce que la fonctionne nous retourne la confirmation que l'événement d'activation de l'AC.

## Envoit vers la base de données
**Envoit des données de température vers la base de données:** Nous appellons la fonction qui envoit la température à la base de données avec des données fictives. Nous validation ensuite qu'une ligne à été ajouté dans la base de données.

**Envoit des événements vers la base de données:** Nous appellons la fonction qui envoit un événement à la base de données avec des données fictives. Nous validation ensuite qu'une ligne à été ajouté dans la base de données.

