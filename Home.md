# Welcome

## Installation
See [Installation](https://github.com/piratecaveman/colstract-rust/wiki/Installation)


## Usage
`colstract [options]`  
The following arguments are accepted:  
|Option | Help|  
|:---|:---|
|`[-i \| --input]` | specify the file to look for colors in|  
|`[-o \| --output]` | use the specified output directory|
|`[-w \| --wallpaper]` | path to wallpaper file|
|`[-W \| --wallpaper-command]` | command used to apply the wallpaper|  
|`[-c \| --config]` | alternate config file to use|

Example `colstract -W feh --bg-fill /my/wall.png --config /some/config.toml -o /some/folder`