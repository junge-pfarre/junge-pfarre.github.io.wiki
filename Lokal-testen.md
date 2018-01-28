_Quelle: https://github.com/WeAreFairphone/community-portal/blob/master/README.md_


## 1. Ruby und Bundler installieren

Stelle erst sicher, dass du [Ruby](https://www.ruby-lang.org/en/documentation/installation/)\* und [bundler](https://bundler.io/) installiert hast.

Dann führe `bundle install` in der Kommandozeile aus und schon kann's losgehen!

\* *Ruby 2.5 wird im Moment nicht unterstützt.*

## 2. Repository herunterladen

Auf das [Repository](https://github.com/pfarrjugend-bnstst/pfarrjugend-bnstst.github.io) gehen und rechts den grünen Button "Clone or download" klicken. Dann entweder "Open in Desktop" (Github Desktop Programm) oder "Download ZIP".

## 3. Entwickeln

Führe `bundle exec jekyll serve` aus, um einen Entwicklungs-Server zu starten und geh dann im Browser auf [localhost:4000](http://localhost:4000/).

Achtung: Wenn du versuchst, das auf einem Windows-Computer ausführst, könnten Probleme mit der Zeichenkodierung auftreten. Um das zu lösen führe `chcp 65001` in der Kommandozeile aus.

### Theme anpassen

Da wir [Slate](https://github.com/pages-themes/slate) verwenden, können wir Dateien dieses Themes herunterladen, sie am gleichen Ort abspeichern und dann beginnen, sie anzupassen.