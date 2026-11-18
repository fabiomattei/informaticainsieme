---
title: 'Laravel: form e CRUD completo'
date: '2026-11-18T08:09:00+01:00'
author: Fabio Mattei
layout: page
---

## Il CRUD

In questa pagina mettiamo insieme tutto quello visto finora (routing,
controller, viste, Eloquent e validazioni) per costruire un **CRUD**
completo per il model `Articolo`: le quattro operazioni di base di ogni
applicazione che gestisce dati, ovvero **C**reate, **R**ead, **U**pdate,
**D**elete.

## Il form

Lo stesso form può servire sia per creare un nuovo articolo sia per
modificarne uno esistente. Lo scriviamo in una partial, che riceve
l'articolo da mostrare, l'indirizzo a cui inviare i dati e il metodo HTTP
da usare:

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/_form.blade.php --}}
<form method="POST" action="{{ $azione }}">
  @csrf
  @method($metodo)

  <div>
    <label for="titolo">Titolo</label>
    <input type="text" id="titolo" name="titolo"
           value="{{ old('titolo', $articolo->titolo) }}">
    @error('titolo')
      <p class="errore">{{ $message }}</p>
    @enderror
  </div>

  <div>
    <label for="testo">Testo</label>
    <textarea id="testo" name="testo">{{ old('testo', $articolo->testo) }}</textarea>
    @error('testo')
      <p class="errore">{{ $message }}</p>
    @enderror
  </div>

  <button type="submit">Salva</button>
</form>
{% endraw %}
{% endhighlight %}

* `@csrf` aggiunge il codice di protezione contro gli attacchi CSRF:
  senza di esso Laravel rifiuta il form;
* `@method($metodo)` permette di inviare richieste `PUT` (per la modifica)
  anche se i browser conoscono solo `GET` e `POST`;
* `old('titolo', $articolo->titolo)` mostra il valore inserito
  dall'utente, se il form è stato rimandato indietro per un errore di
  validazione, altrimenti quello salvato nell'articolo;
* `@error('titolo')` mostra il messaggio di errore relativo a quel campo,
  disponibile nella variabile `$message`.

Le viste `create` ed `edit` riusano la stessa partial:

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/create.blade.php --}}
@extends('layouts.app')

@section('contenuto')
  <h1>Nuovo articolo</h1>
  @include('articoli._form', [
      'azione' => route('articoli.store'),
      'metodo' => 'POST',
  ])
@endsection
{% endraw %}
{% endhighlight %}

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/edit.blade.php --}}
@extends('layouts.app')

@section('contenuto')
  <h1>Modifica articolo</h1>
  @include('articoli._form', [
      'azione' => route('articoli.update', $articolo),
      'metodo' => 'PUT',
  ])
@endsection
{% endraw %}
{% endhighlight %}

## Mass assignment: $fillable

Per motivi di sicurezza, Laravel non permette di salvare in blocco campi che
non siano stati esplicitamente autorizzati: un utente malintenzionato
potrebbe provare ad inviare campi extra non previsti (ad esempio
`is_admin=1`). Per questo nel model si elencano i campi ammessi con
`$fillable` (è l'equivalente degli *strong parameters* di Rails):

{% highlight php %}
<?php
class Articolo extends Model
{
    protected $table = 'articoli';

    protected $fillable = ['titolo', 'testo'];
}
{% endhighlight %}

In più, salvando l'array restituito da `validate()`, si salvano solo i campi
per cui è stata scritta almeno una regola di validazione: una doppia
protezione.

## Il controller completo

{% highlight php %}
<?php
// app/Http/Controllers/ArticoloController.php
namespace App\Http\Controllers;

use App\Models\Articolo;
use Illuminate\Http\Request;

class ArticoloController extends Controller
{
    public function index()
    {
        $articoli = Articolo::latest()->get();

        return view('articoli.index', compact('articoli'));
    }

    public function show(Articolo $articolo)
    {
        return view('articoli.show', compact('articolo'));
    }

    public function create()
    {
        return view('articoli.create', ['articolo' => new Articolo()]);
    }

    public function store(Request $request)
    {
        $articolo = Articolo::create($this->valida($request));

        return redirect()->route('articoli.show', $articolo)
            ->with('notice', 'Articolo creato con successo');
    }

    public function edit(Articolo $articolo)
    {
        return view('articoli.edit', compact('articolo'));
    }

    public function update(Request $request, Articolo $articolo)
    {
        $articolo->update($this->valida($request));

        return redirect()->route('articoli.show', $articolo)
            ->with('notice', 'Articolo aggiornato');
    }

    public function destroy(Articolo $articolo)
    {
        $articolo->delete();

        return redirect()->route('articoli.index')
            ->with('notice', 'Articolo eliminato');
    }

    private function valida(Request $request): array
    {
        return $request->validate([
            'titolo' => 'required|min:3|max:100',
            'testo'  => 'required',
        ]);
    }
}
{% endhighlight %}

Rispetto alla versione Rails, il controller è più corto: non servono gli
`if` attorno a `save` e `update`, perché se la validazione fallisce
`validate()` rimanda automaticamente l'utente al form, con errori e valori
già compilati. E non serve un metodo per cercare l'articolo, perché ci pensa
il route model binding.

## Mostrare tutti gli errori nella view

Oltre a `@error` per il singolo campo, in ogni view è sempre disponibile la
variabile `$errors`, con l'elenco completo degli errori:

{% highlight html %}
{% raw %}
@if ($errors->any())
  <div class="errori">
    <h2>Ci sono {{ $errors->count() }} errori:</h2>
    <ul>
      @foreach ($errors->all() as $messaggio)
        <li>{{ $messaggio }}</li>
      @endforeach
    </ul>
  </div>
@endif
{% endraw %}
{% endhighlight %}

## Generare tutto in automatico

Laravel non ha un vero e proprio *scaffold* come Rails, che scrive anche le
viste, ma offre un comando che genera in un colpo solo model, migrazione,
factory, seeder, Form Request e un controller con tutti i metodi del CRUD
(vuoti, da riempire):

{% highlight bash %}
php artisan make:model Articolo --all
{% endhighlight %}

## Conclusione

Con queste pagine abbiamo percorso tutta la struttura essenziale di una
applicazione Laravel: dalla richiesta del browser, attraverso il routing e
il controller, fino ai dati salvati nel database con Eloquent e restituiti
all'utente tramite le viste Blade. Nelle prossime pagine vedremo come
completare l'applicazione con messaggi, utenti, test e molto altro.
