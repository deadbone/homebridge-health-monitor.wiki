# HomeKit Accessory

The plugin exposes one Leak Sensor named `Homebridge Health Monitor`.

State mapping:

| Health state | Leak Sensor |
| --- | --- |
| No anomaly alert | Leak not detected |
| Alert active | Leak detected |

Every counted anomaly refreshes the reset timer. When `resetAfterSeconds` passes without a new anomaly, the Leak Sensor returns to normal.

---

# Accessoire HomeKit

Le plugin expose un seul capteur de fuite nommé `Homebridge Health Monitor`.

Correspondance des états :

| État de santé | Capteur de fuite |
| --- | --- |
| Aucune alerte | Fuite non détectée |
| Alerte active | Fuite détectée |

Chaque anomalie comptée rafraîchit le timer de réinitialisation. Lorsque `resetAfterSeconds` s'écoule sans nouvelle anomalie, le capteur revient à l'état normal.
