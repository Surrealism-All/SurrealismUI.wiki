# SURSwitch

SURSwitch is a switch used for simple judgment scenarios

SURSwitch是一个用于简单判断场景的开关

## properties

* `in-out property <bool> active` : active option;
* `in property <brush> switch-background-color `: switch circle background color;
* `in property <brush> switch-border-color` : switch circle border color
* `in property <color> switch-drop-shadow-color` : switch circle drop shadow color

## callbacks

* `callback clicked(bool)` : run if you click the switch

## example

```
import { SURSwitch } from "../../index.slint";

component TestSwitch inherits Window {
  height: 400px;
  width: 400px;
  SURSwitch {
    y: 30px;
  }
  SURSwitch {
    theme: Primary;
    y: 80px;
    switch-background-color:#ddd;
    switch-border-color:#00ff00;
  }
  SURSwitch {
    y: 130px;
    theme: Dark;
    clicked(active-or-not)=>{
      debug(active-or-not);
    }
  }
  SURSwitch {
    y: 180px;
    theme: Warning;
  }
  SURSwitch {
    y: 230px;
    theme: Error;
  }
  SURSwitch {
    y: 280px;
    theme: Info;
  }
}
```

![image-20231018185602735](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231018185602735.png)

# SURSwitchGroup

SURSwitchGroup switch group can contain more switch cases

SURSwitchGroup是SURSwitch的集合，可以包含更多的选项

## properties

* `in-out property <bool> active` : active option index;
* `in-out property <[string]> switchs` : switch options
* `in property <length> font-size` : font size , it will effect switch component height
* `private property <brush> theme-color` : inner theme color ⛔

## callbacks

* `callback clicked(int,string)` : run if you click the switch , it will back option index and option name

## example

```
import { SURSwitchGroup } from "../../index.slint";

component TestSwitchGroup inherits Window {
  height: 400px;
  width: 400px;
  SURSwitchGroup {
   theme: Primary;
    clicked(i,name) => {
      debug(i);
      debug(name);
    }
  }
  SURSwitchGroup {
    y: 120px;
    theme:Dark;
    switchs:["1","2","3","4"];
     clicked(i,name) => {
       debug(i);
       debug(name);
     }
   }
}
```

![image-20231104201007098](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231104201007098.png)

# SURSwitchOption

SURSwitchOption can show option info

SURSwitchOption 可以展示选项信息

## properties

* `in-out property <bool> active` : active option;
* `in property <string> left` : left option;
* `in property <string> right` : right option;
* `in property <length> font-size` : font size , it will effect switch component height;
* `in property <brush> switch-background-color` : switch circle background color;
* `in property <brush> switch-border-color` : switch circle border color
* `in property <color> switch-drop-shadow-color` : switch circle drop shadow color

## callbacks

* `callback clicked(bool)` : run if you click the switch

## example

```
import { SURSwitchOption } from "../../index.slint";

component TestSwitchOption inherits Window {
  height: 400px;
  width: 400px;
  SURSwitchOption {
    y: 30px;
    left:"surrealism";
    right:"slint";
    clicked(res) => {
      debug(res)
    }
  }
  SURSwitchOption {
    y: 100px;
    theme: Primary;
    left:"surrealism";
    right:"slint";
  }
  SURSwitchOption {
    y: 170px;
    theme: Dark;
    left:"surrealism";
    right:"slint";
  }
}
```

![image-20231104201049848](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231104201049848.png)