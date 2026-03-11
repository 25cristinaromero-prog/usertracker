# usertracker
L’aplicació permet:
Registrar 3 partides indicant si s’han guanyat o perdut.
Calcular:
total de victòries,
total de derrotes,
percentatge de victòries.
Guardar aquest resultat com un perfil d’usuari.
Consultar altres usuaris registrats i veure:
el seu percentatge de victòries,
una estimació de la teva probabilitat de guanyar contra ells basada en la comparació de percentatges.
Actors
Usuari: introdueix els resultats de les seves 3 partides i consulta altres perfils.
Altres usuaris: perfils guardats amb el seu percentatge
Usabilitat
L’usuari introdueix el seu nom.
L’app li pregunta per 3 partides:
“Partida 1: has guanyat? (sí/no)”
“Partida 2: has guanyat? (sí/no)”
“Partida 3: has guanyat? (sí/no)”
L’app calcula:
victòries,
derrotes,
percentatge de victòries.
Es guarda un objecte amb:
nom,
totalVictories,
totalDerrotes,
percentatge.
L’usuari pot:
veure la seva pròpia estadística,
seleccionar un altre usuari de la llista,
l’app compara percentatges i mostra:
“Tens més probabilitat de guanyar”,
“Tens menys probabilitat de guanyar”,
“Teniu una probabilitat similar”.




MVP DINS
Entrada de dades per a 3 partides (sí/no o booleà).
Càlcul de:
total de victòries,
total de derrotes,
percentatge de victòries.
creació d’un objecte 
Llista d’usuaris
Selecció d’un altre usuari i comparació de percentatges

MVP FORA
Historial llarg de partides.
Estadístiques avançades.
Gràfics.
Autenticació real.




REQUISITS
Registrar 3 resultats de partida per usuari.
Calcular i mostrar estadístiques bàsiques.
Guardar diversos usuaris en una estructura de dades.
Comparar percentatges entre dos usuaris.


Classe usuari:
nom 
victories 
derrotes 
percentatgeVictories

   /kotlin
      User.kt
      MatchResult.kt
      GameService.kt
      UserRepository.kt
      Main.kt
