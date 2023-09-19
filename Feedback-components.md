# Feedback components
## SURResult

SURResult helps you easily build a quick prompt , you can build it in popup window

### properties

- `in property <length> icon-size`: icon size
- `in-out property <string> btn `: the content of the button
- `in-out property <string> content` : content of the result
- `in property <ResType> res-type` : Result type
- `in-out property <Icons> icon`: Icon of the result

### functions

### callbacks

- `callback clicked()` : run if you click the button

```
import {SURResult,ResType} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

export component TestResult inherits Window {
  height: 500px;
  width: 800px;
  SURResult {
    x: 10px;
    y: 10px;
  }
  SURResult {
    x: 220px;
    y: 10px;
    res-type:ResType.Primary;
  }
  SURResult {
    x: 220px;
    y: 260px;
    res-type:ResType.Info;
  }
  SURResult {
    x: 10px;
    y: 260px;
    res-type:ResType.Warning;
  }

  SURResult {
    x: 440px;
    y: 10px;
    res-type:ResType.Error;
  }
  SURResult {
    x: 440px;
    y: 260px;
    res-type:ResType.Help;
  }
}
```

![image-20230910110056779](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230910110056779.png)
## SURPopup

A masked pop-up layer appears in the current window

And users will not be able to use the pop-up layer to cover the components under it. Clicking on the pop-up layer again will close it

### properties

* `in-out property <bool> is-show` : the popup layer is show or not
* `in property <Themes> theme` : Surrealism Themes

### functions

- `public function open()` : open the popup

- `public function close()` : close the popup

### callbacks

### example

```
import {SURPopup,SURButton} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestDivider inherits Window {
  height: 800px;
  width: 800px;
  background: #535353;
 
  SURButton {
    
    content: "show";
    clicked => {
      p.open();
      
      debug("sds1")
    }
  }
 

  p:=SURPopup {
    SURButton {
      content: "you can add anything in Popup";
      y: 160px;
    }
  }
}
```

![image-20230912155117323](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230912155117323.png)
## SURBadge

 SURBadge is a quick way to display user status or events

### properties (card)

 - `in property <Position> position` : where the badge show
 - `in-out property <image> icon` : icon of the badge
 - `in property <brush> icon-color` : icon color
 - `in property <brush> font-color` : font color
 - `in property <ResType> res-type` : icon Type see result!(but you can define without use this property)

### functions

 - `pure public function get-x(p_right:length)->length` 👍
 - `pure public function get-y(p_bottom:length)->length` 👍

### callbacks

### example

```
import {SURBadge,SURAvatar} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestCollection inherits Window {
  height: 460px;
  width: 400px;
  
  b1:=Rectangle {
    
    y: 30px;
    height: avatar.height;
    width: avatar.width;
    avatar:=SURAvatar {
    
    } 
    SURBadge {
      x: self.get-x(avatar.width);
      y: self.get-y(avatar.height);
    }
  }
  b2:=Rectangle {
    
    y: 120px;
    height: avatar2.height;
    width: avatar2.width;
    avatar2:=SURAvatar {
    } 
    SURBadge {
      x: self.get-x(avatar2.width);
      y: self.get-y(avatar2.height);
      position: Left-Bottom;
      res-type: Success;
    }
  }
  b3:=Rectangle {
   
    y: 210px;
    height: avatar3.height;
    width: avatar3.width;
    avatar3:=SURAvatar {
    
    } 
    SURBadge {
      x: self.get-x(avatar3.width);
      y: self.get-y(avatar3.height);
      position: Left-Top;
      res-type: Warning;
      icon-color:#ff0000;
      font-color:#ff0000;
    }
  }
  b4:=Rectangle {
    y: 300px;
    height: avatar4.height;
    width: avatar4.width;
    avatar4:=SURAvatar {
    } 
    SURBadge {
      x: self.get-x(avatar4.width);
      y: self.get-y(avatar4.height);
      position: Right-Top;
      res-type: Error;
    }
  }
  
}
```

![image-20230916001834136](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230916001834136.png)

## SURProgress

SURProgress is commonly used to display download progress or event processing progress
And you can fully control it through the progress property

### properties

- `in property <Themes> theme` : Surrealism theme
- `in property <string> content` : what you wanna show to others
- `in-out property <float> progress` : progress
- `private property <length> unit` : unit of progress length

### functions

- `pure public function get-progress()` : get timely progress
- `public function full()` : make progress 100%
- `public function clear()` : : make progress 0%
- `public function add(num:float)` : increase progress

### callbacks
### example

```
import {SURProgress,SURButton} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestDivider inherits Window {
  height: 400px;
  width: 400px;
  background: #5b64cd;
  SURProgress {
    y: 100px;
  }
  a:=SURProgress {
    y: 200px;
    theme:Primary;
  }
  SURProgress {
    y: 300px;
    theme:Dark;
    progress:86;
  }
  SURButton{
    x: 60px;
    y: 340px;
    content: "add";
    clicked => {
      a.add(5);
    }
  }
  SURButton{
    x: 160px;
    y: 340px;
    content: "full";
    clicked => {
      a.full();
    }
  }
  SURButton{
    x: 260px;
    y: 340px;
    content: "clear";
    clicked => {
      a.clear();
    }
  }
}
```

![image-20230916001718588](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230916001718588.png)

## SURTip

A tip provides supplemental, contextual information elevated near its target component

### properties

* `in property <Themes> theme` : Surrealism Theme
* `in property <string> content` : tip content

### functions

* `public function open()` : open the tip
* `public function close()` : close the tip

### callbacks

* `callback clicked()` : use to open|close the tip

### example

```
import {SURTip,SURButton } from "../../index.slint";
import {Themes} from "../../themes/index.slint";


component TestWindow inherits Window {
  height: 400px;
  width: 400px;
  
  SURTip{
    height:inner.height;
    theme: Dark;
    content:"this is a \ntip window";
    inner:=SURButton { 
      content: "click";
      clicked => {
        parent.clicked();
      }
    }
  }
 
}
```

![image-20230916101547495](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230916101547495.png)

## SURLoading (some error in animation)

This is a loading component that you can embed anywhere you want to add a loading animation (now animation have some error)

### properties

* `in-out property <bool> is-show` : the popup layer is show or not
* `in property <Themes> theme` : Surrealism Themes
* `in property <image> loading-icon `: loading icon
* `in property <duration> duration `: animation duration
* `in property <bool> an` : open animation or not (error : https://github.com/slint-ui/slint/issues/3494)
* `in property <string> content` : loading content

### functions

### callbacks

* `callback open() `: open the loading
* `callback close() `: close the loading

### example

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

## SURDialog

Dialogs are used to confirm messages or events and display content

### properties

- `in property <string> dialog-title` : dialog title;
- `in property <length> dialog-title-size` : dialog title font size;
- `in property <string> dialog-details` : content information in the dialog box;
- `in property <Themes> cancel-btn-theme` : cancel button theme;
- `in property <Themes> confirm-btn-theme` : confirm button theme;
- `in property <string> cancel-btn-content` : cancel button content;
- `in property <string> confirm-btn-content` : confirm button content;
- `in-out property <bool> is-show` : show dialog or not;
- `in property <Themes> theme` : Surrealism Themes
- `in property <float> dialog-height` : Dialog height proportion
- `in property <float> dialog-width` :  Dialog width proportion

### functions

- `public function open()` : open dialog
- `public function close()` : close dialog

### callbacks

- `callback confirm()` : run after confirm button click
- `callback cancel()` : run after cancel button click

### example

```
import {SURDialog,SURButton,SURTable,SURTableColumn} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestDialog inherits Window {
  height: 800px;
  width: 800px;
  background: #535353;
 
  SURButton {
    
    content: "show";
    clicked => {
      p.open();
    }
  }
 

  p:=SURDialog {
    dialog-details : "";
    confirm-btn-theme: Success;
    dialog-width:80%;
    dialog-height:52%;
    // do after confirm btn clicked
    confirm=>{
      debug("confirm btn clicked~!")
    }
    SURTable {
      // you can use this way to get height
      // it depends on how many datas in column
      height: tcol1.get-height();
      width: 350px;
      
      tcol1:=SURTableColumn {
        border:false;
        theme:Themes.Primary;
        width: 100px;
        name:"id";
        // row-height:60px;
        datas: ["101","102","103"];
      }
      SURTableColumn {
        theme:Themes.Primary;
        width: 100px;
        name:"name";
        datas: ["Mat","Jarry","Kaven"];
      }
      SURTableColumn {
        theme:Themes.Primary;
        width: 150px;
        name:"Operations";
        // cheat datas
        datas: [" "," "," "];
        operation-enabled:true;
      }
    }
  }
}
```

![image-20230919091100568](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230919091100568.png)