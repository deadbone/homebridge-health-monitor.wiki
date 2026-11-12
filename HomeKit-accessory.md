# HomeKit Accessory

Choose `errorSensorType` for the main sensor and `warningSensorType` for the optional separate warning sensor.

| Type | Normal state | Active alert |
| --- | --- | --- |
| Contact (`contact`, default) | Closed | Open |
| Leak (`leak`) | No leak detected | Leak detected |

In Eve, **Contact Detected = Yes** means the sensor is **closed** and no alert is active.

**Leak notifications may play a sound even when Do Not Disturb is on.** For contact sensors, use Activity Notifications in the accessory settings in Apple Home. Your iPhone Focus settings determine when notifications can interrupt you. [Apple Home notifications](https://support.apple.com/en-us/105042) · [Apple critical alerts](https://support.apple.com/en-us/108781)

**Upgrading from 0.1.x:** Homebridge replaces existing leak sensors with contact sensors at the first restart on 0.2.0 if their type is omitted. Set the relevant type to `leak` before that restart to keep its existing accessory and automations. Changing either type later replaces that accessory at restart. Set up its activity notifications again and recreate any automations that referenced the previous sensor.

The sensor returns to normal after `resetAfterSeconds` without a new counted anomaly. When the separate warning sensor is enabled, each sensor has its own quiet period.

---

# Accessoire HomeKit

Choisissez le type du capteur principal avec `errorSensorType` et celui du capteur d’avertissements séparé avec `warningSensorType`.

| Type | État normal | Alerte active |
| --- | --- | --- |
| Contact (`contact`, par défaut) | Fermé | Ouvert |
| Fuite (`leak`) | Aucune fuite détectée | Fuite détectée |

Dans Eve, **« Contact détecté : Oui »** signifie que le capteur est **fermé** et qu’aucune alerte n’est active.

**Une notification de fuite peut sonner même si « Ne pas déranger » est activé.** Pour un capteur de contact, utilisez les notifications d’activité dans les réglages de l’accessoire dans Maison. Les réglages de concentration de l’iPhone déterminent quand ces notifications peuvent vous interrompre. [Notifications dans Maison](https://support.apple.com/fr-fr/105042) · [Alertes critiques Apple](https://support.apple.com/fr-fr/108781)

**Mise à jour depuis la version 0.1.x.** Au premier redémarrage avec la version 0.2.0, Homebridge remplace les capteurs de fuite existants par des capteurs de contact si leur type est omis. Sélectionnez `leak` avant ce redémarrage pour conserver le capteur concerné et ses automatisations. Tout changement de type ultérieur remplace l’accessoire au redémarrage. Il faut alors reconfigurer ses notifications d’activité et recréer les automatisations qui utilisaient l’ancien capteur.

Le capteur revient à la normale après `resetAfterSeconds` sans nouvelle anomalie comptabilisée. Lorsque le capteur d’avertissements séparé est activé, chaque capteur a sa propre période de calme.
