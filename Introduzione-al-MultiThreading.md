##  1. **Creazione di due Thread:**
 Abbiamo realizzato due classi, Hi ed Hello, che estendono la classe Thread. Il metodo run fa partire i due thread nel main, HiHello. I due Thread saranno eseguiti contemporaneamente, ma non sappiamo né l'ordine d'esecuzione, né per quanto tempo rimarranno attivi.

##  2. **Creazione di più Thread con una sola classe:**
 Abbiamo creato la classe Say, estendendo la classe Thread. Qua abbiamo creato una variabile di tipo String, cosaDire, che utilizzeremo per creare oggetti differenti. Tutto ciò serve per dimostrare che possiamo creare più thread con l'ausilio di una sola classe, facendoli eseguire anch'essi contemporaneamente all'interno del main.



##  3. **Conflitto tra thread:**
 Abbiamo creato una classe, inc1000, che serve per incrementare un valore. Inizialmente il valore stampato sarà 0, dato che anche il main stesso è un thread, e in quanto tale, non lascerà finire agli altri di lavorare perchè essendo il main, stamperà per primo. Ciò si compenserà utilizzando il comando join, che permette ai thread di terminare prima della stampa. Purtroppo non basterà, perchè il risultato non sarà ancora 2000. Come possiamo risolvere tutto ciò? Utilizzando inc1() come metodo Synchronized.