# ⚡ Circontrol eHome5 — Intégration Home Assistant (Local, Sans Cloud)

> **Méthode 100% locale** — Sans modifier l'OCPP cloud, sans impacter l'app eHome5, sans perdre les mises à jour firmware.

---

## 📋 Prérequis

- Borne **Circontrol eHome5** connectée au réseau local (WiFi)
- **Home Assistant** (OS, Container ou Supervised)
- Accès à l'interface web de la borne (IP locale, ex: `192.168.4.25`)
- Terminal ou SSH sur Home Assistant
- Credentials admin de la borne

---

## 🔍 Comment ça marche

La borne eHome5 expose une **API REST locale** accessible via HTTPS sur son IP.  
Elle utilise une **authentification par session** (JSESSIONID cookie) via une requête `PUT /api/login`.

```
PUT https://192.168.4.25/api/login
Body: {"username":"admin","password":"VOTRE_MOT_DE_PASSE"}
→ Retourne: Set-Cookie: JSESSIONID=xxx

GET https://192.168.4.25/api/dashboard/cpStatus (avec le cookie)
→ Retourne: JSON complet de la borne
```

### Exemple de réponse JSON
```json
{
  "charger": {
    "assigned_current": 20,
    "status": "Operational",
    "error": {"error_code": "No error"}
  },
  "sockets": [{
    "status": "Occupied",
    "current": 20,
    "energy": 4.35,
    "id": "A"
  }],
  "manufacturer": {
    "chargebox_id": "EVCP_XXXX",
    "vendor": "circontrol"
  }
}
```

---

## 🛠️ Installation

### Étape 1 — Activer Modbus TCP (optionnel, pour usage futur)

Dans l'interface web de la borne → **Configuration → Modbus TCP server** → **Enabled**

### Étape 2 — Créer le script de fetch

Dans le **Terminal Home Assistant** :

```bash
mkdir -p /config/scripts

cat > /config/scripts/borne_fetch.sh << 'EOF'
#!/bin/bash
# Login — récupère le cookie de session
curl -k -s \
  -c /tmp/borne_session.txt \
  -X PUT "https://VOTRE_IP_BORNE/api/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"VOTRE_MOT_DE_PASSE"}' > /dev/null

# Récupère les données de la borne
curl -k -s \
  -b /tmp/borne_session.txt \
  "https://VOTRE_IP_BORNE/api/dashboard/cpStatus"
EOF

chmod +x /config/scripts/borne_fetch.sh

# Test
/config/scripts/borne_fetch.sh
```

> ✅ Si le JSON s'affiche, le script fonctionne.

---

### Étape 3 — configuration.yaml

Ajoute dans ton `configuration.yaml` :

```yaml
# ============================================================
# COMMAND LINE — Fetch données borne eHome5
# ============================================================
command_line:
  - sensor:
      name: "Borne Data Raw"
      unique_id: borne_data_raw
      command: "bash /config/scripts/borne_fetch.sh"
      scan_interval: 30
      value_template: >
        {{ value_json.charger.status }}
      json_attributes:
        - charger
        - sockets
        - manufacturer

# ============================================================
# INPUT NUMBER — Cumuls persistants
# ============================================================
input_number:
  borne_energie_totale:
    name: "Borne Énergie Totale"
    min: 0
    max: 999999
    step: 0.001
    unit_of_measurement: kWh
    mode: box
    icon: mdi:lightning-bolt-circle

  borne_cout_total:
    name: "Borne Coût Total"
    min: 0
    max: 999999
    step: 0.001
    unit_of_measurement: TND
    mode: box
    icon: mdi:cash-multiple

  borne_sessions_count:
    name: "Borne Nombre de Sessions"
    min: 0
    max: 99999
    step: 1
    mode: box
    icon: mdi:counter

# ============================================================
# TEMPLATE SENSORS — Données extraites + calculs
# ============================================================
template:
  - sensor:
      - name: "Borne État Prise"
        unique_id: borne_socket_status
        state: >
          {{ state_attr('sensor.borne_data_raw', 'sockets')[0].status
             if state_attr('sensor.borne_data_raw', 'sockets') else 'Unknown' }}
        icon: >
          {% set s = state_attr('sensor.borne_data_raw', 'sockets') %}
          {% set status = s[0].status if s else 'Unknown' %}
          {% if status == 'Available' %} mdi:check-circle
          {% elif status == 'Occupied' %} mdi:battery-charging
          {% else %} mdi:alert-circle {% endif %}

      - name: "Borne Courant Instantané"
        unique_id: borne_current_now
        unit_of_measurement: "A"
        device_class: current
        state: >
          {{ state_attr('sensor.borne_data_raw', 'sockets')[0].current | float(0)
             if state_attr('sensor.borne_data_raw', 'sockets') else 0 }}

      - name: "Borne Énergie Session"
        unique_id: borne_energy_session
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        state: >
          {{ state_attr('sensor.borne_data_raw', 'sockets')[0].energy | float(0)
             if state_attr('sensor.borne_data_raw', 'sockets') else 0 }}

      - name: "Borne Courant Assigné"
        unique_id: borne_assigned_current
        unit_of_measurement: "A"
        state: >
          {{ state_attr('sensor.borne_data_raw', 'charger').assigned_current
             if state_attr('sensor.borne_data_raw', 'charger') else 0 }}

      - name: "Borne Puissance Estimée"
        unique_id: borne_puissance_estimee
        unit_of_measurement: "kW"
        device_class: power
        state: >
          {% set current = states('sensor.borne_courant_instantane') | float(0) %}
          {{ (current * 230 * 3 / 1000) | round(2) }}
        icon: mdi:flash

      - name: "Borne Coût Session"
        unique_id: borne_cout_session
        unit_of_measurement: "TND"
        state: >
          {{ (states('sensor.borne_energie_session') | float(0) * 0.403) | round(3) }}
        # ⚠️ Remplace 0.403 par ton tarif kWh local
        icon: mdi:cash

      - name: "Borne Énergie Cumul"
        unique_id: borne_energie_cumul
        unit_of_measurement: "kWh"
        device_class: energy
        state_class: total_increasing
        state: >
          {{ states('input_number.borne_energie_totale') | float(0) | round(3) }}
        icon: mdi:lightning-bolt-circle

      - name: "Borne Coût Cumul"
        unique_id: borne_cout_cumul
        unit_of_measurement: "TND"
        state_class: total_increasing
        state: >
          {{ states('input_number.borne_cout_total') | float(0) | round(3) }}
        icon: mdi:cash-multiple

# ============================================================
# RECORDER — Historique longue durée
# ============================================================
recorder:
  purge_keep_days: 365
  include:
    entities:
      - sensor.borne_data_raw
      - sensor.borne_etat_prise
      - sensor.borne_courant_instantane
      - sensor.borne_energie_session
      - sensor.borne_energie_cumul
      - sensor.borne_cout_cumul
      - sensor.borne_cout_session
      - input_number.borne_energie_totale
      - input_number.borne_cout_total
      - input_number.borne_sessions_count
```

---

### Étape 4 — automations.yaml

```yaml
- id: borne_fin_session
  alias: "Borne — Fin de session charge"
  description: "Cumule énergie et coût à chaque fin de charge"
  trigger:
    - platform: state
      entity_id: sensor.borne_etat_prise
      from: "Occupied"
      to: "Available"
  condition:
    - condition: template
      value_template: >
        {{ states('sensor.borne_energie_session') | float(0) > 0.01 }}
  action:
    - variables:
        energie_session: "{{ states('sensor.borne_energie_session') | float(0) }}"
        cout_session: "{{ (states('sensor.borne_energie_session') | float(0) * 0.403) | round(3) }}"
        energie_cumul: "{{ states('input_number.borne_energie_totale') | float(0) }}"
        cout_cumul: "{{ states('input_number.borne_cout_total') | float(0) }}"
        sessions: "{{ states('input_number.borne_sessions_count') | float(0) }}"

    - service: input_number.set_value
      target:
        entity_id: input_number.borne_energie_totale
      data:
        value: "{{ (energie_cumul + energie_session) | round(3) }}"

    - service: input_number.set_value
      target:
        entity_id: input_number.borne_cout_total
      data:
        value: "{{ (cout_cumul + cout_session) | round(3) }}"

    - service: input_number.set_value
      target:
        entity_id: input_number.borne_sessions_count
      data:
        value: "{{ (sessions + 1) | int }}"

    - service: notify.persistent_notification
      data:
        title: "⚡ Charge terminée — eHome5"
        message: >
          Session : {{ energie_session | round(2) }} kWh — {{ cout_session }} TND
          Total cumulé : {{ (energie_cumul + energie_session) | round(2) }} kWh
          — {{ (cout_cumul + cout_session) | round(2) }} TND
```

---

### Étape 5 — Cartes Lovelace (Dashboard)

Colle ces cartes dans ton dashboard Lovelace (mode YAML) :

```yaml
# --- HEADING ---
- type: heading
  heading: ⚡ Borne eHome5
  heading_style: title
  card_mod:
    style: |
      h1.heading {
        background: linear-gradient(135deg, rgba(0,188,212,0.15), rgba(41,121,255,0.08));
        backdrop-filter: blur(10px);
        border: 1px solid rgba(0,188,212,0.22);
        border-radius: 12px;
        padding: 8px 16px;
      }

# --- STATUT PRINCIPAL ---
- type: custom:mushroom-template-card
  primary: Borne eHome5
  secondary: >
    {% set status = states('sensor.borne_etat_prise') %}
    {% if status == 'Occupied' %} En charge — {{ states('sensor.borne_courant_instantane') | int }} A
    {% elif status == 'Available' %} Disponible
    {% elif status == 'Finishing' %} Charge terminée
    {% else %} {{ status }}
    {% endif %}
  icon: mdi:ev-station
  icon_color: >
    {% set status = states('sensor.borne_etat_prise') %}
    {% if status == 'Occupied' %} green
    {% elif status == 'Available' %} blue
    {% else %} orange {% endif %}
  badge_icon: >
    {% if states('sensor.borne_etat_prise') == 'Occupied' %}
      mdi:battery-charging
    {% endif %}
  badge_color: green
  layout: horizontal
  grid_options:
    columns: 12
    rows: 1
  card_mod:
    style: |
      ha-card {
        {% if is_state('sensor.borne_etat_prise', 'Occupied') %}
          background: linear-gradient(135deg, rgba(0,230,118,0.22), rgba(0,188,212,0.10));
          border: 1px solid rgba(0,230,118,0.30);
          box-shadow: 0 8px 32px rgba(0,230,118,0.15);
        {% elif is_state('sensor.borne_etat_prise', 'Available') %}
          background: linear-gradient(135deg, rgba(41,121,255,0.18), rgba(0,188,212,0.08));
          border: 1px solid rgba(41,121,255,0.25);
        {% else %}
          background: linear-gradient(135deg, rgba(255,171,0,0.18), rgba(255,171,0,0.08));
          border: 1px solid rgba(255,171,0,0.25);
        {% endif %}
        backdrop-filter: blur(14px);
        border-radius: 16px;
        transition: all 0.5s ease;
      }

# --- SESSION EN COURS ---
- type: custom:mushroom-template-card
  primary: Énergie session
  secondary: "{{ states('sensor.borne_energie_session') | float(0) | round(2) }} kWh"
  icon: mdi:lightning-bolt
  icon_color: green
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(0,230,118,0.18), rgba(0,230,118,0.07));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(0,230,118,0.22);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Courant
  secondary: "{{ states('sensor.borne_courant_instantane') | float(0) | int }} A"
  icon: mdi:current-ac
  icon_color: blue
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(41,121,255,0.15), rgba(41,121,255,0.07));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(41,121,255,0.22);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Coût session
  secondary: "{{ (states('sensor.borne_energie_session') | float(0) * 0.403) | round(3) }} TND"
  icon: mdi:cash
  icon_color: yellow
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(255,235,0,0.18), rgba(255,180,0,0.08));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(255,220,0,0.25);
        border-radius: 16px;
      }

# --- CUMULS ---
- type: custom:mushroom-template-card
  primary: Sessions totales
  secondary: "{{ states('input_number.borne_sessions_count') | int }} charges"
  icon: mdi:counter
  icon_color: purple
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(180,100,255,0.18), rgba(130,50,200,0.08));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(180,100,255,0.22);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Énergie totale
  secondary: "{{ states('sensor.borne_energie_cumul') | float(0) | round(2) }} kWh"
  icon: mdi:lightning-bolt-circle
  icon_color: green
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(0,230,118,0.18), rgba(0,230,118,0.07));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(0,230,118,0.22);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Coût total
  secondary: "{{ states('sensor.borne_cout_cumul') | float(0) | round(2) }} TND"
  icon: mdi:cash-multiple
  icon_color: amber
  layout: horizontal
  grid_options:
    columns: 4
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(255,171,0,0.18), rgba(255,171,0,0.07));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(255,171,0,0.25);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Coût moyen/session
  secondary: >
    {% set s = states('input_number.borne_sessions_count') | float(0) %}
    {% if s > 0 %}{{ (states('sensor.borne_cout_cumul') | float(0) / s) | round(2) }} TND
    {% else %}0 TND{% endif %}
  icon: mdi:cash-clock
  icon_color: orange
  layout: horizontal
  grid_options:
    columns: 6
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(255,150,50,0.15), rgba(255,100,0,0.07));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(255,150,50,0.20);
        border-radius: 16px;
      }

- type: custom:mushroom-template-card
  primary: Énergie moyenne/session
  secondary: >
    {% set s = states('input_number.borne_sessions_count') | float(0) %}
    {% if s > 0 %}{{ (states('sensor.borne_energie_cumul') | float(0) / s) | round(2) }} kWh
    {% else %}0 kWh{% endif %}
  icon: mdi:lightning-bolt
  icon_color: teal
  layout: horizontal
  grid_options:
    columns: 6
    rows: 1
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(0,188,212,0.15), rgba(0,188,212,0.06));
        backdrop-filter: blur(12px);
        border: 1px solid rgba(0,188,212,0.20);
        border-radius: 16px;
      }

# --- GRAPHIQUE MENSUEL ---
- chart_type: bar
  period: month
  type: statistics-graph
  title: Énergie de charge mensuelle (kWh)
  entities:
    - entity: sensor.borne_energie_cumul
      name: Énergie borne
  days_to_show: 90
  stat_types:
    - change
  hide_legend: true
  grid_options:
    columns: 12
    rows: 3
  card_mod:
    style: |
      ha-card {
        background: linear-gradient(135deg, rgba(0,188,212,0.12), rgba(41,121,255,0.06));
        backdrop-filter: blur(14px);
        border: 1px solid rgba(0,188,212,0.18);
        border-radius: 16px;
        padding: 8px;
      }
```

---

## 📊 Entités disponibles

| Entité | Description | Unité |
|--------|-------------|-------|
| `sensor.borne_data_raw` | JSON brut de la borne | — |
| `sensor.borne_etat_prise` | Statut prise (Available/Occupied) | — |
| `sensor.borne_courant_instantane` | Courant en cours | A |
| `sensor.borne_energie_session` | Énergie session courante | kWh |
| `sensor.borne_puissance_estimee` | Puissance calculée (I×230×3) | kW |
| `sensor.borne_cout_session` | Coût session courante | TND |
| `sensor.borne_energie_cumul` | Énergie totale cumulée | kWh |
| `sensor.borne_cout_cumul` | Coût total cumulé | TND |
| `input_number.borne_sessions_count` | Nombre de sessions | — |
| `input_number.borne_energie_totale` | Stockage énergie cumul | kWh |
| `input_number.borne_cout_total` | Stockage coût cumul | TND |

---

## ⚙️ Personnalisation

### Tarif électrique
Remplace `0.403` par ton tarif kWh local dans :
- `configuration.yaml` → sensor `Borne Coût Session`
- `automations.yaml` → variable `cout_session`
- Les cartes Lovelace affichant le coût

### Adapter pour d'autres pays
- Changer l'unité monétaire `TND` → `EUR`, `USD`, etc.
- Ajuster la puissance estimée si monophasé : `current * 230 / 1000`

### Nom de la borne
Remplace `VOTRE_IP_BORNE` par l'IP locale de ta borne.

---

## ✅ Avantages de cette méthode

| | Cette méthode | Changer serveur OCPP |
|---|---|---|
| App eHome5 | ✅ Fonctionne | ❌ Cassée |
| MAJ firmware | ✅ Automatique | ❌ Manuelle |
| Données temps réel | ✅ (30s) | ✅ (immédiat) |
| Contrôle charge | ❌ Lecture seule | ✅ |
| Installation | ⭐ Simple | ⭐⭐ Complexe |

---

## 🔧 Dépannage

**`sensor.borne_data_raw` affiche `Authentification_Error`**
→ Vérifie les credentials dans `borne_fetch.sh`
→ Teste manuellement : `/config/scripts/borne_fetch.sh`

**Le script retourne une réponse vide**
→ L'authentification basic ne fonctionne pas, utilise bien la méthode `PUT /api/login`

**Le sensor ne se met pas à jour**
→ Vérifie que `scan_interval: 30` est bien défini
→ Recharge HA : `Settings → System → Restart`

---

## 📝 Notes

- Testé sur **Circontrol eHome5** firmware `v1.2.0-rc2`
- Le cookie JSESSIONID est renouvelé à chaque appel du script
- Les données sont en **lecture seule** (pas de contrôle de charge via cette méthode)
- Contribué par la communauté Home Assistant Tunisia 🇹🇳

---

*Guide rédigé avec ❤️ — Communauté Home Assistant Tunisia 🇹🇳*
