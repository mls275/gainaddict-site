# gainaddict-site

Statische Seiten für GainAddict (Datenschutz, Support, Impressum), ausgeliefert über GitHub Pages.

Bewusst minimal, damit es nichts anzugreifen gibt: nur HTML und CSS, kein JavaScript, keine Formulare, keine Cookies, keine externen Schriften, Bilder oder Skripte, kein Build-Schritt, keine Abhängigkeiten, keine GitHub Actions. Eine Content-Security-Policy im HTML verbietet alles außer den eigenen Stilen.

Änderungen nur über einen Commit auf `main`; der Branch ist geschützt (kein Force-Push, kein Löschen).

Die Seiten gibt es auf Deutsch (Hauptordner) und Englisch (`en/`), umschaltbar oben im Menü. Inhaltliche Änderungen immer in beiden Sprachen.

## Veröffentlichen (einmalig)

1. Platzhalter in `[ECKIGEN KLAMMERN]` sind ersetzt (`grep -n '\[[A-ZÄÖÜ -]*\]' *.html` findet nichts mehr).
2. Settings → General → Danger Zone → Change visibility → Public.
3. Settings → Pages → Source: Deploy from a branch, Branch `main`, Ordner `/ (root)`. „Enforce HTTPS“ an.
4. Settings → Rules → Rulesets → New branch ruleset für `main`: Restrict deletions, Block force pushes.
5. Settings → Code security: Secret scanning und Push protection an.
6. Die Adressen lauten dann `https://mls275.github.io/gainaddict-site/datenschutz.html`, `…/support.html`, `…/impressum.html`, `…/testen.html`.
