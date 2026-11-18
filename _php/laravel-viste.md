---
title: 'Laravel: viste, layout e Blade'
date: '2026-11-18T08:04:00+01:00'
author: Fabio Mattei
layout: page
---

## Cosa sono le viste

Le **viste** sono i file che definiscono cosa vede l'utente nel browser.
Si trovano dentro `resources/views/`, di solito organizzate in una
sottocartella per ogni risorsa, e sono normali file HTML arricchiti da
alcune istruzioni speciali: il linguaggio di template di Laravel si chiama
**Blade** e i file hanno estensione `.blade.php`.

## Sintassi di Blade

Le istruzioni principali sono:

* `{% raw %}{{ $variabile }}{% endraw %}`: stampa il valore nella pagina
  HTML, applicando automaticamente l'escape dei caratteri speciali (come
  `htmlspecialchars`);
* le **direttive**, che iniziano con `@`: `@if`, `@foreach`, `@else`...
  per cicli e condizioni, senza stampare nulla.

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/index.blade.php --}}
<h1>Elenco articoli</h1>

<ul>
  @foreach ($articoli as $articolo)
    <li>{{ $articolo->titolo }}</li>
  @endforeach
</ul>

@if ($articoli->isEmpty())
  <p>Non ci sono ancora articoli.</p>
@endif
{% endraw %}
{% endhighlight %}

Da notare come la variabile `$articoli`, passata dal metodo `index` del
controller (visto nella pagina precedente) con `view('articoli.index', ...)`,
sia disponibile qui. I commenti Blade si scrivono tra
`{% raw %}{{--{% endraw %}` e `{% raw %}--}}{% endraw %}` e non finiscono
nell'HTML inviato al browser.

## Il layout

Per non dover ripetere in ogni pagina l'intestazione HTML, il menu, il
footer, eccetera, si crea un **layout** comune, ad esempio in
`resources/views/layouts/app.blade.php`:

{% highlight html %}
{% raw %}
<!DOCTYPE html>
<html lang="it">
  <head>
    <meta charset="UTF-8">
    <meta name="csrf-token" content="{{ csrf_token() }}">
    <title>Il mio blog</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
  </head>
  <body>
    <nav>Il mio blog</nav>

    @yield('contenuto')

  </body>
</html>
{% endraw %}
{% endhighlight %}

La direttiva `@yield('contenuto')` indica il punto in cui verrà inserito il
contenuto della view specifica. Ogni view dichiara quale layout usa con
`@extends` e riempie la sezione con `@section`:

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/index.blade.php --}}
@extends('layouts.app')

@section('contenuto')
  <h1>Elenco articoli</h1>
  ...
@endsection
{% endraw %}
{% endhighlight %}

## route(): creare collegamenti

Invece di scrivere gli indirizzi a mano, si usa la funzione `route()` con il
nome della rotta (visto nella pagina sul routing):

{% highlight html %}
{% raw %}
<a href="{{ route('articoli.show', $articolo) }}">Vedi articolo</a>
<a href="{{ route('articoli.create') }}">Nuovo articolo</a>

<form method="POST" action="{{ route('articoli.destroy', $articolo) }}">
  @csrf
  @method('DELETE')
  <button type="submit">Elimina</button>
</form>
{% endraw %}
{% endhighlight %}

Un normale link può fare solo richieste `GET`: per cancellare un articolo
serve quindi un piccolo form. I browser sanno inviare form solo con `GET` e
`POST`, per questo la direttiva `@method('DELETE')` aggiunge un campo
nascosto che dice a Laravel di trattare la richiesta come una `DELETE`.
La direttiva `@csrf` aggiunge invece un codice di sicurezza contro gli
attacchi CSRF, obbligatorio in ogni form che modifica dati.

## Le partial: riusare pezzi di HTML

Quando un pezzo di view viene ripetuto in più punti (ad esempio la scheda di
un singolo articolo) conviene estrarlo in un file separato:

{% highlight html %}
{% raw %}
{{-- resources/views/articoli/_articolo.blade.php --}}
<div class="articolo">
  <h2>{{ $articolo->titolo }}</h2>
  <p>{{ $articolo->testo }}</p>
</div>
{% endraw %}
{% endhighlight %}

Si richiama con `@include`, sia una sola volta sia dentro un ciclo:

{% highlight html %}
{% raw %}
@include('articoli._articolo', ['articolo' => $articolo])

{{-- oppure, per mostrare tutti gli articoli di una collezione: --}}
@foreach ($articoli as $articolo)
  @include('articoli._articolo')
@endforeach
{% endraw %}
{% endhighlight %}

L'underscore iniziale nel nome del file non è obbligatorio in Laravel, ma è
una convenzione comoda (presa in prestito da Rails) per distinguere a colpo
d'occhio le partial dalle view complete. Per componenti più ricchi Laravel
offre anche i **componenti Blade**, richiamabili con una sintassi simile ai
tag HTML (`<x-articolo :articolo="$articolo" />`).
