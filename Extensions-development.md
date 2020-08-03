## Intro

With extensions, you can add new functionality to the script and change the existing one using script vars.

Support for extensions in the script is implemented thanks to hooks. The script looks for scripts in `extensions` folder, parses files headers and include files to hook locations.

## Extensions files

Extension files must be placed in `extensions` directory. If extension consists of several files, it is recommended to place them in a separate directory (ex.: `extensions/my_extension`). The name of directories and files can be arbitrary and is not associated with the name of the extension.

## Extensions files headers

Each extension file must contain the necessary headers - extension name and hook name:

```bash
# Extension: my_extension
# Hook: hook-name
```

Extension name must contain only numbers, upper and lower case characters, dash and underscore. Please note that lines in headers must start with a hash mark and there must be no extra spaces.

## Hooks

You can use any hook from the script. Extensions are connected with the includeExtensions function. The name of the hook is passed to it.

Example:
```bash
# Hook: after-init-vars
includeExtensions after-init-vars
```

You can also add hooks to your extensions to connect other extensions to them. Extension names should not contain spaces or special characters. It is recommended to use lowercase characters and dashes for better readability.

You can see full list of hooks [here](https://github.com/zevilz/zImageOptimizer/wiki/Hooks).