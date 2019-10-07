The new installation page for languages allows to add the language directly withoit manually creating the entry. This is done by a ini file placed in includes/languages with the same name as the directory that contains the language file. It includes the data needed for the installer. Now all you have to do for adding a language is uploading the files to the corresponding language directories.

### SAMPLE english.ini file:

    [language]
    name = English
    code = en
    image = icon.gif
    directory = english
    sort_order = 1

Sort order doesn't seem to be necessary so corresponding buttons were not added. 
There's still a need to add an option to change language id in the languages table in case you will import data from a previous install, so the language ids match the existing data.