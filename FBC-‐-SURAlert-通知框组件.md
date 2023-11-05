# SURAlert

SURAlert is used to display important prompt information on the page

SURAlert用于在页面上显示重要提示信息

## properties

* `private property <Themes> theme` : Surrealism theme (recommand to change res-type) ⛔
* `in-out property <string> content` :  alert content you want to display
* `in-out property <bool> is-show` : show the alert or not
* `in property <ResType> res-type` : result type👍

## functions

* `public function open()` : open alert
* `public function close()` : close alert

## example

```
import {SURButton, SURAlert} from "../../index.slint";
import {Themes,ResType} from "../../themes/index.slint";

component TestAlert inherits Window {
  height: 400px;
  width: 600px;
  background: #535353;
 
  SURButton {
    
    content: "show";
    clicked => {
      p.open();
      debug("sds1")
    }
  }
 

  p:=SURAlert { 
    res-type:ResType.Success ;
    content:"this is a success message!";
  }
}
```

![image-20231018203824259](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231018203824259.png)