---
title: 'Laravel: controller e metodi'
date: '2026-11-18T08:03:00+01:00'
author: Fabio Mattei
layout: page
---

## Il ruolo del controller

Il **controller** è il collegamento tra le rotte e il resto
dell'applicazione: riceve la richiesta HTTP, eventualmente interroga il
model per ottenere o salvare dei dati, e infine decide quale view mostrare
(o dove reindirizzare l'utente).

Ogni metodo pubblico di un controller collegato ad una rotta è chiamato, in
Laravel, **action** (azione).

## Generare un controller

Artisan offre un comando per creare velocemente un nuovo controller:

{% highlight bash %}
php artisan make:controller ArticoloController
{% endhighlight %}

Questo comando crea il file `app/Http/Controllers/ArticoloController.php`.
Aggiungendo l'opzione `--resource` il controller viene creato già con i
sette metodi visti nella pagina sul routing (`index`, `create`, `store`,
`show`, `edit`, `update`, `destroy`), vuoti e pronti da riempire.

Per convenzione, in Laravel il nome del controller è al **singolare**,
seguito dalla parola `Controller`.

## Anatomia di un controller

{% highlight php %}
<?php
// app/Http/Controllers/ArticoloController.php
namespace App\Http\Controllers;

use App\Models\Articolo;

class ArticoloController extends Controller
{
    public function index()
    {
        $articoli = Articolo::all();

        return view('articoli.index', ['articoli' => $articoli]);
    }

    public function show($id)
    {
        $articolo = Articolo::findOrFail($id);

        return view('articoli.show', ['articolo' => $articolo]);
    }
}
{% endhighlight %}

Ogni controller estende la classe `Controller`. A differenza di Rails, dove
le variabili di istanza sono automaticamente visibili nella view, in
Laravel i dati vanno **passati esplicitamente** alla funzione `view()`, sotto
forma di array: la chiave `'articoli'` diventerà la variabile `$articoli`
all'interno di `resources/views/articoli/index.blade.php`.

Una scorciatoia molto usata è la funzione PHP `compact`, che crea l'array
partendo dai nomi delle variabili:

{% highlight php %}
<?php
return view('articoli.index', compact('articoli'));
{% endhighlight %}

## I parametri e l'oggetto Request

I parametri presenti nell'indirizzo arrivano direttamente come argomenti del
metodo. Le informazioni inviate da un form (o presenti nella query string,
dopo il `?`) si leggono invece dall'oggetto **Request**, che Laravel passa
automaticamente al metodo se lo si dichiara tra gli argomenti:

{% highlight php %}
<?php
use Illuminate\Http\Request;

public function index(Request $request)
{
    // se l'indirizzo è /articoli?cerca=laravel, $cerca vale "laravel"
    $cerca = $request->input('cerca');

    $articoli = Articolo::where('titolo', 'like', "%{$cerca}%")->get();

    return view('articoli.index', compact('articoli'));
}
{% endhighlight %}

## Restituire una view o reindirizzare

Al termine di un metodo, il controller deve restituire qualcosa: di norma
una view, oppure un **redirect**:

{% highlight php %}
<?php
public function show($id)
{
    $articolo = Articolo::find($id);

    if ($articolo === null) {
        return redirect()->route('articoli.index')
            ->with('alert', 'Articolo non trovato');
    }

    return view('articoli.show', compact('articolo'));
}
{% endhighlight %}

* **view()** disegna una view, indicata con il percorso a partire da
  `resources/views/` (con il punto al posto della barra);
* **redirect()** invia il browser verso un altro indirizzo, facendo
  ripartire una nuova richiesta HTTP.

## Il route model binding

Molti metodi di uno stesso controller hanno bisogno di eseguire lo stesso
codice preliminare: caricare l'articolo indicato nell'indirizzo. In Rails si
usa un `before_action`; Laravel fa di più, e lo fa da solo grazie al
**route model binding**: basta dichiarare come argomento un model con lo
stesso nome del parametro della rotta (`{articolo}`):

{% highlight php %}
<?php
public function show(Articolo $articolo)
{
    // $articolo è già stato cercato nel database:
    // se non esiste, Laravel risponde automaticamente con un errore 404
    return view('articoli.show', compact('articolo'));
}
{% endhighlight %}

## I middleware

Per eseguire del codice **prima** di un gruppo di azioni (ad esempio
controllare che l'utente abbia fatto l'accesso) Laravel usa i
**middleware**, che si applicano alle rotte:

{% highlight php %}
<?php
// routes/web.php
Route::resource('articoli', ArticoloController::class)
    ->parameters(['articoli' => 'articolo'])
    ->middleware('auth');
{% endhighlight %}

Li rivedremo nella pagina dedicata all'autenticazione.
