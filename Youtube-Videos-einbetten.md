Bei Youtube-Videos kann man einen Embed-Code generieren lassen. Dazu geht man unter dem Video auf "Teilen" und dann auf "Einbetten". (Siehe [Youtube-Hilfe](https://support.google.com/youtube/answer/171780?hl=de))

Bei den Optionen bitte auswählen (1. und 4. Option ändern):

    [ ] Nach Ende des Videos vorgeschlagene Videos anzeigen.
    ✅ Player-Steuerelemente anzeigen.
    ✅ Videotitel und Player-Aktionen anzeigen.
    ✅ Erweiterten Datenschutzmodus aktivieren.

Das Video muss dann bei uns auf der Seite in einen `<div>`-Container eingefügt werden. Das sieht dann so aus: 

    <div class="video-container">
    <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/FC2yR0GPb7g?rel=0" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
    </div>