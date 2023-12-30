## Components

-  `SText` ：It is the simplest and most common component in SurrealismUI
-  `SButton` ：SButton is a button component that you can freely perform regular attribute operations on
-  `SIcon` ：this is a icon container ,  better than Image
-  `SInput` ：This is a basic input box, often used in forms, divided into two types: text and password
-  `SCard` ：A very simple universal card without any layout or restrictions ， you can add anything you want to the card
-  `SStar` ： SStar is a scoring component
-  `SSelect` ：SSelect is a selector that provides three types of optional input parameter values
-  `STag` ：A small tag used to display data
-  `SHeader` ：SHeader is a simple header component that is generated based on routing information
-  `STable` ：This is the outter of the Table, and the column data of the table is separated from the outter . The outter only serves as a standard layout , this is a zero cost construction
-  `STableColumn` ：STableColumn is a component of STable, and each STableColumn forms a complete column of the table . If it's gone, the table will become a card with a horizontal layout
-  `SCollapse` ：SCollapse is a foldable panel. This is the outter of the Collapse, what really works is SCollapseItem. The outter only serves as a standard layout , this is a zero cost construction
-  `SCollapseItem` ：SCollapseItem is a component of SCollapse, without which SCollapse will not work , You can customize the components or use the default text display method in it
-  `SResult` ：SResult helps you easily build a quick prompt , you can build it in popup window
-  `SAvatar` ：SAvatar is a avatar component that defaults to Icons.Avatar when there are no images available
-  `SLink` ：SLink is commonly used to represent text connections or sharing
-  `SDivider` ：A divider groups sections of content to create visual rhythm and hierarchy. Use dividers along with spacing and headers to organize content in your layout. 
-  `SPopup` ：A masked pop-up layer appears in the current window . And users will not be able to use the pop-up layer to cover the components under it. Clicking on the pop-up layer again will close it
-  `SCollection` ：SCollection is an expandable box that can be zoomed in or out by clicking (internal can also be used)
-  `SRadio` ：Radio let people select a single item
-  `SBadge` ：SBadge is a quick way to display user status or events
-  `SPersona` ：This component is used to display simple user introduction information
-  `SProgress` ：SProgress is commonly used to display download progress or event processing progress . And you can fully control it through the progress property
-  `STip` ：A tip provides supplemental, contextual information elevated near its target component
-  `SLoading` ： This is a loading component that you can embed anywhere you want to add a loading animation 
-  `SDialog` ：SDialogs are used to confirm messages or events and display text
-  `SMenu` ：SMenu is a menu bar located on the left side that you can quickly generate through the menu-data property
-  `SSwitch` ：SSwitch is a switch used for simple judgment scenarios
-  `SDrawer` ：Sometimes, the Dialogue component does not meet our needs , such as your form being too long, or if you need to temporarily display some documents, please use the SDrawer
-  `SAlert` ：SAlert is used to display important prompt information on the page
-  `SSwitchGroup` ：SSwitchGroup switch group can contain more switch cases
-  `STree` ：STree can be used to display directory structure, forming a parent-child relationship, and can be easily displayed
-  `SFile` ：SFile can help users present file selectors GUI

## Globals

### global ROOT_STYLES

Root Theme Styles

- out property <FontProps> sur-font : SurrealismUI default font styles
- in-out property <length> tag-size : tag size to `STag`
- out property <brush> font-light : font color - light #fff
- out property <brush> font-black : font color - black #000
- in-out property <ThemeColor> sur-theme-colors : SurrealismUI theme colors
- in-out property <brush> radio-active : radio active color
- out property <ThemePadding> sur-padding : theme padding
- out property <ThemeBorder> sur-border : theme border
- out property <{low:{shadow1:percent,shadow2:percent},high:{shadow1:percent,shadow2:percent}}> sur-opacity : theme opacity
- out property <duration> sur-an-duration : theme animation duration
- out property <easing> sur-an-easing : theme animation easing
- in-out property <SizeProps> sur-size : the size of components
- out property <length> scroll-bar-width : scroll bar width
- out property <ThemeShadow> sur-shadow : theme shadow
- out property <ThemeSpace> sur-spacing : theme spacing
## Structs

### FontProps
- font-family (string) : font family
- font-size (length) : font size (16px👍)
- font-weight (int) : font weight [100,900] 500==Normal 
- font-italic (bool) : font italic
- color (brush) : font color
### ThemeColor
- light (ColorProps) : theme light
- primary (ColorProps) : theme primary
- success (ColorProps) : theme success
- info (ColorProps) : theme info
- warning (ColorProps) : theme warning
- error (ColorProps) : theme error
- dark (ColorProps) : theme dark
#### ColorProps
- name (string) : color name
- weakest (brush) : weakest color
- weaker (brush) : weaker color
- normal (brush) : normal color
- deeper (brush) : deeper color
- deepest (brush) : deepest color
- font (brush) : font color
- opacity (brush) : opacity color
### ThemePadding
- none (PaddingProps) : theme padding none
- tip (PaddingProps) : theme padding tip
- tag (PaddingProps) : theme padding tag
- icon (PaddingProps) : theme padding icon
- small (PaddingProps) : theme padding small
- normal (PaddingProps) : theme padding normal
- large (PaddingProps) : theme padding large
#### PaddingProps 
- padding-top (length) : padding top
- padding-bottom: (length) : padding bottom
- padding-left (length) : padding left
- padding-right (length) : padding right
- padding-same (length) : padding
### ThemeBorder
- none (BorderProps) : no border 
- small (BorderProps) : small border 
- normal (BorderProps) : normal border 
- large (BorderProps) : large border 
- x-large (BorderProps) : x-large border 
- circle:`({
      none:BorderProps,
      small:BorderProps,
      normal:BorderProps,
      large:BorderProps,
      x-large:BorderProps,
    })` : circle border 
#### BorderProps
- border-radius (length) : border radius
- border-width (length) : border width
- border-color (brush) : color of border
### SizeProps
- small (length) : size small
- normal (length) : size normal
- large (length) : size large
- largest (length) : size largest
### ThemeShadow
- low1 (ShadowProps) : lowest shadow
- low2 (ShadowProps) : lower shadow
- low3 (ShadowProps) : low shadow
- high1 (ShadowProps) : high shadow
- high2 (ShadowProps) : higher shadow
- high-empty (ShadowProps) : high blur but no x and y shadow
#### ShadowProps
- x (length) : shadow x
- y (length) : shadow y
- blur (length) : shadow blur
### ThemeSpace
- none (length) : spacing when width == none(0px)
- len20 (length) : spacing when width == 20px
- len40 (length) : spacing when width == 40px
- len60 (length) : spacing when width == 60px
- len80 (length) : spacing when width == 80px
- len120 (length) : spacing when width == 120px
- len160 (length) : spacing when width == 160px
- len200 (length) : spacing when width == 200px
- len240 (length) : spacing when width == 240px
- len280 (length) : spacing when width == 280px
- len320 (length) : spacing when width == 320px
- len360 (length) : spacing when width == 360px
- len400 (length) : spacing when width == 400px
- len440 (length) : spacing when width == 440px
- len480 (length) : spacing when width == 480px
- len520 (length) : spacing when width == 520px
- len560 (length) : spacing when width == 560px
