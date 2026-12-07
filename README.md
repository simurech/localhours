<p align="center">
  <img src=".wordpress-org/banner-1544x500.png" alt="LocalHours – Business Hours & Local SEO Schema" width="100%">
</p>

<h1 align="center">LocalHours – Business Hours & Local SEO Schema</h1>

<p align="center">
  <strong>Öffnungszeiten und Feiertags-Ausnahmen verwalten und anzeigen – inklusive schema.org-Daten fürs lokale SEO.</strong>
</p>

<p align="center">
  <a href="https://github.com/simurech/localhours/releases"><img src="https://img.shields.io/github/v/release/simurech/localhours?label=stable" alt="Stable Release"></a>
  <a href="https://wordpress.org/"><img src="https://img.shields.io/badge/WordPress-6.6%2B-21759b.svg" alt="WordPress 6.6+"></a>
  <a href="https://php.net/"><img src="https://img.shields.io/badge/PHP-7.4%2B-8892be.svg" alt="PHP 7.4+"></a>
  <a href="https://www.gnu.org/licenses/gpl-2.0.html"><img src="https://img.shields.io/badge/Lizenz-GPL--2.0--or--later-green.svg" alt="Lizenz GPL-2.0-or-later"></a>
</p>

<p align="center">
  <a href="https://github.com/simurech/localhours/releases/latest">Download</a> ·
  <a href="#shortcodes">Shortcodes</a> ·
  <a href="#für-entwickler">Für Entwickler</a> ·
  <a href="https://pulacha-labs.ch/plugins/localhours/">Plugin-Seite</a>
</p>

---

Öffnungszeiten und Feiertage einmal im Backend pflegen und per Block oder Shortcode überall auf der Website anzeigen. Zeitzonen werden korrekt behandelt, Full-Page-Caching funktioniert, und auf Wunsch gibt es schema.org-Strukturdaten für lokale Suchmaschinen.

> [!NOTE]
> Die Einreichung bei WordPress.org folgt. Bis dahin gibt es das ZIP unter [Releases](https://github.com/simurech/localhours/releases/latest).

> [!TIP]
> **Ehemals „Opening Hours & Holidays“** (bis 2.1.1) bzw. „Öffnungszeiten Plugin“ (1.x). Einstellungen, Shortcodes und Block bleiben beim Umstieg erhalten. Einstellungen aus Version 1.x werden automatisch migriert, die alten deutschen Shortcodes funktionieren als Aliase weiter.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src=".wordpress-org/screenshot-1.png" alt="Wochentabelle und kommende Feiertage"></td>
    <td width="50%"><img src=".wordpress-org/screenshot-2.png" alt="Kompakte Liste mit Status-Badge"></td>
  </tr>
  <tr>
    <td><sub>Wochentabelle mit hervorgehobenem Tag, kommendem Feiertag und Liste der Ausnahmen</sub></td>
    <td><sub>Kompakte Liste für Footer und Sidebar mit Live-Badge „Jetzt geöffnet“ und bedingtem Inhalt</sub></td>
  </tr>
  <tr>
    <td><img src=".wordpress-org/screenshot-3.png" alt="Einstellungen der Öffnungszeiten"></td>
    <td><img src=".wordpress-org/screenshot-4.png" alt="Feiertage und CSV-Import"></td>
  </tr>
  <tr>
    <td><sub>Reguläre Öffnungszeiten mit zwei Zeitfenstern pro Tag</sub></td>
    <td><sub>Feiertage und Ausnahmen mit Zeiträumen, jährlichen Einträgen und CSV-Import-Vorschau</sub></td>
  </tr>
</table>

## Funktionen

**Öffnungszeiten & Ausnahmen**
- Reguläre Öffnungszeiten pro Wochentag, bis zu zwei Zeitfenster pro Tag, auch über Mitternacht
- Feiertage und Ausnahmen als einzelne Tage oder **Zeiträume** (z. B. Betriebsferien), optional **jährlich wiederkehrend**
- **CSV-Import und -Export** für Feiertage, inkl. Vorlage und Vorschau vor dem Import

**Anzeige**
- **Block „Opening Hours“** mit Live-Vorschau im Block-Editor, dazu sechs Shortcodes
- Badge „Jetzt geöffnet / Aktuell geschlossen“ mit Hinweis **„Öffnet bald / Schliesst bald“**, aktualisiert sich live
- **Bedingte Inhalte:** Text oder Buttons nur während oder nur ausserhalb der Öffnungszeiten
- Zeitformat (12/24 h) und Wochenbeginn gemäss WordPress-Einstellungen
- Anpassbares Design (Farben, Zebra-Streifen, Badges)

**Lokales SEO & Technik**
- Optionale schema.org-Ausgabe (JSON-LD) mit Business-Typ, Adresse, Telefon und Feiertagszeiten
- Kompatibel mit Full-Page-Caching (LiteSpeed, WP Rocket etc.)
- Korrekte Zeitzonen-Behandlung, auch für internationale Besucher
- Vollständig übersetzbar, deutsche Übersetzung mitgeliefert

## Shortcodes

| Shortcode | Zweck | Attribute |
|---|---|---|
| `[opening_hours]` | Wochentabelle, heutiger Tag hervorgehoben | `title`, `title_tag` |
| `[opening_hours_today]` | Heutige Öffnungszeiten mit optionalem Status-Badge | – |
| `[opening_hours_holidays]` | Kommende Feiertage und Ausnahmen | `days` (30), `limit`, `title`, `title_tag` |
| `[opening_hours_compact]` | Kompakte Liste für Footer/Sidebar, gleiche Tage gruppiert | `status`, `title`, `title_tag` |
| `[opening_hours_if_open]…[/opening_hours_if_open]` | Inhalt nur während der Öffnungszeiten | `inline` |
| `[opening_hours_if_closed]…[/opening_hours_if_closed]` | Inhalt nur ausserhalb der Öffnungszeiten | `inline` |

Alle Ansichten gibt es auch als Block **„Opening Hours“**. Legacy-Aliase: `[oeffnungszeiten]`, `[oeffnungszeiten_heute]`, `[oeffnungszeiten_spezial]` (inkl. `tage`-Attribut), `[oeffnungszeiten_kompakt]`.

## Systemanforderungen

| Komponente | Minimum | Getestet bis |
|---|---|---|
| WordPress | 6.6 | 7.2 |
| PHP | 7.4 | 8.5 |

## Installation

1. Das ZIP des aktuellen [Releases](https://github.com/simurech/localhours/releases/latest) herunterladen.
2. Im WordPress-Backend unter **Plugins → Installieren → Plugin hochladen** installieren und aktivieren.
3. Öffnungszeiten unter dem Menüpunkt **Opening Hours** konfigurieren.
4. Block oder Shortcodes in Seiten, Beiträge oder Widgets einfügen.

## Für Entwickler

Business-Typ, Adresse und Telefon werden in den Einstellungen gepflegt. Für alles Weitere gibt es Filter:

| Filter | Zweck |
|---|---|
| `ohhol_schema_data` | schema.org-Array anpassen, z. B. Geo-Koordinaten oder Logo ergänzen |
| `ohhol_output_schema` | `false` zurückgeben, um JSON-LD auf bestimmten Seiten auszulassen |
| `ohhol_schema_conflicts` | Erkennung anderer Plugins mit LocalBusiness-Ausgabe anpassen |
| `ohhol_time_format` | PHP-Datumsformat für die Anzeige der Zeiten ändern |

```php
add_filter('ohhol_schema_data', function ($schema) {
    $schema['geo'] = ['@type' => 'GeoCoordinates', 'latitude' => 46.948, 'longitude' => 7.447];
    return $schema;
});
```

<details>
<summary><strong>Entwicklung & CI</strong></summary>

```bash
composer install     # PHPCS mit WordPress- und PHP-7.4-Kompatibilitätsregeln
vendor/bin/phpcs
```

Die CI prüft bei jedem Push PHP-Lint (7.4 – 8.5), PHPCS, Plugin Check und konsistente Versionsnummern. Ein Version-Bump auf `main` erzeugt automatisch ein GitHub-Release mit Plugin-ZIP. Die Grafiken für WordPress.org liegen in `.wordpress-org/`.

</details>

## Lizenz

GPL-2.0-or-later – siehe [gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html).

Entwickelt von [Pulacha Labs](https://pulacha-labs.ch/) · [@simurech](https://github.com/simurech)
