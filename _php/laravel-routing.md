---
title: 'Laravel: il routing'
date: '2026-11-18T08:02:00+01:00'
author: Fabio Mattei
layout: page
---

## A cosa serve il routing

Quando il browser richiede un indirizzo, ad esempio
`http://localhost:8000/articoli`, Laravel deve capire **quale controller e
quale metodo** devono occuparsi di rispondere. Questo compito è affidato al
file **routes/web.php**, dove si definiscono tutte le rotte
dell'applicazione.

## Rotte semplici

Una rotta semplice collega un metodo HTTP e un percorso ad una coppia
controller/metodo:

{% highlight php %}
<?php
// routes/web.php
use App\Http\Controllers\PagineController;
use Illuminate\Support\Facades\Route;

Route::get('/benvenuto', [PagineController::class, 'home']);
{% endhighlight %}

In questo esempio, quando il browser richiede `/benvenuto` con una richiesta
di tipo `GET`, Laravel chiama il metodo `home` della classe
`PagineController`.

Per pagine molto semplici si può anche passare direttamente una funzione,
senza scrivere un controller:

{% highlight php %}
<?php
Route::get('/chi-siamo', function () {
    return view('chi-siamo');
});
{% endhighlight %}

## La rotta principale

La pagina da mostrare quando si visita la radice del sito
(`http://localhost:8000/`) si definisce semplicemente con il percorso `/`:

{% highlight php %}
<?php
Route::get('/', [PagineController::class, 'home']);
{% endhighlight %}

## Rotte per una risorsa: Route::resource

Nella maggior parte delle applicazioni web esiste il bisogno di gestire una
"risorsa" (ad esempio degli articoli) con le classiche operazioni CRUD:
elenco, dettaglio, creazione, modifica, cancellazione. Scrivere una rotta per
ognuna di queste operazioni sarebbe ripetitivo, per questo Laravel offre la
scorciatoia `Route::resource`:

{% highlight php %}
<?php
use App\Http\Controllers\ArticoloController;

Route::resource('articoli', ArticoloController::class)
    ->parameters(['articoli' => 'articolo']);
{% endhighlight %}

Questa singola istruzione genera automaticamente **sette rotte**:

| Metodo HTTP | Percorso                  | Metodo   | Nome della rotta  | Uso                         |
|:-----------:|---------------------------|:--------:|-------------------|-----------------------------|
| GET         | /articoli                 | index    | articoli.index    | elenco degli articoli       |
| GET         | /articoli/create          | create   | articoli.create   | form per crearne uno nuovo  |
| POST        | /articoli                 | store    | articoli.store    | salva il nuovo articolo     |
| GET         | /articoli/{articolo}      | show     | articoli.show     | mostra un singolo articolo  |
| GET         | /articoli/{articolo}/edit | edit     | articoli.edit     | form per modificarlo        |
| PUT/PATCH   | /articoli/{articolo}      | update   | articoli.update   | salva le modifiche          |
| DELETE      | /articoli/{articolo}      | destroy  | articoli.destroy  | elimina l'articolo          |

Da notare la riga `->parameters(['articoli' => 'articolo'])`: Laravel ricava
il nome del parametro (`{articolo}`) trasformando al singolare il nome della
risorsa, ma lo fa con le regole della lingua **inglese**. Con nomi italiani
come `articoli` non saprebbe come fare, quindi glielo indichiamo noi.

## I parametri nell'indirizzo

Le parti dell'indirizzo racchiuse tra parentesi graffe sono **parametri**,
che vengono passati al metodo del controller:

{% highlight php %}
<?php
Route::get('/articoli/{id}', [ArticoloController::class, 'show']);
{% endhighlight %}

## Vedere tutte le rotte

Per controllare quali rotte sono attive in un progetto, in qualunque momento,
si può usare il comando:

{% highlight bash %}
php artisan route:list
{% endhighlight %}

## Le rotte con nome e l'helper route()

Ogni rotta può avere un **nome**, e quelle create da `Route::resource` ne
hanno già uno (l'ultima colonna della tabella). Il nome si usa nel codice al
posto di scrivere gli indirizzi a mano, tramite la funzione `route()`:
`route('articoli.index')` restituisce `/articoli` e
`route('articoli.show', 3)` restituisce `/articoli/3`.

Per dare un nome ad una rotta scritta a mano:

{% highlight php %}
<?php
Route::get('/benvenuto', [PagineController::class, 'home'])->name('home');
{% endhighlight %}

Questa funzione verrà usata spesso nelle viste, come vedremo più avanti.
