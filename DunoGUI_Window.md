# Duno Window

## Constructor
> ### Arguments
+ Width - The width of the window in pixels
+ Height - The height of the window in pixels
+ Title - Title of the window

> ### Description
This will just set the windows information

> ### Example
    DunoWindow* window = new DunoWindow(800, 600, "Example Window");

## initWindow
> ### Arguments
+ None

> ### Description
This will create and register the window to the OS (Windows)

> ### Example
    window->initWindow();

## addWidget
> ### Arguments
+ widget - The DunoWidget object the will be added to the window

> ### Description
Adds a wedgit to be rendered to the window

> ### Example
    window->addWidget(button);