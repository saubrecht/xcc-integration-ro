# Home Assistant examples

## Bathroom window ventilation reminders

1. Copy the [bathroom blueprint](../blueprints/automation/xcc/bathroom_window_ventilation.yaml)
   to `blueprints/automation/xcc/bathroom_window_ventilation.yaml` in your Home Assistant
   configuration directory. Open **Settings → Automations & scenes → Blueprints**
   and create an automation from **Bathroom window ventilation reminders**.
   Reload automations if the blueprint is missing.
2. Select your IKEA humidity and window contact entities and an outdoor
   temperature sensor that reports in Celsius.
3. Under **Mobile notifications and Wi-Fi helpers**, pair each phone's
   notification target with its own Wi-Fi presence entity. A
   `notify.mobile_app_*` action sends both text and speech on Android.
   A `notify` entity sends text.

   ```yaml
   notify.mobile_app_pixel: input_boolean.pixel_home_wifi
   notify.mobile_app_galaxy: device_tracker.deco_galaxy
   ```

   Use the existing per-phone Wi-Fi toggle if you have one. A Deco tracker
   reports the phone's connection directly, while a confirmed Wi-Fi toggle
   follows the arrival and departure delays configured for that helper.
4. Set the Android text-to-speech language to Czech and keep media volume
   audible. The blueprint uses [Companion App text-to-speech notifications](https://companion.home-assistant.io/docs/notifications/notifications-basic/#text-to-speech-notifications).
5. To escalate to parents, enter their two phones under **Parent mobile
   notifications and Wi-Fi helpers**, with each phone's own Wi-Fi helper:

   ```yaml
   notify.mobile_app_parent_one: input_boolean.parent_one_home_wifi
   notify.mobile_app_parent_two: input_boolean.parent_two_home_wifi
   ```

   The two parent delays default to 30 minutes. For opening, humidity must
   stay above the opening threshold for that long with the window closed.
   For closing, the window must have been open for that long and humidity
   must be below the closing threshold when the alert is sent. Each parent
   receives the reminder once per window episode. If a parent is away, the
   automation checks again while the episode is active.

With the defaults, humidity must stay above 60% for 20 minutes with the
window closed. If humidity is already below 50% when the window opens, the
closing reminder starts immediately. Otherwise it starts when humidity falls
below 50% with the window open. Each active reminder repeats once a minute until
the requested window change. Each send requires an outdoor temperature
below 18 °C and that phone's Wi-Fi presence. Restarting Home Assistant or
reloading automations resets pending humidity timing and the record of which
parents received the current reminder.

## Visitors mode

The [Visitors blueprint](../blueprints/automation/xcc/visitors.yaml) uses a
dashboard toggle to pause selected automations and apply selected scenes.
It works independently of the XCC integration.

1. Copy `blueprints/automation/xcc/visitors.yaml` into your Home Assistant
   configuration directory at `blueprints/automation/xcc/visitors.yaml`.
   Reload automations if needed to discover it.
2. Open **Settings → Devices & services → Helpers → Create helper → Toggle**.
   Name it **Visitors** and note its entity ID (usually `input_boolean.visitors`).
3. Under **Settings → Automations & scenes → Blueprints**, create an automation
   from **Visitors**. Select the helper, two or more automations to pause, and
   two or more scenes to activate. Save and leave this automation enabled.
   Do not include the Visitors automation in its own selection.
4. Edit your dashboard, add a **Manual** card, and paste
   [visitors_dashboard.yaml](visitors_dashboard.yaml). Replace the entity ID
   if your helper has a different one. The card shows an on/off switch.

**On:** stops running actions in the selected automations, disables them, then
applies the scenes in the selected order. **Off:** enables all selected
automations and leaves the current scene settings alone. Re-enabling does not
itself trigger an automation, but future triggers can change those settings.
Scenes apply settings once and do not have a persistent on/off state; the helper
shows whether Visitors mode is enabled. For overlapping scenes, the last applied
scene wins for shared entities.

The helper restores its previous value after a restart, and the blueprint
reapplies that mode at Home Assistant startup. Turning Visitors off enables every
selected automation, even ones that were disabled before Visitors was turned on.
Use the helper switch for normal operation; the automation's own enable switch
controls whether the blueprint runs at all. Manual **Run actions** applies the
helper's current mode without toggling it.

## Deco household Wi-Fi notifications

`deco_household_wifi_notifications.yaml` is an automation blueprint for
notifying when household mobile devices join or leave the home Wi-Fi exposed by
the Deco integration.

1. In Home Assistant, open **Settings → Automations & scenes → Blueprints** and
   import the YAML file from this repository.
2. Create an automation from **Deco household Wi-Fi presence notifications**.
3. Select the Deco `device_tracker` entities for the household phones and
   tablets, select one or more **notify** entities as notification targets, and
   retain the five-minute delay (or adjust it to suit the mesh).

For example, select `notify.alices_phone` and `notify.bobs_phone`. These are
entities (not the legacy `notify.mobile_app_*` action names) and can be found in
**Settings → Devices & services → Entities**.

Optionally set **Device aliases** to a YAML mapping such as the following. The
alias is used in alerts; devices omitted from the mapping retain their Deco name.

```yaml
device_tracker.deco_alices_iphone: Alice
device_tracker.deco_bobs_pixel: Bob
```

Both joining and leaving must remain stable for the confirmation interval. That
prevents duplicate “left” and “connected” alerts when a phone briefly changes
between Deco mesh nodes.

## Confirmed Wi-Fi presence

`deco_confirmed_wifi_presence.yaml` is the more robust option for a Deco mesh.
Create one `input_boolean` helper for each household device, then create one
automation from this blueprint for that device and helper. Set the helper to
match the device's current presence before enabling the automation.

The helper changes only after a confirmed arrival or departure. A short mesh
handoff therefore leaves it unchanged, and the later return to `home` does not
generate a false arrival notification.

Arrival and departure have separate confirmation delays. By default, the device
must remain `home` for one minute to confirm an arrival, or `not_home` for ten
minutes to confirm a departure. Roaming gaps shorter than the departure delay
produce neither a departure notification nor a subsequent arrival notification.
Longer gaps can still be mistaken for a departure.

When updating an existing automation, keep `confirmation_delay` as the departure
delay input and add `arrival_confirmation_delay`. Existing explicit values for
`confirmation_delay` remain in effect; updating the blueprint does not replace
them with the new default. For a ten-minute departure delay and one-minute
arrival delay, use these values under `use_blueprint.input`:

```yaml
confirmation_delay: 10
arrival_confirmation_delay: 1
```

Update the installed blueprint and reload automations after saving the input
changes. Reloading resets any pending confirmation interval.
