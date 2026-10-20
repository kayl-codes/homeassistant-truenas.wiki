# A NAS That Is Not Always On

Many people power their TrueNAS up only when it is needed, for example for a nightly backup run, and shut it down again afterwards. This page explains how the integration behaves in that setup and how to make it reconnect quickly.

---

## 💡 What Happens When the NAS Is Offline

There are two different situations:

* **The NAS goes offline while Home Assistant is running.** The integration stays set up, its entities become `unavailable`, and the next poll after the NAS is back reconnects on its own (60 s by default, see **Options → Poll interval**). Nothing to do here.
* **The NAS is offline while Home Assistant starts** (or while the integration is reloaded). The integration cannot finish its setup and Home Assistant retries it with a growing delay: 5 s, 10 s, 20 s, … up to **10 minutes** between attempts. This retry delay is part of Home Assistant itself and cannot be changed by an integration. Without help, a NAS that comes up later can take up to 10 minutes to show up in Home Assistant.

The rest of this page is about the second case.

---

## 🚀 Built In: Reconnect When the NAS Announces Itself

From **v2.12.1**, the integration retries right away when the NAS announces itself on the network (zeroconf / mDNS). TrueNAS does this on every boot, so in most home networks no extra setup is needed.

This works only when Home Assistant can see the NAS's mDNS announcements:

* The [Zeroconf](https://www.home-assistant.io/integrations/zeroconf/) integration is enabled (it is part of `default_config`).
* Home Assistant and the NAS are in the **same network segment**. mDNS does not cross VLANs or routed subnets, unless your router or firewall runs an mDNS reflector / repeater.

If that is not the case in your network, use one of the automations below.

---

## 🛠️ Automation: Reload When the NAS Answers a Ping

This works in every network, including setups with VLANs.

### 1. Add a Ping sensor for the NAS
1. Go to **Settings → Devices & Services → Add Integration → Ping (ICMP)**.
2. Enter the IP address or hostname of your NAS.
3. Note the entity ID of the new binary sensor, for example `binary_sensor.truenas`.

### 2. Create the automation
Replace the two entity IDs with your own:
* `binary_sensor.truenas`: the Ping sensor from step 1.
* `sensor.truenas_uptime`: any entity of the TrueNAS integration. It tells the action which integration entry to reload, and the condition skips the reload when the integration is already connected.

```yaml
alias: "TrueNAS: reconnect when the NAS is online"
triggers:
  - trigger: state
    entity_id: binary_sensor.truenas
    to: "on"
    # Give the TrueNAS API a moment to start after the network is up.
    for:
      seconds: 30
conditions:
  - condition: state
    entity_id: sensor.truenas_uptime
    state: unavailable
actions:
  - action: homeassistant.reload_config_entry
    target:
      entity_id: sensor.truenas_uptime
mode: single
```

---

## 🔁 Automation: Power Up, Run Tasks, Shut Down

If Home Assistant itself starts the NAS (for example via Wake-on-LAN or a smart plug), you can wait for it inside the same automation and then run your TrueNAS tasks. The example uses Wake-on-LAN; replace the MAC address, the entity IDs and the task entity with your own.

```yaml
alias: "TrueNAS: nightly backup run"
triggers:
  - trigger: time
    at: "02:00:00"
actions:
  - action: wake_on_lan.send_magic_packet
    data:
      mac: "00:11:22:33:44:55"
  # Wait until the NAS answers on the network (max. 10 minutes).
  - wait_for_trigger:
      - trigger: state
        entity_id: binary_sensor.truenas
        to: "on"
    timeout:
      minutes: 10
    continue_on_timeout: false
  # Reconnect the integration right away instead of waiting for its retry.
  - delay:
      seconds: 30
  - action: homeassistant.reload_config_entry
    target:
      entity_id: sensor.truenas_uptime
  # Wait until the integration is connected again.
  - wait_template: "{{ not is_state('sensor.truenas_uptime', 'unavailable') }}"
    timeout:
      minutes: 5
    continue_on_timeout: false
  # Your tasks, e.g. an rsync task.
  - action: truenas_ce.rsync_run
    target:
      entity_id: sensor.truenas_rsync_backup
  # Wait until the rsync task has finished before shutting down.
  - wait_template: >-
      {{ states('sensor.truenas_rsync_backup') not in ['RUNNING', 'WAITING'] }}
    timeout:
      hours: 2
    continue_on_timeout: false
  - action: truenas_ce.system_shutdown
    target:
      entity_id: sensor.truenas_uptime
```

All actions for running tasks and for shutting the NAS down are listed in the README under [Actions](https://github.com/kayl-codes/homeassistant-truenas#actions).

---

## ❓ Troubleshooting

* **The integration still takes minutes to reconnect.** Check whether the announcement reaches Home Assistant: with [debug logging](https://github.com/kayl-codes/homeassistant-truenas#enabling-debug) enabled, the log shows `discovered while waiting to retry setup, retrying now` when the NAS comes up. If that line never appears, mDNS does not reach Home Assistant; use the Ping automation.
* **The reload runs, but the integration is still not connected.** The TrueNAS API can take a bit longer than the network to start. Increase the `for:` / `delay:` of 30 s.
