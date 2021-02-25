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
  - [Filter Card](#filter-card)
  - [Text Overlay Card](#text-overlay-card)
  - [Settings Card](#settings-card)
- [Automation.yaml](#automationyaml)
- [Configuration.yaml](#configurationyaml)

## Overview

The image below shows the full integration of picture_frame into Home Assistant. A user friendly 'step-by-step' instruction will be published on Wolfgang's blog [www.thedigitalpictureframe.com](https://www.thedigitalpictureframe.com/) as soon this picture_frame version is released.

Here we will only provide the required files for the integration.

[[/images/homeassistant/hass_overview.png | Overview Home Assistant integration of picture_frame]]

## Preconditions

- Home Assistant has to be up and running
- Home Assistant device discovery has to be enabled (which by default is)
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

```YAML
...
      ![Image](http://myhost:9000/{{
      states('sensor.picframe_image') | urlencode }})
...
```

and replace `myhost:9000` with the correct 'hostname' and 'port number'. If you enabled SSL in picture_frame's webserver change `http`to `https`.

### Filter Card

Download [hass_card_filter.yaml](files/homeassistant/hass_card_filter.yaml "Home Assistant filter card yaml")

Adjust date format, if needed. It has to correspondend to the regular expression in you [date_from](#picframe_date_from) / [date_to](#picframe_date_to) helper.

```YAML
...
  - entity: input_text.picframe_date_from
    name: Bilder ab (TT.MM.JJJJ)
  - entity: input_text.picframe_date_to
    name: Bilder bis (TT.MM.JJJJ)
...
```

### Text Overlay Card

Download [hass_card_overlay.yaml](files/homeassistant/hass_card_overlay.yaml "Home Assistant overlay card yaml")

### Settings Card

Download [hass_card_settings.yaml](files/homeassistant/hass_card_settings.yaml "Home Assistant settings card yaml")

## Automation.yaml

Download [hass_automation.yaml](files/homeassistant/hass_automation.yaml "Home Assistant automation yaml")

Search for

```YAML
...
      "%d.%m.%Y"
...
```

and change it to the date format you are expecting in [date_from](#picframe_date_from) / [date_to](#picframe_date_to) helpers. The time format could be found here: [docs.python.org datetime](https://docs.python.org/3.8/library/datetime.html#strftime-and-strptime-behavior)

Append the file to your `automation.yaml`
## Configuration.yaml

Download [hass_configuration.yaml](files/homeassistant/hass_configuration.yaml "Home Assistant configuration yaml")

To show the image date in the correct local date format you have to format it to your needs.

```YAML
sensor:
  - platform: template
    sensors:
      picframe_image_date:
        value_template: "{{ state_attr('sensor.picframe_image', 'EXIF DateTimeOriginal') | int | timestamp_custom('%d. %b. %Y %H:%M') }}"
        friendly_name: "Datum"
```

The time format could be found here: [docs.python.org datetime](https://docs.python.org/3.8/library/datetime.html#strftime-and-strptime-behavior)

Copy the sniplet to the appropriate section in your `configuration.yaml`
