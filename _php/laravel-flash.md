---
title: 'Laravel: i messaggi flash'
date: '2026-11-18T08:10:00+01:00'
author: Fabio Mattei
layout: page
---

## Cosa sono i messaggi flash

Nella pagina sul CRUD abbiamo già usato `with` dopo `redirect()`, senza
spiegarlo nel dettaglio:

{% highlight php %}
<?php
return redirect()->route('articoli.show', $articolo)
    ->with('notice', 'Articolo creato con successo');
{% endhighlight %}

Questo è un **messaggio flash**: un piccolo messaggio salvato nella
**sessione** che sopravvive per **una sola richiesta successiva**, pensato
apposta per comunicare all'utente l'esito di un'operazione (salvataggio,
cancellazione, errore...) subito dopo un redirect. Dopo essere stato
mostrato, il messaggio scompare automaticamente, anche se l'utente ricarica
la pagina.

## Scrivere un messaggio flash

`with` è una scorciatoia. Lo stesso risultato si ottiene scrivendo
direttamente nella sessione con il metodo `flash`, usando qualunque nome di
chiave:

{% highlight php %}
<?php
public function store(Request $request)
{
    $articolo = Articolo::create($request->validate([
        'titolo' => 'required',
        'testo'  => 'required',
    ]));

    session()->flash('notice', 'Articolo creato con successo');

    return redirect()->route('articoli.show', $articolo);
}
{% endhighlight %}

Per convenzione, in questo manuale useremo due chiavi: `notice` per i
messaggi positivi e `alert` per gli avvisi e gli errori.

## flash vs now

C'è una differenza importante tra due modi di salvare il messaggio:

* `session()->flash('chiave', ...)` (o `->with(...)`) insieme ad un
  redirect: il messaggio sopravvive fino alla **prossima** richiesta (quella
  generata dal redirect);
* `session()->now('chiave', ...)` insieme ad una view restituita subito: il
  messaggio è disponibile **solo per la richiesta in corso**, senza
  sopravvivere oltre.

{% highlight php %}
<?php
session()->now('alert', 'Questo articolo non è ancora stato pubblicato');

return view('articoli.show', compact('articolo'));
{% endhighlight %}

La regola pratica è semplice: `flash` con un redirect, `now` quando si
restituisce direttamente una view.

In Laravel il secondo caso capita meno spesso che in Rails, perché quando la
validazione fallisce non si ridisegna il form a mano: `validate()` fa già un
redirect indietro, e gli errori arrivano alla view nella variabile
`$errors`, come visto nella pagina precedente.

## Mostrare i messaggi nel layout

Per non dover ripetere il codice in ogni view, i messaggi flash si mostrano
una volta sola nel layout comune, leggendoli con la funzione `session()`:

{% highlight html %}
{% raw %}
{{-- resources/views/layouts/app.blade.php --}}
<body>
  @foreach (['notice', 'alert'] as $tipo)
    @if (session($tipo))
      <div class="flash flash-{{ $tipo }}">
        {{ session($tipo) }}
      </div>
    @endif
  @endforeach

  @yield('contenuto')
</body>
{% endraw %}
{% endhighlight %}

In questo modo, qualunque controller imposti un messaggio flash con una di
queste chiavi, questo verrà mostrato automaticamente in cima ad ogni pagina,
senza bisogno di scrivere altro codice nelle singole view.
