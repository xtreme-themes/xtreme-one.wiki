Erstelle dir ein neues Logo, notiere die Bildabmessungen und lade es per FTP in dein Childtheme in den Ordner `images`. Im Adminstrationsbereich->Design->Xtreme One->Header muß bei Blogtitel H1 <<logo>> ausgewählt sein. Der `body` erhält dadurch die Klasse `logo`. Öffne anschließend die Datei `css/screen/theme.css` aus deinem Childtheme und ergänze bzw. bearbeite folgende CSS-Regel:

```css
.logo #header h1 a, .logo .blogtitle a, .logo .blogtitle span{
    background: url(../../images/dein-neues-logo.png) top left no-repeat;
    width: 250px;
    height: 60px
}
```

Wichtig: ab Version 1.1 besteht die Möglichkeit Logo mit Link und ohne Link zu wählen. Ist ohne Link gewählt, bekommt ein Span das Hintergrundbild.</logo>