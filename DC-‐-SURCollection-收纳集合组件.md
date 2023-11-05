# SURCollection

SURCollection is a grid storage box, but in reality it is not based on grid layout.

It achieves a flexible grid through a combination of dual for loops and horizontal and vertical layouts

Clicking on the pop-up layer again will close it

SURCollection是一个网格存储盒，但实际上它并不是基于网格布局的。它通过双for循环以及水平和垂直布局的组合实现了灵活的网格，再次点击弹出层将关闭它

## properties (card)

* `in property <length> font-size` : font size
* `in property <int> column-num` :  column number
* `in property <int> row-num` : row number
* `in-out property <[[CollectionData]]>` data : collection data , this is the real data!
* `in property <length> row-height` : row height
* `in property <length> column-width` : column width
* `in property <length> row-spaceing` : row spaceing
* `in property <length> column-spacing`: column spacing

## functions

## callbacks

* `clicked(CollectionData)` : run if you click item in SURCollection

```
import {SURButton,SURCollection} from "../../index.slint";
import {Themes} from "../../themes/index.slint";

component TestCollection inherits Window {
  height: 560px;
  width: 900px;
  
  SURCollection{
    card-height: 300px;
    card-width: 300px;
    column-num: 3;
    font-size : 16px;
    theme: Dark;
    data: [
      [
        {id:0,name:"box1",source:@image-url("./collection_imgs/box1.svg")},
        {id:1,name:"box2",source:@image-url("./collection_imgs/box2.svg")},
        {id:2,name:"box3",source:@image-url("./collection_imgs/box3.svg")}
      ],
      [
        {id:3,name:"box4",source:@image-url("./collection_imgs/box4.svg")},
        
      ],
      [
        {id:4,name:"box6",source:@image-url("./collection_imgs/box6.svg")},
        {id:5,name:"box7",source:@image-url("./collection_imgs/box7.svg")},
      ]
    ];
    clicked(item)=>{
      debug(item.name);
      debug(item.id);
    }
  }
  
}
```

![image-20230912155404367](https://github.com/syf20020816/SurrealismUI/blob/main/README/imgs/image-20230912155404367.png)