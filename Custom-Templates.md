### Paths
Colstract looks for templates in `/usr/share/colstract/templates` and `${HOME}/.config/colstract/templates`  
If `$XDG_CONFIG_HOME` is set, it will be used

### Format
Colstract uses [Handlebars](https://handlebarsjs.com/) for templates  
To use your own templates, format them in handlebars syntax and place them in one of the folders mentioned above  

### Variables  

The following variables can be used in a custom template:  
|Format | Output|
|:---|:---|
|{{colorname}}| hex color |
|{{colorname_hex8}} | hex color with alpha transparency|
|{{colorname_rgb}} | rgb format|
|{{colorname_rgba}} | rgba format|
|{{colorname_xrgba}} | a format used by X window system|
|{{colorname_alpha}} | alpha value of a color|
|{{colorname_hex_stripped}} | hex without leading # |
|{{colorname_hex8_stripped}} | hex with transparency without the leading # |
|{{colorname_rgb_stripped}} | rgb with just the bits |
|{{colorname_rgba_stripped}} |rgba with just the bits |
|{{alpha}} | alpha value of the background |  

See [Sample Usage](https://github.com/piratecaveman/colstract-rust/wiki/Custom-Templates#sample-usage) below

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
### Sample Usage  
| Text                   |    Output |
| :--------------------- | --------: |
| `{{color4}}`           | `#4523da` |
| `{{foreground_alpha}}` |     `0.4` |
| `{{cursor_rgb}}`       | `rgb(234,45,120)`|
| `{{color15_hex8}}`| `#ffaaccbb`|
| `{{color2_rgba}}`| `rgba(212,30,22,0.8)`|
| `{{color9_xrgba}}`| `ff/aa/cc/11`|
| `{{color3_hex_stripped}}`| `faccde`|
| `{{color3_hex8_stripped}}` | `faccdeff` |
| `{{color6_rgb_stripped}}`| `50,150,255`|
| `{{color7_rgba_stripped}}`| `40,40,40,0.1`|
| `{{alpha}}` | `0.5`|


