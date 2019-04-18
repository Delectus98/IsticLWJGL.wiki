# Gestion du Temps

## Clock
_IsticLWJGL_ fournit une classe Clock qui calcule le temps entre deux périodes.
Pour obtenir le temps écoulé entre deux périodes il suffit:

* Reinitialiser la montre et prendre à un autre moment dans le code le temps écoulé depuis la dernière reinitialisation.

`Clock clk = new Clock();`

`clk.restart();`

`Time elapsed = clk.getElapsed();`

* Reinitialiser la montre et elle renvoie automatiquement le temps écoulé depuis la dernière réinitialisation.

`Clock clk = new Clock();`

`Time elapsed = clk.restart();`

## Time

La class Time permet de connaitre le temps écoulé en secondes, milliseconds, microsecondes et nanosecondes.

`time.asSeconds(); time.asMilliseconds(); ... `

Elle permet aussi d'obtenir directement seulement les secondes, milliseconds, microsecondes et nanosecondes.

`time.getSeconds(); time.getMiliseconds(); ... `

Vous pouvez comparez deux Time entre eux pour savoir lequel des deux est le plus en retard.
Le temps ne peux pas être negatif mais il peut être rétiré et multiplié.


`Time time = Time.zero(); // la valeur de temps est de 0` 

`time.add(Time.zero()); // on ajoute rien`

`time.add(Time.seconds(1)); // on ajoute une seconde`

`time.remove(Time.seconds(2)); // on enlève deux secondes donc on revient a zero;`

