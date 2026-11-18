---
title: 'Laravel: autenticazione degli utenti'
date: '2026-11-18T08:12:00+01:00'
author: Fabio Mattei
layout: page
---

## Il model User

A differenza di Rails, una applicazione Laravel appena creata contiene
**già** tutto il necessario per gestire gli utenti: il model
`App\Models\User` e la migrazione della tabella `users`, con le colonne
`name`, `email` e `password`.

{% highlight php %}
<?php
// app/Models/User.php (estratto)
class User extends Authenticatable
{
    protected $fillable = ['name', 'email', 'password'];

    protected $hidden = ['password', 'remember_token'];

    protected function casts(): array
    {
        return [
            'password' => 'hashed',
        ];
    }
}
{% endhighlight %}

Il *cast* `'password' => 'hashed'` fa sì che la password venga
automaticamente **cifrata** (con bcrypt) prima di essere salvata: mai
salvare le password in chiaro nel database! È l'equivalente di
`has_secure_password` in Rails.

Per verificare a mano se una password in chiaro corrisponde a quella
salvata si usa la classe `Hash`:

{% highlight php %}
<?php
use Illuminate\Support\Facades\Hash;

$utente = User::create([
    'name'     => 'Mario',
    'email'    => 'mario@example.com',
    'password' => 'segreto123',
]);

Hash::check('sbagliata', $utente->password);    // false
Hash::check('segreto123', $utente->password);   // true
{% endhighlight %}

## Registrazione

{% highlight php %}
<?php
// app/Http/Controllers/RegistrazioneController.php
namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class RegistrazioneController extends Controller
{
    public function create()
    {
        return view('registrazione.create');
    }

    public function store(Request $request)
    {
        $dati = $request->validate([
            'name'     => 'required',
            'email'    => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
        ]);

        $utente = User::create($dati);
        Auth::login($utente);

        return redirect('/')->with('notice', 'Registrazione completata');
    }
}
{% endhighlight %}

La regola `confirmed` richiede che nel form ci sia anche un campo
`password_confirmation` con lo stesso valore di `password`.

## Login e logout con le sessioni

Il **login** consiste nel ritrovare l'utente e, se le credenziali sono
corrette, ricordarlo nella **sessione**: un piccolo spazio di dati che
Laravel mantiene per ogni visitatore tra una richiesta e l'altra
(tipicamente tramite un cookie cifrato). Il metodo `Auth::attempt` fa tutto
in un colpo solo: cerca l'utente per email, controlla la password e, se è
corretta, lo salva nella sessione.

{% highlight php %}
<?php
// app/Http/Controllers/SessioneController.php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class SessioneController extends Controller
{
    public function create()
    {
        return view('sessione.create');
    }

    public function store(Request $request)
    {
        $credenziali = $request->validate([
            'email'    => 'required|email',
            'password' => 'required',
        ]);

        if (Auth::attempt($credenziali)) {
            $request->session()->regenerate();

            return redirect()->intended('/')->with('notice', 'Accesso effettuato');
        }

        return back()
            ->withErrors(['email' => 'Email o password non corretti'])
            ->onlyInput('email');
    }

    public function destroy(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect('/')->with('notice', 'Sei uscito');
    }
}
{% endhighlight %}

Le chiamate a `regenerate` e `invalidate` cambiano l'identificativo della
sessione al momento del login e del logout: è una protezione contro un tipo
di attacco chiamato *session fixation*.

Le rotte corrispondenti, con i nomi che useremo nelle viste:

{% highlight php %}
<?php
// routes/web.php
Route::get('/registrazione', [RegistrazioneController::class, 'create'])->name('registrazione');
Route::post('/registrazione', [RegistrazioneController::class, 'store']);

Route::get('/login', [SessioneController::class, 'create'])->name('login');
Route::post('/login', [SessioneController::class, 'store']);
Route::post('/logout', [SessioneController::class, 'destroy'])->name('logout');
{% endhighlight %}

## L'utente corrente, disponibile ovunque

Laravel mette a disposizione l'utente che ha fatto l'accesso in qualunque
punto dell'applicazione, senza bisogno di scrivere metodi di comodo:

{% highlight php %}
<?php
Auth::user();      // l'utente corrente, oppure null
auth()->user();    // la stessa cosa, con la funzione helper
Auth::check();     // true se l'utente ha fatto l'accesso
{% endhighlight %}

Nelle viste ci sono anche due direttive dedicate, `@auth` e `@guest`:

{% highlight html %}
{% raw %}
@auth
  Ciao, {{ auth()->user()->name }}!
  <form method="POST" action="{{ route('logout') }}">
    @csrf
    <button type="submit">Esci</button>
  </form>
@endauth

@guest
  <a href="{{ route('login') }}">Accedi</a>
@endguest
{% endraw %}
{% endhighlight %}

## Proteggere le pagine riservate

Per bloccare le pagine che richiedono l'accesso si usa il middleware
`auth`, direttamente sulle rotte. Se l'utente non ha fatto l'accesso, viene
mandato automaticamente alla rotta chiamata `login`:

{% highlight php %}
<?php
// routes/web.php
Route::resource('articoli', ArticoloController::class)
    ->parameters(['articoli' => 'articolo'])
    ->only(['index', 'show']);

Route::resource('articoli', ArticoloController::class)
    ->parameters(['articoli' => 'articolo'])
    ->except(['index', 'show'])
    ->middleware('auth');
{% endhighlight %}

In questo modo chiunque può leggere gli articoli, ma solo chi ha fatto
l'accesso può crearli, modificarli o cancellarli.

Per applicazioni più complesse (recupero password, conferma email, accesso
tramite Google...) Laravel offre degli **starter kit** ufficiali, che
generano tutto il codice necessario con un solo comando, già pronto da
personalizzare. Capire prima questo meccanismo "fatto a mano" aiuta molto a
capire cosa fanno davvero quegli starter kit sotto al cofano.
