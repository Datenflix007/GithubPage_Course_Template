# Course Website Template

Einseitiges Dark-Mode-Template für Kurs-Webseiten mit Sidebar-Navigation und Code-Viewer.
Kein Build-Tool, kein Framework — eine einzige `index.html`.

---

## Schnellstart

```
template/
├── index.html       ← alles steckt hier drin
└── README.md
```

Ordner in dein Projekt kopieren, `index.html` im Browser öffnen (oder per lokalem Server), loslegen.

> **Tipp:** Externe Code-Dateien (`data-file="..."`) funktionieren nur mit einem lokalen Webserver,
> nicht per `file://`. Unter Windows reicht `python -m http.server 8080` im Projektordner.

---

## Anpassen

### Kursname & Farben

In `index.html`, Abschnitt `:root` und Sidebar-Brand:

```html
<!-- Sidebar-Kopf -->
<div class="brand-logo">KS</div>   <!-- Kürzel, 2–3 Zeichen -->
<div class="brand-name">Kursname</div>
<div class="brand-sub">Untertitel · Jahr</div>
```

```css
:root {
  --accent:  #63e6b5;   /* Hauptfarbe – z.B. #f97316 für Orange */
  --accent2: #58b5ff;   /* Sekundärfarbe */
}
```

---

## Neues Kapitel hinzufügen

**Zwei Stellen bearbeiten:**

**1. Nav-Link im Sidebar** (in `<nav id="sidebar">`):

```html
<div class="nav-section">
  <div class="nav-group-label">Meine Gruppe</div>
  <a class="nav-link" data-chapter="mein-kapitel">Kapitelname</a>
  <a class="nav-link nav-sub" data-chapter="mein-kapitel-sub">Unterseite</a>
</div>
```

- `nav-sub` → um 12 px eingerückt, kleinere Schrift
- `data-chapter` muss eindeutig sein und exakt mit der Section-ID übereinstimmen

**2. Section in `<main id="main">`:**

```html
<section id="ch-mein-kapitel" class="chapter">
  <h1>Kapitelname</h1>
  <p class="chapter-meta">Gruppe › Untergruppe · Kurzbeschreibung</p>

  <div class="chapter-body">
    <p>Fließtext hier.</p>
  </div>

  <p class="code-viewer-label">Code</p>
  <div class="code-viewer">
    <div class="code-source" data-lang="Pseudocode">// Pseudocode hier</div>
    <div class="code-source" data-lang="Java">// Java hier</div>
  </div>
</section>
```

> Regel: `id="ch-"` + `data-chapter`-Wert. Erste Section braucht `class="chapter active"`.

---

## Bausteine im Chapter

### Fließtext-Abschnitt

```html
<div>
  <h2>Überschrift</h2>
  <p>Text mit <strong>fett</strong>, <em>kursiv</em> und <code>inline-code</code>.</p>
</div>
```

### Aufzählung

```html
<ul>
  <li>Erster Punkt</li>
  <li>Zweiter Punkt mit <strong>Betonung</strong></li>
</ul>
```

### Tabelle

```html
<table class="data-table">
  <thead>
    <tr><th>Spalte A</th><th>Spalte B</th><th>Wert</th></tr>
  </thead>
  <tbody>
    <tr><td>Zeile 1</td><td>Beschreibung</td><td class="mono">O(n)</td></tr>
  </tbody>
</table>
```

`class="mono"` auf `<td>` → Monospace-Schrift in Akzentfarbe (gut für Code-Werte).

### Info-Box

```html
<div class="info-box">
  <p>Wichtiger Hinweis oder Merksatz.</p>
</div>
```

### Bild

```html
<div class="img-wrap">
  <img src="bild.png" alt="Beschreibung" class="chapter-img" />
  <p class="img-caption">Bildunterschrift</p>
</div>
```

### h3 (Label-Stil)

```html
<h3>Abschnitts-Label</h3>
```

Wird in Großbuchstaben und Akzentfarbe dargestellt — gut als visuelle Trennung vor Tabellen oder Listen.

---

## Code-Viewer

### Inline-Code

```html
<div class="code-viewer">
  <div class="code-source" data-lang="Pseudocode">// Code direkt hier reinschreiben</div>
  <div class="code-source" data-lang="Java">public class Beispiel { }</div>
  <div class="code-source" data-lang="Python">def beispiel(): pass</div>
</div>
```

- Jedes `.code-source`-Div = eine Option im Dropdown
- `data-lang` = Anzeigename im Dropdown (frei wählbar)
- Bei nur einer Sprache erscheint kein Dropdown, nur der Name

### Externe Datei laden

```html
<div class="code-source" data-lang="Java" data-file="src/MeineKlasse.java"></div>
```

Der Pfad ist relativ zur `index.html`. Nur mit lokalem Webserver nutzbar.

### Neue Sprache für Syntax-Highlighting

1. Highlight.js-Sprach-Script einbinden (im `<head>`):
   ```html
   <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/languages/cpp.min.js"></script>
   ```
2. Mapping im Script ergänzen:
   ```js
   const LANG_TO_HLJS = {
     // ...
     cpp: 'cpp',
     rust: 'rust',
   };
   ```

Verfügbare Sprachkürzel: [highlight.js/languages](https://github.com/highlightjs/highlight.js/tree/main/src/languages)

---

## Sidebar-Struktur

```html
<nav id="sidebar">

  <div class="sidebar-brand"> ... </div>

  <!-- Gruppe 1 -->
  <div class="nav-section">
    <div class="nav-group-label">Gruppenname</div>
    <a class="nav-link" data-chapter="seite-a">Seite A</a>
    <a class="nav-link nav-sub" data-chapter="seite-a-sub">Unterseite</a>
  </div>

  <!-- Gruppe 2 -->
  <div class="nav-section">
    <div class="nav-group-label">Andere Gruppe</div>
    <a class="nav-link" data-chapter="seite-b">Seite B</a>
  </div>

</nav>
```

| Klasse               | Bedeutung                            |
| -------------------- | ------------------------------------ |
| `nav-link`         | Normaler Eintrag                     |
| `nav-link nav-sub` | Eingerückter Untereintrag           |
| `nav-group-label`  | Gruppenüberschrift (nicht klickbar) |

---

## Abhängigkeiten

Alles über CDN, kein lokales Installieren nötig:

| Paket                                                                 | Version | Zweck               |
| --------------------------------------------------------------------- | ------- | ------------------- |
| [Highlight.js](https://highlightjs.org/)                                 | 11.9.0  | Syntax-Highlighting |
| [Syne](https://fonts.google.com/specimen/Syne)                           | –      | Überschriften-Font |
| [JetBrains Mono](https://www.jetbrains.com/legalnotices/jetbrains-mono/) | –      | Code-Font           |
