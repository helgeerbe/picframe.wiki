- [Overview](#overview)
- [Preconditions](#preconditions)
- [Home Assistant's Device Discovery](#home-assistants-device-discovery)
- [Helpers](#helpers)
  - [input_number](#input_number)
    - [picframe.time_delay](#picframetime_delay)
    - [picframe.brightness](#picframebrightness)
  - [input_text](#input_text)
    - [picframe_date_from](#picframe_date_from)
    - [picframe_date_to](#picframe_date_to)
    - [picframe_location_filter](#picframe_location_filter)
    - [picframe_tags_filter](#picframe_tags_filter)
  - [input_select](#input_select)
    - [picframe_directory](#picframe_directory)
- [Cards](#cards)
  - [Image Card](#image-card)
- [Automations](#automations)
- [Template Sensor](#template-sensor)

## Overview

The image below shows the full integration of picture_frame into Home Assistant. A user friendly 'step-by-step' instruction will be published on Wolfgang's blog [www.thedigitalpictureframe.com](https://www.thedigitalpictureframe.com/) as soon this picture_frame version is released.

Here we will only provide the required files for the integration.

[[/images/homeassistant/hass_overview.png | Overview Home Assistant integration of picture_frame]]

## Preconditions

- Home Assistant has to be up and running
  -Home Assistant device discovery has to be enabled (which by default is)
- Home Assistant's mqtt interface has to be enabled and connected to your mqtt broker
- picture_frame's mqtt interface has to be enabled and is connected to your mqtt broker
- If you enabled SSL to connect to your Home Assistant instance, you have to enable SSL also in picture_frame's web server (if SSL is enabled, Home Assistant will always use SSL no matter if you call http or https to retrieve the images)
- Home Assistant identifys picture_frame through its configured 'device_id'. Default is 'picframe'. This id has to be unique. So for a second picture_frame you have to change it. And accordingly all references to it in the following example scripts.

## Home Assistant's Device Discovery

If the [preconditions](#preconditions) are met. picture_frame will send on network connect auto discovery messages to Home Assistant.

So after a while you schould find picture_frame in Home Assistants 'settings -> Integration -> MQTT -> devices'. Listed with its configured device_id which is by default 'picframe'.

In the device overview you should see all discoverd switches ans sensors.

[[/images/homeassistant/hass_mqtt_device.png | Overview Home Assistant picframe device]]

If anything goes wrong, or you delete an entity from picture_frame by mistake. Don't worry. You can delete the whole device and after a new connection of picture_frame it will appear again.

## Helpers

Switches and sensors could be used directly in Home Assistant cards. For input elements like text fields or the brightness slider you have to create the elements first.

Unfortunatele Home Assistant doesn't provide a YAML import for helpers. You have to crete them over the GUI manually.

### input_number

#### picframe.time_delay

[[/images/homeassistant/hass_picframe_time_delay.png | Helper time delay]]

#### picframe.brightness

[[/images/homeassistant/hass_picframe_brightness.png | Helper brightness]]

### input_text

input_text support regular expressions. They are used to enter a valid date format, which can be processd.

Country | Format | Regex
--- | --- | ---
Germany | dd.mm.yy | `^(0[1-9]\|[12][0-9]\|3[01])\.(0[1-9]\|1[012])\.\d{4}$`

If you define other date formats please share them with us, so we can extend the list. To test the regex I find this site very helpful [regex101.com](https://regex101.com/r/acvpss/1)

For date input you can also use the date picker helper. But this limits you to the standard unix time. So you can't pick a day before 1970.

#### picframe_date_from

[[/images/homeassistant/hass_picframe_date_from.png | width=100 | Helper date from]]

#### picframe_date_to

[[/images/homeassistant/hass_picframe_date_to.png | Helper date to]]

#### picframe_location_filter

[[/images/homeassistant/hass_picframe_location_filter.png | Helper location filter]]

#### picframe_tags_filter

[[/images/homeassistant/hass_picframe_tags_filter.png | Helper tags filter]]

### input_select

#### picframe_directory

[[/images/homeassistant/hass_picframe_directory.png | Helper directory]]
## Cards

If you create a new card in Home Assistant you can switch from visual editing to yaml editor. Download the corresponding yaml-files and paste them in to the editor.
### Image Card

Download [hass_card_image.yaml](files/homeassistant/hass_card_image.yaml "Home Assistant image card yaml")

Search for

```yaml
...
      ![Image](https://myhost:9000/{{
      states('sensor.picframe_image') | urlencode }})
...

```
and replace `myhost:9000` with the correct 'hostname' and 'port number'.

## Automations

## Template Sensor
