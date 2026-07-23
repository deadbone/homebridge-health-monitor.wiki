# Configuration

Example:

```json
{
  "platform": "HealthMonitor",
  "name": "Homebridge Health Monitor",
  "logFile": "/var/lib/homebridge/homebridge.log",
  "errorThreshold": 3,
  "analysisWindowSeconds": 300,
  "resetAfterSeconds": 600,
  "monitorWarnings": false,
  "scanIntervalSeconds": 5,
  "debug": false
}
```

Fields:

- `logFile`: Homebridge log file path. If omitted, the plugin uses `homebridge.log` in Homebridge storage.
- `errorThreshold`: anomaly count required to trigger the Leak Sensor.
- `analysisWindowSeconds`: rolling count window.
- `resetAfterSeconds`: quiet time before automatic reset.
- `monitorWarnings`: whether `WARN` lines count as anomalies.
- `scanIntervalSeconds`: how often new log lines are read.
- `debug`: enables additional debug logs.

---

# Configuration - Français

Exemple :

```json
{
  "platform": "HealthMonitor",
  "name": "Homebridge Health Monitor",
  "logFile": "/var/lib/homebridge/homebridge.log",
  "errorThreshold": 3,
  "analysisWindowSeconds": 300,
  "resetAfterSeconds": 600,
  "monitorWarnings": false,
  "scanIntervalSeconds": 5,
  "debug": false
}
```

Champs :

- `logFile` : chemin du fichier de log Homebridge. Si absent, le plugin utilise `homebridge.log` dans le stockage Homebridge.
- `errorThreshold` : nombre d'anomalies nécessaire pour déclencher le capteur.
- `analysisWindowSeconds` : fenêtre temporelle glissante.
- `resetAfterSeconds` : durée sans nouvelle anomalie avant retour à la normale.
- `monitorWarnings` : indique si les lignes `WARN` comptent comme anomalies.
- `scanIntervalSeconds` : fréquence de lecture des nouvelles lignes.
- `debug` : active des logs de diagnostic supplémentaires.
