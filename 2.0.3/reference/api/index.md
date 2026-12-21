# mkdocs\_manpage

MkDocs Manpage package.

MkDocs plugin to generate a manpage from the documentation site.

Classes:

- **`MkdocsManpagePlugin`** –

  The MkDocs plugin to generate manpages.
- **`PageConfig`** –

  Sub-config for each manual page.
- **`PluginConfig`** –

  Configuration options for the plugin.
- **`PluginLogger`** –

  A logger adapter to prefix messages with the originating package name.

Functions:

- **`get_logger`** –

  Return a logger for plugins.
- **`preprocess`** –

  Pre-process HTML with user-defined functions.

## MkdocsManpagePlugin

```
MkdocsManpagePlugin()
```

Bases: `BasePlugin[PluginConfig]`

The MkDocs plugin to generate manpages.

This plugin defines the following event hooks:

- `on_page_content`
- `on_post_build`

Check the [Developing Plugins](<https://www.mkdocs.org/user-guide/plugins/#developing-plugins>) page of `mkdocs` for more information about its plugin system.

Methods:

- **`on_config`** –

  Save the global MkDocs configuration.
- **`on_files`** –

  Expand inputs for manual pages.
- **`on_page_content`** –

  Record pages contents.
- **`on_post_build`** –

  Combine all recorded pages contents and convert it to a manual page with Pandoc.

### on\_config

```
on_config(config: MkDocsConfig) -> MkDocsConfig | None
```

Save the global MkDocs configuration.

Hook for the [`on_config` event](<https://www.mkdocs.org/user-guide/plugins/#on_config>). In this hook, we save the global MkDocs configuration into an instance variable, to re-use it later.

Parameters:

- #### **`config`**

  (`MkDocsConfig`) –

  The MkDocs config object.

Returns:

- `MkDocsConfig | None` –

  The same, untouched config.

### on\_files

```
on_files(
    files: Files, *, config: MkDocsConfig
) -> Files | None
```

Expand inputs for manual pages.

Hook for the [`on_files` event](<https://www.mkdocs.org/user-guide/plugins/#on_files>). In this hook we expand inputs for each manual pages (glob patterns using `*`).

Parameters:

- #### **`files`**

  (`Files`) –

  The collection of MkDocs files.
- #### **`config`**

  (`MkDocsConfig`) –

  The MkDocs configuration.

Returns:

- `Files | None` –

  Modified collection or none.

### on\_page\_content

```
on_page_content(
    html: str, *, page: Page, **kwargs: Any
) -> str | None
```

Record pages contents.

Hook for the [`on_page_content` event](<https://www.mkdocs.org/user-guide/plugins/#on_page_content>). In this hook we simply record the HTML of the pages into a dictionary whose keys are the pages' URIs.

Parameters:

- #### **`html`**

  (`str`) –

  The page HTML.
- #### **`page`**

  (`Page`) –

  The page object.

### on\_post\_build

```
on_post_build(config: MkDocsConfig, **kwargs: Any) -> None
```

Combine all recorded pages contents and convert it to a manual page with Pandoc.

Hook for the [`on_post_build` event](<https://www.mkdocs.org/user-guide/plugins/#on_post_build>). In this hook we concatenate all previously recorded HTML, and convert it to a manual page with Pandoc.

Parameters:

- #### **`config`**

  (`MkDocsConfig`) –

  MkDocs configuration.

## PageConfig

Bases: `Config`

Sub-config for each manual page.

Attributes:

- **`header`** –

  Header to show in the manual page; defaults to the standard section header.
- **`inputs`** –

  Source page URIs to include, with optional `*` patterns.
- **`output`** –

  Path of the generated manual page, relative to the MkDocs config file.
- **`title`** –

  Title to show in the manual page; defaults to the site name.

### header

```
header = mkconf.Optional(mkconf.Type(str))
```

Header to show in the manual page; defaults to the standard section header.

### inputs

```
inputs = mkconf.ListOfItems(mkconf.Type(str))
```

Source page URIs to include, with optional `*` patterns.

### output

```
output = mkconf.File(exists=False)
```

Path of the generated manual page, relative to the MkDocs config file.

### title

```
title = mkconf.Optional(mkconf.Type(str))
```

Title to show in the manual page; defaults to the site name.

## PluginConfig

Bases: `Config`

Configuration options for the plugin.

Attributes:

- **`enabled`** –

  Whether to generate manual pages.
- **`pages`** –

  Configuration for the manual pages to generate.
- **`preprocess`** –

  Path to a Python file that preprocesses each manual page's HTML.

### enabled

```
enabled = mkconf.Type(bool, default=True)
```

Whether to generate manual pages.

### pages

```
pages = mkconf.ListOfItems(mkconf.SubConfig(PageConfig))
```

Configuration for the manual pages to generate.

### preprocess

```
preprocess = mkconf.Optional(mkconf.File(exists=True))
```

Path to a Python file that preprocesses each manual page's HTML.

## PluginLogger

```
PluginLogger(prefix: str, logger: Logger)
```

Bases: `LoggerAdapter`

A logger adapter to prefix messages with the originating package name.

Parameters:

- ### **`prefix`**

  (`str`) –

  The string to insert in front of every message.
- ### **`logger`**

  (`Logger`) –

  The logger instance.

Methods:

- **`process`** –

  Process the message.

### process

```
process(
    msg: str, kwargs: MutableMapping[str, Any]
) -> tuple[str, Any]
```

Process the message.

Parameters:

- #### **`msg`**

  (`str`) –

  The message:
- #### **`kwargs`**

  (`MutableMapping[str, Any]`) –

  Remaining arguments.

Returns:

- `tuple[str, Any]` –

  The processed message.

## get\_logger

```
get_logger(name: str) -> PluginLogger
```

Return a logger for plugins.

Parameters:

- ### **`name`**

  (`str`) –

  The name to use with `logging.getLogger`.

Returns:

- `PluginLogger` –

  A logger configured to work well in MkDocs, prefixing each message with the plugin package name.

## preprocess

```
preprocess(html: str, module_path: str, output: str) -> str
```

Pre-process HTML with user-defined functions.

Parameters:

- ### **`html`**

  (`str`) –

  The HTML to process before conversion to a manpage.
- ### **`module_path`**

  (`str`) –

  The path of a Python module containing a `preprocess` function. The function must accept one and only one argument called `soup`. The `soup` argument is an instance of [`bs4.BeautifulSoup`](<https://www.crummy.com/software/BeautifulSoup/bs4/doc/api/bs4.html#bs4.BeautifulSoup>).
- ### **`output`**

  (`str`) –

  The output path of the relevant manual page.

Returns:

- `str` –

  The processed HTML.
