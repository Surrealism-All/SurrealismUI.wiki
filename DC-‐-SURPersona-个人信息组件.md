# SURPersona

This component is used to display simple user introduction information

此组件用于显示简单的用户介绍信息

## properties (card)

- `in property <string> name `: person name
- `in property <string> des `: person description
- `in property <string> btn `: click button content
- `in property <image> avatar `: avatar image
- `in property <length> name-font-size `: name font size
- `in property <length> des-font-size`: des font size
- `in property <length> avatar-height`: avatar height
- `in property <length> name-height`: name height
- `in property <length> des-height`: des height
- `in property <Themes> avatar-theme `: avatar theme
- `in property <Themes> name-theme`: name theme
- `in property <Themes> des-theme`: des theme
- `in property <Themes> btn-theme`: btn theme

## functions

## callbacks

- `callback clicked() `: run if you click the target button

## example

```
import {SURPersona} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestCollection inherits Window {
  height: 700px;
  width: 400px;
  
  SURPersona {
    y: 10px;
  }
  SURPersona {
    y: 350px;
    btn-theme:Dark;
    theme:Themes.Dark;
    name-theme:Themes.Dark;
    des-theme:Themes.Light;
    avatar : @image-url("../.https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/logo.png");
    avatar-height:160px;
    card-height: 310px;
    clicked=>{
      debug("view page!")
    }
  }
}
```

![image-20230916001748114](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230916001748114.png)