# Tips for error reporting

Bash allows for some error reporting by default, often just reporting a line number where the error *maybe*, but by utilizing functions already written for this project it is posible to have more verbose and usefull errors to be reported when a command or function call fails.
Here are two general examples of this error handling.
```bash
_function_args="${@:---help='<function_name>' --exit='# [<function_name>] # Failed to recieve any arguments'}"
Arg_checker ${_function_args} -ep='<function_name>'
<command_to_test> || Arg_checker --help='<function_name>' --exit='# [<command_to_test>] # Failed' -ep='<function_name>'
```

The first example uses `||` redirection to detect when `<command_to_test>` failed. In *human speek* the first line reads, run `<command_to_test>` and if failed (`||`) run function `Arg_checker` with arguments to print help (`--help=*`) on function and log errors through the use of setting a string value to exit status with `--exit=*`.

The second example uses `bash`'s abilaty to set default values when a variable's value is not set. This is done via `variable_name="${@:-<default_value>}"` form, in the above example a value assigning help and exit status are set if no value was assigned or passed into `$@`'s variable.

The above both utilize `Arg_checker` & `Error_generator` functions found under `~/functions/shared/` directory to perform the required actions.
And will require that `<command_to_test>` & `<function_name>` be set properly to be usefull in adding features that also make use of this script's error reporting options.

# Tips for adding new functions or features for testing

This script pack allows for many ways to add new features and functions that make use of exsisting variables, functions, and scripts.

To load all functions and assigne variables without calling any by default pass `-A=NULL` to the `Sandcastle.sh` script and then add calls to the custom script that makes use of these values via `;` or `&&` like so

```bash
user@host~# bash ~/Downloads/Perinoid_Linux_Project/Sandcastle.sh --apps-list=NULL ; /path_to/customscript.sh
## or
user@host~# bash ~/Downloads/Perinoid_Linux_Project/Sandcastle.sh --apps-list=NULL && /path_to/customscript.sh
```
Note you may use any other arguments prior to calling the custom script, for example to assigne `bind9`'s default directory to `/etc` use `--bind9-dir=/etc`, or load a variable file with `var-file=/path_to/var_file.sh` to assigne a bunch of custom values.
The `/path_to/customscript.sh` should be a valid shell script or use `bash /path_to/customscript.sh` to specify that Bash should be the custom script's intrupriter when called.

The above is great when testing if the features you wish to add will be compatible with the current script pack and it may also be usefull for those that wish to write their own plugins that are intended to remain seperate from main project. Though if you wish to have your code edits fully incorperated into this project you'll want to read on.

# Tips for adding new functions or features for main project

This script pack allows for adding new features for incorperation to main project through the use of editing a few files after tests have passed. The main `Arg_checker` function should be modifide for any new arguments that you wish to be reconized and the `Sandcastle.sh` script should be modifide to include a new `case` match for the application you wish to support. Then just add your files and source calls like the ones already there, ei in their own sub-directory, and re-run the script with new options.
Some additional files that may nead modifide are the firewall output function if adding an application that makes use of networking, but for the most part this script pack is setup for minimal editing to add new features.


