##  1. **Creazione di due Thread:**
 Abbiamo realizzato due classi che estendono la classe Thread. Il metodo run fa partire i due thread nel main. Non è detto però che questi due thread terminino di scrivere, né che le loro stampe siano ordinate.

##  2. **Creazione di più Thread con una sola classe:**
 Abbiamo creato la classe Say, estendendola alla classe Thread. Qua abbiamo creato una variabile, cosaDire, che utilizzeremo per creare più oggetti. Tutto ciò serve per dimostrare che possiamo creare più thread con l'ausilio di una sola classe.



##  3. **Conflitto tra thread:**
 Abbiamo creato una classe, inc1000, che serve per, appunto, incrementare un valore. Inizialmente il valore stampato sarà 0, dato che anche il main stesso sarà un thread, non lasciando finire agli altri di lavorare. Ciò si compenserà utilizzando il comando join, che permette ai thread di terminare prima della stampa. Purtroppo non basterà, perchè il risultato non sarà ancora 2000. Come possiamo risolvere tutto ciò? Utilizzando inc1() come metodo Syncronize.