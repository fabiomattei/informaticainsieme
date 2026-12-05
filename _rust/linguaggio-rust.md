---
title: 'Linguaggio Rust'
date: '2026-08-23T00:00:00+01:00'
author: Fabio Mattei
layout: page
---

Il linguaggio **Rust** è un linguaggio di programmazione sviluppato da **Graydon Hoare** come progetto personale e successivamente sostenuto da Mozilla: l'organizzaizione che sviluppa il broser web Firefox.
La prima release stabile viene pubblicata nel 2015. 
Rust nasce come linguaggio di basso livello, cioè linguaggio molto vicino all'hardware, con l'obiettivo specifico di risolvere un problema storico dei linguaggi come C e C++ risolvere i problemi di gestione della memoria che da sempre hanno afflitto questi linguaggi. 

I problemi più diffusi che per anni hanno dato grattacapi agli sviluppatori erano: accessi alla memoria non validi, race condition, puntatori penzolanti.

Il compilatore del linguaggio Rust va a verificate la correttezza della gestione della memoria prima di produrre il file eseguibile e questo, statiscamente risolve i problemi alla base di circa il 70% dei bug.

Rust è un linguaggio **compilato**, a **tipizzazione statica**, senza garbage collector: la gestione della memoria è affidata a un sistema di regole chiamato **ownership** (proprietà), controllato interamente a tempo di compilazione. 
Oggi viene utilizzato per la creazione di sistemi operativi, browser (parti di Firefox), strumenti da riga di comando, sistemi embedded e servizi ad alte prestazioni.

Per esercitarci con Rust useremo il [Rust Playground](https://play.rust-lang.org/), un compilatore online che non richiede installazione. Per un uso più continuativo si può installare la toolchain ufficiale con [rustup](https://rustup.rs/).

Iniziamo a sporcarci le mani guardando un primo esempio di codice

{% highlight rust %}
fn main() {
    // definizione delle variabili
    let base = 10;
    let altezza = 5;
    // esecuzione delle elaborazioni
    let area = base * altezza;
    // comunicazione dei risultati
    println!("Il rettangolo con:");
    println!("base: {}", base);
    println!("altezza: {}", altezza);
    println!("ha come area: {}", area);
}
{% endhighlight %}

A differenza di Python, in Rust le variabili sono **immutabili di default**: `let base = 10;` non può essere riassegnata. In effetti non è nemmeno corretto di parlare di variabili, sono più che altro valori a cui viene viene assegnato un simbolo cioè viene dato un nome. 

Il tipo di dato che viene "assegnato" alla variabile viene quasi sempre **dedotto** automaticamente dal compilatore, ma può anche essere dichiarato esplicitamente (`let base: i32 = 10;`).

L'assegnazione ha una sintassi simile a Python così come gli operatori matematici sono analoghi.

## Output

Il comando per mandare le informazioni in output è la macro **println!**, che usa `{}` come segnaposto per i valori da inserire nella stringa.

println! è in effetti una macro e ha il compito di stampare testo sullo standard output (la console o il terminale) aggiungendo automaticamente un carattere di fine linea (\n) alla fine della stringa gli viene richiesto di scrivere.

Il punto esclamativo (!) indica il fatto che si tratta di una **macro** e non di una normale funzione. Questo permette a println! di accettare un numero variabile di argomenti e di controllare a tempo di compilazione che i segnaposto nella stringa corrispondano ai dati passati.

Nel precedente script lo abbiamo visto utilizzato quattro volte.

{% highlight rust %}
println!("Il rettangolo con:");
println!("base: {}", base);
println!("altezza: {}", altezza);
println!("ha come area: {}", area);
{% endhighlight %}

Cio che apparirà nella console o nel terminale sarà:

Il rettangolo con:
base: 10
altezza: 5
ha come area: 50


### Come funzionano i segnaposto {}

Rust utilizza le parentesi graffe {} per formattare i valori all'interno della stringa. Questo torna utile quando abbiamo bisogno di comunicare dei valori all'utente. 

{% highlight rust %}
println!("{0} ama {1}, ma {1} preferisce {0}.", "Marco", "Luca");
{% endhighlight %}

Quanto utilizziamo questo comando dobbiamo distinguere tra il primo argomento passato alla println! ed i seguenti.

Il primo argomento è una format string (Stringa di formato). Il primo argomento ("{0} ama {1}, ma {1} preferisce {0}.")  funge da template statico, è una forma che andrà successivamente riempita dai valori.

I placeholder posizionali (Segnaposto) sono I token {0} e {1}. Questi referenziano gli argomenti tramite il loro indice a base zero (zero-based indexing).

Gli argomenti variadici: Le stringhe "Marco" (indice 0) e "Luca" (indice 1) sono gli argomenti passati alla macro dopo la format string, che verranno valutati e serializzati in testo.

Il risultato finale sarà Marco ama Luca ma Luca preferisce Marco

I placeholders possono essere **nominativi**: puoi assegnare un nome ai parametri direttamente nella macro.

{% highlight rust %}
println!("{lingua} è molto {aggettivo}!", lingua = "Rust", aggettivo = "veloce");
{% endhighlight %}

Utilizzando questa seconda modalità si rischia meno di sbagliare.

## Introduciamo l'input

{% highlight rust %}
use std::io;

fn main() {
    let mut input = String::new();
    println!("Inserisci un numero: ");
    io::stdin()
        .read_line(&mut input)
        .expect("Errore nella lettura");

    let numero: i32 = input.trim().parse().expect("Non è un numero valido");
    println!("Hai inserito: {}", numero);
}
{% endhighlight %}

Utilizziamo `io::stdin().read_line(...)` per leggere una riga di testo dall'utente. Il risultato è sempre una `String`: per ottenere un numero occorre convertirla con `.parse()`. Notiamo `mut`: `input` deve essere dichiarata **mutabile** perché `read_line` la modifica.

**Condizione**

La sintassi della condizione in Rust è simile a quella del C. La parola chiave è **if**, ma le parentesi attorno alla condizione **non sono richieste** (le parentesi graffe invece sono sempre obbligatorie).

{% highlight rust %}
use std::io;

fn main() {
    let mut input = String::new();
    io::stdin().read_line(&mut input).expect("Errore");
    let numero: i32 = input.trim().parse().expect("Non è un numero");

    if numero > 0 {
        println!("numero positivo");
    } else {
        println!("numero negativo");
    }
}
{% endhighlight %}
