## Usage  
Using this "theme" is not difficult, but you need to know a few basics, so your design can make its best impression. It is depending on two things, namely using a theme and make extensive use of the `template` function from the `custom_component` [button-card](https://github.com/custom-cards/button-card) made by RomRaider.
The design system consists of graphical buttons, that are changed depending on their use.

### Table of content  
* [Changing templates](#changing-templates)
* [List of templates](#list-of-templates)  
* [Tap actions](#tap-actions)  
* [Color scheme](#color-cheme)  
* [Icons](#icons)  

#### Chips  
At the top of each page we find the chips, which allow to quickly visualize important information.  

![Chips](./screenshots/chips.png)  

#### Title  
Titles are used to separate the different sections. Kind of a divider...

![Title](./screenshots/title.png)    

#### Vertical buttons
For using the cards as a button.  

![Title](./screenshots/scene.gif)    

#### Cards   
`Cards` are the main part of this design and are widely used in very different designs and functions. With these `cards` you can set up nearly every entity in HA, showing from "state-only" over a "full blown" information graphic with various values to "controlling" your covers and climate entities.

![Cards](./screenshots/cards.png)

##### Anatomy of cards  
![Anatomy](./screenshots/anatomy.png)  
1. **Dot**: Visible when the device is unavailable. Also used on the entity **person**
2. **Icon**: Icon that represents the device
3. **Primary line**: Main information
4. **Secondary line**: Secondary information
5. **Optional part**: Possibility to display buttons to launch actions related to the device. Or display a graph to view the history of a sensor or you let your fantasy take the ride...

In the list above #5 enhances the normal `cards` with a "second line", that is used to display other information like a graph or the controls for your covers. For this readme the `cards` are divided into three groups:
* 1-line cards: These are cards for `sensor` or `binary_sensors` like *light* or *power outlets*.
* 2-line cards: These are cards with a second line for informations or controls, eg. your `cover controls`.
* Custom cards: These are special cards, that you can install, only if needed. These cards are mostly developed and contributed to the repository. Eg. an `aircondition-card` that shows the state of your aircondition and buttons to control it.  

### Changing templates
There are cases, actually a lot of them, where you want to change or extend existing template code. Doing this inside the code from the repository isn't a good idea, as the next update would overwrite your changes.  
But don't worry, we have taken care of that and you can very easily extend our code with your own.  

Take a look at this page: [Changing a template](usage-changing_template.md)  

### <a name="list-of-templates"></a>List of templates to use in "view"-files
The following list is just an overview, you can find the extended list with example code, picture and description [here](usage-template_list.md).  

<table>
<tr>
<td><h4>Chips</h4></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_temperature">chip_temperature</a></td>
<td>This `chip` is to display a weather icon together with the outside and inside temperature.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_icon_only">chip_icon_only</a></td>
<td>This `chip` displays just an icon.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_icon_state">chip_icon_state</a></td>
<td>This `chip` displays an icon and a label, where the label can be any state of a sensor you configure.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_icon_double_state">chip_icon_double_state</a></td>
<td>This `chip` displays an icon and a two labels, where each label can be any state of a sensor you configure.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_back">chip_back</a></td>
<td>This is a `back-button`, primarly used if you switch between views and want a convenient way back. Set the `tap-action` to navigate back to the default view, eg. home.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_presence_detection">chip_presence_detection</a></td>
<td>This `chip` shows you the actual presence in your home. Shows residents and guests (guests only if one or more).</td>
</tr>
<tr>
<td><a href="usage-template_list.md#chip_power_consumption">chip_power_consumption</a></td>
<td>This `chip` shows you the electric consumption from a sensor. Configurable to show power (kWh) or price (currency).</td>
</tr>
<tr>
<td><h4>Title</h4></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_title">card_title</a></td>
<td>Titles (and optionally subtitles) are used to seperate different areas in your design.</td>
</tr>
<tr>
<td><h4>Vertical buttons</h4></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#vertical_buttons">vertical_buttons</a></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#vertical_buttons_blue">vertical_buttons_blue</a></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#vertical_buttons_green">vertical_buttons_green</a></td>
<td></td>
</tr>
<tr>
<td><h4>Cards</h4></td>
<td></td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_generic">card_generic</a></td>
<td>This is the `generic-card` to display values from a sensor, eg. to show humidity, your next waste collection date or whatever sensor value is provided.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_generic_swap">card_generic_swap</a></td>
<td>This is the same as the `generic-card`, but with *name* and *state* swapped.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_light">card_light</a></td>
<td>This is the `light-card`, used to toggle a light or a light group. Shows state of the light and, if available, brightness in %.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_light_slider">card_light_slider</a></td>
<td>The `light-slider-card` controls a light with the added possibilty to control the brightness of your light with a slider.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_power_outlet">card_power_outlet</a></td>
<td>This is the `power-outlet-card`. It shows you the state of a power outlet, and if configured, the actual power consumption of the power outlet.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_binary_sensor">card_binary_sensor</a></td>
<td>The `binary-sensor-card` is to show the state (on/off, open/close, etc.) of a binary sensor, eg. your garage door or a window contact sensor.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_input_boolean">card_input_boolean</a></td>
<td>The `input-boolean-card` is to switch an `input_boolean` on or off.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_navigate">card_navigate</a></td>
<td>The `card_navigate` is for navigating inside your HA dashboard(s).</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_media_player">card_media_player</a></td>
<td>The `card_media_player` shows you the *app*, the *title* and the *album name* playing, if the data is available through HA. The *app* is shown via a different icon.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_media_player_with_control">card_media_player_with_control</a></td>
<td>This is the second `media-player-card`, in contrast to the first one above, it shows the cover art from your media player.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_battery">card_battery</a></td>
<td>The `battery-card` is a slightly enhanced `generic-card`, just to ease the use. You could always configure it from the `generic-card` yourself.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_person">card_person</a></td>
<td>The `card_person` shows if a person is `home` or `not_home`. If you have setup other [zones](https://www.home-assistant.io/integrations/zone/), it will show these as well.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_cover_with_buttons">card_cover_with_buttons *</a></td>
<td>With the `cover-card` you have the state of your cover and on the second line UP / PAUSE / DOWN to control it.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_graph">card_graph *</a></td>
<td>The `card_graph` shows an entity with the actual state and a *min-graph-card* integrated. This can be used for a thermostat to show the actual temperature and the history.</td>
</tr>
<tr>
<td><a href="usage-template_list.md#card_media_player_with_controls">card_media_player_with_controls *</a></td>
<td>With the `card_media_player_with_controls` you have the state of your media_player and on the second line PREVIOUS / PLAY-PAUSE / NEXT to control it.</td>
</tr>
<tr>
<td colspan="2">*= 2-line-card</td>
</tr>
</table>

### Tap actions  
One of the great features of button-card is, that you can set an `action`. These `actions` can be set on every card you configure, despite the cards that already have buttons. You have three possibilities to choose from:  
* `tap_action`  
* `hold_action`  
* `double_tap_action`  

Each of these "events" can be configured to use a specific `action`. These `actions` are:  
* more-info  
  ```yaml
  xxx_action:
    action: more-info # to show the more-info popup  
    entity: your_entity # if set, the more-info popup is shown for this entity, not the entity of the card
  ```  
* toggle  
  ```yaml
  xxx_action:
    action: toggle # toggles the entity of the card
  ```  
* call-service  
  ```yaml
  xxx_action:
    action: call-service # to call a service from HA  
    service: service.service_arg  # the service
    service_data: # additional data, eg. an entity_id
  ```  
* none  
  ```yaml
  xxx_action:
    action: none # explicitly set to do nothing
  ```  
* navigate (HA internal)  
  ```yaml
  xxx_action:
    action: navigate  
    navigation_path: /ui-lovelace/home # the path to navigate to
  ```  
* url (only external)  
  ```yaml
  xxx_action:
    action: url  
    url_path: https://homeassistant.io
  ```  

### Color scheme  
|Type|Color|Hex|RGB|
|---|---|---|---|
|💡 Light<br />⚡ Electricity|![#ff9101](https://via.placeholder.com/30/ff9101/000000?text=+)|#FF9101|rgb(255,145,1)|
|🔥 Heating|![#f54436](https://via.placeholder.com/30/f54436/000000?text=+)|#F54436|rgb(245,6,54)|
|☑️ On/off devices<br />🏠 Home|![#3d5afe](https://via.placeholder.com/30/3d5afe/000000?text=+)|#3D5AFE|rgb(61,90,254)|
|🌲 Exterior|![#01c852](https://via.placeholder.com/30/01c852/000000?text=+)|#01C852|rgb(1,200,82)|

### Icons  
For the `chips`, this "theme" uses the standard *unicode emojis*. The main reason is, they are multi-color whereas the `mdi-icons` that HomeAssistant uses are one color only. 
> These emojis are *only used* on the `chips`, all *other cards or buttons* use the standard `mdi-icons`!

Overview over standard *unicode emojis*:  
* [https://emojipedia.org](https://emojipedia.org) or  
* [https://github.com/ikatyang/emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet)  

Overview Home Assistant *mdi-icons*: 
* [https://materialdesignicons.com/](https://materialdesignicons.com/) 

Using emojis is easy:
* Go to one of the Github pages above
* Select the emoji you want and copy it ("CTRL + C" or right-click "copy" / at <i>emojipedia.org</i> you already find a "copy" button)
* Go to your view and paste the icon

> There are a lot of emojis on these pages, so we suggest you use the built-in search at <i>emojipedia</i> or the browser integrated search by pressing "CTRL + F" and type in your query like "heart". 