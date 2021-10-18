## Installation of custom-cards

> **Note:** *The following instructions are only, if you installed for `yaml`-mode! If you installed for `UI`-mode, you or the generator have already taken care of this!*   

This "theme" is designed with an open structure in mind, that's why it is possible to add `custom-cards` without much hassle. A few `custom-cards` are readily available through the folder `custom-cards` in your download. You can always take a look in the forum thread [here](https://community.home-assistant.io/t/lovelace-ui-minimalist/322687?u=paddy0174), if new cards were contributed. The installation of these is easy and straightforward.

* Copy the folder of the `custom-card` you want to use and paste it in the folder `minimalist-templates`. This should give you this structure:
  
  ```
  └── minimalist-templates/
     └── button_card_templates.yaml
     └── EN.yaml
     └── custom_card_paddy0174_temperature/
        └── custom_card_paddy0174_temperature.yaml
        └── readme.md
        └── languages/
           └── EN.yaml
  ```
  
* Check, if the `custom-card` has specific requirements, like installed `lovelace-cards` or integrations from Home Assistant activated! The readme of the corresponding card explicitly notes, if there are any requirements.  
* Check, if the folder `languages` is available in the `custom-cards` folder. This is only the case, if the `custom-card` needs specific language variables.  
  If this folder is present, you need to take care, that **only ONE** language file is used by **deleting all but one**. If more than one language file is present, the language strings will possibly get messed up and you may find a mix between all provided languages. 

> If you want to develop and share your card with the community, please [see this page](development-custom_card.md) to get further information.  

### <a name="list-special-custom-cards"></a>List of custom cards (in alphabetical order) included in the download  

<table>
<tr>
<th>Name</th>
<th>Page</th>
<th>Description</th>
<th>Author</th>
</tr>
<tr>
<td>AirCondition card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_tpx01_aircondition/readme.md">more information</a></td>
<td>2-line card to control your air condition.</td>
<td>tpx01</td>
</tr>
<tr>
<td>DWD pollen card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_paddy_dwd_pollen/readme.md">more information</a></td>
<td>Card to show the DWD pollen warning</td>
<td>paddy0174</td>
</tr>
<tr>
<td>Flower card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_schumijo_flower/readme.md">more information</a></td>
<td>Card to show a plant status</td>
<td>schumijo</td>
</tr>
<tr>
<td>NAS card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_nas/readme.md">more information</a></td>
<td>A card to show values from your NAS.</td>
<td></td>
</tr>
<tr>
<td>Playstation card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_playstation/readme.md">more information</a></td>
<td>Card to show...</td>
<td></td>
</tr>
<tr>
<td>Waste collection card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_paddy_waste_collection/readme.md">more information</a></td>
<td>Card to show the next waste collection date</td>
<td>paddy0174</td>
</tr>
<tr>
<td>Welcome card</td>
<td><a href="https://github.com/UI-Lovelace-Minimalist/UI/tree/main/custom_cards/custom_card_paddy_welcome/readme.md">more information</a></td>
<td>Card to show a welcome message and optionally weather data, the current date or a news block.</td>
<td>paddy0174</td>
</tr>
</table>