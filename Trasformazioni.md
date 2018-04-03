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


***
