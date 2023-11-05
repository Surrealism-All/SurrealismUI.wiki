# SURTip

A tip provides supplemental, contextual information elevated near its target component

提示提供了在目标组件附近提升的补充上下文信息

## properties

* `in property <Themes> theme` : Surrealism Theme
* `in property <string> content` : tip content
* `in-out property <bool> show-tip` : hover and tip will show
* `in property <TipPosition> pos` : the position of the tip

## functions

* `public function open()` : open the tip
* `public function close()` : close the tip

## callbacks

* `callback clicked()` : use to open|close the tip

#### example

```
import {SURTip,SURButton } from "../../index.slint";
import {Themes} from "../../themes/index.slint";


component TestWindow inherits Window {
  height: 400px;
  width: 400px;
  SURTip{
    y: 80px;
     height:inner0.height;
     width: inner0.width;
     theme: Dark;
     pos:Top;
     content:"this is a \n........tip window";
     show-tip:inner0.has-hover;
     inner0:=SURButton { 
       content: "click";
     }
   }
  SURTip{
    height:inner.height;
    width: inner.width;
    theme: Dark;
    pos:Left;
    content:"this is a \n........tip window";
    inner:=SURButton { 
      content: "click";
      clicked => {
        parent.clicked();
      }
    }
  }
  SURTip{
   y: 300px;
    height:inner2.height;
    width: inner2.width;
    theme: Dark;
    pos:Top;
    content:"this is a \n........tip window";
    inner2:=SURButton { 
      content: "click";
      clicked => {
        parent.clicked();
      }
    }
  }
 
}
```

![image-20230930183024974](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230930183024974.png)