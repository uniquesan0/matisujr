# matisujr
Personal Webebsite For Matisu -- Cybersecurity and IT enthusiast.
```
matisujr.github.io/
├─ index.html
├─ services.html
├─ about.html
├─ contact.html
├─ assets/
│  ├─ css/styles.css
│  └─ js/main.js
└─ README.md
```

---

## 1) `index.html`

```html
<!doctype html>
<html lang="sw">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>MatisuJR | Cybersecurity & IT</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1>MatisuJR Security</h1>
      <nav>
        <a href="/">Nyumbani</a>
        <a href="services.html">Huduma</a>
        <a href="about.html">Kuhusu</a>
        <a href="contact.html">Mawasiliano</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <h2>Cybersecurity & IT Solutions</h2>
      <p>Tunatoa huduma za usalama wa mitandao, IT consulting, penetration testing, network setup, na zaidi.</p>
      <p><a class="btn" href="services.html">Angalia Huduma</a></p>
    </section>

    <section class="cards">
      <article class="card">
        <h3>Penetration Testing</h3>
        <p>Tunakagua mifumo yako kugundua udhaifu kabla ya wahalifu wa mtandaoni.</p>
      </article>
      <article class="card">
        <h3>Network Security</h3>
        <p>Ufungaji na uimarishaji wa mitandao kwa kutumia best security practices.</p>
      </article>
      <article class="card">
        <h3>IT Support</h3>
        <p>Tunatoa usaidizi wa IT kwa biashara ndogo na za kati.</p>
      </article>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">© <span id="year"></span> MatisuJR Security</div>
  </footer>

  <script src="assets/js/main.js"></script>
</body>
</html>
```

---

## 2) `services.html`

```html
<!doctype html>
<html lang="sw">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Huduma - Cybersecurity & IT</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1>MatisuJR Security</h1>
      <nav>
        <a href="/">Nyumbani</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <h2>Huduma Zetu</h2>
    <ul>
      <li>Penetration Testing & Security Assessment</li>
      <li>Malware Removal & System Hardening</li>
      <li>Network Configuration & Firewall Setup</li>
      <li>IT Support & System Maintenance</li>
      <li>Cybersecurity Awareness Training</li>
    </ul>
  </main>

  <footer class="site-footer">
    <div class="container">© <span id="year-s"></span> MatisuJR Security</div>
  </footer>
  <script>document.getElementById('year-s').textContent = new Date().getFullYear()</script>
</body>
</html>
```

---

## 3) `about.html`

```html
<!doctype html>
<html lang="sw">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Kuhusu - Cybersecurity & IT</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1>MatisuJR Security</h1>
      <nav>
        <a href="/">Nyumbani</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <h2>Kuhusu Sisi</h2>
    <p>Sisi ni timu inayobobea kwenye Cybersecurity na IT Solutions. Tunalenga kulinda biashara na watu binafsi dhidi ya vitisho vya mtandaoni na kutoa huduma bora za kiteknolojia.</p>
  </main>

  <footer class="site-footer">
    <div class="container">© <span id="year-a"></span> MatisuJR Security</div>
  </footer>
  <script>document.getElementById('year-a').textContent = new Date().getFullYear()</script>
</body>
</html>
```

---

## 4) `contact.html`

```html
<!doctype html>
<html lang="sw">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Mawasiliano - Cybersecurity & IT</title>
  <link rel="stylesheet" href="assets/css/styles.css">
</head>
<body>
<header class="site-header">
    <div class="container">
      <h1>MatisuJR Security</h1>
      <nav><a href="/">Nyumbani</a></nav>
    </div>
</header>

<main class="container">
  <h2>Mawasiliano</h2>
  <p>Tutafute kupitia:</p>
  <ul>
    <li>Email: info@example.com</li>
    <li>WhatsApp: +255 xxx xxx xxx</li>
    <li>GitHub: @matisujr</li>
  </ul>
</main>

<footer class="site-footer">
  <div class="container">© <span id="year-c"></span> MatisuJR Security</div>
</footer>
<script>document.getElementById('year-c').textContent = new Date().getFullYear()</script>
</body>
</html>
```

Ikiwa unataka design iwe dark mode, neon cyber style, au website iwe kama Kali Linux theme, niambie niboreshe. 😎
