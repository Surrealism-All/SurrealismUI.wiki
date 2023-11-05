# SURTree

SURTree can be used to display directory structure, forming a parent-child relationship, and can be easily displayed

SURTree可以用来显示目录结构，形成父子关系，并且可以轻松显示

## properties

* `in-out property <TreeData> tree-data` : the data to be displayed

## callbacks

* `callback clicked(int,string,string)` : run after you click an item

## example

```
import {SURTree } from "../../index.slint";
import { IconSources } from "../../themes/index.slint";

component TestTree inherits Window {
  height: 400px;
  width: 400px;
  SURTree{
    y: 10px;
    theme: Dark;
    height: 45%;
    width: 96%;
    tree-data:{
      icon : IconSources.icons.Folder_filled,
      label: "SurrealismUI",
      extra:"",
      children:[
        {
          icon:IconSources.icons.FileCode,
          label:"slint.slint",
          extra:"12KB", 
        },
        {
          icon:IconSources.icons.FileCode,
          label:"surrealism.slint",
          extra:"126KB", 
        },
        {
          icon:@image-url("../../icons/file-jpg.svg"),
          label:"icon.jpg",
          extra:"196KB", 
        },
        {
          icon:@image-url("../../icons/file-gif.svg"),
          label:"ui.gif",
          extra:"91KB", 
        },
        {
          icon:@image-url("../../icons/file-gif.svg"),
          label:"ui2.gif",
          extra:"107KB", 
        }
      ]
    };
    clicked(i,n,e)=>{
      debug(n);
    }
  }
  SURTree {
    y: 200px;
    height: 46%;
    width: 96%;
  }
}
```

![image-20231105160644598](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20231105160644598.png)