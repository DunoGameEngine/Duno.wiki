# Button Widget

## Constructor
> ### Arguments
+ Layout - A [DunoLayout](https://github.com/DunoGameEngine/Duno/wiki/DunoGUI_Layout) object that defines the layout type
+ Text - The text that the button will display
+ Width - Width of the button in pixels
+ Height - Height of the button in pixels

> ### Description
Defines all the buttons data

> ### Example
    DunoButton* button = new DunoButton(layout, "Click Me", 510, 60);

## setOnClick
> ### Arguments
+ func - The function that the button will call when it has been clicked

> ### Description
Sets what the button will do when it has been clicked

> ### Example
    button->setOnClick([] { MessageBox(NULL, _T("You Clicked A Button"), _T("Click Me Button"), NULL); });