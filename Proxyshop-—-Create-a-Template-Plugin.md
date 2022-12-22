Proxyshop comes with a plugin loader that makes it simple to integrate your own Photoshop templates and release them as a plugin! Let's explore the basic steps.

## The Photoshop Template
If you are setting out to create a Photoshop template (PSD file) or have one of your own you'd like to use, its important to structure your layers as similarly to existing Proxyshop templates as possible, this will make integrating your template much easier. Let's take a look at how layers are usually structured:

![Layer Example](https://i.imgur.com/8JasR8l.png)

Please note your template doesn't need to include features like Nyx borders, Companion elements, or even some basic elements like Legendary Crowns. For example, if you look at the Kaldheim template included with Proxyshop there are no Legendary Crown layers. Just make sure to name and structure your layers as similarly to this format as possible, we'll explain how to omit things like Legendary Crowns later.

Another thing to keep in mind is Art Frame and Full Art Frame is the reference area that Proxyshop uses to size and frame the art for your card. Make sure these match the bounds of where your image should be placed. Under Text and Icons, you will also see "Textbox Reference", this is the references used to size and position the cards rule text. Make sure this fits inside the bounds of your rules text area. You also have "Expansion Reference", this is used to size and position the Expansion Symbol.

## Your Template Script
Let's create the code for your template! In your text editor of choice, create a new file called `templates.py`. Copy the following code and paste it in:
```python
"""
<YOUR NAME> TEMPLATES
"""
import os
from functools import cached_property

import proxyshop.text_layers as text_classes
from proxyshop import templates as temp
from proxyshop import format_text, gui
from proxyshop.constants import con
from proxyshop.settings import cfg
import proxyshop.helpers as psd

import photoshop.api as ps
console = gui.console_handler
app = ps.Application()

class <TemplateName> (temp.NormalTemplate):
    """
     * Notes about my template here
     * Created by <YourName>
    """
    template_file_name = "<YourName>/<Filename>"
    template_suffix = "<Suffix>"

    # OPTIONAL
    @property
    def property_name(self):
        # Overwrite a property with a new value
        return some_value

    # OPTIONAL
    @cached_property
    def cached_property_name(self):
        # Cached properties are saved to memory the first time they are accessed
        # Can improve execution time for properties like layer objects
        return psd.getLayer('Some layer name')
    
    # OPTIONAL
    def __init__ (self, layout):
        # DO STUFF
        super().__init__(layout)
    
    # OPTIONAL
    def enable_frame_layers (self):
        # DO STUFF
        super().enable_frame_layers()

    # OPTIONAL
    def basic_text_layers (self):
        # DO STUFF
        super().basic_text_layers()

    # OPTIONAL
    def rules_text_and_pt_layers (self):
        # DO STUFF
        super().rules_text_and_pt_layers()
```

* `<YourName>` - Replace this with your creator name
* `<TemplateName>` - The name identifying your template, example: MysticalArchiveTemplate
* `<Filename>` - The filename of your psd template, example: mystical-archive.psd
* `<Suffix>` - The suffix that will be placed inside parenthesis at the end of cards rendered with this template, example: `Mystical Tutor (Mystical Archive).png`

Lets talk about the structure of your code:
* The code at the top of the file are your imports, you shouldn't need to edit this as I've included all the useful imports here. If you are an advanced user and want to build in your own module such as your own "helpers.py" script in your plugin folder, you can add your own imports here as well.
* `class TemplateName (SuperTemplate):` — This is your templates class name, ex: MysticalArchiveTemplate. In parenthesis is the super template. Your template can adopt the features of another template, in most cases this will be temp.NormalTemplate. If your PSD is structured identically to the NormalTemplate (normal.psd) you won't have to write any special code at all! If you are making a highly customized template with a lot of special code, you might instead use temp.BaseTemplate which only provides the most basic functionality, or temp.StarterTemplate which provides a little bit more functionality.
* OPTIONAL: @property and @cached_property — This is the lifeblood of custom templates. Because of improvements to Proxyshop in version 1.2.0 most of the important customization can now be handled by simply changing a few properties. For example you can change a layer property if you want to use unconventional layer names, or you can change toggle properties like `is_legendary` to disable legendary crown functionality.
* OPTIONAL: `__init__` — This method will execute before anything else in your template code (when the class initializes). You probably won't need this method, but a common use case is for overwriting user settings. For example if your template has a small text box and you want to **always** remove reminder text, you could add the line `cfg.remove_reminder = True`to this method before super is called. You could also overwrite global constants in the `con` object (more advanced).
* OPTIONAL: `enable_frame_layers` — This method enables the layers that contain the imagery of the card frame, such as the pinlines, the twins (name and title boxes), and the background. If you don't include this function, it will just enable the layers according to your super template (NormalTemplate in this case). You only need this if your PSD is structured differently than your extended template and requires specialized code.
* OPTIONAL: `basic_text_layers` — This method governs basic text layers such as name, type line, mana cost. You likely won't need to touch this unless you're an advanced user.
* OPTIONAL: `rules_text_and_pt_layers` — This method governs rules text and PT text. Again, you likely won't need to touch this unless you're an advanced user.

Lets take a look at one of my custom template classes as an example:

```python
class KaldheimTemplate (temp.NormalTemplate):
    """
    Kaldheim viking legendary showcase.
    Original Template by FeuerAmeise
    """
    template_file_name = "MrTeferi/kaldheim"
    template_suffix = "Kaldheim"

    def __init__(self, layout):
        cfg.remove_reminder = True
        super().__init__(layout)

    @property
    def is_nyx(self) -> bool:
        return False

    @property
    def is_legendary(self) -> bool:
        return False

    @property
    def twins_layer(self) -> Optional[ArtLayer]:
        return

    @property
    def background_layer(self) -> Optional[ArtLayer]:
        return

    @cached_property
    def pt_layer(self) -> Optional[ArtLayer]:
        if "Vehicle" in self.layout.type_line:
            return psd.getLayer("Vehicle", con.layers['PT_BOX'])
        return psd.getLayer(self.twins, con.layers['PT_BOX'])

    @cached_property
    def pinlines_layer(self) -> Optional[ArtLayer]:
        if self.is_land:
            return psd.getLayer(self.pinlines, con.layers['LAND_PINLINES_TEXTBOX'])
        if "Vehicle" in self.layout.type_line:
            return psd.getLayer("Vehicle", con.layers['PINLINES_TEXTBOX'])
        return psd.getLayer(self.pinlines, con.layers['PINLINES_TEXTBOX'])
```
My Kaldheim template doesn't have legendary crowns, so `is_legendary` is disabled, it doesn't support Nyx backgrounds so `is_nyx` is disabled. During `__init__` I forced remove_reminder to be enabled because reminder text is typically not printed on showcase frames. The `background_layer` and `twins_layer` properties return none because the Kaldheim template doesn't have seperate background or title/type bars. I've made adjustments to the `pt_layer` and `pinlines_layer` properties to support layers for vehicle cards. Most of the modifications I made were doable by just changing properties of the template! How easy is that? 

## Template Class Map
The last thing you need is a JSON file inside your plugin folder that tells Proxyshop how to load in your templates. This is the easy part, In your text editor, create a file called `template_map.json`, copy the following code:
```json
{
    "normal": {
        "Template Name": "TemplateClass",
        "Another Name": "AnotherTemplateClass"
    },
}
```
* `normal` — This is the card type, in most cases you'll probably be making normal cards. Some cards have unique card types that Proxyshop needs to do extra lifting for, this first section maps these templates to the normal type. Other types include saga, planeswalker, mdfc-front, mdfc-back, transform-front, transform-back, leveler, mutate, adventure, etc. You can add another block after the last comma, and structure it the same way but replace this with a different card type and build in templates for that type.
* `TemplateName` — The name of your template that will be displayed in the launcher and used in the config file, example: `Mystical Archive`
* `TemplateClass` — The name of this template's class in your `templates.py` module, ex: `MysticalArchiveTemplate`

## Update Manifest
You may wish to integrate your plugin with the Proxyshop Updater feature so users can download new versions of your template files when they become available. In order to do this just create a file called `manifest.json` inside your plugin directory. The structure of this file should look something like this:
```json
{
  "Normal": {
    "Silvan Extended": {
      "file": "extended.psd",
      "id": "12qSjPe7W5obNWGz0H828rR8rSn9O2Kby"
    }
  },
  "MDFC": {
    "Silvan Extended Front": {
      "file": "extended-mdfc-front.psd",
      "id": "1ALesKmMQ_1icVr5gF4nsaVFsHsmdemar"
    },
    "Silvan Extended Back": {
      "file": "extended-mdfc-back.psd",
      "id": "1XTuL2i2eFXxIy1kuoagbX6m6xQVVRd0j"
    }
  }
}
```
This is the SilvanMTG plugin manifest. As you can see the structure goes Card Type > Plugin Name > file: file-name.psd, id: google-drive-file-ID.
Most plugin creators choose to host their PSD files on google drive because they can be rather large and Google Drive offers a good amount of space for free, and very low rates on additional storage. To grab the ID right click one of your PSD files, hit share, copy the long ID string in the middle of the link and paste it in the id field on your JSON.

## Packaging Your Plugin
Now that your plugin is complete, you can package your files in a zip and share it with others!
Here's how to structure your zip file:
```
/templates/CreatorName/
---------- my-template.psd
---------- my-other-template.psd
/proxyshop/plugins/CreatorName/
---------- template_map.json
---------- templates.py
---------- manifest.json [OPTIONAL]
---------- README.txt [OPTIONAL]
```
Feel free to include a readme explaining your templates, or any additional functionality you might build in!
That's about it, look out for my Advanced User guide for building more advanced functionality :)
Happy crafting!