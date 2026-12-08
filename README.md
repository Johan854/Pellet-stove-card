# Pellet Stove Card (FR)

Carte Home Assistant pour **poêle à granulés** (ex. Boston – Stuff Pellet Italia) : flamme animée, température, consigne réglable, marche/arrêt et capteurs associés. Style verre, thème clair/sombre automatique, éditeur visuel, textes en français.

## Installation (HACS)
HACS → ⋮ → Dépôts personnalisés → URL de ce dépôt, catégorie **Tableau de bord** → installer → recharger la page.

## Configuration
Tout se règle dans l'éditeur visuel, ou en YAML :

```yaml
type: custom:pellet-stove-card
entity: climate.poele
name: Poêle du salon
image: /local/poele.png        # facultatif : votre photo (dossier /config/www/)
image_mode: background         # background (photo en fond + dessin animé) | replace
image_opacity: 0.35
status_entity: sensor.poele_status   # statut traduit en français
status_map:                          # traductions personnalisées (facultatif)
  load pellet: Chargement pellet
power_entity: input_number.poele_puissance   # puissance de 1 à 5
power_real_entity: sensor.maison_real_power
power_min: 1
power_max: 5
pellet_entity: sensor.niveau_granules
info_entities:                 # capteurs renommables
  - entity: sensor.maison_smoke_temperature
    name: Température de fumées
    icon: mdi:smoke
  - entity: sensor.maison_air_temperature
    name: Température de l'air
theme: auto                    # auto | light | dark
```

| Option | Description |
|---|---|
| `entity` | Entité `climate` du poêle (obligatoire) |
| `name` | Nom affiché |
| `image` | Photo du poêle (facultative) |
| `image_mode` | `background` : photo en grand à droite, estompée, derrière les valeurs, comme sur les cartes électroménager (défaut) · `replace` : la photo remplace le dessin |
| `image_opacity` | Opacité de la photo de fond |
| `image_on` | Image du poêle allumé (ex. une image animée `.webp`), affichée à la place du dessin quand la flamme brûle |
| `image_off` | Image du poêle éteint, affichée à la place du dessin le reste du temps |
| `status_entity` | Entité dont l'état est traduit en français (`load pellet` → Chargement pellet, `flame light` → Flamme allumée, `work` → Travail, `cleaning final` → Nettoyage final, `ext`/`extinguish` → Extinction…) ; la flamme suit le statut |
| `status_map` | Vos propres traductions (`état: libellé`), prioritaires sur les traductions intégrées |
| `power_entity` | `input_number` ou `number` de puissance : boutons 1 à 5 |
| `power_real_entity` | Lecture de la puissance réelle (affichée sous le réglage) |
| `power_min` / `power_max` | Bornes des boutons de puissance (1 et 5 par défaut) |
| `pellet_entity` | Niveau de granulés en % (barre colorée) |
| `info_entities` | Capteurs affichés en tuiles (clic = historique), avec `entity`, `name` (nom affiché) et `icon` facultatifs ; une simple liste d'entités reste acceptée |
| `temp_step` | Pas de la consigne (0 = automatique) |
| `show_controls` | Boutons marche/arrêt et consigne |
| `theme` | `auto`, `light`, `dark` |

Le bouton marche/arrêt demande une confirmation. Licence MIT.

## Apparence : nuance de couleur

Dans l'éditeur visuel, à côté du thème :

| Option | Valeurs |
|---|---|
| `nuance` | `theme` (par défaut), `braise`, `ocean`, `lagon`, `foret`, `lavande`, `framboise`, `ambre`, `ardoise`, `perso` |
| `nuance_perso` | Couleur au choix (sélecteur de couleur), utilisée avec `nuance: perso` |
| `intensite` | De `0` (neutre) à `2` (très coloré), `1` par défaut |

La nuance teinte le dégradé de fond (et la couleur d'accent quand la carte en a une). Les couleurs d'état (vert, orange, rouge…) ne changent pas.

**Une seule nuance pour toutes les cartes Johan854** : laisse `nuance: theme` et ajoute à ton thème Home Assistant :

```yaml
carte-nuance: "#2f8fd8"
```

Sans cette ligne, `nuance: theme` garde les couleurs d'origine de la carte.

## Historique des versions

- **1.1.0** : nuance de couleur au choix (8 nuances, couleur personnalisée, intensité, ou nuance commune via `carte-nuance` dans le thème).

## Compteur de sacs de granulés (v1.4.0)

Affiche le compteur de granulés (m³), le nombre de sacs et le poids estimé, avec un bouton **Ajouter un sac** qui demande une confirmation avant d'appuyer sur ton bouton.

```yaml
bag_button_entity: input_button.ajout_de_granules
bag_counter_entity: sensor.sac_granules
bag_volume: 0.0224   # m³ par sac
bag_kg: 15           # kg par sac
```

Le bouton est pressé avec `input_button.press` (ou `button.press`) ; c'est ton compteur qui s'incrémente, la carte ne modifie aucune valeur elle-même.

## Images du poêle allumé / éteint (v1.5.0)

Remplace le dessin animé par tes propres images, choisies selon l'état de la flamme (fondu enchaîné entre les deux). Une image animée (WebP ou GIF) reste fluide : elle n'est pas rechargée à chaque mise à jour des capteurs.

```yaml
image_on: /local/poele_anime.webp   # flamme allumée
image_off: /local/poele_eteint.png  # poêle éteint ou en attente
```

Place les fichiers dans `/config/www/`. Avec une seule des deux images, elle sert dans les deux cas. Des images à fond transparent (PNG, WebP) se fondent dans la carte, en thème clair comme sombre.

## Image pendant le chargement des granulés (v1.6.0)

Avec une entité de statut (`status_entity`), la carte peut afficher une troisième image pendant le chargement des granulés (statut « load pellet », « CHARGE PELLET » et équivalents) :

```yaml
image_on: /local/poele_anime.webp
image_off: /local/poele_eteint.png
image_loading: /local/poele_chargement.webp   # granulés qui tombent dans le creuset
# image_loading_states: ["load pellet"]       # facultatif : statuts qui affichent cette image
```

## Image pendant le nettoyage final (v1.7.0)

```yaml
image_cleaning: /local/poele_nettoyage.webp   # braises qui s'éteignent, cendres qui tourbillonnent
# image_cleaning_states: ["NETTOYAGE FINAL"]  # facultatif : statuts qui affichent cette image
```

Par défaut, l'image s'affiche sur « NETTOYAGE FINAL », « cleaning final » et équivalents.

## Temps de marche, consommation, relance et absence (v1.8.0)
```yaml
runtime_today_entity: sensor.poele_en_marche_aujourd_hui            # history_stats, en heures
runtime_bag_entity: sensor.poele_en_marche_depuis_le_dernier_sac    # history_stats, en heures
consumption_entity: sensor.poele_consommation_moyenne               # kg/h (facultatif)
runtime_prev_bag_entity: input_number.poele_heures_sac_precedent    # sinon kg/h = bag_kg / heures du sac précédent
relaunch_entity: input_number.poele_seuil_temp_relance              # curseur « Relance si la maison passe sous »
relaunch_temp_entity: sensor.maison_air_temperature
absence_entity: input_boolean.chauffage_absence                     # pastille « Absent »
embedded: false                                                     # true : sans cadre (vue chauffage-maison-card)
```
Le bloc « Temps de marche » affiche aujourd'hui, depuis le dernier sac (avec une estimation des kg brûlés et restants) et la consommation moyenne.
