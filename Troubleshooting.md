# Troubleshooting

If no alert is triggered:

- check that `logFile` points to the real Homebridge log file;
- make sure Homebridge can read the file;
- reduce `errorThreshold` temporarily;
- enable `monitorWarnings` only if warnings should count;
- enable `debug` for more plugin logs.

If monitoring is disabled at startup, the configured log file probably does not exist or cannot be opened.

---

# Dépannage

Si aucune alerte ne se déclenche :

- vérifiez que `logFile` pointe vers le vrai fichier de log Homebridge ;
- vérifiez que Homebridge peut lire le fichier ;
- baissez temporairement `errorThreshold` ;
- activez `monitorWarnings` uniquement si les avertissements doivent compter ;
- activez `debug` pour plus de logs du plugin.

Si la surveillance est désactivée au démarrage, le fichier de log configuré n'existe probablement pas ou ne peut pas être ouvert.
