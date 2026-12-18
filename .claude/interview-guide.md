# Frontend-Bewerbungsaufgabe: Leitfaden für Interviewer

Repo: https://github.com/ChurnM4c/gfea

## Ablauf

1. Gleich zu Beginn öffnet der Kandidat den Link zur Umgebung (siehe unten). Der Start dauert etwa eine Minute. Diese Zeit nutzt ihr für die Vorstellungsrunde.
2. Der Kandidat schaut sich die fertige App (`main`) an.
3. Danach arbeitet er die Aufgaben nacheinander ab. Jede Aufgabe liegt auf einem eigenen Branch.
4. Nach jeder Aufgabe stellt ihr die Fragen dazu.

Auf `main` liegen alle Musterlösungen. Der Kandidat sollte nur dort hineinschauen, wenn ihr dabei seid.

## Umgebung

### 1. StackBlitz (Standard)

Kein Account nötig. Installation und Start laufen automatisch.

| Was | Link |
| --- | --- |
| Fertige App (`main`) | https://stackblitz.com/github/ChurnM4c/gfea/tree/main |
| Aufgabe 1: Produkt-Grid | https://stackblitz.com/github/ChurnM4c/gfea/tree/exercise/css/product-list |
| Aufgabe 2: Preisformatierung | https://stackblitz.com/github/ChurnM4c/gfea/tree/exercise/fullstack/price |
| Aufgabe 3: Sterne-Bewertung | https://stackblitz.com/github/ChurnM4c/gfea/tree/exercise/fullstack/rating |

Jeder Link öffnet ein eigenes StackBlitz-Projekt und installiert neu.

### 2. GitHub Codespaces (Notfall)

Falls StackBlitz nicht lädt oder hängt.

- Link: https://codespaces.new/ChurnM4c/gfea
- Der Kandidat braucht einen GitHub-Account. Für ihn ist es gratis, es läuft über sein Gratiskontingent.
- Der Start dauert etwa eine Minute. Backend und Frontend starten automatisch. **Nicht** zusätzlich `npm start` eintippen.
- App öffnen: unten im Reiter **Ports** bei **Frontend (3000)** auf den Globus klicken. Die App öffnet sich in einem neuen Browser-Tab, den man neben den Editor legen kann. Port 4000 (Backend) muss man nicht öffnen.
- Optional im selben Fenster: Rechtsklick auf Frontend (3000) → Portsichtbarkeit → Öffentlich, dann „Preview in Editor“. Das geht nur, wenn der GitHub-Account des Kandidaten das erlaubt. Bei Firmen-Accounts ist es oft gesperrt.
- Zur Aufgabe wechseln: unten links auf den Branch-Namen klicken, oder im Terminal:
  - `git checkout exercise/css/product-list`
  - `git checkout exercise/fullstack/price`
  - `git checkout exercise/fullstack/rating`
- Die Server laufen weiter, nur die Vorschau neu laden.
- Nach dem Gespräch den Codespace auf https://github.com/codespaces löschen.

### Adressen in der App

| Was | Pfad |
| --- | --- |
| App | `/` |
| GraphiQL (Schema ansehen, Queries testen) | `/graphql` |

Lokal ist das `http://localhost:3000` bzw. `http://localhost:3000/graphql`. In StackBlitz und Codespaces hängt man den Pfad an die Vorschau-Adresse an.

## Checkliste vor dem Gespräch

- [ ] StackBlitz-Link für `main` öffnen: Produkte erscheinen, sortiert nach Bewertung, mit Sternen.
- [ ] `/graphql` in StackBlitz öffnen: GraphiQL lädt, eine Query lässt sich ausführen.
- [ ] Codespace über den Notfall-Link öffnen: App startet, Branch-Wechsel funktioniert.
- [ ] Codespaces-Prebuild für `main` ist grün (Repo → Actions).

---

## Aufgabe 1: Responsives Produkt-Grid

Branch: `exercise/css/product-list`

### Was ist zu tun?

- Die Produktkacheln stehen untereinander. Sie sollen als responsives Raster erscheinen: 1 Spalte auf dem Handy, ab 700px 2 Spalten, ab 992px 3 Spalten.
- Die Media-Queries sind in `frontend/components/productList/productList.module.css` schon vorbereitet, die Blöcke sind leer.
- Die Trennlinien zwischen den Kacheln sind bereits umgesetzt.
- **Nebenaufgabe:** Beim Hover über eine Kachel wird das Bild leicht vergrössert. Im Moment springt es abrupt auf die neue Grösse. Der Kandidat soll es weich vergrössern lassen.

### Was möchten wir vom Kandidaten sehen?

- CSS Grid mit `display: grid`, `grid-template-columns` in den vorbereiteten Blöcken und `gap` für die Abstände.
- Er versteht, dass die Regeln aufeinander aufbauen (Mobile-first, `min-width`).
- Er prüft das Ergebnis bei verschiedenen Breiten in den DevTools.
- Nebenaufgabe: Er setzt die `transition` auf den Grundzustand (`.img`), nicht nur auf `:hover`.

### Musterlösung

```css
.productList .listWrapper {
  display: grid;
  gap: 8px 1px;
  grid-template-columns: 1fr;
}

@media (min-width: 700px) {
  .productList .listWrapper {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 992px) {
  .productList .listWrapper {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

Nebenaufgabe, in `productTile.module.css` (die erste Regel im Block ist neu):

```css
@media (hover: hover) and (pointer: fine) and (prefers-reduced-motion: no-preference) {
    .img {
        transition: transform 0.2s ease;
    }

    .productTileWrapper:hover .img {
        transform: scale(1.03);
    }
}
```

### Was könnte man fragen?

1. **Wie bist du an das Layout herangegangen? Was ist der Unterschied zwischen Grid und Flexbox?**
   Grid ist zweidimensional (Zeilen und Spalten), Flexbox eindimensional (eine Reihe). Für ein Raster mit gleich breiten Spalten ist Grid die passende Wahl.

2. **Die Trennlinie ist ein absolut positioniertes Pseudo-Element. Woran orientiert es sich?**
   Am nächsten Vorfahren mit `position` ungleich `static`, hier `.productTileWrapper` mit `position: relative`. Ohne das würden alle Linien an derselben Stelle am Seitenrand sitzen.

3. **Was würdest du am bestehenden CSS verbessern?**
   Offene Frage, z. B. unnötige Verschachtelung wie `.productList .listWrapper` bei CSS Modules, feste Pixelwerte, wiederkehrende Werte in CSS-Variablen.

---

## Aufgabe 2: Preisformatierung

Branch: `exercise/fullstack/price`

### Was ist zu tun?

- Die Preise erscheinen roh aus der API, z. B. `999` oder `1.5`.
- Sie sollen im Schweizer Shop-Format erscheinen: ganze Beträge mit Strich (`999.–`), Beträge mit Rappen auf zwei Stellen (`1.50`).
- Das gilt für den Preis und für den Streichpreis („was 1099.–“).
- Gearbeitet wird in `frontend/components/productTile/ProductTile.tsx`.

### Was möchten wir vom Kandidaten sehen?

- Eine eigene Funktion statt Logik im JSX, verwendet für beide Preise.
- Eine saubere Unterscheidung zwischen ganzen Beträgen und Beträgen mit Rappen.
- Zwei Nachkommastellen über `toFixed(2)` oder `Intl.NumberFormat`, nicht durch Anhängen einer `0`.
- Bonus: Er lagert die Funktion aus der Komponente aus, idealerweise in eine eigene Datei.

### Musterlösung

`frontend/utils/formatPrice.ts`:

```ts
export const formatPrice = (price: number) => {
    if (price % 1 === 0) {
        return `${price}.–`;
    }
    return price.toFixed(2);
};
```

### Was könnte man fragen?

1. **Wie bist du vorgegangen, und welche Fälle hast du berücksichtigt?**
   Er hat sich die Daten angeschaut und zwei Fälle erkannt: ganze Beträge (`999.–`) und Beträge mit Rappen (`1.50`). Er hat an Grenzfälle gedacht, z. B. zwei Nachkommastellen.

2. **Wo hast du die Funktion definiert, und warum? Was wäre der Unterschied zwischen innerhalb und ausserhalb der Komponente?**
   Innerhalb wird sie bei jedem Rendern neu erzeugt und kann auf Props zugreifen. Ausserhalb wird sie nur einmal erzeugt, ist testbar und wiederverwendbar. Weil sie nur vom Preis abhängt, gehört sie nach aussen.

3. **Was ist der Unterschied zwischen `const`, `let` und `var`?**
   `const` lässt sich nicht neu zuweisen, `let` schon. Beide gelten nur im Block `{ }`. `var` gilt in der ganzen Funktion und wird heute nicht mehr verwendet.

4. **Was ist der Unterschied zwischen `interface` und `type`?**
   Beide beschreiben die Form eines Objekts. `interface` lässt sich erweitern und mehrfach deklarieren. `type` kann zusätzlich Unions wie `"full" | "half"` und andere zusammengesetzte Typen.

5. **Was ist Hoisting?**
   JavaScript zieht Deklarationen gedanklich an den Anfang ihres Bereichs. `var` ist vorher schon da, hat aber den Wert `undefined`. Funktionsdeklarationen kann man sogar vor ihrer Definition aufrufen.

   **Folgefrage: Was ist die Temporal Dead Zone?**
   `let` und `const` werden auch nach oben gezogen, sind aber bis zu ihrer Deklaration gesperrt. Ein Zugriff in diesem Bereich wirft einen Fehler statt `undefined` zu liefern.

---

## Aufgabe 3: Sterne-Bewertung

Branch: `exercise/fullstack/rating`

### Was ist zu tun?

- Unter jeder Produktkachel soll die Bewertung als Sterne erscheinen, dazu die Anzahl Bewertungen.
- Die Daten (`rating`, `ratingCount`) liegen im Backend, werden aber nicht abgefragt. Der Kandidat muss:
  1. die Felder in der GraphQL-Query ergänzen (`frontend/components/productList/graphql/query.ts`),
  2. den Typ `product` erweitern,
  3. die Werte von `ProductList` über `ProductTile` an `Rating` durchreichen,
  4. in `Rating.tsx` die Sterne anzeigen.
- Vorgegeben sind die Sterne-Berechnung (`calcStars`), die Stern-Komponente (`RatingStarCss`) sowie Markup, Klassen und CSS der Bewertung.
- **Nebenaufgabe:** Die Liste nach Bewertung sortieren, beste zuerst, über die Query.
- Hinweis an den Kandidaten: Unter `/graphql` läuft GraphiQL. Dort kann er das Schema anschauen und Queries ausprobieren.

### Was möchten wir vom Kandidaten sehen?

- Er schaut im Schema nach (GraphiQL), statt Feldnamen zu raten.
- Er versteht, warum die Daten ohne Query-Feld nicht ankommen.
- Er führt die Typen sauber nach und reicht die Props durch.
- Bei der Sortierung nutzt er die Argumente der Query (`sortField`, `sortOrder`), idealerweise mit Variablen.

Achtung: `sortField` und `sortOrder` sind im Schema einfache Strings. Ein Tippfehler wie `"ratting"` gibt keinen Fehler, die Liste bleibt einfach unsortiert.

### Musterlösung

Query:

```graphql
query GetProducts($sortField: String, $sortOrder: String) {
  allProducts(sortField: $sortField, sortOrder: $sortOrder) {
    # … bestehende Felder
    rating
    ratingCount
  }
}
```

`ProductList.tsx`:

```ts
const { loading, error, data } = useQuery(GET_PRODUCTS, {
    variables: { sortField: "rating", sortOrder: "desc" },
});
```

`Rating.tsx`:

```tsx
<div className={styles.rating}>
    {calcStars(rating).map((fill, index) => (
        <RatingStarCss fill={fill} key={index} />
    ))}
    <span className={styles.ratingCount}>{ratingCount}</span>
</div>
```

### Was könnte man fragen?

1. **Wie hast du herausgefunden, welche Felder es gibt?**
   Über GraphiQL oder das Schema. Dort sieht man alle Felder und Argumente mit ihren Typen.

2. **Warum kamen `rating` und `ratingCount` nicht im Frontend an, obwohl sie im Backend sind?**
   GraphQL liefert nur die Felder, die die Query anfragt. Was nicht in der Query steht, schickt der Server nicht.

3. **Sortierung, je nachdem, wie er es gelöst hat:**
   - **Hat er im Frontend mit `.sort()` sortiert:** „Könnte man das auch anders lösen?“
     Ja, über die Query mit `sortField` und `sortOrder`. Dann sortiert der Server.
   - **Hat er über die Query sortiert:** „Warum so, und was ist der Vorteil gegenüber `.sort()` im Frontend?“
     Der Server sortiert über alle Daten, auch wenn das Frontend nur eine Seite davon lädt. Mit `.sort()` sortiert man nur, was schon geladen ist.

4. **Warum Variablen statt die Werte fest in die Query zu schreiben?**
   Die Query bleibt gleich, nur die Werte ändern sich. So kann man sie wiederverwenden, z. B. für eine Sortierauswahl durch den Nutzer.

5. **Für die Sterne nutzen wir eine Icon-Font. Welche anderen Möglichkeiten gibt es, und was sind die Vor- und Nachteile?**
   Die Alternative ist SVG, im Projekt liegt `RatingStarSvg` schon bereit. Eine Icon-Font färbt man einfach über `color`, sie hat aber nur eine Farbe pro Zeichen und kann für Screenreader problematisch sein. SVG ist immer scharf, mehrfarbig möglich und besser zugänglich, macht das JavaScript-Bundle aber etwas grösser.
