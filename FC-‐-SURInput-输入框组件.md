# SURInput

This is a basic input box, often used in forms, divided into two types : text and password

这是一个基本的输入框，通常用于表单，分为两种类型：文本和密码

## properties :

 - `in property <string> placeholder` : default placeholder which you wanna show when no content
 - `in property <Themes> theme` : Surrealism themes
 - `in property <int> font-weight` : font weight for input
 - `in property <length> input-width` : Please do not use width to adjust the length of the input box , use this property to instead
 - `in property <length> font-size` : font size 
 - `in property <bool> disabled` : can input be edited
 - `in property <bool> clearable` : can input be cleared
 - `in property <bool> password` : can the password input display the password
 - `out property <bool> has-focus ` : input is focused or not
 - `private property <brush> placeholder-color ` : placeholder color
 - `in-out property <InputType> type ` : input type (text or password)
 - `in-out property <brush> font-color ` : font color
 - `in-out property <brush> icon-color ` : icon color
 - `in-out property <string> content ` : the content of the input

## functions :

- `pure public function get() ->string ` : get content
- `public function set(content` :string) ` : set content
- `public function clear()` : clear content
- `public function select-all()` : select all 
- `public function clear-selection()` : clears the selection
- `public function cut()` : copies the selected text to the clipboard and removes it from the editable area
- `public function copy() `: copies the selected text to the clipboard

* `public function paste()` : pastes the text content of the clipboard at the cursor position

## callbacks :

 - `callback accepted(string) ` : run when pressed down Enter key
 - `callback changed(string) ` : run when content changed

## example

```slint
import {SURText,SURInput,SURButton, SURIcon,SURPopup} from "../../index.slint";
import {Themes} from "../../themes/index.slint";
import { TextEdit , LineEdit} from "std-widgets.slint";
import { Invoke } from "./invoke_input.slint";

export component TestInput inherits Window {
  height: 500px;
  width: 600px;
  p:=SURPopup {
    Invoke {}
  }
  SURInput{
    y: 20px;
    width: 60%;
    placeholder :"please enter your username";
    input-width:300px;
    clearable: true;
    accepted(res)=>{
      debug("content in input:" + res);
      p.open();
    }
    changed(change-res)=>{
      debug(change-res);
    }
    
  }
 
  w:=SURInput{
    y: 80px;
    width: 60%;
    theme:Themes.Success;
    type:InputType.password;
    password:true;
  }
  SURInput{
    y: 140px;
    width: 60%;
    theme:Themes.Error;
    disabled:true;
    content:"disabled";
  }
  SURInput{
    y: 200px;
    width: 60%;
    theme:Themes.Dark;
  }

  SURInput{
    y: 260px;
    width: 60%;
    theme:Themes.Warning;
    clearable:true;
  }
  SURInput{
    y: 320px;
    // width: 60%;
    theme:Themes.Info;
    type:InputType.password;
    clearable:true;
    password:true;
  }
  
}
```

![image-20231105000702807](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231105000702807.png)