# Detection Rules

The plugin watches only new lines appended after startup.

Rules:

- `ERROR` lines are always counted.
- `WARN` lines are counted only when `monitorWarnings` is enabled.
- Logs from `homebridge-health-monitor`, `HealthMonitor`, or `Homebridge Health Monitor` are ignored.
- Plugin attribution is inferred from useful Homebridge bracket prefixes when possible.

Example:

```text
[homebridge-camera] [ERROR] Stream failed
```

This is stored as an error attributed to `homebridge-camera`.

---

# Règles de détection

Le plugin surveille uniquement les nouvelles lignes ajoutées après le démarrage.

Règles :

- les lignes `ERROR` sont toujours comptées ;
- les lignes `WARN` sont comptées uniquement si `monitorWarnings` est activé ;
- les logs de `homebridge-health-monitor`, `HealthMonitor` ou `Homebridge Health Monitor` sont ignorés ;
- le plugin source est déduit des préfixes Homebridge utiles lorsque c'est possible.

Exemple :

```text
[homebridge-camera] [ERROR] Stream failed
```

Cette ligne est stockée comme erreur attribuée à `homebridge-camera`.
