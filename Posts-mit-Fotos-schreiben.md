_Vorbereitung: Fotos auf 640px Breite (=Maximalbreite der Homepage) skalieren und im Ordner `/assets/fotos` abspeichern. Im Idealfall sollten Fotos nicht mehr als ca. 300 KB haben._

Posts werden in der Form `YYYY-MM-DD-title.md` benannt und im Ordner `_posts` abgespeichert. Hier ist der Minimal-Code für einen Post, der ein Foto beinhaltet:

```
---
title: Ein kurzer, aussagekräftiger Titel
---
![Beschreibung des Bildes für die barrierefreie Darstellung][1]

[1]: {{ site.baseurl }}{% link /assets/fotos/bild.jpg %}
```

Im Folgenden eine detaillierte Beschreibung der einzelnen Zeilen:

```
---
title: Ein kurzer, aussagekräftiger Titel
---
```
Das ist die [YAML-Frontmatter](https://jekyllrb.com/docs/frontmatter/). Wenn das Attribut `title` weggelassen wird, wird der Teil des Dateinamens nach dem Datum verwendet: `YYYY-MM-DD-title.md`


```
![Beschreibung des Bildes für die barrierefreie Darstellung][1]
```

Ein Link zu einem Bild beginnt mit einem `!`. Danach folgt die Beschreibung des Bildes in eckigen Klammern. Man kann hier kurz angeben, was auf dem Bild zu sehen ist, damit Browser ohne Bilddarstellung auch Informationen über das Foto wiedergeben können. Dies entspricht dem [`alt`-Attribut in HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Img#attr-alt). Zuletzt kommt in eckigen Klammern die Referenz zur Fußnote, wo dann der Link zum Bild vermerkt wird.

```
[1]: {{ site.baseurl }}{% link /assets/fotos/bild.jpg %}
```
Der Aufbau des Links folgt der [Jekyll-Dokumentation](https://jekyllrb.com/docs/templates/#links). Der [Liquid Template](https://jekyllrb.com/docs/templates/) tag `{{ site.baseurl }}` stellt sicher, dass die Fotos auch korrekt angezeigt werden, wenn die Seite in einem Fork gebuildet wird. Z.B. `/assets/bild.jpg` wird zu:

- `https://junge-pfarre.github.io/assets/fotos/bild.jpg`
- `https://stefanbrand.github.io/junge-pfarre.github.io/assets/fotos/bild.jpg`


