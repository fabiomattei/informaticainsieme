---
title: 'Laravel: i test automatici'
date: '2026-11-18T08:13:00+01:00'
author: Fabio Mattei
layout: page
---

## Perché scrivere test

Un test automatico è un programma che verifica che un altro programma
funzioni come previsto. Scrivendo dei test si può modificare il codice in
futuro (aggiungere una funzionalità, sistemare un bug) con la tranquillità
di accorgersi subito se qualcosa che funzionava prima ha smesso di
funzionare.

Laravel include di serie **PHPUnit** (e, in alternativa, **Pest**, che
offre una sintassi più compatta) e organizza i test nella cartella
`tests/`, divisa in due sottocartelle:

* **tests/Unit/**: test di singole classi o funzioni, isolate dal resto;
* **tests/Feature/**: test che simulano vere richieste HTTP e coinvolgono
  tutta l'applicazione (rotte, controller, database...).

Per creare un nuovo file di test:

{% highlight bash %}
php artisan make:test ArticoloTest
{% endhighlight %}

## Le factory: dati di prova

Per non dover creare a mano i dati necessari in ogni test, Laravel usa le
**factory**, già incontrate nella pagina sui seeder: classi che sanno
generare record con dati inventati. Prendono il posto delle *fixture* di
Rails.

{% highlight php %}
<?php
// database/factories/ArticoloFactory.php
public function definition(): array
{
    return [
        'titolo' => fake()->sentence(),
        'testo'  => fake()->paragraph(),
    ];
}
{% endhighlight %}

Nei test si possono creare uno o più articoli, eventualmente imponendo
alcuni valori:

{% highlight php %}
<?php
$articolo = Articolo::factory()->create(['titolo' => 'Primo articolo']);
$altri = Articolo::factory()->count(3)->create();
{% endhighlight %}

## Test delle richieste (feature test)

Dato che in Laravel le validazioni si trovano nel controller e non nel
model, la maggior parte dei test si scrive simulando richieste HTTP e
verificando la risposta del server:

{% highlight php %}
<?php
// tests/Feature/ArticoloTest.php
namespace Tests\Feature;

use App\Models\Articolo;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ArticoloTest extends TestCase
{
    use RefreshDatabase;

    public function test_la_pagina_index_risponde_con_successo(): void
    {
        $this->get(route('articoli.index'))->assertOk();
    }

    public function test_mostra_il_titolo_di_un_articolo(): void
    {
        $articolo = Articolo::factory()->create(['titolo' => 'Primo articolo']);

        $this->get(route('articoli.show', $articolo))
            ->assertOk()
            ->assertSee('Primo articolo');
    }

    public function test_creare_un_articolo_valido_reindirizza_alla_pagina_show(): void
    {
        $utente = User::factory()->create();

        $risposta = $this->actingAs($utente)->post(route('articoli.store'), [
            'titolo' => 'Nuovo',
            'testo'  => 'Testo',
        ]);

        $this->assertDatabaseCount('articoli', 1);
        $risposta->assertRedirect(route('articoli.show', Articolo::first()));
    }

    public function test_un_articolo_senza_titolo_non_viene_salvato(): void
    {
        $utente = User::factory()->create();

        $this->actingAs($utente)
            ->post(route('articoli.store'), ['titolo' => '', 'testo' => 'Testo'])
            ->assertSessionHasErrors('titolo');

        $this->assertDatabaseCount('articoli', 0);
    }
}
{% endhighlight %}

Alcune cose da notare:

* il trait `RefreshDatabase` riporta il database allo stato iniziale prima
  di ogni test, così ogni test parte da zero e non dipende dagli altri;
* `actingAs($utente)` simula un utente che ha fatto l'accesso (necessario
  per le rotte protette dal middleware `auth`, viste nella pagina
  precedente);
* `assertSessionHasErrors` verifica che la validazione sia fallita proprio
  sul campo indicato.

## Eseguire i test

{% highlight bash %}
php artisan test                                  # esegue tutti i test
php artisan test tests/Feature/ArticoloTest.php   # solo un file
php artisan test --filter=senza_titolo            # solo i test con quel nome
{% endhighlight %}

Nel file `phpunit.xml` Laravel imposta di default un database separato per
i test (un database SQLite in memoria), così eseguire i test non tocca mai i
dati di sviluppo o di produzione.
