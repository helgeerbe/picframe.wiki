- [Overview](#overview)
- [Preconditions](#preconditions)
- [Home Assistant's Device Discovery](#home-assistants-device-discovery)
- [Cards](#cards)
- [Helpers](#helpers)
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

## Cards

## Helpers

## Automations

## Template Sensor
