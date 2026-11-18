---
title: 'Laravel: Eloquent e i modelli'
date: '2026-11-18T08:05:00+01:00'
author: Fabio Mattei
layout: page
---

## Cos'è Eloquent

**Eloquent** è lo strato di Laravel che si occupa di collegare gli oggetti
PHP (i **model**) alle tabelle di un database relazionale. È un **ORM**
(Object-Relational Mapping): grazie ad esso non serve quasi mai scrivere SQL
a mano, perché ogni tabella del database corrisponde ad una classe PHP, e
ogni riga della tabella corrisponde ad un oggetto di quella classe.

## Convenzioni tra classe e tabella

Eloquent collega automaticamente classe e tabella seguendo una convenzione
sui nomi:

* la classe si scrive al **singolare** e con l'iniziale maiuscola: `Articolo`;
* la tabella corrispondente si chiama al **plurale** e minuscola.

Il plurale però viene calcolato con le regole della lingua **inglese**: per
la classe `Articolo` Laravel cercherebbe una tabella chiamata `articolos`.
Usando nomi italiani conviene quindi indicare esplicitamente il nome della
tabella con la proprietà `$table`:

{% highlight php %}
<?php
// app/Models/Articolo.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Articolo extends Model
{
    protected $table = 'articoli';

    protected $fillable = ['titolo', 'testo', 'pubblicato'];
}
{% endhighlight %}

Come in Rails, non serve dichiarare gli attributi: vengono dedotti
automaticamente dalle colonne della tabella del database (che creeremo con
le migrazioni, nella prossima pagina).

La proprietà `$fillable` elenca invece i campi che si possono valorizzare
"in blocco", passando un array a metodi come `create` o `update`. È una
protezione di sicurezza (chiamata **mass assignment protection**) di cui
parleremo meglio nella pagina sui form.

## La console Tinker

Per provare i comandi di Eloquent senza dover creare viste o controller,
si può usare **Tinker**, una sessione PHP interattiva già collegata
all'applicazione e al database:

{% highlight bash %}
php artisan tinker
{% endhighlight %}

## Creare record

{% highlight php %}
<?php
Articolo::create(['titolo' => 'Il mio primo post', 'testo' => 'Ciao a tutti!']);

// oppure, in due passaggi
$articolo = new Articolo(['titolo' => 'Secondo post', 'testo' => '...']);
$articolo->save();
{% endhighlight %}

## Leggere record

{% highlight php %}
<?php
Articolo::all();                              // tutti gli articoli
Articolo::find(3);                            // l'articolo con id 3 (null se non esiste)
Articolo::findOrFail(3);                      // come find, ma errore 404 se non esiste
Articolo::firstWhere('titolo', 'Ciao');       // il primo che soddisfa la condizione
Articolo::where('pubblicato', true)->get();   // tutti quelli con pubblicato = true
Articolo::orderBy('titolo')->get();           // ordinati per titolo
Articolo::first();
Articolo::latest()->first();                  // il più recente
Articolo::count();
{% endhighlight %}

Da notare il metodo `get()` alla fine di `where` e `orderBy`: questi metodi
non interrogano subito il database, ma costruiscono la query un pezzo alla
volta; è `get()` ad eseguirla davvero e a restituire i risultati.

## Modificare record

{% highlight php %}
<?php
$articolo = Articolo::find(3);
$articolo->titolo = 'Titolo modificato';
$articolo->save();

// oppure, in un solo passaggio
$articolo->update(['titolo' => 'Titolo modificato']);
{% endhighlight %}

## Cancellare record

{% highlight php %}
<?php
$articolo = Articolo::find(3);
$articolo->delete();
{% endhighlight %}

## Combinare le condizioni

I metodi di Eloquent si possono concatenare tra loro, perché ognuno
restituisce a sua volta una query su cui si può continuare a lavorare,
fino alla chiamata finale a `get()`:

{% highlight php %}
<?php
Articolo::where('pubblicato', true)
    ->orderByDesc('created_at')
    ->limit(5)
    ->get();
{% endhighlight %}
