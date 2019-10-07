There are two very commmon page types in admin: ones that displays tabular data and other that presents forms to be edited.

An example of the first ones is the language page setup. It shows tabular data that contains a list of the currently installed languages and another table that contains other languages currently present on the file system but still not installed.

![languages_layout](https://user-images.githubusercontent.com/8008804/66303219-ddabc280-e8fa-11e9-80ab-285823e959d0.jpg)

In the above example we can see English and Spanish languages are installed and german files are present but currently uninstalled. The tables displays several columns containing data for each language in rows. There is an "actions" column on the right of each table containing icon buttons that triggers actions for each language (in this case the star represents the default language and the bin can is used for deleting the language. For German there is a plus icon for installing it. 

Now you can notice a gear icon on the top rigt. This button loads the following setup page:
![page_setup](https://user-images.githubusercontent.com/8008804/66302373-1b0f5080-e8f9-11e9-9db4-2f245006b4d9.jpg)

In this page you can decide what columns and actions will be shown in the languages table. Each one is a separate modulethat can be installed or uninstalled as needed. So if at some point you need for example a button that shows the ISO code 3 that's already contained somewhere in the database, you can add a new module that will show up in this page and enable it. And if you don't want the ISO code 2 to be shown in the languages table you can disable or completely remove the module (note the files won't be deleted and it could be later installed again).

The left part of the image shows the columns of the two tables in the languages page. You can choose the "installed" or the "uninstalled" table columns by clicking on the tab above. And some for the right part of the paghe, that contains the actions that will be shown.

Tis is the basic file structure for page setup modules


    ├── _config.yml
    ├── includes
    |   └── actions
    |       └── admin
    |           ├── 'page 1 action1'.php * These files contains the actions for each
    |           ├── 'page 1 action2'.php * button on 'page X'
    |           ├── 'page 2 action1'.php 
    |           └── ...
    |   └── languages
    |       └── ('language') This contains the buttons modules
    |           └── pages
    |               ├── buttons * This contains the buttons modules language files
    |               ├── columns * This contains the columns modules language files
    |               ├── 'page 1 table'.php * These files contains the heading title
    |               ├── 'page 2 table'.php *  for each table of page setup
    |               └── ...
    |   └── pages
            ├── buttons * This contains the buttons modules
            └── columns * This contains the columns modules



