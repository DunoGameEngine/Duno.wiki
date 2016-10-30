# Example Code

## Simple Button Grid

### Code
    /* Initialize the insistence */
    DunoGUIInsistence::init(hInstance, hPrevInstance, lpCmdLine, nCmdShow);
	
    /* Create a new window */
    DunoWindow* window = new DunoWindow(800, 600);
	
    /* Define the layout and add widgets */
    DunoLayout* layout = new DunoLayout(DUNOLAYOUT_HORZ, 10);
    window->addWidget(new DunoButton(layout, "Test Button", 120, 60));
    window->addWidget(new DunoButton(layout, "Test Button", 120, 60));
    window->addWidget(new DunoButton(layout, "Test Button", 120, 60));
    window->addWidget(new DunoButton(layout, "Test Button", 120, 60));

    layout->nextLine();
    DunoButton* button = new DunoButton(layout, "Click Me", 510, 60);
    button->setOnClick([] { MessageBox(NULL, _T("You Clicked A Button"), _T("Click Me Button"), NULL); });
    window->addWidget(button);

    layout->nextLine();
    window->addWidget(new DunoButton(layout, "Test Button", 250, 60));
    window->addWidget(new DunoButton(layout, "Test Button", 250, 60));

    /* Create the window */
    window->initWindow();

    /* Run the WinAPI loop */
    int out = DunoGUIInsistence::startLoop();
	
    /* Clean up */
    delete window;
    delete layout;

### Screen Shot
![Button Example](https://raw.githubusercontent.com/DunoGameEngine/Duno/master/Screen-Shots/Duno-GUI/buttons_example.png)