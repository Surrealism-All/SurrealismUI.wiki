# Config And QuickStart
## Download
Please select the latest released version for download

After download , please unzip the package and put the package into your slint project

![unzip](https://github.com/syf20020816/SurrealismUI/assets/92167095/5f1fd397-e613-4084-b9a6-6a12b11c1651)

## import and use 

```
// import Surrealism Components
import { SURInput } from "../surrealism-ui_0.1.4/index.slint";

export component AppWindow inherits Window {
    height: 400px;
    width: 400px;
    SURInput{
        y: 160px;
    }
}
```