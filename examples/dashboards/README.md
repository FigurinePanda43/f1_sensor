# Formula 1 Home Assistant Dashboards

Ce dossier contient des tableaux de bord complets pour l'intégration F1 Home Assistant.

## Fichiers disponibles

### `f1_complete_dashboard.yaml`
Dashboard complet avec des fonctionnalités avancées. Utilise quelques cartes personnalisées HACS pour une meilleure expérience.

**Cartes HACS recommandées:**
- `mushroom-cards` - Pour des cartes visuellement attrayantes
- `apexcharts-card` - Pour les graphiques de progression des points

### `f1_vanilla_dashboard.yaml`
Dashboard utilisant **uniquement** les cartes natives de Home Assistant. Aucune dépendance HACS requise.

## Installation

### Méthode 1: Via l'interface (recommandée)

1. Allez dans **Paramètres > Tableaux de bord**
2. Cliquez sur **Ajouter un tableau de bord**
3. Choisissez un nom (ex: "Formula 1") et une icône (`mdi:car-sports`)
4. Ouvrez le nouveau tableau de bord
5. Cliquez sur les 3 points en haut à droite > **Modifier le tableau de bord**
6. Cliquez à nouveau sur les 3 points > **Éditeur de configuration brut**
7. Collez le contenu du fichier YAML choisi
8. Cliquez sur **Enregistrer**

### Méthode 2: Via configuration.yaml

Ajoutez ceci à votre `configuration.yaml`:

```yaml
lovelace:
  mode: storage
  dashboards:
    lovelace-f1:
      mode: yaml
      title: Formula 1
      icon: mdi:car-sports
      show_in_sidebar: true
      filename: dashboards/f1_complete_dashboard.yaml
```

Puis copiez le fichier YAML dans votre dossier de configuration Home Assistant.

## Pages du Dashboard

| Page | Description |
|------|-------------|
| **Vue d'ensemble** | Résumé rapide: prochaine course, leaders, météo, état live |
| **Prochaine Course** | Détails complets du prochain Grand Prix et programme du week-end |
| **Classement Pilotes** | Championnat du monde pilotes avec top 3 et classement complet |
| **Classement Constructeurs** | Championnat constructeurs avec détails par équipe |
| **Live Timing** | Données en direct: positions, pneus, arrêts, race control, team radio |
| **Météo** | Conditions météo en piste (live) et prévisions |
| **Résultats** | Dernière course et récapitulatif de la saison |
| **Progression** | Évolution des points par manche (pilotes et constructeurs) |
| **Documents FIA** | Documents officiels de la FIA pour le week-end |
| **Diagnostics** | État de connexion et paramètres techniques |

## Capteurs utilisés

Le dashboard exploite tous les capteurs de l'intégration:

### Capteurs non-live
- `sensor.f1_next_race` - Prochaine course
- `binary_sensor.f1_race_week` - Semaine de course
- `sensor.f1_current_season` - Nombre de courses
- `sensor.f1_driver_standings` - Classement pilotes
- `sensor.f1_constructor_standings` - Classement constructeurs
- `sensor.f1_weather` - Météo prévue
- `sensor.f1_last_race_results` - Résultats dernière course
- `sensor.f1_season_results` - Tous les résultats de la saison
- `sensor.f1_sprint_results` - Résultats des sprints
- `sensor.f1_driver_points_progression` - Progression points pilotes
- `sensor.f1_constructor_points_progression` - Progression points constructeurs
- `sensor.f1_fia_documents` - Documents FIA

### Capteurs live
- `sensor.f1_current_session` - Session actuelle
- `sensor.f1_session_status` - Statut de session
- `sensor.f1_track_weather` - Météo en piste
- `sensor.f1_race_lap_count` - Tour actuel
- `sensor.f1_driver_list` - Liste des pilotes
- `sensor.f1_current_tyres` - Pneus actuels
- `sensor.f1_track_status` - État de la piste
- `binary_sensor.f1_safety_car` - Safety Car
- `sensor.f1_race_control` - Messages Race Control
- `sensor.f1_team_radio` - Radios d'équipe
- `sensor.f1_pitstops` - Arrêts aux stands
- `sensor.f1_top_three_p1/p2/p3` - Top 3 en direct
- `sensor.f1_championship_prediction_drivers` - Prédiction champion pilotes
- `sensor.f1_championship_prediction_teams` - Prédiction champion constructeurs

### Capteurs diagnostics
- `sensor.f1_live_timing_diagnostics` - Mode live timing
- `binary_sensor.f1_live_timing_online` - Connectivité

### Entités de configuration
- `number.f1_live_delay` - Délai live
- `switch.f1_delay_calibration` - Calibration du délai
- `button.f1_match_live_delay` - Synchronisation
- `button.f1_jolpica_user_agent_test` - Test API

## Personnalisation

### Changer le préfixe des entités

Si vous avez configuré un nom de capteur différent de "f1" lors de l'installation, remplacez toutes les occurrences de `f1_` par votre préfixe.

Par exemple, si votre préfixe est "formula1":
- `sensor.f1_next_race` devient `sensor.formula1_next_race`

### Ajouter des graphiques (ApexCharts)

Pour la page Progression, installez `apexcharts-card` via HACS:

1. HACS > Frontend > Rechercher "apexcharts-card"
2. Installer et redémarrer Home Assistant
3. Les graphiques fonctionneront automatiquement

### Couleurs des équipes

Les données de couleur des équipes sont disponibles dans `state_attr('sensor.f1_driver_list', 'drivers')` sous `team_color` (format hex).

Exemple d'utilisation dans une carte template:
```yaml
style: |
  ha-card {
    --primary-color: #{{ state_attr('sensor.f1_driver_list', 'drivers')[0].team_color }};
  }
```

## Support

Pour signaler des problèmes ou demander des fonctionnalités:
https://github.com/Nicxe/f1_sensor/issues
