# Forme disponibili nella libreria
### Introduzione
Per disegnare un oggetto sarà necessario crearlo come variabile dentro al nostro codice, usando l'apposita funzione della libreria come constructor. Per fare un esempio:

    var nome = new D.figura(opzioni);

Se siete dei neofiti totali: abbiamo dichiarato una variabile assegnandole un valore. Siamo liberi di deciderne il nome, fin tanto che questo nome non va in conflitto con altri nomi (già usati da noi oppure "riservati", ossia già considerati come in uso prima ancora che il programma venga avviato), e possiamo scegliere la figura tra quelle disponibili nella libreria: punto, linea, cerchio...

_Dichiarare una variabile significa, in parole semplici, avvisare il programma dell'esistenza di un oggetto dovrà predisporre e che potrà utilizzare durante lo svolgimento. In javascript, un linguaggio non fortemente tipizzato, ossia possiamo dichiarare una variabile senza dover decidere subito di che tipo (un numero, una sequenza di caratteri, un vettore...) sarà. Javascript si arrangerà a decidere da solo._

_Assegnare una variabile significa dare un valore, in senso lato, alla variabile. In questa fase javascript deciderà che tipo di variabile ha di fronte, anche se potrebbe cambiare idea a seconda delle necessità, durante lo svolgimento, dato che una variabile può essere riassegnata a piacere._

_Parole "riservate" esistono in ogni linguaggio di programmazione, servono per comunicare al programma comandi predisposti, o per recuperare informazioni di sistema o altro. Nel nostro esempio, var e new sono parole riservate, e sarà quindi una pessima idea chiamare proprio "var" una variabile._

Questa libreria mette a disposizione diverse forme di base, ognuna con le sue caratteristiche. Alcune di queste devono essere indicate al momento della creazione (dichiarazione e primo assegnamento) della variabile, altre vengono ereditate dalle opzioni che la libreria mantiene costantemente in memoria, e che riguardano aspetti generali: il colore del tratto di disegno, quello del riempimento, lo spessore del tratto, ed altro. Un oggetto recupera queste impostazioni generali al momento della sua "nascita", ma modificare successivamente le stesse opzioni non avrà effetto sull'oggetto.
Per le opzioni di disegno, fare riferimento alla pagina apposita di questa wiki.

***

## Punto

    D.punto(X,Y);

Crea un punto alle coordinate (_X_,_Y_). Usa come raggio lo spessore del tratto di disegno, e come colore il colore del tratto.

## Segmento

    D.linea(Xa,Ya,Xb,Yb,offset);

Crea un segmento di estremi (_Xa_,_Ya_) e (_Xb_,_Yb_), ereditando colore e spessore del tratto. _Offset_ è opzionale, e posizione il centro di rotazione del segmento: il suo valore di default è 0.5, il valore -1 posiziona il centro sul primo estremo del segmento, +1 sul secondo.
