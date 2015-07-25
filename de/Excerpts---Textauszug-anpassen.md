**Theme Feature:** xtreme-make-excerpts-wp-compatible Im Normalfall sind die Xtreme Excerpts, die mit konfigurierbarer Wortanzahl arbeiten, nicht in der Lage, einen speziell vorgegebenen manuellen Textauszug im Artikel auch 1:1 auszugeben. Es wird immer ein Excerpt aus dem Artikel gebildet und der Markup dabei entfernt. Für diese Limitierung haben wir folgende 3 Möglichkeiten.

### "Weiterlesen" entfernen

Mit der Übergabe des zweiten Parameters `explicit_no_readmore` wird der -Kommentar aus dem _post_excerpt_ entfernt.

```php
add_theme_support('xtreme-make-excerpts-wp-compatible', 'explicit_no_readmore' );
```

### "Weiterlesen" erkennen

Mit dem Werte `explicit_detect_readmore` könnt Ihr, wenn der -Kommentar vorhanden ist, entsprechend in der Funktion `xtreme_excerpt()` einen "weiterlesen"-Text ausgeben.

```php
add_theme_support('xtreme-make-excerpts-wp-compatible', 'explicit_detect_readmore' );
```

### "Weiterlesen" erkennen und erweitern

Ähnlich wie bei `explicit_detect_readmore`-Kommentar hinzugefügt, wenn dieser nicht vorhanden ist.

```php
add_theme_support('xtreme-make-excerpts-wp-compatible', 'explicit_auto_readmore' );
```