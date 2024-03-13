# Voici un appercu et explications des différentes tables que nous avons eu besoin pour le laboratoire 2.

## CIMetrics
Nous avons eu besoin d'une table CIMetrics pour enregistrer les différentes métriques et information du nouveau pipeline CI mis en place.
* **id** est tout simplement l'identifiant d'une entrée.
* **nomappel** est le nom de l'appel utiliser. ex: `"/CI/executionTime"`
* **param** sont les paramètres passé à chacun des différentes appels. ex: `"{""startDate"":""2024-03-01"",""endDate"":""2024-03-12""}"`
* **response** est tout simplement la reponse à la requête effectuer. ex `"{""success"":9,""failed"":14}"`

## HvacEvent
Nous avons eu besoin de cette table pour enregistrer tous les événements du système lorsqu'il se produit un refroidissement ou un réchauffement et à quel momment.
* **timestamp** est le moment ou l'évènement s'est produit.
* **event** est le nom de l'évenement. ex: `"TurnOnHeater"`

## HvacTemperature
Nous avons eu besoin de cette table pour enregistrer les différentes températures.
* **timestamp** est le moment où la température s'est enregistrée.
* **temp** est la valeur de la température enregistrée.