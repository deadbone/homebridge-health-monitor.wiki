# Persistent Anomaly History

The plugin stores a bounded JSON history in the Homebridge storage directory:

```text
homebridge-health-monitor-history.json
```

The history is diagnostic data only. It is not the HomeKit alert source of truth.

The file stores recent anomalies with:

- timestamp;
- severity;
- optional plugin name;
- short message.

---

# Historique persistant des anomalies

Le plugin stocke un historique JSON borné dans le répertoire de stockage Homebridge :

```text
homebridge-health-monitor-history.json
```

Cet historique est uniquement une donnée de diagnostic. Il n'est pas la source de vérité de l'alerte HomeKit.

Le fichier contient les dernières anomalies avec :

- horodatage ;
- sévérité ;
- nom du plugin si disponible ;
- message court.
