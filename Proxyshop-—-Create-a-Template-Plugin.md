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
import proxyshop.text_layers as txt_layers
from proxyshop import format_text, gui
from proxyshop.constants import con
from proxyshop.settings import cfg
import proxyshop.helpers as psd
import photoshop.api as ps
console = gui.console_handler
app = ps.Application()

class <Name>Template (temp.NormalTemplate):
    """
     * Notes about my template here
     * Created by <Your Name>
    """
    def template_file_name (self):
        return "<Your Name>/<filename>"
    
    def template_suffix (self):
        return "<Subname>"
    
    # OPTIONAL
    def __init__ (self, layout):
        # DO STUFF
        super().__init__(layout, file)
    
    # OPTIONAL
    def enable_frame_layers (self):
        # DO STUFF
        super().enable_frame_layers()
```

* `<Your Name>` - Replace this with your creator name
* `<Name>` - The name identifying your template, example: MysticalArchive
* `<Subname>` - The suffix that will be placed inside parenthesis at the end of cards rendered with this template, example: `Mystical Tutor (Mystical Archive).png`

Lets talk about the structure of your code:
* `class TemplateName (SuperTemplate):` -- This is your templates class name, ex: MysticalArchiveTemplate. In parenthesis is the super template. Your template can adopt the features of another template, in most cases this will be temp.NormalTemplate. If your PSD is structured identically to the NormalTemplate (normal.psd) you won't have to write any special code at all! If you are making a highly customized template with a lot of special code, you might instead use temp.BaseTemplate which only provides the most basic functionality.
* `def template_file_name (self):` -- This defines the filename of your PSD file, ex: MrTeferi/sketch. The first part is your creator folder / the second part is the filename (minus `.psd`).
* `def template_suffix (self):` -- The suffix that will be placed inside parenthesis at the end of cards rendered with this template, `Mystical Archive` for example will result in: `Card Name (Mystical Archive).png`
* OPTIONAL: `__init__` -- This function will execute before anything else in your template code (when the class initializes). This is where you will want to alter any of your layout data, for example if you wanted to force your template to remove reminder text you might add:
```python
layout.oracle_text = format_text.strip_reminder_text(layout.oracle_text)
```
* OPTIONAL: `enable_frame_layers` -- This function enables the layers that contain the imagery of the card frame, such as the pinlines, the twins (name and title boxes), and the background. If you don't include this function, it will just enable the layers for your super template (NormalTemplate in this case). You only need this if your PSD is structured differently than the super template. Let's take my Kaldheim template for example:
```python
def enable_frame_layers (self):

    # PT Box, no title boxes for this one
    if self.is_creature:
        # Check if vehicle
        if self.layout.type_line.find("Vehicle") >= 0: 
            psd.getLayer("Vehicle", con.layers['PT_BOX']).visible = True
        else: psd.getLayer(self.layout.twins, con.layers['PT_BOX']).visible = True
    else: psd.getLayerSet(con.layers['PT_BOX']).visible = False
    
    # Land or not?
    if self.is_land: pinlines = psd.getLayerSet(con.layers['LAND_PINLINES_TEXTBOX'])
    else: pinlines = psd.getLayerSet(con.layers['PINLINES_TEXTBOX'])
    
    # Check if vehicle
    if self.layout.type_line.find("Vehicle") >= 0: psd.getLayer("Vehicle", pinlines).visible = True
    else: psd.getLayer(self.layout.pinlines, pinlines).visible = True
```
My Kaldheim template doesn't have legendary crowns, it doesn't have name and type boxes, it doesn't have companion or nyx layers, so I omitted that stuff. Generally you can copy the code from enable_frame_layers on the NormalTemplate (proxyshop/templates.py) and just remove the stuff that you don't need.

The code at the top of the file are your imports, you won't need to edit this part this just makes all the functionality of Proxyshop accessible. If you are an advanced user and want to build in your own module such as your own "helpers.py" script in your plugin folder, you can add:
`import plugins.MyName.MyModuleName as ModuleAlias`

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
* `normal` -- This is the card type, in most cases you'll probably be making normal cards. Some cards have unique card types that Proxyshop needs to do extra lifting for, this first section maps these templates to the normal type. Other types include saga, planeswalker, mdfc-front, mdfc-back, transform-front, transform-back, leveler, mutate, adventure, etc. You can add another block after the last comma, and structure it the same way but replace this with a different card type and build in templates for that type.
* `TemplateName` -- The name of your template that will be displayed in the launcher and used in the config file, example: `Mystical Archive`
* `TemplateClass` -- The name of this template's class in your `templates.py` module, ex: `MysticalArchiveTemplate`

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