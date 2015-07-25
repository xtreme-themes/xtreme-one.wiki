**Theme Feature:** xtreme-textwidget-shortcodes The text widgets known from WordPress are now able to evaluate short codes and, if necessary, replace them in the output. With this feature activated, the execution of short codes in the content is allowed for every text widget. Please note that short codes referring to single articles may be useless or deliver wrong results, when they are supposed to be evaluated on an archive page (article overview, category, tag or search result page).

```php
add_theme_support('xtreme-textwidget-shortcodes');
```