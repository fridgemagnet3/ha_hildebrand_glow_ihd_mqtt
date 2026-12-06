The main useful thing here is the [energy-cost-tracker template](energy-cost-tracker.yaml), which can be used with the Energy Dashboard to correctly track electricity and gas costs, included standing charges and (for electricity), variable rate tariffs. This is a reworked version from https://github.com/megakid/ha_hildebrand_glow_ihd_mqtt/issues/77. The template sits outside of the Glow IHD MQTT integration and can just be dropped into HA. 

The updates to the integration itself do something similar for the _Smart Meter Electricity: Cost (Today)_ sensor from the the IHD itself. This is based on a proposed change from https://github.com/megakid/ha_hildebrand_glow_ihd_mqtt/issues/87. This _could_ be used with the Energy Dashboard but the template is cleaner and avoids potential reset issues around midnight. Hence how worthwhile this integration change is questionable and I may drop trying to keep it in-sync with the upstream repo.... 

# hildebrand_glow_ihd
Hildebrand Glow IHD Local MQTT Home Assistant integration

Inspired and heavily based on [@robertalexa](https://github.com/robertalexa) forum thread here: https://community.home-assistant.io/t/glow-hildebrand-display-local-mqtt-access-template-help/428638

# Guide

## Installation & Usage

1. Install MQTT Addon (https://home-assistant.io/components/mqtt/) - required for this integration to work
2. Buy a Hildebrand Glow IHD device (https://shop.glowmarkt.com/products/display-and-cad-combined-for-smart-meter-customers)
3. Follow this blog post to connect the Hildebrand Glow IHD device (https://medium.com/@joshua.cooper/glow-local-mqtt-f69b776b7af4)
4. Add repository to HACS (see https://hacs.xyz/docs/faq/custom_repositories) - use "https://github.com/fridgemagnet3/ha_hildebrand_glow_ihd_mqtt" as the repository URL.
5. Install the `hildebrand_glow_ihd_mqtt` integration inside HACS
6. Restart HA
7. Add Hildebrand Glow IHD MQTT integration using the normal HA integration configuration screen - note if you leave the Device ID as '+' it will automatically detect all Hildebrand Glow IHD devices publishing to your MQTT - this is the recommended way.
8. Your various `sensor`s will be named something like `sensor.smart_meter...` grouped as devices.

![image](https://user-images.githubusercontent.com/1478003/173249987-4724af89-ceaa-4422-a426-4b8a2b16d98e.png)
