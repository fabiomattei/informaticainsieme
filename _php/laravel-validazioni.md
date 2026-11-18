---
title: 'Laravel: le validazioni'
date: '2026-11-18T08:08:00+01:00'
author: Fabio Mattei
layout: page
---

## Perché servono le validazioni

Un database, da solo, non garantisce che i dati inseriti abbiano senso: non
impedisce, ad esempio, di salvare un articolo senza titolo. Le
**validazioni** sono regole che vengono controllate prima di salvare i
dati, impedendo che vengano scritti dati non validi.

## Una differenza importante rispetto a Rails

In Rails le validazioni si scrivono nel **model**. In Laravel, invece, si
scrivono nel punto in cui i dati **entrano** nell'applicazione: la
richiesta HTTP, cioè nel **controller** (o in una classe dedicata, come
vedremo tra poco). Il model Eloquent, di suo, non fa nessuna validazione.

## Un primo esempio

{% highlight php %}
<?php
// app/Http/Controllers/ArticoloController.php
public function store(Request $request)
{
    $dati = $request->validate([
        'titolo' => 'required',
    ]);

    Articolo::create($dati);

    return redirect()->route('articoli.index');
}
{% endhighlight %}

Il metodo `validate` fa due cose:

* se i dati **sono validi**, restituisce un array che contiene solo i campi
  validati, pronto per essere salvato;
* se **non sono validi**, interrompe il metodo e rimanda automaticamente
  l'utente alla pagina precedente (il form), insieme ai messaggi di errore e
  ai valori già inseriti, così che non debba riscriverli da capo.

Non serve quindi nessun `if`: il codice dopo `validate` viene eseguito solo
se tutto è corretto.

## Le regole più comuni

{% highlight php %}
<?php
$request->validate([
    'titolo' => 'required|min:3|max:100',
    'testo'  => 'required',
    'slug'   => 'unique:articoli,slug',
    'voto'   => 'numeric|between:0,10',
    'email'  => 'email',
]);
{% endhighlight %}

* **required**: il campo non può essere vuoto;
* **min / max**: controlla la lunghezza minima/massima di una stringa;
* **unique:tabella,colonna**: il valore non deve già esistere in un altro
  record della tabella indicata (utile ad esempio per email o username);
* **numeric**, **between**: il valore deve essere un numero, con eventuali
  limiti;
* **email**: il valore deve essere un indirizzo email valido.

Le regole si possono scrivere separate dal carattere `|`, oppure come array,
forma utile quando diventano tante:

{% highlight php %}
<?php
'titolo' => ['required', 'min:3', 'max:100'],
{% endhighlight %}

## Messaggi di errore in italiano

I messaggi di errore predefiniti di Laravel sono in inglese. Si possono
personalizzare passando un secondo array a `validate`:

{% highlight php %}
<?php
$request->validate(
    ['titolo' => 'required'],
    ['titolo.required' => 'Il titolo è obbligatorio']
);
{% endhighlight %}

Per tradurre tutti i messaggi una volta per tutte si impostano
`APP_LOCALE=it` nel file `.env` e i file di traduzione nella cartella
`lang/` (esistono pacchetti già pronti con la traduzione italiana).

## Validazioni personalizzate

Quando le regole predefinite non bastano, si può scrivere una regola
personalizzata, ad esempio sotto forma di funzione:

{% highlight php %}
<?php
$request->validate([
    'titolo' => [
        'required',
        function (string $campo, mixed $valore, Closure $fallisci) {
            if (str_contains(strtolower($valore), 'spam')) {
                $fallisci("Il titolo non può contenere la parola 'spam'");
            }
        },
    ],
]);
{% endhighlight %}

Per regole da riusare in più punti si può creare una classe dedicata con
`php artisan make:rule`.

## Le Form Request

Quando le regole diventano tante, o servono sia in `store` che in `update`,
conviene spostarle in una classe apposita, chiamata **Form Request**:

{% highlight bash %}
php artisan make:request ArticoloRequest
{% endhighlight %}

{% highlight php %}
<?php
// app/Http/Requests/ArticoloRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class ArticoloRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'titolo' => 'required|min:3|max:100',
            'testo'  => 'required',
        ];
    }
}
{% endhighlight %}

Basta poi usarla al posto di `Request` come argomento del metodo: Laravel
eseguirà la validazione **prima ancora** di entrare nel metodo.

{% highlight php %}
<?php
public function store(ArticoloRequest $request)
{
    Articolo::create($request->validated());

    return redirect()->route('articoli.index');
}
{% endhighlight %}

## Perché non basta la validazione lato browser

Anche se in un form HTML si può richiedere che un campo sia obbligatorio
(con l'attributo `required`), la validazione lato server rimane comunque
indispensabile: un utente potrebbe disattivare JavaScript, usare strumenti
che inviano richieste direttamente al server, o semplicemente il browser
potrebbe avere un bug. Le validazioni di Laravel sono l'ultima e più
affidabile linea di difesa contro dati non validi.
