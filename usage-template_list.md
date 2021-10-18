## <a name="template-list"></a>List of templates to use in your "view"-file  
This is the in-depth list of our "usage" templates. 

> **Note:** *Depending on the card you use, there are different things to set. Sometimes the entity is needed, sometimes the entity needs to be set as a variable, eg. ulm_card_xy_entity. In the template list is explained what you have to set.*  
> *On this page, ![#3d5afe](https://via.placeholder.com/10/3d5afe/000000?text=+) variables have a blue square in front, ![#ff9101](https://via.placeholder.com/10/ff9101/000000?text=+) entries itself have an orange square in front, to help differentiate between the two.*

### Chips  

#### <a name="chip_temperature"></a>Chip - temperature  
<table>
<tr>
<td width="50%">This `chip` is to display a weather icon together with the outside and inside temperature.</td>
<td width="50%"><img src="./screenshots/chip_temperature.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_temperature
  variables:
    ulm_chip_temperature_inside: sensor.my_temperature_sensor_inside
    ulm_chip_temperature_outside: sensor.my_temperature_sensor_outside
    ulm_chip_temperature_weather: weather.my_weather_provider 
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_temperature
variables:
  ulm_chip_temperature_inside: sensor.my_temperature_sensor_inside
  ulm_chip_temperature_outside: sensor.my_temperature_sensor_outside
  ulm_chip_temperature_weather: weather.my_weather_provider
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/20/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_temperature_inside</td>
<td>sensor.livingroom_temperature</td>
<td>yes</td>
<td>This is the sensor that provides your inside temperature. The state of this sensor should represent a numeric value (°C or °F doesn't matter).</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/20/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_temperature_outside</td>
<td>sensor.outside_temperature</td>
<td>yes</td>
<td>This is the sensor that provides your outside temperature. If you want to use eg. a temperature value from your weather provider, you'd need to setup a template sensor first. The state of this sensor should represent a numeric value (°C or °F doesn't matter).</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/20/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_temperature_weather</td>
<td>weather.accu_weather</td>
<td>yes</td>
<td>This is the sensor from your weather provider, like AccuWeather or DarkSky. The state of this sensor should provide a value like "rainy" or "cloudy" or something like that. If you're using one of the standard weather providers in HA, the state already is this value.</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="chip_icon_only"></a>Chip - icon only
<table>
<tr>
<td width="50%">This `chip` displays just an icon.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_icon_only
  variables:
    ulm_chip_icon_only: '❤️'
``` 
</td>
</tr>
</table>

<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_icon_only
variables:
  ulm_chip_icon_only: '❤️'
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_only</td>
<td>❤️</td>
<td>no</td>
<td>This is the icon to show. See [icons](#icons) at the end of this page to read more about the used unicode `emojis`.</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="chip_icon_state"></a>Chip - icon with state  
<table>
<tr>
<td width="50%">This `chip` displays an icon and a label, where the label can be any state of a sensor you configure.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_icon_state
  variables:
    ulm_chip_icon_state_icon: '🛏️'
    ulm_chip_icon_state_entity: sensor.bed_occupancy
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_icon_state
variables:
  ulm_chip_icon_state_icon: '🛏️'
  ulm_chip_icon_state_entity: sensor.bed_occupancy
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_state_icon</td>
<td>🛏️</td>
<td>yes</td>
<td>This is the icon to show. See <a href="#icons">icons</a> at the end of this page to read more about the used unicode `emojis`.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_state_entity</td>
<td>sensor.bed_occupancy</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="chip_icon_double_state"></a>Chip - icon with double state   
<table>
<tr>
<td width="50%">This `chip` displays an icon and a two labels, where each label can be any state of a sensor you configure.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

 ```yaml
- type: 'custom:button-card'
  template: chip_icon_double_state
  variables:
    ulm_chip_icon_double_state_icon: '💻'
    ulm_chip_icon_double_state_entity_1: sensor.nas_disk_used
    ulm_chip_icon_double_state_entity_2: sensor.nas_cpu_load
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_icon_double_state
variables:
  ulm_chip_icon_double_state_icon: '💻'
  ulm_chip_icon_double_state_entity_1: sensor.nas_disk_used
  ulm_chip_icon_double_state_entity_2: sensor.nas_cpu_load
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_double_state_icon</td>
<td>💻</td>
<td>yes</td>
<td>This is the icon to show. See [icons](#icons) at the end of this page to read more about the used unicode `emojis`.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_double_state_entity_1</td>
<td>sensor.nas_disk_used</td>
<td>yes</td>
<td></td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_icon_double_state_entity_2</td>
<td>sensor.nas_cpu_load</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="chip_back"></a>Chip - back button   
<table>
<tr>
<td width="50%">This is a `back-button`, primarly used if you switch between views and want a convenient way back. Set the `tap-action` to navigate back to the default view, eg. home.</td>
<td width="50%"><img src="./screenshots/chip_return.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_back
  variables:
    ulm_chip_back_path: /ui-lovelace-minimalist/home
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_back
variables:
  ulm_chip_back_path: /ui-lovelace-minimalist/home
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_back_path</td>
<td>see example code above</td>
<td>yes</td>
<td>Set the navigation path to your default view, eg. <i>ui-lovelace-minimalist/home</i> or <i>lovelace</i></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="chip_presence_detection"></a>Chip - presence counter   
<table>
<tr>
<td width="50%">This `chip` shows you the actual presence in your home. Shows residents and guests (guests only if one or more).</td>
<td width="50%"><img src="./screenshots/chip_localisation_present.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_presence_detection
  variables:
    ulm_chip_presence_counter_residents: sensor.my_residents_counter
    ulm_chip_presence_counter_guests: sensor.my_guests_counter
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_presence_detection
variables:
  ulm_chip_presence_counter_residents: sensor.my_residents_counter
  ulm_chip_presence_counter_guests: sensor.my_guests_counter
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_presence_counter_residents</td>
<td>sensor.my_residents_counter</td>
<td>yes</td>
<td>This is the sensor that shows your residents counter.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_presence_counter_guests</td>
<td>sensor.my_guests_counter</td>
<td>yes</td>
<td>This is the sensor that shows your guests counter.</td>
</tr>
</table>
<br />
</details>
</td>
</tr>
</table>

#### <a name="chip_power_consumption"></a>Chip - electric consumption  
<table>
<tr>
<td width="50%">This `chip` shows you the electric consumption from a sensor. Configurable to show power (kWh) or price (currency).</td>
<td width="50%"><img src="./screenshots/power_consumption.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: chip_power_consumption
  variables:
    ulm_chip_electric_consumption: sensor.my_electric_power_consumption
    ulm_chip_electric_price: sensor.my_electric_power_price
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: chip_power_consumption
variables:
  ulm_chip_electric_consumption: sensor.my_electric_power_consumption
  ulm_chip_electric_price: sensor.my_electric_power_price
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/20/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_electric_consumption</td>
<td>sensor.my_electric_power_consumption</td>
<td>yes</td>
<td>This is your consumed energy. This is the sensor, that shows how many *kWh*s are consumed.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/20/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_chip_electric_price</td>
<td>sensor.my_electric_power_price</td>
<td>no</td>
<td>This is the price for your consumed energy, if you have such a sensor. This should be a sensor that shows a price in your defined currency. If this variable is not set, the chip shows only the *kWh*s! If this variable is set the chip shows the price for the consumed energy!</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

### <a name="card_title"></a>Title   
<table>
<tr>
<td width="50%">Titles (and optionally subtitles) are used to seperate different areas in your design.</td>
<td width="50%"><img src="./screenshots/title.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: 
  name: My Title
  label: 'Subtitle'  
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_title
name: My Title
label: 'Subtitle'  
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>name</td>
<td>My_Title</td>
<td>yes (one of or both)</td>
<td>This is a main title</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>label</td>
<td>My_Subtitle</td>
<td>yes (one of or both)</td>
<td>Thi is a subtitle</td>
</tr>
<tr>
<td colspan=4>You can use one, the other or both! At least one is required.<br>Just use the main title for bigger headlines (=divider) and the subtitle for smaller ones.</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

### Vertical buttons  
Vertical buttons are just another style of buttons, mainly you can display an icon, a state *and* a label, all aligned vertically. 

> In previous versions of this "theme" these buttons were called *scenes*, as these were primarly used for showing different presence states. If you still want to use these as in previous versions, please refer to the [examples page](examples.md).

![Scene](./screenshots/scene.gif)

<details>
<summary>Usage</summary>

##### <a name=""></a>Example

```yaml
- type: 'custom:button-card'
  template: vertical_buttons
  entity: sensor.present
```

##### <a name=""></a>Variables  
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

</details>

### Cards 

### 1-line cards

#### <a name="card_generic"></a>Generic (aka sensor) 
<table>
<tr>
<td width="50%">This is the `generic-card` to display values from a sensor, eg. to show humidity, your next waste collection date or whatever sensor value is provided.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_generic
  entity: sensor.next_waste_collection
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_generic
entity: sensor.next_waste_collection
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>sensor.next_waste_collection</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_generic_swap"></a>Generic swapped  
<table>
<tr>
<td width="50%">This is the same as the `generic-card`, but with <i>name</i> and <i>state</i> swapped.</td>
<td width="50%"><img src="./screenshots/generic.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_generic_swap
  entity: sensor.next_waste_collection
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_generic_swap
entity: sensor.next_waste_collection
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>sensor.next_waste_collection</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_light"></a>Light   
<table>
<tr>
<td width="50%">This is the `light-card`, used to toggle a light or a light group. Shows state of the light and, if available, brightness in %.</td>
<td width="50%"><img src="./screenshots/light.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_light
  entity: light.my_livingroom_light
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_light
entity: light.my_livingroom_light
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>light.my_livingroom_light</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_light_slider"></a>Light slider (by schumijo)   
<table>
<tr>
<td width="50%">The `light-slider-card` controls a light with the added possibilty to control the brightness of your light with a slider. </td>
<td width="50%"><img src="./screenshots/light_slider.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_light_slider
  variables:
    ulm_card_light_slider_name: Livingroom Light
  entity: light.my_livingroom_light
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_light_slider
variables:
  ulm_card_light_slider_name: Livingroom Light
entity: light.my_livingroom_light
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_light_slider_name</td>
<td>Livingroom light</td>
<td>no</td>
<td>If you want to set a specific name, eg. because your friendly name is too long for the card, this is the place to fill it in. If this is not set, the friendly name will be used.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>light.my_livingroom_light</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_power_outlet"></a>Power Outlet  
<table>
<tr>
<td width="50%">This is the `power-outlet-card`. It shows you the state of a power outlet, and if configured, the actual power consumption of the power outlet.</td>
<td width="50%"><img src="./screenshots/outlet.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_power_outlet
  variables:
    ulm_card_power_outlet_consumption_sensor: sensor.power_outlet_livingroom_consumption 
  entity: switch.power_outlet_livingroom
  name: Power Outlet Livingroom
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_power_outlet
variables:
  ulm_card_power_outlet_consumption_sensor: sensor.power_outlet_livingroom_consumption 
entity: switch.power_outlet_livingroom
name: Power Outlet Livingroom
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_power_outlet_consumption_sensor</td>
<td>sensor.power_outlet_livingroom_consumption</td>
<td>no</td>
<td>If you set this sensor, the `power-outlet-card` shows the energy consumption next to the state.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>switch.power_outlet_livingroom</td>
<td>yes</td>
<td></td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>name</td>
<td>Power Outlet Livingroom</td>
<td>yes</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_binary_sensor"></a>Binary sensor  
<table>
<tr>
<td width="50%">The `binary-sensor-card` is to show the state (on/off, open/close, etc.) of a binary sensor, eg. your garage door or a window contact sensor.</td>
<td width="50%"><img src="./screenshots/binary_sensor-1.png"><br><img src="./screenshots/binary_sensor-2.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_binary_sensor
  entity: binary_sensor.garage_door
  show_last_changed: true
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_binary_sensor
entity: binary_sensor.garage_door
show_last_changed: true
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>binary_sensor.garage_door</td>
<td>yes</td>
<td>The <i>binary_sensor</i> to show</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>show_last_changed</td>
<td>13 minutes ago</td>
<td>no</td>
<td>Set this to <i>true</i> or <i>false</i>. This is set to <i>true</i> be default and shows the `last_changed` attribute of your <i>binary_sensor</i>.</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_input_boolean"></a>Input boolean  
<table>
<tr>
<td width="50%">The `input-boolean-card` is to switch an `input_boolean` on or off.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_input_boolean
  entity: input_boolean.guest_mode
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_input_boolean
entity: input_boolean.guest_mode
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>input_boolean.guest_mode</td>
<td>yes</td>
<td>The <i>input_boolean</i> to switch</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_navigate"></a>Navigate  
<table>
<tr>
<td width="50%">The `card_navigate` is for navigating inside your HA dashboard(s).</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: custom:button-card
  template: card_navigate
  variables:
    ulm_card_navigate_path: /ui-lovelace-minimalist/media
    ulm_card_navigate_title: Media
    ulm_card_navigate_icon: mdi:television 
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: custom:button-card
template: card_navigate
variables:
  ulm_card_navigate_path: /ui-lovelace-minimalist/media
  ulm_card_navigate_title: Media
  ulm_card_navigate_icon: mdi:television 
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_navigate_path</td>
<td>/ui-lovelace-minimalist/media</td>
<td>yes</td>
<td>The path to your lovelace dashboard</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_navigate_title</td>
<td>Media</td>
<td>yes</td>
<td>Title to show for the link</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_navigate_icon</td>
<td>mdi:television</td>
<td>yes</td>
<td>Icon to show</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_media_player"></a>Media player  
<table>
<tr>
<td width="50%">The `card_media_player` shows you the *app*, the *title* and the *album name* playing, if the data is available through HA. The *app* is shown via a different icon.</td>
<td width="50%"><img src="./screenshots/media.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Additional information</summary>
<br>
Currently there are icons for
<ul>
<li><i>Spotify</i></li>
<li><i>GooglePodcast</i></li>
<li><i>Plex</i></li>
<li><i>Soundcloud</i></li>
<li><i>YoutubeMusic</i></li>
</ul>

Unfortunately <i>AmazonMusic</i>, <i>AppleMusic</i> and <i>Deezer</i> don't have an `mdi:icon`, so the default icon (a speaker) will be presented.

If you're looking for a `card_media_player_with_controls`, see a little downwards under <i>2-line cards</i>.
</details>
</td>
</tr>
<tr>
<td>
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_media_player
  entity: media_player.livingroom_shield
  name: Livingroom Nvidia Shield
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_media_player
entity: media_player.livingroom_shield
name: Livingroom Nvidia Shield
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>media_player.livingroom_shield</td>
<td>yes</td>
<td>The entity of the media player</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>name</td>
<td>Livingroom Nvidia Shield</td>
<td>no</td>
<td>The displayed name of your media player</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_media_player_with_control"></a>Media player with cover art (album picture)
<table>
<tr>
<td width="50%">This is the second `media-player-card`, in contrast to the first one above, it shows the cover art from your media player.</td>
<td width="50%"><img src="https://via.placeholder.com/426x126/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_media_player_with_control
  entity: media_player.livingroom_shield
  name: Livingroom Nvidia Shield
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_media_player_with_control
entity: media_player.livingroom_shield
name: Livingroom Nvidia Shield
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>media_player.livingroom_shield</td>
<td>yes</td>
<td>The entity of the media player</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>name</td>
<td>Livingroom Nvidia Shield</td>
<td>no</td>
<td>The displayed name of your media player</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_battery"></a>Battery
<table>
<tr>
<td width="50%">The `battery-card` is a slightly enhanced `generic-card`, just to ease the use. You could always configure it from the `generic-card` yourself.</td>
<td width="50%"><img src="./screenshots/generic.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_battery
  variables:
    ulm_card_battery_attribute: battery_attribute
  entity: sensor.livingoom_thermometer_battery
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_battery
variables:
  ulm_card_battery_attribute: battery_attribute
entity: sensor.livingoom_thermometer_battery
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_battery_attribute</td>
<td>battery_attribute</td>
<td>no</td>
<td>If your entity provides the battery percent in an attribute (= not as an own sensor), fill in the <u>attributes name</u> here.<br />Eg. if you have `sensor.livingroom_thermometer` and the attribute for your battery power is `sensor.livingroom_thermometer.attributes.battery_percent`, you fill in <i>battery_percent</i> here.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="entry" title="entry"></td>
<td>entity</td>
<td>sensor.livingroom_thermometer_battery</td>
<td>yes</td>
<td>This is your battery entity</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_person"></a>Person
<table>
<tr>
<td width="50%">The `card_person` shows if a person is `home` or `not_home`. If you have setup other <a href="https://www.home-assistant.io/integrations/zone/">zones</a>, it will show these as well.</td>
<td width="50%"><img src="./screenshots/person.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Additional information</summary>
    
**Dot** : 
- At home : Blue
- Away : Green 

**Dot icon** :
- `home` : Home
- `not_home` : Home minus
- if an icon is configured for your [zone](https://www.home-assistant.io/integrations/zone/), it will be used

</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_person
  variables:
    ulm_card_person_entity: person.username
    ulm_card_person_use_entity_picture: true
    ulm_card_person_zone1: work
    ulm_card_person_zone2: school
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_person
variables:
  ulm_card_person_entity: person.username
  ulm_card_person_use_entity_picture: true
  ulm_card_person_zone1: work
  ulm_card_person_zone2: school
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_person_entity</td>
<td>person.username</td>
<td>yes</td>
<td>The person entity to show</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_person_use_entity_picture</td>
<td>true</td>
<td>no</td>
<td>If you set this to true, the card shows the entity picture from your user, otherwise (set to false) shows the icon. Default is false.</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_person_zone1</td>
<td>work</td>
<td>no</td>
<td></td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_person_zone2</td>
<td>school</td>
<td>no</td>
<td></td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

### 2-line cards

#### <a name="card_cover_with_buttons"></a>Cover  
<table>
<tr>
<td width="50%">With the `cover-card` you have the state of your cover and on the second line UP / PAUSE / DOWN to control it.</td>
<td width="50%"><img src="./screenshots/cover_buttons.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: 
    - card_cover_with_buttons
  variables:
    ulm_card_cover_with_buttons_name: "Cover Livingroom Window"
    ulm_card_cover_with_buttons_entity: "cover.livingroom_window"
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: 
  - card_cover_with_buttons
variables:
  ulm_card_cover_with_buttons_name: "Cover Livingroom Window"
  ulm_card_cover_with_buttons_entity: "cover.livingroom_window"
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_cover_with_buttons_name</td>
<td>Cover Livingroom Window</td>
<td>no</td>
<td>The name of your cover entity</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_cover_with_buttons_entity</td>
<td>cover.livingroom_window</td>
<td>yes</td>
<td>The <i>entity_id</i> of your cover</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_graph"></a>Graph  
<table>
<tr>
<td width="50%">The `card_graph` shows an entity with the actual state and a *min-graph-card* integrated. This can be used for a thermostat to show the actual temperature and the history.</td>
<td width="50%"><img src="./screenshots/entity_graph.png"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: card_graph
  variables:
    ulm_card_graph_color: "var(--google-blue)"
    ulm_card_graph_name: Temperature Livingroom
    ulm_card_graph_entity: sensor.livingroom_temperature
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: card_graph
variables:
  ulm_card_graph_color: "var(--google-blue)"
  ulm_card_graph_name: Temperature Livingroom
  ulm_card_graph_entity: sensor.livingroom_temperature
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_graph_color</td>
<td>var(--google-blue)</td>
<td>no</td>
<td>This is to adjust your color value. Use a CSS varible from HA or set a color value (eg. #FFFFFF)</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_graph_name</td>
<td>Temperature Livingroom</td>
<td>no</td>
<td>The name of your sensor</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_graph_entity</td>
<td>sensor.livingroom_temperature</td>
<td>yes</td>
<td>Your <i>entity_id</i> for the temperature sensor</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>

#### <a name="card_media_player_with_controls"></a>Media player with controls  
<table>
<tr>
<td width="50%">With the `card_media_player_with_controls` you have the state of your media_player and on the second line PREVIOUS / PLAY-PAUSE / NEXT to control it</td>
<td width="50%"><img src="https://via.placeholder.com/426x175/efefef/999999?text=Sorry,+no+image+yet"></td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>"View" code</summary>
<br>
<table>
<tr>
<td>You're working in <b>yaml-mode</b> <i>(Remember to take care of indentation)</i></td>
</tr>
<tr>
<td>

```yaml
- type: 'custom:button-card'
  template: 
    - card_media_player_with_controls
  variables:
    ulm_card_media_player_with_controls_name: "Livingroom Shield"
    ulm_card_media_player_with_controls_entity: media_player.livingroom_shield
```

</td>
</tr>
</table>
<table>
<tr>
<td>You're working in <b>UI-mode</b></td>
</tr>
<tr>
<td>

```yaml
type: 'custom:button-card'
template: 
  - card_media_player_with_controls
variables:
  ulm_card_media_player_with_controls_name: "Livingroom Shield"
  ulm_card_media_player_with_controls_entity: media_player.livingroom_shield
```

</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
<tr>
<td colspan="2">
<details>
<summary>Variables / Entries</summary>
<br>
<table>
<tr>
<th colspan="2">Variable / Entry</th>
<th>Example</th>
<th>Required</th>
<th>Explanation</th>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_media_player_with_controls_entity</td>
<td>media_player.livingroom_shield</td>
<td>yes</td>
<td>The entity of the media player</td>
</tr>
<tr>
<td><img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable"></td>
<td>ulm_card_media_player_with_controls_name</td>
<td>Living room Media Player</td>
<td>no</td>
<td>The name of the media player (only displayed when off)</td>
</tr>
</table>
<br>
</details>
</td>
</tr>
</table>