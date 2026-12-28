Semantic GAP
--
il livello di astrazione del linguaggio macchina è basso, istruzioni vicino al linguaggio macchina.

Livelli di astrazione e Macchine Virtuali
--
é possibile costruire strati di software che realizzano macchine virtuali capaci di eseguire funzioni più complesse, e trattare dati maggiormente strutturati.
le istruzioni sono direttamente eseguite dai circuiti elettronici del computer: M0 quindi è completamente realizzata in hardware.

Livello di Astrazione
Esistono 2 tecniche per realizzare una macchina virtuale di livello i+1 a partire da un macchina virtuale di livello i

1. Scrivere un INTERPRETE nel linguaggio di Mi, che esegua ul ciclo di [FETCH (Legge della memoria le istruzioni j in linguaggio L i +1) - DECODE ( Riconosce ) - EXECUTE (Esegue una procedura Ij in Li che realizza la funzione corrispondente)]
2. Scrivere un traduttore, nel linguaggio di Mi, che dato in input un programma p', equivalente a P, ma espresso nel linguaggio di Mi (e quindi eseguibile direttamente da Mi)




Livelli Convenzionali
--

![[Pasted image 20261228193447.png]]Livello 5 [Linguaggio Applicativo ] [linguaggio Applicativo ] --> macchina virtuale normalemente usata dal programmatore di applicazione sviluppate con linguaggi di alto livello eseguite dal sistema Calcolo.
Livello 4 [Livello del linguaggio assemblativo] [Assembler e Librerie] --> Macchina Virtuale che offre una codice simbolica di L2 + L3, usata per sviluppare programmi e routine efficienti e compatte.
Livello 3 [Livello del Sistema Operativo] [Nucleo del sistema operativo] --> Macchina virtuale che estende L2 con System Call, che realizzano funzioni per permettere l'attivazione di processi, l'interazione fra processi, l'uso ottimizzato dalle risorse e l'uso delle risorse fisiche del sistema da parte dei processi attraverso operazioni astratte.
Livello 2 [Linguaggio macchina convenzionale] [Istruction Set Architecture -ISA] [Livello del linguaggio Macchina]--> il livello di definizione delle istruzione base del computer e degli altri dispositivi fisici che compongono il sistema 
Livello 1 [Microarchitetturale] [Logica Digitale] --> il livello di definizione delle funzioni svolte dai circuiti logici che compongono l'hardware del sistema, delle interconnessioni e meccanismi di spostamento di infomazioni tra registri, ALU, dei segnali che il controllano e dal meccanismo di sequalizzazione delle microistruzioni.