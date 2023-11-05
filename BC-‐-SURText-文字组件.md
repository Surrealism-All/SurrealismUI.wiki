# SURText

It is the simplest and most common component in SurrealismUI

它是SurrealismUI中最简单、最常见的组件

## properties:

 - `in property <Themes> theme` : Surrealism themes 
 - `in-out property <string> content` : the content in SURText

## functions:

 - `pure public function get()->string` : get content
 - `public function set(content:string)` : set content

## example

```
import {SURText} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestWindow inherits Window {
  height: 400px;
  width: 400px;
  background:#fff;
  SURText {
    x: 100px;
    y: 20px;
    content: "hello world";
  }
  SURText {
    x:100px;
    y:100px;
    theme:Themes.Error;
  }
 
}
```

![image-20230910102940392](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230910102940392.png)