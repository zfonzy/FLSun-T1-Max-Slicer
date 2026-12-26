# Vitesses FLSUN T1 / T1 Max — valeurs du profil et specs constructeur

Toutes les valeurs ci-dessous sont **relevées dans les fichiers livrés** par le
paquet (`/usr/share/flsun-t1-max-slicer/profils/`) et confrontées aux
caractéristiques publiées de la machine.

## 1. Vitesses d'impression (profil `impression/FLSUN T1 Max.ini`)

| Réglage | Clé du profil | Valeur | Rôle |
|---|---|---:|---|
| Contour externe | `external_perimeter_speed` | **300 mm/s** | paroi visible |
| Périmètres | `perimeter_speed` | **400 mm/s** | parois internes |
| Petit périmètre | `small_perimeter_speed` | 100 % | hérite du périmètre |
| Remplissage | `infill_speed` | **700 mm/s** | remplissage interne |
| Remplissage plein | `solid_infill_speed` | **400 mm/s** | couches pleines |
| Dessus | `top_solid_infill_speed` | **300 mm/s** | dernières couches |
| Première couche | `first_layer_speed` | **80 mm/s** | accroche |
| Déplacement | `travel_speed` | **1000 mm/s** | sans extrusion |
| Ponts | `bridge_speed` | **80 mm/s** | portées dans le vide |
| Remplissage de vide | `gap_fill_speed` | 150 mm/s | comblement |
| Support | `support_material_speed` | 400 mm/s | supports |
| Repassage | `ironing_speed` | 15 mm/s | lissage de surface |
| Plafond général | `max_print_speed` | **1000 mm/s** | aucune vitesse ne le dépasse |
| Débit volumétrique | `max_volumetric_speed` | **52 mm³/s** | buse 0,4 standard |

## 2. Accélérations (même fichier)

| Réglage | Clé | Valeur |
|---|---|---:|
| Par défaut | `default_acceleration` | 5000 mm/s² |
| Contour externe | `external_perimeter_acceleration` | 6000 mm/s² |
| Périmètres | `perimeter_acceleration` | 9000 mm/s² |
| Remplissage | `infill_acceleration` | **13 000 mm/s²** (max du profil) |
| Déplacement | `travel_acceleration` | 10 000 mm/s² |
| Décélération | `set_deceleration_acceleration` | 6000 mm/s² |

## 3. Vitesse dans les coins

`external_perimeters_corner_velocity`, `perimeters_corner_velocity`,
`infill_corner_velocity`, `solid_infill_corner_velocity`,
`top_solid_infill_corner_velocity`, `bridge_corner_velocity` = **5** partout,
ce qui émet `M205 X5` — identique à `square_corner_velocity: 5` du
`printer.cfg`. Une valeur plus haute (150, 300, 800) rendrait les virages
brusques et dégraderait la qualité.

## 4. Limites machine du profil (`machine/FLSUN T1 Max.ini`) vs firmware

| Limite | Profil (slicer) | Klipper (`printer.cfg`) |
|---|---:|---:|
| Vitesse max X/Y | 1200 mm/s | `max_velocity: 1200` |
| Vitesse max Z | 1000 mm/s | `max_z_velocity: 1000` |
| Accélération X/Y | 40 000 mm/s² | `max_accel: 40000` |
| Accélération extrusion | 13 000 mm/s² | — |
| Accélération déplacement | 10 000 mm/s² | — |
| Accélération rétraction | 5000 mm/s² | — |
| Jerk X/Y | 5 | `square_corner_velocity: 5` |
| `machine_limits_usage` | `time_estimate_only` | — (G-code non bridé) |

## 5. Specs constructeur (fiches publiées)

| Caractéristique | T1 / T1-U | T1 Max |
|---|---:|---:|
| Vitesse d'impression max | 1000 mm/s | 1000 mm/s |
| Accélération max | 30 000 mm/s² | 30 000 mm/s² |
| Débit buse | 90 mm³/s | **52 mm³/s** (buse standard), 90 en « high flow » |
| Volume utile | ⌀260 × 330 mm | ⌀300 × 297 mm |
| Buse | 0,4 mm, 300 °C | 0,4 mm, 300 °C |
| Plateau | 110 °C | 100 °C |
| Hauteur de couche | 0,1 – 0,4 mm | 0,1 – 0,35 mm |

Sources : fiches T1 et T1 Max de *Les Imprimantes 3D.fr* (comparateur FLSUN),
recoupées avec les valeurs du firmware de la machine.

## 6. Conclusion

Le profil reste **sous** les plafonds constructeur : 1000 mm/s au maximum
(travel et `max_print_speed`) pour 1000 mm/s annoncés, 13 000 mm/s² pour
30 000 mm/s² annoncés. Le débit est limité à 52 mm³/s, soit la buse standard ;
avec une buse « high flow », passer `max_volumetric_speed` à 90.

À 0,45 mm de largeur et 0,2 mm de couche, 700 mm/s représentent 63 mm³/s : la
limite de 52 mm³/s est donc atteinte avant la vitesse, c'est elle qui règle le
débit réel.
