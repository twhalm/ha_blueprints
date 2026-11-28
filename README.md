# Home Assistant Blueprints

A small collection of Home Assistant automation blueprints.

## UniFi Protect Event Notification

Sends a single Android notification when a UniFi Protect event occurs:

1. Immediately posts a notification with the event thumbnail.
2. After a configurable delay, updates that same notification with the event video.
3. The update uses the same notification tag and `alert_once: true`, so it should not make a second sound or vibration.
4. After the update, tapping the notification opens the specific event recording instead of the live camera dashboard.

### Requirements

- Home Assistant 2024.6.0 or newer (uses blueprint input sections).
- UniFi Protect integration configured in Home Assistant.
- Android Home Assistant Companion App on the receiving phones.
- A notification service/group, such as `notify.notify_phones`.

### Import

In Home Assistant, go to **Settings → Automations & scenes → Blueprints → Import Blueprint** and paste:

```
https://github.com/twhalm/ha_blueprints/blob/main/blueprints/automation/twhalm/unifi_protect_event_notification.yaml
```

### Configure

Create an automation from the blueprint and select:

- **Event entity:** the UniFi Protect event entity to monitor.
- **Event type:** choose Person, Animal, Vehicle, License plate, Package, Face, Car, Pet, or Doorbell ring.
- **Notification service:** your notify group/service.
- **Notification tag:** use a unique tag for each automation so separate event types do not replace each other.
- **Initial tap action:** where to navigate if tapped before the video update.
- **Video delay:** how long to wait before sending the video attachment.
- **Cooldown:** minimum time between triggers; set to zero to disable.
- **Automation mode:** controls how new triggers are handled while an automation run is active.

The event type options are static. They must match the event types emitted by the selected entity. The known working values are `person` and `ring`; verify the other values against the entity's `event_types` attribute if needed.

### Notes

- The first and second notifications must use the same tag for Android to replace the existing notification.
- `alert_once: true` is an Android notification option. It prevents the replacement notification from alerting again when the tag matches.
- The updated notification's tap action points to the UniFi Protect event video endpoint. Test this on your phone to confirm your Companion App opens the recording as expected.
- The video delay is configurable because Protect may need time to finish processing the recording. If the video is unavailable, increase the delay.
- The blueprint uses the event ID from the original trigger for both the thumbnail and video, so the update corresponds to the event that caused the notification.
