# Homebridge Health Monitor Wiki

Homebridge Health Monitor watches the configured Homebridge log file and exposes a HomeKit sensor (contact by default) when recent log anomalies indicate that Homebridge or a plugin may be unhealthy.

The plugin is intentionally lightweight:

- it reads only the configured Homebridge log file;
- it starts at the end of the file and ignores old lines;
- it detects `ERROR` lines;
- it can optionally count `WARN` lines;
- it ignores its own logs;
- it never uses Homebridge UI private APIs;
- it never executes system commands;
- it never reads system, Docker, or external logs.

## Pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Detection rules](Detection-rules)
- [HomeKit accessory](HomeKit-accessory)
- [Persistent anomaly history](Persistent-anomaly-history)
- [Troubleshooting](Troubleshooting)
- [Development](Development)
- [Releases and beta versions](Releases-and-beta-versions)
- [Security and privacy](Security-and-privacy)

---

# Wiki Homebridge Health Monitor

Homebridge Health Monitor surveille le fichier de log Homebridge configuré et expose un capteur HomeKit de type contact par défaut lorsque des anomalies récentes indiquent que Homebridge ou un plugin peut être en mauvais état.

Le plugin reste volontairement léger :

- il lit uniquement le fichier de log Homebridge configuré ;
- il démarre à la fin du fichier et ignore les anciennes lignes ;
- il détecte les lignes `ERROR` ;
- il peut compter les lignes `WARN` ;
- il ignore ses propres logs ;
- il n'utilise jamais d'API privée de Homebridge UI ;
- il n'exécute jamais de commande système ;
- il ne lit jamais les logs système, Docker ou externes.
