# Configuration

Example:

```json
{
  "platform": "HealthMonitor",
  "name": "Homebridge Health Monitor",
  "logFile": "/var/lib/homebridge/homebridge.log",
  "errorThreshold": 3,
  "errorSensorType": "contact",
  "separateWarningSensor": false,
  "warningSensorType": "contact",
  "warningThreshold": 5,
  "analysisWindowSeconds": 300,
  "resetAfterSeconds": 600,
  "monitorWarnings": false,
  "scanIntervalSeconds": 5,
  "debug": false
}
```

Fields:

- `logFile`: Homebridge log file path. If omitted, the plugin uses `homebridge.log` in Homebridge storage.
- `errorThreshold`: anomaly count required to trigger the main sensor.
- `errorSensorType`: main sensor type, `contact` by default or `leak`.
- `separateWarningSensor`: enable a dedicated warning sensor.
- `warningSensorType`: separate warning sensor type, `contact` by default or `leak`.
- `warningThreshold`: warning count required to trigger the separate warning sensor.
- `analysisWindowSeconds`: rolling count window.
- `resetAfterSeconds`: quiet time before automatic reset.
- `monitorWarnings`: whether `WARN` lines count toward the main alert when the separate warning sensor is off.
- `scanIntervalSeconds`: how often new log lines are read.
- `debug`: enables additional debug logs.

See [HomeKit accessory](HomeKit-accessory) for the upgrade instructions and the audible leak alert warning.

---

# Configuration - Français

Exemple :

```json
{
  "platform": "HealthMonitor",
  "name": "Homebridge Health Monitor",
  "logFile": "/var/lib/homebridge/homebridge.log",
  "errorThreshold": 3,
  "errorSensorType": "contact",
  "separateWarningSensor": false,
  "warningSensorType": "contact",
  "warningThreshold": 5,
  "analysisWindowSeconds": 300,
  "resetAfterSeconds": 600,
  "monitorWarnings": false,
  "scanIntervalSeconds": 5,
  "debug": false
}
```

Champs :

- `logFile` : chemin du fichier de log Homebridge. Si absent, le plugin utilise `homebridge.log` dans le stockage Homebridge.
- `errorThreshold` correspond au nombre d’anomalies nécessaire pour déclencher le capteur principal.
- `errorSensorType` choisit le type du capteur principal, `contact` par défaut ou `leak` pour une fuite.
- `separateWarningSensor` active le capteur d’avertissements séparé.
- `warningSensorType` choisit le type du capteur d’avertissements séparé, `contact` par défaut ou `leak`.
- `warningThreshold` correspond au nombre d’avertissements nécessaire pour déclencher le capteur séparé.
- `analysisWindowSeconds` : fenêtre temporelle glissante.
- `resetAfterSeconds` : durée sans nouvelle anomalie avant retour à la normale.
- `monitorWarnings` : indique si les lignes `WARN` comptent dans l’alerte principale lorsque le capteur séparé est désactivé.
- `scanIntervalSeconds` : fréquence de lecture des nouvelles lignes.
- `debug` : active des logs de diagnostic supplémentaires.

Voir [Accessoire HomeKit](HomeKit-accessory) pour les consignes de mise à jour et l’avertissement sur les alertes sonores.
