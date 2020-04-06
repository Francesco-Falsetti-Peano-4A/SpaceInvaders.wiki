SpaceInvaders

In questo programma vi è un main chiamato SpaceInvaders, esso estende la classe Jframe.
Jframe permette di avere delle funzionalità riguardanti l'ambiente grafico, un esempio è la X in alto a destra nella finestra di gioco.
Vi è inoltre una classe col nome di Space che estende la Classe Canvas che permette di intrappolare gli input dell'utente, un esempio è quando si preme un pulsante della tastiera.

STEP 1:
Per prima cosa abbiamo creato la classe Into, essa estende la classe Space.
In questa classe, con l'aggiunta di un Override, abbiamo la possibilità di implementare elementi grafici, come ad esempio il setColor o il setFont.
La classe infine eredita a sua volta la classe Canvas.

STEP 2:
In questo step si da un'animazione alla scritta che compare quando si avvia il programma, essa infatti si muoverà verso l'interno dello schermo, per questo si crea all'interno della classe Intro e non solo, si richiama il metodo repaint che viene ereditato dalla classe Canvas all'interno di un ciclo.
Dopo aver fatto sviluppare un'immagine al metodo paint che cancella l'immagine che veniva sviluppata in precedenza.

STEP 3:
In questo step si elimina lo sfarfallio che viene causato dal titolo.
Per rimediare a questo problema abbiamo creato due Canvas, esse infatti dovranno preparare subito un'immagine dopo che quella precedente viene sviluppata(per fare tutto questo abbiamo inoltre utilizzato la classe BufferStrategy che viene derivata dalla classe Canvas).
Questa tecnica permette di far sostituire la prima immagine con quella successiva.
Quest'ultimo verrà messo e avviato all'interno del metodo run(); dove vi saranno due buffer, di cui uno servirà per disegnare l'immagine del metodo draw(), successivamente verrà mostrato sullo schermo che verrà avviato tramite il metodo strategy.show().