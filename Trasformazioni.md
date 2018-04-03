# Trasformazioni

### Introduzione
Applicare le trasformazioni agli oggetti è facilissimo:

    var nome=new D.figura(opzioni):
    nome.trasformazione(opzioni);

molte trasformazioni sono disponibili con lo stesso nome su tutti gli oggetti per i quali hanno senso (ha senso traslare un punto, ma non ruotarlo!), e le opzioni cominciano tipicamente con elementi specifici della trasformazione (due coordinate per una traslazione, un angolo per una rotazione) e si concludono con l'indicazione della durata della trasformazione. Se volessimo ad esempio traslare un punto A dalla posizione (100,100) alla posizione (200,150) in un tempo pari a 1000, avremmo:

    var A=new D.punto(100,100); //creiamo il punto A nella posizione di partenza
    A.trasla(100,50,1000); //aggiungiamo 100 alla coordinata x e 50 alla y

Si possono "cumulare" trasformazioni di vario tipo, ma trasformazioni di caratteristiche diverse seguiranno ognuna la propria coda temporale. Così:

    D.tratto("rgb(255,0,0)"); //prepariamo il colore rosso
    var A=new D.punto(100,100); //creiamo il punto A nella posizione di partenza
    A.trasla(100,50,1000); //aggiungiamo 100 alla coordinata x e 50 alla y
    A.sfuma([-255,+255,0],1000); //sfumiamo il colore da rosso a verde

farà si che punto trasli e cambi colore allo scadre dell'intervallo 1000, e non che prima trasli e poi cambi colore. Per comodità, è possibile scrivere le stesse trasformazioni direttamente in una sola riga:

    A.trasla(100,50,1000).sfuma([-255,+255,0],1000);

### Easing

Deve essere ancora implementata, ma è sicuramente prevista, la possibilità di definire funzioni di _easing_ per tutte le animazioni, ossia funzioni che diano un'impressione di accelerazione in partenza o in cocnlusione dell'animazione, o comunque di diversa velocità durante tutto il tempo previsto.

### Una nota sul tempo

Il tempo viene scandito da un ciclo che ripete le operazioni di disegno una volta ogni _deltaTime_ millisecondi. Questo valore per l'intervallo "di base" è di default pari a 20 millisecondi. Siccome la libreria adotta come strategia quella di ampliare le dimensioni degli oggetti (compilando e raccogliendo in ogni oggetto le informazioni utili a disegnare ogni singolo fotogramma) per snellire le procedure di disegno (la lettura dell'ultimo fotogramma ancora non disegnato per ogni oggetto), venti millisecondi sono più che sufficienti a percorrere tutta la routine del ciclo.
La definizione di un intervallo base più breve non incide sulla velocità dell'animazione in modo utile: si possono ridurre i tempi direttamente al momento della definizione di una trasformazione, e se è vero che si perderà qualche fotogramma, è altrettanto vero che non dovrebbe fare troppa differenza per l'occhio umano. Il rapporto tra i tempi, che *non sono quindi direttamente traducibili in millisecondi* e animazione può essere usato per giocare sulla frequenza dei singoli interventi di disegno quando si vogliono comporre figure a tratteggio, più che per rendere più fluida l'animazione.

***

## Traslazioni

    oggetto.trasla(X,Y,tempo);

* _X_,_Y_: le componenti del vettore traslazione da applicare (quanto aggiungo o tolgo alle due coordinate).
* _tempo_: la durata dell'animazione, si può porre nulla per avere una trasformazione istantanea. Questo parametro non verrà ulteriormente commentato
Si applica a: punto, linea, cerchio

##Rotazioni

    oggetto.ruota(angolo,tempo);

* _angolo_: l'angolo di traslazione, antiorario se positivo.

Si applica a: linea

##Sfumature

    oggetto.sfuma([rosso,verde,blu],tempo);

* _[rosso,verde,blu]_: un vettore di tre valori (quindi va scritto con le parentesi quadre), che corrispondono ai canali RGB, che indica di quanto modificare ogni singolo canale. Validi anche valori negativi, ricordando comunque che i canali supportano valori tra 0 e 255.

Si applica a: qualsiasi oggetto in qualche modo colorato