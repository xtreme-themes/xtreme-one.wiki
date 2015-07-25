### Hinzufügen einer zweiten Spalte

Es wird dem Header eine zweite Spalte hinzugefügt. Ist dieses Feld aktiv, werden 3 weitere Optionen eingeblendet. **Zweite Spalte als Widget Area** Hier haben Sie die Möglichkeit, die zweite Spalte als Widget Area zu definieren. **Position der zweiten Spalte** Wählen Sie, ob die zweite Spalte rechts oder links im Header angeordnet sein soll. **Breite der zweiten Spalte** Geben Sie den gewünschten Wert in _px_, _em_ oder _%_ ein. Die Hauptspalte passt sich dem entsprechend an.

### Blogtitel

Sie haben für Ihren Blogtitel 4 Varianten zur Auswahl: Text mit und ohne Link auf die Startseite und Bild mit und ohne Link auf die Startseite. Haben Sie Bild gewählt, wird dem `body` die Klasse `.logo` zugewiesen. Ist Bild ohne Link gewählt, wird statt dem Element `a` ein `span` um das Bild geschrieben. Sie können das Logo verändern, in dem Sie in Ihrem Childtheme eine Grafik für das Logo im Verzeichnis `images` ablegen und im `theme.css` folgende Anweisung schreiben:

```css
.logo #header h1 a {
  background: transparent url(../../images/ihr_logo.png) top left no-repeat;
  width: 248px; /*ändern Sie den Wert für Ihr Logo */
  height: 52px; /*ändern Sie den Wert für Ihr Logo */
}
```

### Blogtitel Tag

Wählen Sie das Überschriften-Element für Ihren Blogtitel. Zur Verfügung stehen h1-h3\. Defaultwert ist h1.

### Zeige Blogslogan

Bei aktiver Checkbox wird der Blogslogan angezeigt. Den Blogslogan finden Sie unter _Einstellungen->Allgemein_ in Ihrem Backend.

### HTML5 Tag

Wenn Sie in _Einstellungen->Allgemein_ Ausgabe als HTML5 aktiviert haben, wird das gewählte Element aus der Auswahlbox für den Header verwendet. Zur Auswahl stehen aside, footer, header, nav und section. Standardwert ist header.