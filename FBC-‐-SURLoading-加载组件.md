# SURLoading (some error in animation < version V0.1.6)

This is a loading component that you can embed anywhere you want to add a loading animation

这是一个加载组件，您可以将其嵌入到要添加加载动画的任何位置

## properties

* `in-out property <bool> is-show` : the popup layer is show or not
* `in property <Themes> theme` : Surrealism Themes
* `in property <image> loading-icon `: loading icon
* `in property <duration> duration `: animation duration
* `in property <bool> an` : open animation or not (error : https://github.com/slint-ui/slint/issues/3494) (solve in V0.1.6)
* `in property <string> content` : loading content

## functions

## callbacks

* `callback open() `: open the loading
* `callback close() `: close the loading

## example

```
import {SURLoading,SURButton,SURCard} from "../../index.slint";

export component TestLoading inherits Window {
    height: 600px;
    width: 400px;
    SURButton {
      y: 100px;
      content: "show";
      clicked => {
        p.open();
      }
    }
    SURButton {
      y: 160px;
      content: "close";
      clicked => {
        p.close();
      }
    }
    SURCard{
      y: 260px;
      clip: true;
      card-height: 260px;
      card-width: 180px;
      p:=SURLoading { }
    }
}
```

![image-20230918220357041](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230918220357041.png)