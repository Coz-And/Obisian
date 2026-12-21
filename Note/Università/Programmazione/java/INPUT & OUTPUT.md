```
public classe main{
	public static void main (String [] args){
	System.out.println("Welcome");
  }
}
```

per scrivere il commento all'interno di un programma basta inserire " //  ", per creare un commento. quando bisogno scrivere un commento lungo basta scrivere un  "asterisco e / "e conclude con " asterisco e / "
Caratteri
----------------------------------------------------------------------------------------------
i caratteri NEWLINE indicano ai metodi print and println quando posizionare il cursose di output all'inizio della nuova linea nella finestra termianle.
i caratteri  newline sono caratteri di spazi bianchi, il backslash è chiamato caratteri di escape "fa indicare un carattere speciale", forma una sequenza di escape insieme al carattere successivo.

Stampare
----------------------------------------------------------------------------------------------
Metodo [System.out.printf] --> F sta per formatted, visualizza dati formattati, più argomenti sono passati al metodo tramite una lista separata da virgole.
chiamare un metodo é anche indicato come invocare un metodo.
il primo argomento del metodo printf s é una stringa di formato : 
1. può consistere di un testo fisso e specificare di formato
2. il testo fisso viene utilizzato in output come lo sarebbe da print o println
3. Ogni specificatore di formato è un segnaposto per un valore e specifica il tipo di dati da produrre
lo specificatore di formato %s è un segnaposto per una stringa

OPERAZIONI
----------------------------------------------------------------------------------------------
Somma di interi 
INTEGERS  vanno come -22,7 - 0 - 1024, i programmi ricordano i numeri e altri dati nella memoria del computer e accedono a quei dati attraverso elementi del programma chiamati variabili.

Memoria 
----------------------------------------------------------------------------------------------
Ogni variabile ha un nome, un tipo, una dimensione, e un valore, le operazioni che si possono fare in java operation 

| Operazione      | Operator |     |
| --------------- | -------- | --- |
| Addizione       | +        |     |
| Sottrazione     | -        |     |
| Moltiplicazione | *        |     |
| Divisione       | /        |     |
| Resto           | %        |     |
le espressioni artimetiche in java devono essere scritte in linea per facilitarne l'inserimento, le parentesi sono usate per raggruppare i termini nelle espressioni allo stesso modo delle espressioni algebriche.
Un'espressione contiene parentesi nidificate, l'espressione nell'insieme più interno di parentesi viene valutata per prima


Condizioni 
----------------------------------------------------------------------------------------------

| Operazione Algebraic | Operazione | Descrizione     |
| -------------------- | ---------- | --------------- |
| =                    | ==         | Uguale          |
| =/                   | !=         | Diverso         |
| >                    | >          | Maggiore        |
| <                    | <          | Minore          |
| >=                   | =>         | Maggiore Uguale |
| <=                   | <=         | Minore Uguale   |
oggetti e classe String in Java
---
gestione degli oggetti : 
- oggetti predefiniti System.out e System.in, gestiti direttamente dalla classe system
- oggetti creati tramite Scanner e istaziati con l'operatore new 
Operazioni fondamentali sulle stringhe :
- inizializzazione : creazione di stringhe popolate o vuote ("").
-  .letght () --> restituisce la lunghezza in caratteri della stringa.
-  .equals () --> confronta il contenuto tra due oggeti [String]
- .isEmpty () --> controllo testuale non contiene caratteri 


Per Creare una stringa Vuota bisogna fare  : 
[String  nome =  "";]

Concatenazione di Stringhe 
---
Operatore  " + ", viene utilizzato per unire duo o più oggetti di String, accoda i caratteri delle stringhe successive direttamente alla fine della prima, Genera una nuova combinazione testuale mantenendo la sequenza ordinata dalle stringhe unite

Metodi StartsWith( ) e endWith ( )
---
.startsWith ( ) : 
 Verifica se la stringa inizia con una determinata sottostringa

  .endsWith ( ): 
  Verifica se la stringa termina con una determinata sottostringa

