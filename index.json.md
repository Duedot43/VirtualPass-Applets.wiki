# Index.json
The index.json file controls what plugins are displayed and how to install them.<br>
This file can show a custom name to displayed in the context of a button on the plugin installer.<br>
Here is a sample entry:<br>
```json
"sample":{
    "name":"sample",
    "html_name":"This is a sample",
    "changed":0,
    "setup":"None",
    "location":{
    "0":"None"
    },
    "description":"This is a sample entry for the documentation",
    "clone_url":{
    "0":"/src/stupid.php"
    },
    "orig_url":{
    "0":"None"
    },
    "to_remove_file":"0",
    "remove_file":{
    "0":"None"
    },
    "to_remove_dir":"0",
    "remove_dir":{
    "0":"None"
    },
    "vers":"0",
    "valid_ver":{
    "0":"V9.1"
    }
}
```
This sample will display `This is a sample` as the button context and `This is a sample entry for the documentation` as the description.<br>
## Name variable
The **name** variable specifies the name of the plugin.<br>
This value *must* be the same as the KEY for the plugin.<br>
For example the **name** variable shown above is `sample` and the key for this plugin is also called `sample`<br>
## Html name
The **html_name** variable will be shown as a button in the plugin manager menu.<br>
This can be anything you want it to be but try to keep it short.<br>
## Description
The **description** variable displays a description for the plugin showed in the install prompt when the user clicks the **html_name** button.<br>
## Changed
The **changed** variable is an intiger that specifies what files need to be changed.<br>
This must be the max number in **location**, **clone_url** and **orig_url**<br>
## Setup
The **setup** variable sets a setup program that will run when the user wants to install the program.<br>
This is optional set it to `None` (Note the capital "N").<br>
Or this can be set to a link containing the raw text for the program to run it must have no redirects.<br>
NOTE: A setup program ***must*** return to `/administrator/plugin_manager/use_plugin.php` with the GET variables having the plugin name which is sent via the GET variable to your setup.php program and a variable named `setup` being `1` to not run the setup program again.<br>
## Location
The **location** variable specifies where a file can be installed/uninstalled.<br>
This variable can never be `None` it must point do a file in VirtualPass [You can see the file structure here](https://Duedot43/VirtualPass) it must also start with a `/`<br>
Each entry for the **location** variable must be `0` through how many files you want to modiofy as represented by the **changed** variable.<br>
For example if **changed** was `1` then it would look something like this:<br>
```json
"location":{
    "0":"/src/administrator/menu.php",
    "1":"/src/stupid.php"
}
```
## Clone URL
The **clone_url** variable specifies what file to get when installing your plugin this can be a local file in the VirtualPass file system or a remote file.<br>
This must be raw text with no redirects.<br>
This follows the changed variable for example if **changed** is `1` and location is:<br>
```json
"location":{
    "0":"/src/administrator/menu.php",
    "1":"/src/stupid.php"
}
```
Then **clone_url** will look like:<br>
```json
"clone_url":{
    "0":"https://raw.githubusercontent.com/Duedot43/VirtualPass/V9.1/src/administrator/menu.php",
    "1":"None"
}
```
This will get the raw text from the file/URL specified in the `0` KEY in **clone_url** and put it in the file specified  the `0` KEY in **location**<br>
This will not do anything to the file location specified in the `1` KEY in **location** as specified by the `None` variable.<br>
Any **clone_number** variable can be `None` to specify that you do not wish to modiofy the file this can be usefull for the uninstall function explained below.<br>
## Orig URL
The **orig_url** variable tells the program what file you want to revert back to when uninstalling this can be a local file in the VirtualPass file system or a remote file.<br>
This must be raw text with no redirects.<br>
This alsoo follows the **changed** variable for example if **changed** is `1` and location is:<br>
```json
"location":{
    "0":"/src/administrator/menu.php",
    "1":"/src/stupid.php"
}
```
and **clone_url** is:<br>
```json
"clone_url":{
    "0":"https://raw.githubusercontent.com/Duedot43/VirtualPass/V9.1/src/administrator/menu.php",
    "1":"None"
}
``` 
Then **orig_url** could be:<br>
```json
"orig_url":{
    "0":"None",
    "1":"https://raw.githubusercontent.com/Duedot43/VirtualPass/V9.1/src/stupid.php"
}
```
**orig_url** is only used in uninstalling.<br>
What this will do is the file/URL specified in the `0` KEY in **orig_url** is written into the file specified in the `0` KEY in **location**<br>
The `None` variable is specified that the file will not be modiofied when uninstalling<br>
## To Remove File
The **to_remove_file** variable works in the same way that the **changed** variable does as in it specifies how many files to remove.<br>
This variable must be `0` or the max ammount of files you want to remove as explained below.<br>
### Remove File
This specifies what files to remove.<br>
For example if you wanted to remove the files `/src/stupid.php` and `/src/regqrid.php` you would make **to_remove_file** `1` to specify that you want to remove 2 files.<br>
```json
"to_remove_file":"1",
"remove_file":{
    "0":"/src/stupid.php",
    "1":"/src/regqrid.php"
}
```
If you dont wish to remove any files during the uninstall process then **to_remove_file** must be `0` and **remove_file[0]** must be `None`.<br>
## To Remove DIR
The **to_remove_dir** variable works in the same way that the **changed** variable does as in it specifies how many DIR's to remove.<br>
This variable must be `0` or the max ammount of DIR's you want to remove as explained below.<br>
### Remove DIR
This specifies what DIR's to remove.<br>
For example if you wanted to remove the DIR's  `/config` and `/src/registered_phid` you would make **to_remove_dir** `1` to specify that you want to remove 2 DIR's.<br>
```json
"to_remove_dir":"1",
"remove_dir":{
    "0":"/config",
    "1":"/src/registered_phid"
}
```
If you dont wish to remove any DIR's during the uninstall process then **to_remove_dir** must be `0` and **remove_dir[0]** must be `None`.<br>
The directry you want to remove *must* be empty otherwise the operation will fail.<br>
## Vers
The **vers** variable specifies how many versions the plugin is compatitable with.<br>
### Valid Ver
The **valid_ver** variable specifies what versions of VirtualPass are valid for install.<br>
For example if your plugin is compatioble with 2 versions of VirtualPass `V9.0` and `V9.1` you would make **vers** 1
and **valid_ver** must look like this:<br>
```json
"vers":"1",
"valid_ver":{
    "0":"V9.0",
    "1":"V9.1"
}
```
