# libreriaD
## Una libreria javascript per piccole animazioni
### Presentazione
Benvenuti nella documentazione della libreria di disegno creata da Alberto Carminati (ElefantinoDesign/EduNiBa) per animare facilmente sullo schermo delle forme semplici. La libreria è anche un primo esperimento dell'autore nella creazione, appunto, di librerie, ed è un work in progress. Non avendo un vero limite o obiettivo, rimarrà tale ancora per lungo tempo, ma questo non significa che non ci siano degli obiettivi che questo lavoro si propone! Tra questi:
* permettere il disegno di elementi semplici quali punti, linee, cerchi, eccetera
* permettere di animare le figure suddette con comandi intuitivi e concatenabili
* fornire uno strumento per un approccio alla grafica "informatica", in italiano (ma anche in inglese!), per non programmatori
* permettere di salvare le animazioni create come pagina web immediatamente caricabile su un sito, o localmente
Non tutti questi obiettivi sono già chiari e in vista, ma nel frattempo la libreira servirà da palestra e sarà, si spera, un lavoro divertente.

***
## Come cominciare
Per iniziare ad utilizzare la libreriaD avrete bisogno di una pagina html, nella quale caricare (nell'header) la libreria. Se non siete troppo abili nella programmazione, vi basterà prendere un editor di testo (anche il semplice notepad di windows, ma consiglio tra i tanti Notepad++ o, se pensate di volervi dedicare un più assiduamente alla programmazione, Visual Studio Code), creare un nuovo file con nome a piacere ed estensione html, e inserire questo codice:
    
    <!DOCTYPE html>
    <head>
      <meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta http-equiv="X-UA-Compatible" content="ie=edge">
	<title>LibreriaD</title>
	<script src="libreriaD.js"></script>
    </head>

    <body>
	<script>
          //...
	</script>
    </body>

    </html>
Fatto questo, salvate il file e mettetelo in una cartella assieme al file libreriaD.js. Ora siete pronti a cominciare ad utilizzare la libreria!
Per prima cosa, dovrete inserire all'interno del tag html <script> il comando **D.creaTela(x,y)** per creare la tela sulla quale disegnare i vostri oggetti:

    <script>
      //Creazione della tela
      D.creaTela(600,600);
      
      //...
    </script>

Adesso la vostra tela, di dimensioni pari a 600x600 pixels, è pronta, le coordinate sono come quelle di un piano cartesiano, con l'origine (0,0) in basso a sinistra, asse x verso destra e asse y verso l'alto. Proviamo ad aprire il nostro file html... ma non si vede nulla, ovviamente: non abbiamo chiesto di disegnare nulla! Aggiungiamo qualcosa di semplice, ad esempio un bel punto esattamente nel centro:
    <script>
      //Creazione della tela
      D.creaTela(600,600);
      
      //creaiamo un punto al centro
      var punto=new D.punto(300,300);

      //...
    </script>

Ancora nulla? Certo: dovete dire alla libreria che può cominciare a disegnare gli oggetti che avete creato, inserendo alla fine il comando **D.anima()**:

    <script>
      //Creazione della tela
      D.creaTela(600,600);
      
      //creiamo un punto al centro
      var punto=new D.punto(300,300);
      
      //avviamo il disegno
      D.anima();
    </script>

Se tutto è andato come doveva, aprendo la vostra pagina html avrete... ok, un punticino al centro di una paigna bianca. Non è molto, ma significa che avete sistemato tutto a dovere, e la libreria è pronta all'uso!
Per chi volesse buttarsi dritto dritto nella mischia, ecco il codice completo della paginetta così creata:

    <!DOCTYPE html>
    <head>
      <meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta http-equiv="X-UA-Compatible" content="ie=edge">
	<title>LibreriaD</title>
	<script src="libreriaD.js"></script>
    </head>

    <body>
	<script>
          //Creazione della tela
          D.creaTela(600,600);
      
          //creiamo un punto al centro
          var punto=new D.punto(300,300);
      
          //avviamo il disegno
          D.anima();
	</script>
    </body>

    </html>