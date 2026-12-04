# WhatDropsHere – Konzept

Stand: 01.11.2026

## Ziel

Eine persönliche Drop-Statistik pro Beutequelle (Rohstoffvorkommen, Behälter, Leichen, Taschendiebstahl).
Beim Anvisieren einer Quelle steht neben dem Fadenkreuz, was diese Quelle mir bisher gegeben hat.

Keine vollständige Loot-Tabelle wie in WoW: In ESO droppt fast alles fast überall, und Materialstufen hängen vom Level ab.
Der Mehrwert sind die eigenen Zahlen, z. B.:

> *Schwere Truhe (Vvardenfell) – 47× geöffnet · 3× Set-Item (Gold) · 1× Stilseite*
> *Eisenerz – Ø 3,4 · 8 % Stilmaterial · 2 % Härtungsmittel*

## Abgrenzung zu vorhandenen Addons

| Addon | Was es macht | Was fehlt |
|---|---|---|
| LootLog | durchsuchbares Protokoll aller Beute, Set-Erkennung | keine Quelle |
| Votan's Fisherman | Fischgründe: Position, Köder, Fang am Fadenkreuz | nur Fischgründe |
| RareFishTracker | seltene Fische pro Zone (über Errungenschaften) | keine Quellen, keine Positionen |
| HarvestMap | Positionen von Vorkommen, Truhen, schweren Säcken, Diebeshorten | keine Beute |
| Farming Party Plus, LWT Loot Tracker, GREED | Beute pro Session, Spieler oder Gruppe | keine Quelle |
| LootDrop Reborn | Beute-Einblendung als Stapel am Bildschirmrand | keine Quelle, keine Statistik |
| Advanced Loot Tracker | Beute von dir und der Gruppe, Filter nach Qualität und Name | keine Quelle |
| Filtered Loot Tracker | Beute von dir und der Gruppe, frei konfigurierbare Filter | keine Quelle |
| Loot Tracker Solution | Beute- und Goldstatistik mit TTC/MM-Preisen, Kategorien über `GetItemLinkFilterTypeInfo` | keine Quelle |
| LibLootSummary | Bibliothek für Beute-Zusammenfassungen im Chat | (nützlich für die Debug-Ausgabe) |

Alle geprüften Tracker hören nur auf `EVENT_LOOT_RECEIVED`. Dieses Event enthält keine Quelle; keiner nutzt
`GetLootTargetInfo()` oder das Fadenkreuz (geprüft am 01.11.2026).
Die Kombination *Quelle → Beute* mit Anzeige am Fadenkreuz ist damit weiterhin neu.

## Erfassung

- `EVENT_LOOT_UPDATED` + `GetLootTargetInfo()` → Name der Quelle
- `GetNumLootItems()` / `GetLootItemInfo(i)` / `GetLootItemLink(i)` → Items, Anzahl, Qualität, Typ
- `EVENT_LOOT_RECEIVED` → Fälle ohne Lootfenster (Taschendiebstahl über `isPickpocketLoot`, Auto-Loot)
- Bei Auto-Loot: letztes Interaktionsziel merken und Beute innerhalb eines kurzen Zeitfensters zuordnen

### Zusammenspiel mit Auto-Loot-Addons

Geprüft: Much Smarter AutoLoot (MSAL) 6.1.1 und Smarter AutoLoot 1.8.0 (je nach Charakter aktiv).

- Beide hören auf `EVENT_LOOT_UPDATED`, rufen `LootItemById()` für die gewünschten Items auf und schließen mit `EndLooting()`.
- MSAL drosselt nur (Latenz + 100 ms zwischen zwei Durchläufen), es verzögert nicht. Smarter AutoLoot handelt sofort.
- `LootItemById()` ist eine Anfrage an den Server. Im selben Event-Durchlauf ist die Lootliste noch vollständig lesbar,
  egal ob unser Handler vor oder nach dem Auto-Loot-Addon läuft. (Im Spiel bestätigen.)
- `EVENT_LOOT_UPDATED` feuert nach jedem genommenen Item erneut mit kürzerer Liste.

**Strategie: erfassen, was die Quelle *angeboten* hat, nicht was genommen wurde.**

1. Eine Plünder-Sitzung beginnt mit dem ersten `EVENT_LOOT_UPDATED` und endet mit `EVENT_LOOT_CLOSED`.
2. Beim ersten Update: Quelle (`GetLootTargetInfo()`) und komplette Liste sichern.
3. Bei weiteren Updates: nur `lootId`s hinzufügen, die noch nicht gesehen wurden.
4. Bei `EVENT_LOOT_CLOSED`: Sitzung in die Datenbank schreiben.

So verfälschen die Filter des Auto-Loot-Addons die Statistik nicht: Was liegen bleibt, wird trotzdem gezählt.
`EVENT_LOOT_RECEIVED` dient nur als Ersatz für Fälle ohne Lootliste (Taschendiebstahl).

### Beute ohne Lootfenster („Nehmen")

Kleintiere (Insekten, Quallen, Motten, Schmetterlinge …) und einzelne Gegenstände werden mit „Nehmen" eingesammelt,
ohne Kampf und ohne Lootfenster. Sie liefern Köder und Handwerkswaren (z. B. Schmetterlingsflügel).

- Beim Drücken der Interaktionstaste wird das Ziel gemerkt: Hook auf `INTERACTIVE_WHEEL_MANAGER:StartInteraction`
  (Tastatur und Gamepad rufen das laut `bindings.xml` vor `GameCameraInteractStart` auf), Name aus `GetGameCameraInteractableActionInfo()`.
- `EVENT_LOOT_RECEIVED` innerhalb von 3 Sek. danach, ohne offenes Lootfenster → gehört zu diesem Ziel.
- Alle Items einer Interaktion bilden eine Sitzung; gespeichert wird 1 Sek. nach dem letzten Item.
- Taschendiebstahl nutzt dieselbe gemerkte Interaktion als Opfernamen (vorher: Ziel unter dem Fadenkreuz).
- **Herumliegende Gegenstände** (seit 0.3.1, Test 08.11.2026: „Nehmen – Schild" ergab „Nachtholzschild", Trash,
  Verwerten bringt kein Material): keine eigene Quelle. Erkennung: Sitzung ohne Fenster, deren Items alle Waffe/Rüstung
  sind oder so heißen wie die Quelle (`IsLooseItem`). Der Name der Interaktion ist nicht der Itemname, daher reicht
  ein Namensvergleich nicht. Frei herumliegend → nicht gespeichert (Debug „nicht gespeichert").
  Gestohlen (jede Sitzung ohne Fenster mit `isOwned`) → Sammeleintrag `#loose#theft` je Zone, „Einzelne Gegenstände".
  Datenversion 3 stellt Altdaten um (Einträge ohne `targetType`).
- Nachlauffrist (2 Sek., „kurz nach Lootfenster") gilt nur nach echten Lootfenstern; vorher verschluckte sie den
  zweiten von mehreren schnell genommenen Gegenständen.

### Ausgrabungen

Test 17.11.2026 (Debug): Während einer Ausgrabung kommt **kein** `EVENT_LOOT_RECEIVED`, auch nicht nach dem Verlassen.
Reihenfolge: Interaktion „Ausgraben – Ausgrabungsstätte“, 3,8 Sek. später `EVENT_ANTIQUITY_DIGGING_READY_TO_PLAY`,
dann `…_BONUS_LOOT_UNEARTHED` / `…_ANTIQUITY_UNEARTHED` je Fund, `…_GAME_OVER(0)` bei Erfolg, `…_EXIT_RESPONSE(true)`.

- Die Liste der Zusammenfassung (`GetNumDigSpotBonusLootRewards`, `GetDigSpotBonusLootRewardInfo`,
  `GetDigSpotNewLeadRewardAntiquityId`) gibt es nur in `internalingame`, für Addons `nil` (Lua-Fehler im Test 17.11.2026).
- Deshalb: Zwischen `READY_TO_PLAY` und `EXIT_RESPONSE(true)` + 2 Sek. sind angemeldet
  `EVENT_INVENTORY_SINGLE_SLOT_UPDATE` (Rucksack und Handwerkstasche, Grund DEFAULT, `stackCountChange > 0`),
  `EVENT_MONEY_UPDATE` und `EVENT_ANTIQUITY_LEAD_ACQUIRED`. Alles davon ist Beifang.
- Schlüssel: Name der Interaktion („Ausgrabungsstätte“) + Zone, `kind = "dig"`, Art `excavation` mit eigener Schwelle.
- Die Antiquität selbst ist kein Beifang: nicht gezählt, nur `rec.digs[antiquityId]` (Auswertung nach Schwierigkeit später möglich).
  Gibt sie ein Item als Belohnung (`GetAntiquityRewardId` → `GetItemRewardItemId`), wird dieses Item übersprungen.
- Nur gelungene Ausgrabungen zählen (`ANTIQUITY_DIGGING_GAME_OVER_FLAGS_VICTORY`, im Test 0).
- Test 21.11.2026: Neue Spur kommt über `EVENT_ANTIQUITY_LEAD_ACQUIRED` und erscheint als „Spur: …“;
  Gold und Beifang stimmen mit der Zusammenfassung des Spiels überein.
- Offen: Bekommt man bei misslungener Ausgrabung den schon freigelegten Beifang trotzdem? (Wird bisher verworfen.)

### Erneut geöffnete Quellen (Reste im Lootfenster)

MSAL kann so eingestellt werden, dass nur ein Teil automatisch genommen wird; der Rest bleibt im Lootfenster.
Schließt man es und öffnet dieselbe Leiche/Truhe erneut, würde dieselbe Beute ein zweites Mal gezählt.

- ~~Die `lootId`s der letzten Lootfenster-Sitzung werden gemerkt.~~ Test 04.12.2026: Beim erneuten Öffnen vergibt das
  Spiel **neue** `lootId`s (Truhe: 5, 6, 7 → 8, 9). Die Erkennung über `lootId`s griff also nie.
- Seit 04.12.2026: Gemerkt werden die **Reste** beim Schließen (Item-Link und Menge), Ort und Zeit.
  Erneut geöffnet = gleicher Name (bei geknackten Truhen ohne `#lock<n>`), höchstens 10 Minuten und 8 m entfernt,
  kein Gold und **genau** dieselben Reste. Dann wird gar nichts gespeichert (Debug: „erneut geöffnet").
- Eine andere Quelle gleichen Namens wird gezählt, sobald sich ihr Inhalt von den Resten unterscheidet. Fehlerfall:
  zwei gleichnamige Leichen dicht beieinander, die zweite enthält genau die Reste der ersten.
- Einschränkung: Erkannt wird nur die **zuletzt** geöffnete Quelle. A öffnen, B öffnen, zurück zu A → A zählt doppelt.

### Flächenplündern (AoE-Loot)

MSAL schaltet die Spieleinstellung `LOOT_SETTING_AOE_LOOT` **ein** (und das eingebaute Auto-Loot aus).
Damit landen die Leichen in der Nähe in **einem** Lootfenster, `GetLootTargetInfo()` liefert aber nur **einen** Namen.
Genau das Problem „Weltboss + namenlose Adds".

- Beim Speichern `GetSetting(SETTING_TYPE_LOOT, LOOT_SETTING_AOE_LOOT)` mitprüfen.
- Eine Plünderung mit AoE-Loot als **Sammelplünderung** markieren und getrennt speichern
  (z. B. „Weltboss X + Umgebung"), statt sie dem einen Namen gutzuschreiben.
- Option im Menü: „Sammelplünderungen in die Statistik einbeziehen" (aus/ein).
- Wer genaue Zahlen will, kann AoE-Loot in den Spieleinstellungen abschalten. MSAL setzt es aber beim Laden ggf. wieder.

**Schlüssel einer Quelle:** Name + Zone (`zoneId`). ESO liefert keine eindeutige ID pro Objekt; alle „Eisenerz"-Vorkommen einer Zone landen bewusst im selben Eintrag.

## Kategorien

**Seit Datenversion 2 (06.11.2026): Jeder Fund wird mit Item-ID gespeichert**, zusätzlich seine Kategorie
und bei Set-Ausrüstung das Set. Ob ein Item mit Namen oder als Kategorie erscheint, entscheidet erst die Anzeige.
Damit wirkt jede Anzeige-Einstellung auch rückwirkend. (Vorher wurde nur ab einer Speicher-Schwelle die Item-ID
gespeichert, darunter nur die Kategorie; das ließ sich nachträglich nicht mehr aufschlüsseln.)

Anzeige-Modus je Kategorie (`CAT.ModeOf`):

| Immer mit Namen (DETAIL) | Mit Namen ab Schwelle (DETAIL_Q) | Immer als Kategorie (COUNT) |
|---|---|---|
| Einrichtung, Baupläne, Stilbücher, Stilseiten | Rezepte, Behälter | Ausrüstung ohne Set, Gefährten-Ausrüstung |
| Schatzkarten, Vermessungsberichte, Trophäen | alle Handwerksmaterialien, Härtungsmittel | Schätze, Trash |
| Sammlungsstücke, Spuren | Reagenzien, Lösungsmittel, Zutaten, Runen | Köder, Tränke, Essen, Glyphen, Werkzeug |

Set-Ausrüstung erscheint zusammengefasst pro Set (setId + Platz).

- Set-Items: **setId** speichern, nicht den Namen. Der Name wird bei der Anzeige in der eingestellten Sprache geholt.
- Keine kompletten Itemlinks speichern, nur Item-ID, Zähler, Qualität und Kategorie.
- Größe: grob 100–150 Byte pro Item und Quelle in der Speicherdatei. Bei 10–30 verschiedenen Items pro Quelle
  sind 1000 Quellen etwa 2–5 MB; unkritisch (HarvestMap und Master Merchant speichern deutlich mehr).

### Stoff und Leder

Das Spiel unterscheidet Stoff und Leder nicht über den Itemtyp (beides `ITEMTYPE_CLOTHIER_(RAW_)MATERIAL`).
`WDH_Categories.lua` führt deshalb eine Liste der 20 Leder-IDs (roh und veredelt, alle Stufen; Quelle: CraftingMaterialLevelDisplay)
→ `MAT_LEATHER`, alles andere Schneidermaterial → `MAT_CLOTH` (Stoff). Daten von vor dieser Änderung stehen gemischt unter „Stoff".

### Zwei Schwellwerte (beide nur für die Anzeige)

1. **Anzeigen ab Qualität je Art der Quelle** (`showEnemy`, `showContainer`, `showResource`, `showOther`, `showTheft`;
   `-1` = Aus): darunter erscheint ein Eintrag gar nicht am Fadenkreuz. Bis 0.2 eine gemeinsame Schwelle `showQuality`
   plus Schalter `hud<Art>`; beim Update werden sie zur Vorlage für alle Charaktere.
2. **Mit Namen anzeigen ab Qualität** (`nameQuality`): darunter erscheinen Items der DETAIL_Q-Kategorien in ihrer Kategorie

### Rohstoffe

Pro Quelle:
- Anzahl der Plünderungen
- Hauptrohstoff: Minimum, Maximum, Summe (→ Durchschnitt)
- Beifang: Zähler pro Kategorie (Köder, Stilmaterial, Härtungsmittel …)
- Runensteine über `ITEMTYPE_ENCHANTING_RUNE_*`

## Anzeige am Fadenkreuz

- Hook nach dem Vorbild von Votan's Fisherman: `ZO_PreHookHandler(RETICLE.interact, "OnEffectivelyShown", …)`.
  Wird nur aufgerufen, wenn der Interaktionstext sichtbar ist. Idee übernehmen, Code nicht kopieren, Votan im Kommentar danken.
- Ziel auslesen mit `GetGameCameraInteractableActionInfo()` (Vorkommen, Behälter, Leichen).
- Label an `RETICLE.interactContext` verankern.
- Im Kampf ausblenden: `EVENT_PLAYER_COMBAT_STATE` / `IsUnitInCombat("player")`.
- Lebende NPCs (`reticleover`) erst später; die Erkennung hat Lücken (siehe CompanionRapportCooldown) und im Kampf wird ohnehin ausgeblendet.

**Umsetzung (Phase 2, `WDH_Hud.lua`):**
- Statt des Hooks von Votan: `SecurePostHook(RETICLE, "TryHandlingInteraction", …)`. Läuft jedes Bild, solange kein Lootfenster offen ist;
  der Text wird nur neu gebaut, wenn sich Ziel oder Daten ändern.
- Label als Kind von `RETICLE.interact`, unter `RETICLE.additionalInfo` (Schlossstufe o. ä.) verankert → verschwindet automatisch mit der Interaktionsanzeige.
- Inhalt: Kopfzeile „12x geplündert · Ø 4 Gold", dann Einträge ab Anzeige-Schwelle, sortiert nach Qualität und Anzahl,
  je Eintrag Anzahl und Anteil der Plünderungen in %. Höchstens 6 Einträge, Rest als „+N weitere (/wdh name)".
- Befehle: `/wdh_hud` (an/aus), `/wdh_show 0-5` (Anzeige-Schwelle, Standard 1 = ab weiß).

**Lebende Ziele (vorgezogen aus Phase 5):**
- Zweites Label für `reticleover` (kein Spieler, nicht tot), nur wenn keine Interaktionsanzeige sichtbar ist.
  Aktualisiert per `SecurePostHook(RETICLE, "UpdateInteractText", …)`, Elternteil `RETICLE.control`, Position unter `RETICLE.interact`.
- Nur eindeutige Zuordnungen (Name + Zone); Sammelplünderungen (`#aoe`) werden hier nicht gezeigt.
- Im Kampf ausgeblendet; die Anzeige ist also vor allem beim Anschleichen bzw. Anvisieren aus der Distanz sichtbar.
- Befehl `/wdh_units` (an/aus).

## Einstellungsmenü und Art der Quelle

`WDH_Menu.lua` (LibAddonMenu-2.0, optional; ohne Bibliothek bleiben die Slash-Befehle). Grundsatz:
**Anzeige-Einstellungen filtern nur die Anzeige, gespeichert wird immer alles.**

Art der Quelle (`rec.type`), erkannt beim Plündern:
- `enemy`: `IsGameCameraInteractableUnitMonster()` beim Öffnen des Lootfensters bzw. beim Druck auf E
  (so ermittelt auch das Spiel den Plündersound in `ZO_PlayLootWindowSound`)
- `resource`: `GetInteractionType() == INTERACTION_HARVEST` in den 3 Sek. nach dem Druck auf E (Abfrage alle 100 ms, wie HarvestMap)
- `container`: alle übrigen Lootfenster (Truhen, Säcke, Fässer, Kisten, Rucksäcke …)
- `theft`: Quelle gehört jemandem (`isOwned` aus `GetLootTargetInfo()` bzw. `GetGameCameraInteractableActionInfo()`).
  Eigener Schlüssel `name#theft`, damit eine gestohlene „Kiste" die freien Kisten nicht verfälscht.
  Die Anzeige sucht bei einem fremden Ziel am Fadenkreuz den `#theft`-Eintrag.
- `other`: Taschendiebstahl und „Nehmen" ohne Lootfenster
- `container` ist der Rückfall und überschreibt eine einmal erkannte Art nicht. Alte Einträge ohne Art nutzen die
  niedrigste eingeschaltete Schwelle.

## Koordinaten

- **Nur für feste, seltene Quellen:** Truhen, schwere Säcke, Diebeshorte, Weltbosse.
- **Nicht** für Fässer, Kisten, Urnen, normale NPCs und Tiere (zu viele, NPCs laufen herum, wenig Nutzen).
- Keine Triangulation nötig: Votan's Fisherman trianguliert, weil Fischgründe weit weg liegen. Behälter plündert man aus 2–3 m, die eigene Position (LibGPS) reicht.
- Vorher prüfen, ob HarvestMap das schon abdeckt, um doppelte Arbeit zu vermeiden.

## Hilfsbibliotheken

- **LibSets:** Dropzonen (`GetDropZonesBySetId`) und Dropart (`GetDropMechanic`) pro Set → „ungewöhnlicher Drop" markieren, wenn ein Set hier eigentlich nicht hingehört.
- **LibAddonMenu-2.0:** Einstellungen
- **LibGPS:** nur für Phase 4
- **LibLeadDrop** (CC BY-SA 2.5, Daten von UESP): pro Antiquität die Dropzonen (`GetLeadDropZones`) und ein Hinweistext,
  woher die Spur kommt (`getLeadDropHint`, mit Quell-Link). Später nutzbar, um eigene Spurenfunde mit den UESP-Angaben
  zu vergleichen oder im Tooltip anzuzeigen. Nur zur Laufzeit abfragen, nicht mitliefern (sonst gelten Namensnennung und ShareAlike).
- **Spuren:** Im Lootfenster gibt es keine Antiquitäten-ID. `EVENT_LOOT_RECEIVED` liefert sie bei
  `lootType == LOOT_TYPE_ANTIQUITY_LEAD` im Parameter `itemId` (so machen es LootDrop und LootLog).
- **UespLog:** nicht nötig. Es ist ein Sammler, der zur UESP hochlädt, und liefert keine Item-Datenbank für das Spiel. Alle Infos kommen aus dem Itemlink (`GetItemLinkSetInfo`, `GetItemLinkItemType`, `GetItemLinkEquipType`, `GetItemLinkDisplayQuality`, `GetItemLinkFurnitureDataId`, `IsItemLinkSetCollectionPiece`).

## Testergebnisse

**01.11.2026, Vvardenfell, mit MSAL, Flächenplündern an:**
- Erfassung und Kategorien funktionieren bei Vorkommen (Holz, Erz, Runenstein), Tier und NPC-Leiche.
- Beifang wird erkannt (Kernholz, Regulus, Platinstaub, Weltliche Rune).
- `targetType` war bei **allen** Quellen 1 (Vorkommen, Tier, NPC). Der Typ unterscheidet die Quellenarten also nicht.
- Einmal kam kein `EVENT_LOOT_CLOSED`. Deshalb wird eine Sitzung jetzt auch nach 5 Sek. ohne Update
  (wenn das Lootfenster nicht sichtbar ist) und vor einem Ladebildschirm gespeichert.
- Gold war überall 0, auch beim Banditen. Jetzt wird es wie bei MSAL über `LOOT_SHARED:GetLootCurrencyInformation()` gelesen.

**01.11.2026, zweiter Test (Vvardenfell, MSAL):**
- **Gold funktioniert** über `LOOT_SHARED` (Netchgauner-Eisenhaut: 49 Gold). Die anderen Quellen hatten wirklich keins.
- **Kleintiere funktionieren** („Nehmen" → Köder).
- **Fass** lief über den Weg ohne Lootfenster (`targetType=nil`), Schwerer Sack und Trinkschlauch dagegen mit Lootfenster.
  Die Zuordnung stimmte trotzdem. Beide Wege landen im selben Eintrag, weil der Schlüssel nur der Name ist.
- „Neues Ziel ohne LOOT_CLOSED" kam wieder nach einem **Runenstein** (wie beim ersten Mal nach Rubediterz). Wird abgefangen.
- Keine Meldung „Beute ohne Lootfenster" mehr.
- Noch nicht getestet: Flächenplündern mit mehreren Leichen, Spuren, Taschendiebstahl, Set-Drops.

**01.11.2026, dritter Test (Vvardenfell, MSAL):**
- `EVENT_LOOT_RECEIVED` kommt **nach** `EVENT_LOOT_CLOSED` (MSAL schließt das Fenster, bevor der Server die Items bestätigt).
  Deshalb ist es richtig, die angebotene Liste zu zählen und nicht den Empfang. Spuren werden über denselben Weg
  nachträglich der letzten Quelle zugeordnet.
- Die Debug-Meldung „kurz nach Lootfenster" kam dadurch für jedes Item. Jetzt nur noch, wenn das Item **nicht** in der Lootliste stand.
- **Zunderfliege** (Kleintier, „Nehmen") öffnet ein Lootfenster (`targetType=1`), anders als Fässer im zweiten Test.
- Denata (blau) wird wie gewollt ab Speicher-Schwelle einzeln gespeichert.

**01.11.2026, vierter Test (Eiermine von Matus-Akin, Gruppe Grollgarde-Rüpel, Flächenplündern an):**
- Gruppe erst komplett besiegt, dann geplündert (alle Leichen dicht beieinander). Trotzdem hatte jede Leiche ein
  **eigenes** Lootfenster mit eigenem Inhalt, `AoE-Ziel=false`, `targetType=1`.
  Kein Hinweis darauf, dass Beute mehrerer Leichen in einem Fenster zusammengefasst wurde.
- Mehrere „Interaktion: Durchsuchen" ohne Lootfenster = im Kampf unterbrochene Versuche. Werden nicht gespeichert.
- Da alle Gegner gleich hießen, ist die Zuordnung hier ohnehin eindeutig.
- Offen: Wie Flächenplündern in ESO genau wirkt (ein Fenster für alle oder Beute der Nachbarn direkt ins Inventar).
  Neue Debug-Zeile „Beute während Lootfenster, aber nicht in dessen Liste" macht den zweiten Fall sichtbar.
- Nächster Test: zwei **verschiedene** Gegnertypen dicht beieinander erledigen, dann einen plündern.

**07.11.2026, Test 0.3.0-beta (deutscher Client):**
- Dunkler Anker (Alik'r-Wüste): Die Belohnungstruhe heißt „Truhe" und liefert im Lootfenster keinen Namen.
  Vor dem Fix wurde beim Nehmen nach mehr als 3 Sek. eine namenlose Plünderung begonnen und verworfen
  (Truhe selbst richtig gezählt). Nach dem Fix: nur noch ein Block „Truhe", keine „nicht gezählt"-Zeilen.
- Einstellungen je Charakter: Umstellung der 0.2-Einstellungen, eigene Werte je Charakter, Kopieren von einem
  anderen Charakter, Original bleibt unverändert – alles wie erwartet.
- Schwelle je Art: „Lila" bei Feinden blendet bei Leichen und lebenden Gegnern darunter aus, Truhen/Rohstoffe
  behalten ihre Schwelle; „Aus" blendet die Art komplett aus.
- Noch nicht im Spiel geprüft: englischer Client (Begriffe „Clothing material", „Temper", „Bait").

## Beta 0.2.0 (06.11.2026)

Veröffentlichung als Beta, weil vieles allein nicht absehbar testbar ist. Debug-Ausgabe ist ab dieser Version
standardmäßig aus (bestehende Einstellungen bleiben). Nur deutsche Texte.

**Einstellungen je Charakter (seit 0.3.0-beta):** `WDH_Saved.chars[GetCurrentCharacterId()] = { name, settings }`.
Neue Charaktere starten mit `WDH_Saved.template` (die Account-Einstellungen aus 0.2) bzw. den Standardwerten.
Account-weit bleiben nur Daten und `settings.debug`. Kopieren im Menü, Liste über `GetCharacterInfo` (gelöschte fallen heraus).

**Todos nach der Beta:**
- [ ] **Datenbanken extern zusammenführen** (ähnlich HarvestMapData): Skript außerhalb des Spiels, Ergebnis als
      „Gemeinschaftsdaten" getrennt von den eigenen Daten. Hürde: Quellen sind über den Namen gespeichert (sprachabhängig).
      Ausgearbeitet im Abschnitt „Synchronisation (Gemeinschaftsdaten)“.
- [ ] **Anzeige feiner steuern**, z. B. für Rohstoffe Minimum–Maximum pro Plünderung statt Gesamtmenge
      (`min`/`max` werden seit Phase 1 je Kategorie und Item gespeichert). Entspricht Phase 3.
- [ ] **Heatmap** für bestimmte Rohstoffe/Set-Items zum Farmen. Braucht Positionen (Phase 4) zumindest grob,
      z. B. pro Karte in Raster-Zellen statt exakter Koordinaten.
- [x] Englische Texte (`lang/en.lua` als Standard, `lang/de.lua` überschreibt; Manifest mit `$(language)`), seit 0.3.0-beta.

**Ideen für später:**
- Normal/Veteran in Verliesen und Prüfungen unterscheiden (`GetCurrentZoneDungeonDifficulty()`), gleiche Zonen-ID.
- Statistiken teilen: Datei tauschen + Skript zum Zusammenführen als „Gemeinschaftsdaten" (getrennt von eigenen Daten).
  Hürde: Quellen sind über den Namen gespeichert, also sprachabhängig. Server wie bei HarvestMapData nur bei vielen Nutzern.

## Synchronisation (Gemeinschaftsdaten)

Stand: 24.11.2026, Konzept, noch nichts umgesetzt.

**Ziel:** Die Statistiken vieler Spieler zusammenführen. Jeder sieht am Fadenkreuz zusätzlich zu den eigenen
Zahlen die „Gemeinschaftsdaten“ – mit viel mehr Plünderungen, also verlässlicheren Prozenten.

### Rahmenbedingungen

- **Addons haben keinen Netzzugriff.** Austausch nur über Dateien: Das Spiel schreibt die SavedVariables beim
  Ausloggen, bei `/reloadui` und beim normalen Beenden (nicht bei Absturz). Daten ins Spiel kommen nur als Lua-Datei
  eines Addons, gelesen beim Laden.
- **Eigene Daten bleiben getrennt.** Gemeinschaftsdaten werden nie in `WhatDropsHere_Saved` gemischt, sondern liegen
  in einem eigenen Daten-Addon. Die Anzeige wählt: eigene / Gemeinschaft / beides.
- **Alle Zähler sind addierbar:** `loots`, `gold`, `n`, `hits`, `q[...]`, `slots[...]`, `digs[...]` werden summiert,
  `min`/`max` als Minimum/Maximum übernommen. Prozente (`hits / loots`) ergeben sich danach neu.
- **Item-, Set-, Antiquitäten- und Zonen-IDs sind sprachunabhängig.** Problem sind nur die Quellen-Schlüssel (Name).

### Bausteine

```
Spiel (SavedVariables)          Website / Server                 Du (Merge auf Befehl)          Minion
WhatDropsHere.lua  ──Upload──▶  nimmt an, prüft, speichert  ──▶  merge-Skript: alle Stände  ──▶  WhatDropsHereData
(im Browser bereinigt)          je anonymer ID den letzten      zusammenführen, Daten-Addon     auf ESOUI, alle
                                Stand                           erzeugen                        bekommen das Update
```

1. **Upload-Seite (Website, kein .exe).** Datei `SavedVariables/WhatDropsHere.lua` per Drag & Drop. Im Browser:
   Lua-Tabelle lesen, **bereinigen** (nur `zones` je Server; kein @Account, keine Charakternamen, keine Einstellungen),
   Vorschau „das wird gesendet“, Zustimmung, senden. Läuft ohne Installation, auch auf Mac/Linux.
   Eine .exe hätte Nachteile: SmartScreen-Warnung, Virenscanner-Fehlalarme ohne Code-Signatur, nur Windows.
2. **Server.** Nimmt Uploads an, prüft Format und Plausibilität, speichert **je Beitragender-ID den letzten Stand**
   (neuer Upload ersetzt den alten → keine Doppelzählung). Gibt nichts öffentlich aus außer den fertigen Daten.
   Kandidat: Cloudflare Workers + R2/D1 (kostenlose Stufe reicht für den Anfang), alternativ kleiner VPS.
3. **Merge-Skript (Python, bei dir, auf Befehl).** Lädt alle Stände, übersetzt Quellen-Schlüssel (siehe unten),
   summiert, filtert Ausreißer, schreibt `WhatDropsHereData/Data.lua` + Manifest, baut das ZIP.
4. **Verteilung über ESOUI/Minion.** Du lädst `WhatDropsHereData` hoch, Minion aktualisiert es bei allen.
   Kein eigener Download-Weg nötig (so verteilt auch HarvestMapData seine Daten).
5. **Addon.** Liest `WhatDropsHereData` (optionale Abhängigkeit), zeigt Gemeinschaftsdaten am Fadenkreuz und in `/wdh`.
   Wenn das Daten-Addon fehlt, ändert sich nichts.

Ein eigenes Client-Tool (automatisch hochladen und herunterladen, wie der TTC-Client) erst, wenn sich die Website bewährt hat.

### Beitragender-ID (gegen Doppelzählung)

- Zufällige ID, einmal vom Addon erzeugt und in den SavedVariables gespeichert (`SV.contributorId`, je Server und Account).
  Kein Bezug zum @Account. Das Addon kann keinen echten Zufall aus dem Netz holen, aber `GetTimeStamp()`,
  `GetGameTimeMilliseconds()` und `math.random` reichen für eine eindeutige ID.
- Der Server ersetzt bei jedem Upload den Stand dieser ID. Wer die SavedVariables löscht, bekommt eine neue ID;
  sein alter Stand zählt weiter, bis er verfällt (z. B. ohne Upload seit 12 Monaten) oder auf Wunsch gelöscht wird.
- Löschwunsch: Die Upload-Seite zeigt die ID; mit ihr lässt sich der eigene Beitrag löschen.

### Sprachabhängige Quellen-Schlüssel (die wichtigste Entscheidung)

Quellen werden unter ihrem Namen in der Client-Sprache gespeichert („runenstein“ / „runestone“). ESO liefert für
Vorkommen, Behälter und Leichen keine sprachunabhängige Kennung (`GetLootTargetInfo`, `GetGameCameraInteractableActionInfo`
und `GetUnitName` geben nur Text).

Möglichkeiten:
- **A. Je Sprache getrennt zusammenführen.** Einfach und sofort machbar; Gemeinschaftsdaten je Client-Sprache.
  Nachteil: kleinere Töpfe, deutsche Spieler sehen keine Daten englischer Spieler.
- **B. Übersetzen beim Merge über die Sprachdateien des Spiels.** Die `.lang`-Dateien (aus den Spieldaten, z. B. mit
  EsoExtractData; daraus baut auch LibMultilingualName seine Tabellen) enthalten jeden Text mit derselben ID in allen
  Sprachen. Das Merge-Skript ordnet „Runenstein“ (de) und „Runestone“ (en) derselben Text-ID zu und führt beide zusammen.
  Das Daten-Addon liefert die Namen je Sprache mit, damit es im Spiel über den Namen in der Client-Sprache sucht.
  Risiken: ein Text kann zu mehreren IDs gehören (gleicher deutscher Name, verschiedene englische), Geschlechts-Endungen
  (`^n`, `^f`) müssen gleich normalisiert werden wie im Addon. Nicht zuordenbare Namen bleiben in ihrer Sprache (wie A).
- **C. Eigene Zuordnungstabelle** von Hand bzw. aus Beiträgen. Zu viel Pflege.

**Empfehlung:** Mit **A** starten, **B** als Ausbau. Dafür muss das Addon **ab sofort die Client-Sprache mitspeichern**
(`GetCVar("language.2")`, je Quelle als `rec.lang` bei der Anlage, bzw. je Upload). Das ist additiv und sollte vor 1.0
kommen, damit vorhandene Daten zugeordnet werden können. Altdaten ohne Sprache: beim Upload die aktuelle Client-Sprache
annehmen (passt fast immer).

### Datenschutz

- Gesendet werden nur Spieldaten: Zonen, Quellennamen, Item-IDs, Zähler. **Nicht** gesendet: @Account, Charakternamen,
  Charakter-IDs, Einstellungen. Das Bereinigen passiert im Browser vor dem Senden; die Vorschau zeigt es.
- Upload nur nach ausdrücklicher Zustimmung (Häkchen), kurzer Datenschutzhinweis auf der Seite. Server-Logs ohne IP
  bzw. nur kurz. Für eine öffentliche Website in Deutschland voraussichtlich Impressum und Datenschutzerklärung nötig.
- Die Zeitstempel (`rec.last`) verraten Spielzeiten; beim Upload weglassen oder auf den Tag runden.

### Datenqualität und Missbrauch

- Formatprüfung auf dem Server (Struktur, Typen, Größenlimit je Upload).
- Plausibilität im Merge: unbekannte Item-IDs verwerfen, Mengen je Plünderung begrenzen (z. B. `n / loots` > 50 →
  verdächtig), `hits` ≤ `loots`.
- Ausreißer: Beiträge, die stark vom Rest abweichen, mit weniger Gewicht oder gar nicht übernehmen; Quelle erst ab
  mehreren Beitragenden zeigen (z. B. ≥ 3).
- Begrenzung der Uploads je ID und Tag.

### Versionen und Formate

- `uploadVersion` im Upload, `dataVersion` im Daten-Addon. Das Addon zeigt Gemeinschaftsdaten nur, wenn es deren
  `dataVersion` kennt.
- `SAVED_VERSION` der Beitragenden mitsenden; das Merge-Skript wendet dieselben Migrationen an wie das Addon
  (z. B. herumliegende Gegenstände, Datenversion 3).
- Spiel-Patches können Item-IDs und Namen ändern; Daten je Spiel-API-Version mitführen (`GetAPIVersion()`),
  alte Beiträge nach großen Patches ggf. abwerten.

### Größe

- Eigene SavedVariables heute ~0,5 MB. Gemeinschaftsdaten könnten mehrere MB groß werden. Ladezeit und Speicher
  beim Login beachten: nur Zähler, keine Itemlinks, Kategorien/Namen per ID; ggf. je Zone eine eigene Tabelle, die
  erst beim Betreten gebraucht wird (die Datei wird trotzdem ganz geladen).

### Reihenfolge

1. ✅ **Addon vorbereiten** (umgesetzt 24.11.2026, unveröffentlicht): `rec.lang` bei neuen Quellen, `SV.lang`
   (Sprache des letzten Logins) und `SV.contributorId` (bleibt auch bei `/wdh_reset`). Additiv, keine Migration.
2. **Merge-Skript lokal** mit deinen eigenen Daten (EU + NA, mehrere Accounts) als Testfall; Format von
   `WhatDropsHereData` festlegen; Anzeige „Gemeinschaft“ im Addon.
3. **Upload-Seite + Server** (minimal), erst mit Testern aus der Gilde.
4. **Erstes `WhatDropsHereData` auf ESOUI.**
5. **Ausbau B** (Übersetzung über Sprachdateien), Plausibilitätsregeln nach den ersten echten Daten schärfen.

### Offene Fragen

- [ ] Server: Cloudflare Workers oder VPS? Domain? Wer betreibt es langfristig?
- [ ] Rechtliches: Impressum/Datenschutzerklärung für die Upload-Seite; ESOUI- und ZOS-Regeln für externe Dienste prüfen
      (Lesen der SavedVariables durch externe Tools ist üblich: TTC, Master Merchant, HarvestMap).
- [ ] Sprachdateien (Variante B): Wie kommt das Merge-Skript an die `.lang`-Dateien aller Sprachen, und dürfen
      daraus abgeleitete Namen im Daten-Addon verteilt werden?
- [ ] Ab wie vielen Beitragenden wird eine Quelle angezeigt?
- [ ] Gemeinschaftsdaten auch in `/wdh` und der Zonenliste, oder nur am Fadenkreuz?

## Vor Version 1.0: Datenmodell festlegen

**Grundsatz:** Nach der Beta darf sich die Bedeutung gespeicherter Daten nicht mehr ändern. Was danach kommt,
muss **additiv** sein (neue Felder, neue Auswertungen). Alles, was bestimmt, *welcher Quelle* eine Plünderung
zugeordnet wird, muss deshalb in der Beta entschieden werden. Bis dahin steht in Beschreibung und README,
dass ein Update das Löschen aller Daten empfehlen kann. Jede solche Änderung steht deutlich im CHANGELOG.

Was sich nachträglich korrigieren lässt und was nicht:
- **Korrigierbar (Migration über `SAVED_VERSION`):** Kategorie eines Items. Jedes Item ist mit Item-ID gespeichert,
  `CAT.Classify` lässt sich aus der ID neu berechnen (Kategorie, Set, Platz). Auch Anzeige-Regeln sind frei änderbar.
- **Nicht korrigierbar:** alles, was beim Plündern nicht gespeichert wurde. Zuordnung zur Quelle (Schlüssel = Name),
  Art der Quelle (`rec.type`), Zone, Schwierigkeit, Position. Gemischte Einträge lassen sich nicht mehr trennen.
  Ein späteres Auftrennen geht nur mit Genauigkeitsverlust (alte Daten bleiben gemischt oder werden verworfen).

Offene Entscheidungen (vor 1.0):
- [ ] **Kleintiere mit „Einfangen"** (Fleischfliegen): öffnen ein Lootfenster und gelten als Monster → `enemy`.
      Sollen `other` sein. Erkennung prüfen (Aktion, Unit-Typ, Lootfenster-Ziel).
- [x] **Truhen am Dunklen Anker / Weltereignissen** vs. gewöhnliche Truhen (04.12.2026): Verschlossene Truhen
      („Aufschließen“, `ADDITIONAL_INTERACT_INFO_LOCKED`, Kontext = Schloss 1 einfach … 4 meisterhaft, im Spiel
      geprüft) bekommen den Schlüssel `truhe#lock<n>`. Unverschlossene Truhen („Benutzen“, `Info=0`, z. B. am Dunklen
      Anker in Grünschatten) bleiben `truhe`. Alte gemischte Einträge `truhe`/`chest` werden gelöscht (Datenversion 4).
      Schatzkarten-Truhen heißen „Versteckter Schatz“ und sind dadurch eigene Quellen.
      Erneut geöffnete geknackte Truhe: „Benutzen“ ohne Schloss, wird über die Reste erkannt.
- [ ] **Normal / Veteran** in Verliesen und Prüfungen: gleiche Zonen-ID. `GetCurrentZoneDungeonDifficulty()` mitspeichern?
- [ ] **Position für die Heatmap:** muss ab dem ersten Tag mitgespeichert werden, sonst gibt es nur Daten ab Einführung
      (kein Fehler, aber keine Historie). Grobes Raster pro Karte reicht, Größe der SavedVariables beachten.
- [x] **Speicherort je Server und Account** (11.11.2026, ESOUI-Prüfung durch Baertram): `WhatDropsHere_Saved[GetWorldName()][GetDisplayName()]`,
      vorher `WDH_Saved` für alle. Übernahme der Altdaten durch den ersten Account nach dem Update (0.3.1).
      **Vor 1.0:** `WDH_Saved` aus `## SavedVariables` im Manifest streichen.
- [ ] **Sprachabhängige Schlüssel:** Quellen über den Namen in der Client-Sprache. Für das Zusammenführen mehrerer
      Spieler ein Problem; ESO hat keine sprachunabhängige Kennung. Entscheidung siehe „Synchronisation“:
      Schlüssel bleibt der Name, dazu **Client-Sprache je Quelle speichern** (`rec.lang`), Übersetzung erst beim Merge.
- [ ] **Sammelplünderung (`#aoe`):** bisher im Spiel nie beobachtet. Schlüssel beibehalten oder streichen?
- [x] **Herumliegende Gegenstände** (08.11.2026): frei → nicht speichern, gestohlen → Sammeleintrag je Zone.
      Umgesetzt in 0.3.1 mit Migration (Datenversion 3). Offen: Gibt es freie Einzelstücke, die keine Waffe/Rüstung
      sind und anders heißen als die Quelle (z. B. Tränke in Verliesen)? Die blieben eigene Quellen.



- [x] Ist die Lootliste vollständig lesbar, wenn MSAL bzw. Smarter AutoLoot im selben Event schon `LootItemById()` aufgerufen hat?
  Meist ja (LootItemById ist eine Anfrage an den Server). **Aber:** MSAL meldet seinen LOOT_UPDATED-Handler bei
  jeder Entsorgung ab und wieder an, die Reihenfolge der Handler ist danach zufällig. Läuft MSAL zuerst und ruft
  `EndLooting()`, finden wir ein leeres Fenster ohne Ziel (`targetType=0`, keine Items, Gold 0). Seit 0.3.0-beta:
  solche Sitzungen warten 2 Sek. und zählen Items aus LOOT_RECEIVED und Gold aus EVENT_MONEY_UPDATE (Grund LOOT).
  Beobachtet 07.11.2026 bei „Schwerer Sack" und „Fleischfliegen" (Einfangen) in der Alik'r-Wüste.
- [ ] Welchen Namen liefert `GetLootTargetInfo()` bei einer Sammelplünderung (AoE-Loot)? Den der angeklickten Leiche?
- [ ] Gibt es bei AoE-Loot irgendeinen Hinweis, wie viele Leichen beteiligt waren?
- [ ] Fadenkreuz: Erscheint die Anzeige bei Vorkommen, Behältern, Leichen und Kleintieren? Passt die Position, stört sie?
- [ ] Art der Quelle: Stimmt `Art=` im Debug für Leichen (enemy), Vorkommen und Runensteine (resource), Truhen/Säcke (container)?
      Wohin fallen Kleintiere mit Lootfenster (Zunderfliege)?
- [ ] Taschendiebstahl noch nicht getestet.
- [ ] Diebstahl aus fremden Behältern: Erscheint `[Diebstahl]` bzw. `Art=theft`? Auch beim Stehlen einzelner Gegenstände ohne Lootfenster?
- [x] Erneut geöffnete Quelle: Bleiben die `lootId`s beim zweiten Öffnen gleich? Nein (04.12.2026), Erkennung über die Reste.
- [ ] Lebende Ziele: Erscheint die Anzeige beim Anvisieren? Welche Gegner werden nicht erkannt (vgl. CompanionRapportCooldown)?
- [ ] Fadenkreuz: Stimmt der Name am Fadenkreuz mit dem Namen im Lootfenster überein (z. B. bei Leichen)?
- [ ] **Rucksack** („Nehmen") wurde nicht erfasst. Vermutung: Lootfenster ohne Namen der Quelle → Sitzung wurde stillschweigend verworfen.
      Jetzt: Rückfall auf den Namen der letzten Interaktion, dazu Debug-Zeilen „Interaktion: …", „ohne Namen verworfen", „kurz nach Lootfenster".
- [ ] Kleintiere: Wird die Beute nach „Nehmen" dem richtigen Tier zugeordnet? Wie heißt die Quelle (Tiername)?
- [ ] Bleibt die Meldung „Beute ohne Lootfenster" danach noch für etwas anderes als Quest- oder Belohnungs-Items?
- [x] Gibt es `INTERACT_TARGET_TYPE_AOE_LOOT`? Ja, laut ESOUIDocumentation (API 101051). Im Spiel noch mit mehreren Leichen prüfen.
- [x] Kommt `EVENT_LOOT_RECEIVED` noch während das Lootfenster offen ist oder erst danach? Mit MSAL erst danach.
      Alternative laut API-Doku: `GetLootAntiquityLeadId(lootId)` liefert die ID direkt im Lootfenster.
- [x] `GetLootCurrency(CURT_MONEY)` liefert `unownedCurrency, ownedCurrency` (API-Doku). Trotzdem war Gold im Test 0 → jetzt über `LOOT_SHARED`; im Spiel prüfen.
- [ ] Feuert `EVENT_LOOT_UPDATED` auch beim eingebauten Auto-Loot (ohne Addon)?
- [ ] Wie heißen Leichen am Fadenkreuz („Durchsuchen" + Name)? Gleicht der Name dem Lootfenster?
- [ ] Wie verhalten sich Taschendiebstahl, Diebeshorte und Safes?
- [ ] Wo trennt man „seltene" von „normalen" Materialien sauber über Itemtyp / Specialized Itemtype?

## Reihenfolge

1. Beute erfassen und kategorisieren, Name + Zone als Schlüssel, Debug-Ausgabe im Chat
2. Anzeige am Fadenkreuz für Vorkommen, Behälter und Leichen, Ausblenden im Kampf, Qualitätsschwellen
3. Mengenstatistik für Rohstoffe und Beifang
4. Koordinaten für feste Quellen, nur falls HarvestMap das nicht abdeckt
5. Später: lebende NPCs, Taschendiebstahl je NPC-Typ
