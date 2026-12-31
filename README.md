# Home Check for Home Assistant

Home Check tells you when something in your smart home needs attention. It adds six sensors and changes none of your devices or automations.

| Sensor | What it shows |
|---|---|
| `sensor.home_check_status` | `Healthy` or `Attention` |
| `sensor.home_check_devices_offline` | Devices that have been unavailable for more than an hour |
| `sensor.home_check_low_batteries` | Batteries below 20% |
| `sensor.home_check_updates_waiting` | Updates you haven't installed |
| `sensor.home_check_broken_automations` | Automations that failed to load |
| `sensor.home_check_backup_age` | Days since the last successful automatic backup |

Each counting sensor lists the names in its `items` attribute. Updates waiting don't change the status.

**Beta:** the version 0.2.0 checks run on one Raspberry Pi and were tried on a second system with 933 entities. Please [open an issue](../../issues) if yours behaves differently.

## Install

1. Copy `packages/home_check.yaml` to `/config/packages/`.
2. Add this to `configuration.yaml`. If you already have a `homeassistant:` section, add only the second line to it.

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Check your configuration in **Developer tools**, then restart Home Assistant.

The sensors update at start-up and once an hour. A backup age of 999 means that no automatic backup was found.

TVs and media players don't count as offline, because many drop off when they're switched off. To leave out any other device, give it the label `home_check_ignore` on its device page.

## Show it on a dashboard

Add a Markdown card:

```yaml
type: markdown
title: Home check
content: |
  **{{ states('sensor.home_check_status') }}**
  {% for s in ['devices_offline', 'low_batteries', 'broken_automations'] %}
  {%- for i in state_attr('sensor.home_check_' ~ s, 'items') or [] %}
  - {{ i }}
  {%- endfor %}
  {%- endfor %}
```

## Get a phone message

Replace `notify.notify` with your phone's notify action if you like.

```yaml
alias: Home check needs attention
triggers:
  - trigger: state
    entity_id: sensor.home_check_status
    to: Attention
    for: "02:00:00"
actions:
  - action: notify.notify
    data:
      message: Something in your smart home needs attention.
```

## Privacy

Everything stays in your Home Assistant. Home Check sends nothing to us or anyone else.

## Who makes this

[Lifestyle Automations](https://lifestyleautomations.co.za/), a home automation company in South Africa. The code was written with AI help. If you'd rather have someone look after your system, we offer a paid [Smart Home Care Plan](https://lifestyleautomations.co.za/#care-plan) worldwide.

Not affiliated with Home Assistant or the Open Home Foundation.
