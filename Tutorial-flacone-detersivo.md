**TUTORIAL REALIZZAZIONE DI UN FLACONE PER DETERSIVI**

1. Inserire le immagini raster di riferimento per la realizzazione dell'oggetto attraverso la finestra "Slate material editor", posizionarle lungo i piani del sistema di riferimento in maniera ortogonale con il piano xy al centro del worldspace;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/1-img%20raster.png)

2. Creare un cilindro, di altezza e raggio adatti, dalle "standard primitives" e posizionarlo al centro del worldspace (x e y uguali a 0);

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/2-cilindro.png)

3. Convertire il cilindro in "edit poly" e eliminare le faccia superiore e inferiore selezionando la voce "polygon" e premendo canc da tastiera;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/3-edit%20poly.png)

4. Utilizzare il comando "swift loop" per iniziare ad inserire dei loop utili a rendere la struttura del cilindro più simile a quella del flacone;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/4-swift%20loop.png)

5. Attraverso il comando "scala" e sposta selezionare i vari "edges" per rendere il cilindro più stretto in alto dove verrà poi realizzato il tappo, conferire poi una forma schiacciata simile a quella dell'oggetto reale;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/5-scala%20forma%20simile.png)
![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/6-scala.png)

6. Eliminare metà oggeto e posizionare tutti i vertici ai confini con x=0 per poter sfruttare il lavoro in simmetria;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/7-simmetria.png)

7. Inserire loop dove è necessario, attraverso i comandi scala con riferimento e sposta si potrà modellare l'oggetto conferendo le tipiche forme bombate e incurvate;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/8-comandi%20sposta%20per%20mod.png)

8. Utilizzare la "soft selection" e il comando sposta per per scavare le parti rientrate in maniera uniforme;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/9-soft%20selection.png)

9. Selezionare i poligoni che si intendono eliminare per forare l'oggetto e creare il manico, attraverso il comando "extrude" creare la profondità necessaria e canc da tastiera per eliminare la faccia selezionata;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/10-poligoni.png)
![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/11-extrude.png)
![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/12-elimina%20facce.png)

10. Allineare i vertici nella zona del manico dalle coordinate (x,y,z), in modo tale da avere un manico dritto nella foratura;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/12-elimina%20facce.png)

11. Selezionare l'oggetto simile a quello reale finito e duplicarlo attraverso il comando "symmetry" con la funziona "mirror" lungo l'asse delle x, in seguito selezionare entrambi gli oggetti attraverso la voce "vertex" e premere il comando "attacch" per renderli un unico oggetto.;

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/15-symmetry%20mirror.png)

12. Applicare l'algoritmo di divisione "turbosmooth" per apprezzare l'effetto finale curvo dell'oggetto, e modificare sempre attraverso i comando sposta e scala eventuali discrepanze con l'oggetto reale.

![](https://github.com/DavideCatapano/labmod17_ex1/blob/master/img/tutorial/16-turbosmooth.png)