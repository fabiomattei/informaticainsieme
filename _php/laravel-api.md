---
title: 'Laravel: creare una API in JSON'
date: '2026-11-18T08:17:00+01:00'
author: Fabio Mattei
layout: page
---

## Laravel non serve solo per pagine HTML

Finora abbiamo sempre visto controller che rispondono con una pagina HTML
disegnata da una view Blade. Ma Laravel può rispondere, con la stessa
identica struttura di model e controller, anche con dati in formato
**JSON**: il formato più usato per far comunicare tra loro applicazioni
diverse (ad esempio un frontend scritto con JavaScript, oppure una app
mobile).

## Restituire JSON

In Laravel restituire JSON è ancora più semplice che in Rails: se un metodo
del controller restituisce un model Eloquent o una collezione, Laravel la
converte **automaticamente** in JSON.

{% highlight php %}
<?php
// app/Http/Controllers/Api/ArticoloController.php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Articolo;

class ArticoloController extends Controller
{
    public function index()
    {
        return Articolo::all();
    }

    public function show(Articolo $articolo)
    {
        return $articolo;
    }
}
{% endhighlight %}

Dietro le quinte Laravel chiama il metodo `toJson` del model, che serializza
tutti gli attributi del record (tranne quelli elencati nella proprietà
`$hidden`, come la password nel model `User`).

Per avere più controllo, ad esempio sul codice di stato HTTP, si usa
`response()->json()`:

{% highlight php %}
<?php
return response()->json($articolo, 200);
{% endhighlight %}

## Le rotte delle API

Le rotte di una API si scrivono di solito in un file separato,
`routes/api.php`, che si attiva con il comando:

{% highlight bash %}
php artisan install:api
{% endhighlight %}

Tutte le rotte di questo file hanno automaticamente il prefisso `/api`, e
non usano sessioni e cookie come le pagine web. Al posto di
`Route::resource` si usa `Route::apiResource`, che genera solo le cinque
rotte utili per una API (senza `create` ed `edit`, che servono solo a
mostrare dei form HTML):

{% highlight php %}
<?php
// routes/api.php
use App\Http\Controllers\Api\ArticoloController;

Route::apiResource('articoli', ArticoloController::class)
    ->parameters(['articoli' => 'articolo']);
{% endhighlight %}

Con questa configurazione, `/articoli/1` restituisce la pagina HTML (dal
controller delle pagine web), mentre `/api/articoli/1` restituisce lo
stesso articolo in formato JSON.

## Gestire gli errori in JSON

{% highlight php %}
<?php
public function store(Request $request)
{
    $dati = $request->validate([
        'titolo' => 'required',
        'testo'  => 'required',
    ]);

    $articolo = Articolo::create($dati);

    return response()->json($articolo, 201);
}
{% endhighlight %}

Quando la richiesta arriva da un client che si aspetta JSON (cioè con
l'header HTTP `Accept: application/json`), se la validazione fallisce
Laravel non fa un redirect al form, ma risponde automaticamente con il
codice **422** e un JSON con l'elenco degli errori:

{% highlight json %}
{
  "message": "The titolo field is required.",
  "errors": {
    "titolo": ["The titolo field is required."]
  }
}
{% endhighlight %}

Da notare l'uso dei codici di stato HTTP (**201** per una risorsa creata
con successo, **422** quando la validazione fallisce): sono parte
fondamentale del "contratto" di una API ben progettata.

## Le API Resource: scegliere cosa mostrare

Restituire direttamente il model mostra tutte le sue colonne, così come sono
nel database. Per decidere con precisione quali campi esporre, e con quali
nomi, si usano le **API Resource**:

{% highlight bash %}
php artisan make:resource ArticoloResource
{% endhighlight %}

{% highlight php %}
<?php
// app/Http/Resources/ArticoloResource.php
public function toArray(Request $request): array
{
    return [
        'id'        => $this->id,
        'titolo'    => $this->titolo,
        'testo'     => $this->testo,
        'pubblicato_il' => $this->created_at->format('d/m/Y'),
    ];
}
{% endhighlight %}

{% highlight php %}
<?php
return new ArticoloResource($articolo);                  // un solo articolo
return ArticoloResource::collection(Articolo::all());    // una collezione
{% endhighlight %}

## Laravel come sola API

Se un progetto è pensato **fin dall'inizio** per essere solo una API (ad
esempio perché il frontend sarà una applicazione separata in JavaScript),
Laravel non ha una modalità dedicata come `rails new --api`: si crea un
progetto normale e si usa soltanto il file `routes/api.php`, ignorando viste
e asset. Per proteggere le rotte della API con un login, il comando
`install:api` installa anche **Sanctum**, il pacchetto ufficiale per
l'autenticazione tramite token.
