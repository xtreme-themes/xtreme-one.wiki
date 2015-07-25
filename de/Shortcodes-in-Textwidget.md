**Theme Feature:** xtreme-textwidget-shortcodes Die von WordPress bekannten Textwidgets wurden in die Lage versetzt, nun auch Shortcodes auszuwerten und diese bei der Ausgabe ggf. zu ersetzen. Wird dieses Feature benutzt, wird für jedes Text Widget die Ausführung von Shortcodes im Inhalt zugelassen und durchgeführt. Zu beachten ist dabei, dass Shortcodes, die sich auf einen einzelnen Artikel beziehen, unter Umständen wirkungslos sind oder falsche Ergebnisse liefern, wenn sie auf einer Archiv Seite (Artikelübersicht, Kategorie-, Tag- oder Suchergebnisseite) ausgewertet werden sollen.

```php
add_theme_support('xtreme-textwidget-shortcodes');
```