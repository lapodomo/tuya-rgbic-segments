# Tuya RGBIC Segments

Experimentele Home Assistant-service voor LSC 10m smartledstrip 2026 (action)  Tuya RGBIC-strip met 20 segmenten.
Geen algemene ondersteuning voor alle Tuya RGBIC-strips.

## Vereisten

- Een werkend apparaat in [make-all/tuya-local](https://github.com/make-all/tuya-local).
- Het passende deviceprofiel moet de benodigde DP's bevatten.
- DP 103 voor segmentcommando's; DP 20/21 voor de normale route; DP 22/23 voor wit.
- Gebruikt interne Tuya Local-attributen; toekomstige updates kunnen compatibiliteit breken.

## Installatie

1. Kopieer `custom_components/tuya_rgbic_segments` naar dezelfde map onder je Home Assistant-configuratiemap.
2. Voeg aan `configuration.yaml` toe (als dit nog niet bestaat):

```yaml
tuya_rgbic_segments:
```

3. Herstart Home Assistant.
4. Gebruik `tuya_rgbic_segments.set_segments` bij Ontwikkelaarstools → Acties.

Geen HACS-installatie of configuratiewizard inbegrepen.

## Gekozen segmenten groen, achtergrond ongemoeid

De strip moet vooraf aanstaan met de gewenste achtergrond.

```yaml
action: tuya_rgbic_segments.set_segments
data:
  entity_id: light.keuken_keuken_strip
  segments: [3, 4]
  hue: 120
  saturation: 100
  brightness: 100
  preserve_background: true
```

## Alleen gekozen segmenten uit

```yaml
action: tuya_rgbic_segments.set_segments
data:
  entity_id: light.keuken_keuken_strip
  segments: [3, 4]
  erase: true
  preserve_background: true
```

## Eenmalig warmwit met groene segmenten instellen

```yaml
action: tuya_rgbic_segments.set_segments
data:
  entity_id: light.keuken_keuken_strip
  segments: [3, 4]
  hue: 120
  saturation: 100
  brightness: 100
  background_mode: white
  background_brightness: 70
  background_temperature: 0
```

Deze witroute schrijft eerst de hele strip wit, daarna de gekozen segmenten.
Gebruik deze route niet herhaaldelijk om te knipperen; gebruik daarvoor preserve_background.
De gemeten temperatuurschaal is 0 = warm, 1000 = koud; dit zijn geen kelvinwaarden.

## Segmenten wit, elk met een eigen kleurtemperatuur

Met `mode: white` krijgen de gekozen segmenten wit van de witte LED's (warm/koud), met een eigen helderheid en
kleurtemperatuur. De rest van de strip blijft zoals hij is, dus twee aanroepen geven bijvoorbeeld de ene helft warm
wit en de andere helft koud wit.

```yaml
action: tuya_rgbic_segments.set_segments
data:
  entity_id: light.keuken_keuken_strip
  segments: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
  mode: white
  brightness: 40
  temperature: 1000
  preserve_background: true
```

Dit stuurt één bericht voor alle gekozen segmenten. `mode: white` werkt met `preserve_background: true` of
`background_mode: white`.

## Alle segmenten in één bericht

Met `grouped: true` gaan alle gekozen segmenten (kleur of `erase`) in één DP 103-bericht in plaats van één per
segment. Dat is veel sneller en voorkomt tussenstanden.

## DP 103-formaat

DP 103 is Tuya's `paint_colour_1`. De formatter staat in Tuya's eigen paneelcode:
[Tuya-Community/tuya-ray-materials](https://github.com/Tuya-Community/tuya-ray-materials),
`template/LampStringLightTemplate/src/devices/protocols/paintColour1.ts`. Alle getallen big-endian.

| Byte(s) | Betekenis |
|---|---|
| 0 | versie, `00` |
| 1 | modus: `00` wit, `01` kleur, `02` kleurkaart, `03` combinatie (kleur per segment, `full_pattern`) |
| 2 | effect, `00` |
| 3 | aantal segmenten, `14` (20) |
| 4 | penseel: `00` hele strip, `01` gekozen segmenten, `02` gum (gekozen segmenten uit); bij modus `03` het combinatietype |
| kleur | tint (2 B, 0–360), verzadiging (2 B, 0–1000), helderheid (2 B, 0–1000) |
| wit | helderheid (2 B, 10–1000), kleurtemperatuur (2 B, 0 warm – 1000 koud), en `00 00` als er segmenten volgen |
| segmenten | `0x80 + aantal`, dan de segmentnummers (1–20) |

- Wit op gekozen segmenten werkt alleen met de twee opvulbytes `00 00` na helderheid en temperatuur. Zonder die bytes
  leest de strip de segmentlijst verkeerd en verandert hij één of twee willekeurige segmenten plus het wit van de hele
  strip.
- Een kleurkaart-bericht (`02`) laat de niet-gekozen segmenten ongemoeid, ook als die wit zijn. Een kleur-bericht
  (`01`) doet dat niet.

Getest op dezelfde LSC 10m-strip (Action, 20 segmenten, protocol 3.5) via LocalTuya: wit per segment (warm/koud en
verschillende helderheid tegelijk), kleurkaart en gum met een segmentlijst in één bericht. De encoders geven
byte voor byte dezelfde berichten.

## Beperkingen

- `preserve_background: true` stuurt alleen DP 103, zonder extra pauze tussen segmenten.
- Zonder `grouped: true` worden segmenten afzonderlijk en opeenvolgend verstuurd.
- Achtergrondbehoud door de firmware en betrouwbare verwerking zonder pauze moeten lokaal worden getest.
- `preserve_background` kan niet samen met `clear_others: true` of `full_pattern`.
- RGB `full_pattern` vereist `clear_others: true`, overschrijft alle segmenten en schakelt naar colour.
- RGB full_pattern behoudt geen echte witte achtergrond; die route gaf op onze strip een paarse achtergrond.
- In de individuele RGB-route wist clear_others de niet-geselecteerde segmenten; RGB-achtergrondvelden worden daar niet gebruikt.
- Niet getest op andere apparaten; witte achtergrondhelderheid 0 is niet bevestigd.
- Geen device-YAML, local key, device ID of andere credentials inbegrepen.

## Bestanden

- `__init__.py`: service en pakketopbouw.
- `manifest.json`: integratiegegevens en afhankelijkheid van Tuya Local.
- `services.yaml`: velden voor de service-interface.

De pakketopbouw komt uit de besproken lokale tests. Dit is geen officiële Tuya Local-uitbreiding.
