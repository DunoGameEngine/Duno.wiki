# Duno Layout

## Constructor
> ### Arguments
+ Type - The type of layout, this the DUNOLAYOUT_VERT or DUNOLAYOUT_HORZ
+ Padding - Amount of space around each widget that is left blank

> ### Description
Set the data for the layout

> ### Example
    DunoLayout* layout = new DunoLayout(DUNOLAYOUT_HORZ, 10);

## nextLine
> ### Arguments
+ None

> ### Description
Moves onto the next line with no overlap

> ### Example
    layout->nextLine();

## getWindowWidth
> ### Arguments
+ None

> ### Description
Returns the width of all the elements together

> ### Example
    layout->getWindowWidth();

## getWindowHeight
> ### Arguments
+ None

> ### Description
Returns the height of all the elements together

> ### Example
    layout->getWindowHeight();