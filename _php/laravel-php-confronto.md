---
title: 'Laravel: la stessa applicazione, scritta in PHP puro'
date: '2026-11-18T08:19:00+01:00'
author: Fabio Mattei
layout: page
---

## Perché questo confronto

Nelle pagine precedenti abbiamo costruito, pezzo dopo pezzo, un piccolo blog
con Laravel: articoli, commenti, autenticazione, validazioni. Per capire
davvero **quanto lavoro fa Laravel al posto nostro**, proviamo a confrontarlo
con la stessa identica applicazione (elenco articoli, dettaglio, creazione,
login) scritta in **PHP puro**, senza framework, usando solo PDO per il
database.

Il confronto qui è ancora più diretto che con Rails: il linguaggio è lo
stesso, cambia solo la presenza del framework. Il codice completo della
versione in PHP puro si trova nella pagina
[Rails e PHP puro a confronto]({{ site.baseurl }}{% link _ruby/rails-php-confronto.md %}.html);
qui ne riprendiamo i pezzi principali, mettendoli accanto al codice Laravel
visto nelle pagine precedenti.

## La struttura dei file

{% highlight text %}
mio_blog_php/
├── includes/
│   └── db.php
├── articoli.php     (elenco + creazione)
├── articolo.php     (dettaglio + commenti)
├── login.php
├── logout.php
└── register.php
{% endhighlight %}

In PHP puro non esiste un router centrale: **ogni pagina visibile dal
browser corrisponde ad un file PHP**, ed è il nome del file stesso a fare da
"rotta". In Laravel, invece, tutte le richieste passano da
`public/index.php` e vengono smistate dalle rotte scritte in
`routes/web.php`.

## Il database

{% highlight sql %}
CREATE TABLE articoli (
  id INT AUTO_INCREMENT PRIMARY KEY,
  titolo VARCHAR(255) NOT NULL,
  testo TEXT NOT NULL,
  created_at DATETIME NOT NULL
);

CREATE TABLE commenti (
  id INT AUTO_INCREMENT PRIMARY KEY,
  articolo_id INT NOT NULL,
  testo TEXT NOT NULL,
  FOREIGN KEY (articolo_id) REFERENCES articoli(id) ON DELETE CASCADE
);
{% endhighlight %}

In Laravel queste tabelle sono il risultato delle migrazioni: scritte in PHP,
versionate insieme al codice e applicabili su qualunque database (SQLite,
MySQL, PostgreSQL...) con `php artisan migrate`. In PHP puro lo script SQL
va scritto e mantenuto a mano, e va eseguito a mano su ogni computer.

## Elenco e creazione degli articoli

In PHP puro, un unico file si occupa di tutto: leggere i dati inviati,
validarli, scrivere la query, salvare il messaggio per l'utente e
reindirizzare.

{% highlight php %}
<?php
// articoli.php (estratto)
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $titolo = trim($_POST["titolo"] ?? "");
    $testo  = trim($_POST["testo"] ?? "");

    if ($titolo === "") {
        $errori[] = "Il titolo non può essere vuoto";
    }
    if ($testo === "") {
        $errori[] = "Il testo non può essere vuoto";
    }

    if (empty($errori)) {
        $pdo = ottieni_connessione();
        $stmt = $pdo->prepare(
            "INSERT INTO articoli (titolo, testo, created_at) VALUES (?, ?, NOW())"
        );
        $stmt->execute([$titolo, $testo]);

        $_SESSION["messaggio"] = "Articolo creato con successo";
        header("Location: articoli.php");
        exit;
    }
}

$pdo = ottieni_connessione();
$articoli = $pdo->query("SELECT * FROM articoli ORDER BY created_at DESC")->fetchAll();
{% endhighlight %}

La stessa logica, in Laravel, occupa due brevi metodi del controller:

{% highlight php %}
<?php
public function index()
{
    $articoli = Articolo::latest()->get();

    return view('articoli.index', compact('articoli'));
}

public function store(Request $request)
{
    $articolo = Articolo::create($request->validate([
        'titolo' => 'required',
        'testo'  => 'required',
    ]));

    return redirect()->route('articoli.show', $articolo)
        ->with('notice', 'Articolo creato con successo');
}
{% endhighlight %}

E nella view, dove in PHP puro ogni valore va protetto a mano:

{% highlight php %}
<?php foreach ($articoli as $articolo): ?>
  <li><?= htmlspecialchars($articolo["titolo"]) ?></li>
<?php endforeach; ?>
{% endhighlight %}

in Blade l'escape è automatico:

{% highlight html %}
{% raw %}
@foreach ($articoli as $articolo)
  <li>{{ $articolo->titolo }}</li>
@endforeach
{% endraw %}
{% endhighlight %}

## Il dettaglio di un articolo

In PHP puro bisogna leggere l'id dall'indirizzo, cercare l'articolo e
gestire a mano il caso in cui non esista:

{% highlight php %}
<?php
// articolo.php (estratto)
$id = (int) ($_GET["id"] ?? 0);

$stmt = $pdo->prepare("SELECT * FROM articoli WHERE id = ?");
$stmt->execute([$id]);
$articolo = $stmt->fetch();

if (!$articolo) {
    http_response_code(404);
    echo "Articolo non trovato";
    exit;
}

$stmt = $pdo->prepare("SELECT * FROM commenti WHERE articolo_id = ?");
$stmt->execute([$id]);
$commenti = $stmt->fetchAll();
{% endhighlight %}

In Laravel il route model binding cerca l'articolo (e risponde con un 404
se non esiste), e la relazione `commenti` evita la seconda query scritta a
mano:

{% highlight php %}
<?php
public function show(Articolo $articolo)
{
    return view('articoli.show', compact('articolo'));
}

// nella view: @foreach ($articolo->commenti as $commento) ...
{% endhighlight %}

## Il login

In PHP puro la password va verificata a mano con `password_verify`, e
l'utente salvato a mano nella sessione:

{% highlight php %}
<?php
// login.php (estratto)
$stmt = $pdo->prepare("SELECT * FROM utenti WHERE email = ?");
$stmt->execute([$email]);
$utente = $stmt->fetch();

if ($utente && password_verify($password, $utente["password_hash"])) {
    $_SESSION["utente_id"] = $utente["id"];
    header("Location: articoli.php");
    exit;
}
{% endhighlight %}

In Laravel tutto questo è racchiuso in una sola chiamata:

{% highlight php %}
<?php
if (Auth::attempt($credenziali)) {
    $request->session()->regenerate();

    return redirect()->intended('/');
}
{% endhighlight %}

Da notare anche che il codice in PHP puro, così com'è, non rigenera
l'identificativo di sessione dopo il login e non protegge i form dagli
attacchi CSRF: due accorgimenti di sicurezza che in Laravel sono già
presenti (`regenerate()` e `@csrf`), e che in PHP puro andrebbero aggiunti
a mano.

## Cosa cambia davvero

| Compito | Laravel | PHP puro |
|---|---|---|
| Routing | `Route::resource('articoli', ...)` in una riga | un file `.php` per ogni pagina |
| Accesso al database | Eloquent (`Articolo::all()`, `->where()`...) | SQL scritto a mano con PDO |
| Struttura del database | migrazioni versionate | script SQL eseguiti a mano |
| Validazioni | `$request->validate([...])` | `if` scritti a mano, ripetuti in ogni form |
| Escape HTML automatico | sì, in ogni `{% raw %}{{ }}{% endraw %}` | manuale, con `htmlspecialchars` |
| Messaggi flash | `->with('notice', ...)`, gestiti da Laravel | `$_SESSION`, da svuotare a mano |
| Password sicure | cast `hashed` e `Auth::attempt` | `password_hash` / `password_verify` |
| Protezione CSRF | `@csrf`, controllata automaticamente | da implementare a mano |
| Struttura MVC | imposta dal framework | da inventare e mantenere da soli |

Il codice PHP puro funziona, ed è utilissimo scriverlo almeno una volta per
capire cosa succede davvero ad ogni richiesta. Ma si vede chiaramente come,
crescendo l'applicazione (più tabelle, più pagine, più regole di
validazione), il codice ripetuto tenda ad aumentare rapidamente, e con esso
il rischio di dimenticare qualche controllo di sicurezza: è esattamente
questo il problema che framework come Laravel sono nati per risolvere,
offrendo strutture e convenzioni condivise al posto di soluzioni scritte
ogni volta da zero.
