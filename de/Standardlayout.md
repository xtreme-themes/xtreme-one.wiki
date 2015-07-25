Das Standardlayout ist nach der Installation von Xtreme One zunächst das einzige Layout und betrifft alle Templates in Ihrem Theme. Wählen Sie Ihre Einstellungen so, wie Sie es auf den meisten Ansichten wünschen. Sie können im Layout Manager (Xtreme Layouts) neue Layouts für ein oder mehrere Templates anlegen. Sie können eigene Sidebars anlegen, die dann auch in der Auswahlliste bei Datei Sidebar 1 und Datei Sidebar 2 erscheinen. Dazu legen Sie in Ihrem Childtheme im Verzeichnis `includes/sidebars/` (falls es das Verzeichnis noch nicht in Ihrem Childtheme gibt, legen Sie es an.) eine entsprechende Datei an. Orientieren Sie sich dabei an den bereits existierenden Dateien `sidebar-one.php` und `sidebar-two.php`.

### Layout

Es stehen 6 verschiedene Layouts zur Verfügung:

#### 1 Spalte

*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col1">
    <!-- Inhaltsbereich-->
</div>
```

#### 2 Spalten – rechte Sidebar

*   Breite Sidebar 1: Wert in %,em oder px
*   Datei Sidebar 1: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 1: links, zentriert, rechts
*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col3">
    <!-- Inhaltsbereich -->
</div>
<div class="ym-col1">
    <!-- Sidebar rechts -->
</div>
```

#### 2 Spalten – linke Sidebar

*   Breite Sidebar 1: Wert in %,em oder px
*   Datei Sidebar 1: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 1: links, zentriert, rechts
*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col1">
   <!-- Sidebar links -->
</div>
<div class="ym-col3">
   <!-- Inhaltsbereich -->
</div>
```

#### 3 Spalten – rechte und linke Sidebar

*   Breite Sidebar 1: Wert in %,em oder px
*   Datei Sidebar 1: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 1: links, zentriert, rechts
*   Breite Sidebar 2: Wert in %,em oder px
*   Datei Sidebar 2: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 2: links, zentriert, rechts
*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col2">
    <!-- Sidebar links -->
 </div>
 <div class="ym-col3">
    <!-- Inhaltsbereich -->
 </div>   
<div class="ym-col1">
    <!-- Sidebar rechts -->
</div>
```

#### 3 Spalten – 2 rechte Sidebars

*   Breite Sidebar 1: Wert in %,em oder px
*   Datei Sidebar 1: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 1: links, zentriert, rechts
*   Breite Sidebar 2: Wert in %,em oder px
*   Datei Sidebar 2: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 2: links, zentriert, rechts
*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col3">
    <!-- Inhaltsbereich -->
</div>   
<div class="ym-col2">
    <!-- Sidebar 1 -->
</div>
<div class="ym-col1">
    <!-- Sidebar 2 -->
</div>
```

**Wichtig:** Bei diesem Layout müssen die Einheiten bei der Breite beider Sidebars identisch sein!

#### 3 Spalten – 2 linke Sidebars

*   Breite Sidebar 1: Wert in %,em oder px
*   Datei Sidebar 1: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 1: links, zentriert, rechts
*   Breite Sidebar 2: Wert in %,em oder px
*   Datei Sidebar 2: Auswahlliste der zur Verfügung stehenden Sidebars
*   Textausrichtung Sidebar 2: links, zentriert, rechts
*   Textausrichtung Inhaltsbereich: links, zentriert, rechts

```html
<div class="ym-col1">
    <!-- Sidebar 1 -->
</div>
<div class="ym-col2">
    <!-- Sidebar 2 -->
</div>
<div class="ym-col3">
    <!-- Inhaltsbereich -->
</div>
```

**Wichtig:** Bei diesem Layout müssen die Einheiten bei der Breite beider Sidebars identisch sein!

### An-/Abschaltung von Header, Teaser, Footer und Siteinfo

Aktivieren bzw. deaktivieren Sie die Container, die Sie benutzen möchten. Die Einstellungen der einzelnen Container finden Sie in den dazugehörigen Metaboxen. Diese Einstellungen können Sie auch unter Xtreme Layouts für jedes neu erstellte Layout separat vornehmen.

### Titel-Tag in den Widget Areas der Sidebars

In der Auswahlbox können Sie das Überschriften-Element der Widget Areas in den Sidebars festlegen. Es stehem Ihnen h3-h6 zur Verfügung. Die Liste der Tags kann um weitere Tags per Filter erweitert werden. Den Filter [xtreme_widget_allowed_tags_post_headline](https://github.com/nullbytes/xt/wiki/Filter-de#xtreme_allowed_tags_post_headline) findet ihr mit Beispiel in unserer Dokumentation.

### HTML5 Tag der Sidebars

Wenn Sie in _Einstellungen->Allgemein_ Ausgabe als HTML5 aktiviert haben, wird das gewählte Element aus der Auswahlbox für die Sidebars verwendet. Zur Auswahl stehen aside, footer, header, nav und section. Defaultwert ist aside.