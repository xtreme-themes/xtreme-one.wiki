In Xtreme One gibt es folgende Skip-Links:

*   #content – zum Inhaltsbereich
*   #primarynav – dieser Skip-Link wird nur geschrieben, wenn es eine primäre Navigation gibt
*   #secondarynav – dieser Skip-Link wird nur geschrieben, wenn es eine sekundäre Navigation gibt
*   #content – im Footer zum Anfang der Seite springen

Die oberen 3 Skip-Links befinden sich in der ungeordneten Liste `#skiplinks` gleich nach dem öffnenden body-Tag. Möchtest du zusätzlich einen oder mehrere Skip-Links der Liste hinzufügen, kannst du den Hook `xtreme_add_skip_link`benutzen. Dazu schreibst du eine kleine Funktion in die functions.php deines Childthemes:

```php
function xtreme_demo_action_xtreme_add_skip_link() {
    ?>
        <li><a href="#dein_anker">Zur Sidebar springen (Press Enter)</a></li>
    <?php
}
add_action('xtreme_add_skip_link', 'xtreme_demo_action_xtreme_add_skip_link');
```

Wichtig: Das Listenelement muß die Klasse `skip` bekommen.