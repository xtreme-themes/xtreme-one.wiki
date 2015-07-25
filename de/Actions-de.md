### xtreme_meta

Hook im head Bereich des Dokuments. Wird zur Ausgabe des Titels, der Description und den Meta Tags genutzt. Siehe header.php.

### xtreme_stylesheets

Dient zur Ausgabe der Stylesheets. Siehe header.php.

### xtreme_ie_patch

Dient zur Ausgabe der Stylesheets für den Internet Explorer.

### xtreme_add_script

Nutzen Sie diesen Hook für Javascript-Aufrufe innerhalb von jQuery(document).ready(function($){ ... });. Siehe Funktion xtreme_collect_scripts in lib/xtreme-javascripts.php.

### xtreme_add_skip_link

Hook innerhalb der Skiplinks. Sie können zusätzliche Listenelemente mit Skiplinks hinzufügen. Siehextreme_skiplinks in lib/xtreme-template-functions.php.

### xtreme_after_body_tag

Hook nach dem öffnenden body Tag. Siehe xtreme_body in lib/xtreme-template-functions.php.

### xtreme_after_start_layout

Dieser Hook steuert die öffnenden Container .page_margins und .yamlpage bei Bloglayout.

### xtreme_after_image_header

Hook nach dem Container #imageheader.

### xtreme_before_header

Hook vor dem Container #header.

### xtreme_header_top

1\. Hook im #header. Sollte #header eine 2.Spalte besitzen, befindet sich der Hook vor den inneren Containern im #header.

### xtreme_header_col1

Hook innerhalb der 2\. Spalte im #header. Nur, wenn #header eine 2.Spalte hat.

### xtreme_header_col3

Hook innerhalb von #header. Ist der #header zweispaltig, befindet er sich innerhalb von .col3\. Der Blogname und die Blogbeschreibung werden hier ausgegeben.

### xtreme_header_bottom

4\. Hook im #header. Sollte #header eine 2.Spalte besitzen, befindet sich der Hook nach den inneren Containern im #header.

### xtreme_after_header

Hook nach dem Container #header.

### xtreme_before_teaser

Hook vor dem Container #teaser.

### teaser_subcol

Hook im Container #teaser. Über die Filter teaser_subcol_content_override undteaser_subcol_widget_area_override kann der Inhalt des #teaser gesteuert werden.

### xtreme_after_teaser

Hook nach dem Container #teaser.

### xtreme_before_main

Hook vor dem Conatiner #main.

### xtreme_before_columns

Hook im Container #main, vor den Inhaltsspalten .col1, .col2 und .col3.

### xtreme_after_main

Hook am Ende von dem Container #main.

### xtreme_before_footer Hook vor dem Container #footer.

### footer_subcol

Hook im Container #footer. Über die Filter footer_subcol_content_override undfooter_subcol_widget_area_override kann der Inhalt des #footer gesteuert werden.

### xtreme_after_footer

Hook nach dem Container #footer

### xtreme_before_siteinfo

Hook vor dem Container #siteinfo.

### xtreme_siteinfo_top

1\. Hook im #siteinfo. Sollte #siteinfo eine 2.Spalte besitzen, befindet sich der Hook vor den inneren Containern im #siteinfo.

### xtreme_siteinfo_col1

Hook innerhalb der 2\. Spalte in #siteinfo. Nur, wenn #siteinfo eine 2.Spalte hat.

### xtreme_siteinfo_col3

Hook innerhalb von #siteinfo. Ist #siteinfo zweispaltig, befindet er sich innerhalb von .col3\. Copyright usw. werden hier ausgegeben.

### xtreme_siteinfo_bottom

4\. Hook in #siteinfo. Sollte #siteinfo eine 2.Spalte besitzen, befindet sich der Hook nach den inneren Containern in #siteinfo.

### xtreme_after_siteinfo

Hook nach dem Container #siteinfo.

### xtreme_after_end_layout

Hook nach den schließenden Divs von .yamlpage und .page_margins bei Bloglayout.

### xtreme_childtheme_sidebars

Hook zum registrieren/deregistrieren von Widget Areas

### xtreme_archive_title

Hook für den Seitentitel der archive.php

### xtreme_author_title

Hook für den Seitentitel der author.php

### xtreme_category_title

Hook für den Seitentitel der categroy.php

### xtreme_search_title

Hook für den Seitentitel der search.php

### xtreme_before_loop

Hook vor dem Loop.

### xtreme_before_post

Hook am Anfang der while-Schleife noch vor jeder Ausgabe.

### xtreme_before_single_post

Hook am Anfang der while-Schleife in der single.php noch vor jeder Ausgabe.

### xtreme_after_single_post

Hook am Ende der while-Schleife in der single.php.

### xtreme_after_post

Hook am Ende der while-Schleife.

### xtreme_after_loop

Hook nach dem Loop.

### xtreme_after_comments_template

Hook nach dem Kommentarformular (single.php und page-comments.php)

### xtreme_comments_before_commentlist

Hook vor der Liste der Kommentare

### xtreme_comments_after_commentlist

Hook nach der Liste der Kommentare

### xtreme_comments_before_pinglist

Hook vor der Liste der Pings/Trackbacks

### xtreme_comments_after_pinglist

Hook nach der Liste der Pings/Trackbacks

### xtreme_sidebar_one

Hook wird ausgeführt, wenn die Sidebar keine Widgets enthält

### xtreme_sidebar_two

Hook wird ausgeführt, wenn die Sidebar keine Widgets enthält

### sidebar-three-top

Hook wird ausgeführt, wenn die Sidebar keine Widgets enthält

### sidebar-three-bottom-left

Hook wird ausgeführt, wenn die Sidebar keine Widgets enthält

### sidebar-three-bottom-right

Hook wird ausgeführt, wenn die Sidebar keine Widgets enthält

### xtreme_print_ie_script

Hook wird ausgeführt, wenn die Seite im InternetExplorer ausgeführt wird. Die hook Funktion bekommt 2 Parameter übergeben: Major Version , Minor Version des IE. Man kann speziell für den IE dann ein Script Tag ausgeben lassen

### xtreme_document_head

Hook wird direkt nach dem Tag ausgeführt

### xtreme_theme_stylesheet

Hook am Ende des -Bereichs zum Hinzufügen der Stylesheets.

### xtreme_layout2_col1_top

Hook am Anfang der .ym-col1

### xtreme_after_columns

Hook am Ende der Columns.

### xtreme_blindtext

Action für nicht aktivierte Sidebar “widgetized-homepage” in der homepage_widgets.php

### xtreme_social_template_tag

Action innerhalb der Funktion xtreme_post_socials().

### xtreme_setup_theme

Action innerhalb des after_setup_theme nach laden der Seitenoptionen.

### xtreme_author_inside_vcard

Action innerhalb der Author-VCARD

### xtreme_author_after_vcard

Action nach der Author-VCARD

### xtreme_single_footer

Action innerhalb eines Artikel-Templates auf der single.php im Modus HTML5

### xtreme_authorbox_inside_vcard

Action am Ende der Author-Box

### xtreme_before_post_headline

Action welche vor der Post-Headline gefeuert wird.

### xtreme_after_post_headline

Action welche nach der Post-Headline gefeuert wird.

### xtreme_before_post_subtitle

Action welche vor der Sub-Headline gefeuert wird.

### xtreme_widget_before_post_subtitle

Action welche vor der Post-Sub-Headline gefeuert wird

### xtreme_widget_after_post_subtitle

Action welche nach der Post-Sub-Headline gefeuert wird

### xtreme_after_post_subtitle

Action welche nach der PSubost-Headline gefeuert wird.

### xtreme_widget_before_post_headline

Action welche vor dem Widget-Title gefeuert wird.

### xtreme_widget_after_post_headline

Action welche nach dem Widget-Title gefeuert wird.

### xtreme_before_post_thumbnail

Action welche vor der Einbindung des the_post_thumbnail() ausgeführt wird.

### xtreme_after_post_thumbnail

Action welche nach der Einbindung des the_post_thumbnail() ausgeführt wird.

### xtreme_before_background_post_thumbnail

Bei Nutzung der der Option “als Hintergrundbild anzeigen” unter “Post-Template”-Einstellungen wird statt the_post_thumbnail() das Bild als Background eingebunden. Dieser Hook wird vor dem Background-Container ausgeführt

### xtreme_after_background_post_thumbnail

Bei Nutzung der der Option “als Hintergrundbild anzeigen” unter “Post-Template”-Einstellungen wird statt the_post_thumbnail() das Bild als Background eingebunden. Dieser Hook wird nach dem Background-Container ausgeführt