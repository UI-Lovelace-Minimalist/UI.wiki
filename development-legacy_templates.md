## Legacy templates
This "theme" was re-written prior to the release of version 1.0.0 and differs as such from the originally created templates. We tried to leave legacy templates in place (where applicable), so you can easily adjust your code over time. These legacy templates work by using the *old* naming and forwarding these to the *new* name. In the following table we have made an overview from the old to the new naming. 

> **Note**  
> * *Depending on the card you use, there are different things to set. Sometimes the entity is needed, sometimes the entity needs to be set as a variable, eg. ulm_card_xy_entity. In the template list is explained what you have to set.*  
> * *On this page, ![#3d5afe](https://via.placeholder.com/10/3d5afe/000000?text=+) variables have a blue square in front, ![#ff9101](https://via.placeholder.com/10/ff9101/000000?text=+) entries itself have an orange square in front, to help differentiate between the two.* 

<table>
  <tr>
    <th>Old name</th>
    <th></th>
    <th>New name</th>
    <th>New variables/entries</th>
    <th>Note</th>
  </tr>
  <tr>
    <td style="vertical-align: top;">chips_icon</td>
    <td style="vertical-align: top;">&rarr;</td>
    <td style="vertical-align: top;">chip_icon_state</td>
    <td style="vertical-align: top;">
      <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_chip_icon_state_icon<br>
      <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_chip_icon_state_entity
    </td>
    <td style="vertical-align: top;"></td>
  </tr>
  <tr>
    <td style="vertical-align: top;">chips_return</td>
    <td style="vertical-align: top;">&rarr;</td>
    <td style="vertical-align: top;">chip_back</td>
    <td style="vertical-align: top;">
      <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_chip_back_path
    </td>
    <td style="vertical-align: top;"></td>
  </tr>
  <tr>
    <td style="vertical-align: top;">chips_localisation_present</td>
    <td style="vertical-align: top;">&rarr;</td>
    <td style="vertical-align: top;">chip_presence_detection</td>
    <td style="vertical-align: top;">
      <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_chip_presence_counter_residents<br>
      <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_chip_presence_counter_guests
    </td>
    <td style="vertical-align: top;"></td>
  </tr>
  <tr>
    <td style="vertical-align: top;">title</td>
    <td style="vertical-align: top;">&rarr;</td>
    <td style="vertical-align: top;">card_title</td>
    <td style="vertical-align: top;"></td>
    <td style="vertical-align: top;"></td>
  </tr>
<tr>
<td style="vertical-align: top;">generic</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_generic</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">light</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_light</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">light_slider</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_light_slider</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_light_slider_name
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">binary_sensor</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_binary_sensor</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">outlet</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_power_outlet</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_power_outlet_consumption_sensor<br>
  <img src="https://via.placeholder.com/10/ff9101/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;name
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">cover_buttons</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_cover_with_buttons</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_cover_with_buttons_name<br>
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_cover_with_buttons_entity
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">graph</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_graph</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_graph_color<br>
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_graph_name<br>
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_graph_entity
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">media</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_media_player</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">battery</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_battery</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_battery_attribute
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">media_mini_album</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_media_player_with_cover</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">media_buttons</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">card_media_player_with_controls</td>
<td style="vertical-align: top;">
  <img src="https://via.placeholder.com/10/3d5afe/000000?text=+" alt="variable" title="variable">&nbsp;&nbsp;ulm_card_media_player_with_controls_entity
</td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">scene</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">vertical_buttons</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">scene_blue</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">vertical_buttons_blue</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
<tr>
<td style="vertical-align: top;">scene_green</td>
<td style="vertical-align: top;">&rarr;</td>
<td style="vertical-align: top;">vertical_buttons_green</td>
<td style="vertical-align: top;"></td>
<td style="vertical-align: top;"></td>
</tr>
</table>