### Paths
Colstract looks for templates in `/usr/share/colstract/templates` and `${HOME}/.config/colstract/templates`  
If `$XDG_CONFIG_HOME` is set, it will be used

### Format
Colstract uses [Handlebars](https://handlebarsjs.com/) for templates  
To use your own templates, format them in handlebars syntax and place them in one of the folders mentioned above  

### Variables  

The following variables can be used in a custom template:  

```handlebars
{{colorname}}
{{colorname_hex8}} 
{{colorname_rgb}} 
{{colorname_rgba}}
{{colorname_xrgba}}
{{colorname_alpha}}
{{colorname_hex_stripped}} 
{{colorname_hex8_stripped}}
{{colorname_rgb_stripped}}
{{colorname_rgba_stripped}}
{{alpha}} 


Available colorname:
 - background
 - foreground
 - cursor
 - color0
 - color1
 - color2
 - color3
 - color4
 - color5
 - color6
 - color7
 - color8
 - color9
 - color10
 - color11
 - color12
 - color13
 - color14
 - color15
```
#### Sample Usage  
|Text | Output|
|:---|---:|
|`{{color4}}`| `#4523da`|
|`{{foreground_alpha}}` | `0.4`|

