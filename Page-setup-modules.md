There are two very commmon page types in admin: ones that displays tabular data and other that presents forms to be edited.

An example of the first ones is the language page setup. It shows tabular data that contains a list of the currently installed languages and another table that contains other languages currently present on the file system but still not installed.

![languages_layout](https://user-images.githubusercontent.com/8008804/66303219-ddabc280-e8fa-11e9-80ab-285823e959d0.jpg)

In the above example we can see English and Spanish languages are installed and german files are present but currently uninstalled. The tables displays several columns containing data for each language in rows. There is an "actions" column on the right of each table containing icon buttons that triggers actions for each language (in this case the star is used to set the default language and the bin can is used for deleting the language. For German there is a plus icon for installing it. The page uses a new class to handle language files configurations.

### Configure page setup
Now you can notice a gear icon on the top rigt. This button loads the following setup page:
![page_setup](https://user-images.githubusercontent.com/8008804/66302373-1b0f5080-e8f9-11e9-9db4-2f245006b4d9.jpg)

In this page you can decide what columns and actions will be shown in the languages table. Each one is a separate modulethat can be installed or uninstalled as needed. So if at some point you need for example a button that shows the ISO code 3 that's already contained somewhere in the database, you can add a new module that will show up in this page and enable it. And if you don't want the ISO code 2 to be shown in the languages table you can disable or completely remove the module (note the files won't be deleted and it could be later installed again).

The left part of the image shows the columns of the two tables in the languages page. You can choose the "installed" or the "uninstalled" table columns by clicking on the tab above. And some for the right part of the paghe, that contains the actions that will be shown.

Tis is the basic file structure for page setup modules (note the Oscommerce CE actions class has been modified to allow admin actions)


    ├── _config.yml
    ├── includes
    |   └── actions
    |       ├── shop *** The shop actions have been moved up to this directory
    |       └── admin
    |           ├── 'page 1 action1'.php * These files contains the actions for each
    |           ├── 'page 1 action2'.php * button on 'page X'
    |           ├── 'page 2 action1'.php 
    |           └── ...
    |   └── includes
    |       └── classes
    |           └── actions.php *** This stock file has ben modified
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

This is an example module for a button:

    <?php

      class onepage_delete_action {
        var $code;
        var $group;
        var $title;
        var $description;
        var $sort_order;
        var $enabled = false;

        function __construct($id = 0) {
          $this->code = get_class($this);
          $this->group = basename(dirname(__FILE__));
          $this->cfg_key = 'ADMIN_PAGES_BUTTON_' . strtoupper($this->code) . '_';
          $this->javascript = $this->get_javascript();
          $this->title = constant($this->cfg_key . 'TITLE');
          $this->description = constant($this->cfg_key . 'DESCRIPTION');
          
          if ( defined($this->cfg_key . 'STATUS')) {
            $this->enabled = (constant($this->cfg_key . 'STATUS') == 'True');
            $this->sort_order = constant($this->cfg_key . 'SORT_ORDER');
            $this->value = $this->get_value($id);
          }
        }
      
        function get_value ($id) {
          // contains button code
          $button = '                  <a href="javascript:JsAction(\'' . $id . '\')"><i class="fas fa-trash fa-lg text-danger"></i></a>' . PHP_EOL;
          return $button;
        }

        function get_javascript () {
          // contains javascript code if needed
          $jScript = <<<EOD
      function JsAction(id){
       // We can call an action here, show a form....
      }
    EOD;

          return $jScript;
        }

        function check() {
          return defined(constant($this->cfg_key . 'STATUS'));
        }
        
        function isEnabled() {
          return $this->enabled;
        }

        function set_sort_order($sort_order) {
          $this->sort_order = $sort_order;
          tep_db_query("update " . TABLE_CONFIGURATION . " set configuration_value = '" . $this->sort_order . "', last_modified = now() where configuration_key = '" .  $this->cfg_key . "SORT_ORDER" . "'");
        }

        function toggle() {
           $this->enabled = !$this->enabled;
            tep_db_query("update " . TABLE_CONFIGURATION . " set configuration_value = '" . ($this->enabled ? "True": "False") . "', last_modified = now() where configuration_key = '" .  $this->cfg_key . "STATUS" . "'");
        }
        
        function install() {
          tep_db_query("insert into " . TABLE_CONFIGURATION . " (configuration_title, configuration_key, configuration_value, configuration_description, configuration_group_id, sort_order, set_function, date_added) values ('Enable Generic Text Footer Module', '" . $this->cfg_key . 'STATUS' . "', 'True', 'Do you want to enable the Generic Text content module?', '6', '1', 'tep_cfg_select_option(array(\'True\', \'False\'), ', now())");
          tep_db_query("insert into " . TABLE_CONFIGURATION . " (configuration_title, configuration_key, configuration_value, configuration_description, configuration_group_id, sort_order, date_added) values ('Sort Order', '" . $this->cfg_key . 'SORT_ORDER' . "', '2', 'Sort order of display. Lowest is displayed first.', '6', '0', now())");
        }

        function remove() {
          tep_db_query("delete from " . TABLE_CONFIGURATION . " where configuration_key in ('" . implode("', '", $this->keys()) . "')");
        }

        function keys() {
          return array(
            $this->cfg_key . 'STATUS', 
            $this->cfg_key . 'SORT_ORDER',
            );
        }
      }