# LAVABO EDEN COD. 5205 - CERAMICA GALASSIA
## Modellazione
- Creare un box delle misure dell'oggetto da rappresentare
- Convertire il box in **Editable Poly**
- Sotto la voce **Edge** selezionare tutti quelli appartenenti al solito Ring e, con il comando **Connect**, dividere gli stessi in 4 parti uguali (**3 loop equidistanti**)
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/2.png)
- A questo punto eliminare **2** loop adiacenti, dei 3 appena creati, tenendo premuto il tasto **Ctrl** ed usando il comando **Remove**
- Adesso andare sotto la voce **Polygon** selezionare la "faccia" più grande delle due
- Con il comando **Inset**, sempre con la faccia "selezionata", creare una nuova faccia in scala (come da immagine), che andrà poi estrusa 
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/3.png)
- Con il comando **Extrude**, estrudere la faccia appena formatasi verso il basso, creando così la parte concava del lavabo 
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/4.png)
- Selezionare gli Edges del Ring ortogonale a quello precedente e, sempre con il comando **Connect**, creare due loop che definiranno i limiti delle curvature del lavabo
- A questo punto, sotto la voce **Vertex** selezionare i vertici indicati nell'immagine, e trascinarli (verso la parte che avrà il rubinetto) di quanto interessato per la creazione del lavabo
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/5.png)
- Spostare anche gli altri vertici, indicati nell'immagine, di quanto ritenuto opportuno
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/6.png)
- Premendo **x** da tastiera e richiamando il comando **Swift Loop**, aggiungere un Loop per circoscrivere il foro che andrà a rappresentare lo scarico del lavabo
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/7.png)
- Per la creazione del foro, prendere un cilindro a base **esagonale** con **Height Segments** pari ad **1**
- Convertire il cilindro in **Editable Poly** ed eliminarne la faccia inferiore
- A questo punto, con il comando **Scale**, scalare la faccia esagonale delle dimensioni più simili al foro da rappresentare
- Con l'aiuto degli **Snap**, spuntando solamente la voce **Vertex**, posizionare l'esagono dove verrà a crearsi il foro
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/8.png)
- Tornando a lavorare sul **Box**, eliminare le due facce che comprenderanno il foro, come da immagine
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/9.png)
- Sempre premendo **x** da tastiera, richiamare il comando **Attach** e selezionare la faccia esagonale, unendo così i due pezzi in un unico oggetto
- Utilizzare il solito procedimento anche per gli altri fori (come quello per il rubinetto)
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/10.png)
- Adesso, sotto la voce **Edge**, con il comando **Bridge** unire gli Edges dell'esagono con il box
- Eliminare adesso la faccia esagonale, oppure estruderla verso il basso ed eliminarla poi, se vogliamo dare l'idea di una tubatura interna
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/11.png)
- A questo punto, agli Edges che necessitano spigolosità, assegnare un valore di **Crease** pari ad **1**
- Applicare l'algoritmo di suddivisione (**Turbosmooth**) a **3** iterazioni per avere un risultato come da immagine
![](https://raw.githubusercontent.com/puccesco/labmod17_ex3/master/img/tutorial/12.png)