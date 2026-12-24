# Lyrion CLI Integration

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)
[![maintained](https://img.shields.io/maintenance/yes/2026.svg)](#)
[![maintainer](https://img.shields.io/badge/maintainer-%20%40petes--UK-blue.svg)](#)
[![version](https://img.shields.io/github/v/release/peteS-UK/lyrion_cli)](#)

This repo contains a Home Assistant integration with actions for the Lyrion/Squeezebox CLI/API. The `method` and `query` actions duplicate the call_method and call_query actions which already exist in the core Squeezebox integration, which we believe at some point may be depreacted, due to a desire from the core Home Assistant team to restrict access to complex APIs in favour of more use specific actions. The `query` action returns its result using the modern response variable mechanism, rather than call_query which stored the result in a state attribute.

For a query action, you can target either a Squeezebox device, or a Squeezebox media player entity. Only one device or entity may be targetted by each query. For a method action, you can target multiple devices or entities, or a combination of both.

This is a companion component to the official [Squeezebox](https://www.home-assistant.io/integrations/squeezebox/) integration. It uses the LMS and player information that is created and maintained by the official component, rather than managing a duplicate set of this information itself. As such, it's dependent on the official installation being installed and configured.

## Installation

The preferred installation approach is via Home Assistant Community Store - aka [HACS](https://hacs.xyz/).

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=peteS-UK&repository=lyrion_cli&category=integration)

If you want to download the integration manually, create a new folder called lyrion_cli under your custom_components folder in your config folder. If the custom_components folder doesn't exist, create it first. Once created, download the files from the [github repo](https://github.com/peteS-UK/lyrion_cli/tree/main/custom_components/lyrion_cli) into this lyrion_cli folder.

Once downloaded either via HACS or manually, restart your Home Assistant server.

## Configuration

Configuration is done through the Home Assistant UI.  Once you're installed the integration, go into your Integrations (under Settings, Devices & Services), select Add Integration, and choose the Lyrion CLI integration, or click the shortcut button below (requires My Homeassistant configured).

[![Add Integration to your Home Assistant
instance.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=lyrion_cli)

## Usage

Usage is the same as call_method and call_query. See the docs at https://www.home-assistant.io/integrations/squeezebox/#actions

In addition, the query action supports an additional timeout attribute

| Data attribute | Optional | Description                                                                          |
| -------------- | -------- | ------------------------------------------------------------------------------------ |
| `timeout`      | yes      | The number of seconds to wait before the query times out. The default is 10 seconds. |

### Get alarm data

The `lyrion_cli.get_alarm_data` action targets one Squeezebox device or media player
entity. Its response contains `count`, the player's overall `alarms_enabled` setting
(a boolean), and up to the first 100 alarms in `alarms_loop`. Without an `alarm_id`,
`count` is the total returned by LMS, which may exceed the number of alarms in the
list. Optionally supply `alarm_id` to filter the list; `count` is then the number of
matches in the first 100 alarms, or zero if none match.

```yaml
action: lyrion_cli.get_alarm_data
target:
  entity_id: media_player.example
data:
  alarm_id: f49df869
response_variable: alarm_data
```

You might use this response data to create a sensor entity for the alarm data.  For example

```yaml
template:
  - triggers:
      - trigger: time_pattern
        minutes: "/15"
      - trigger: homeassistant
        event: start
    actions:
      - action: lyrion_cli.get_alarm_data
        target:
          entity_id: media_player.kitchen
        response_variable: alarm_data
    sensor:
      - name: "Kitchen Alarms"
        unique_id: kitchen_lyrion_alarms
        state: "{{ alarm_data.count | default(0) }}"
        attributes:
          alarms_enabled: "{{ alarm_data.alarms_enabled | default(false) }}"
          alarms: "{{ alarm_data.alarms_loop | default([]) }}"

```
