# What is Rimokon?

Rimokon is a highly customizable telegram-bot that enables the remote control of the device it is
running on. It requires Python 3 to run.

## How to use it?

Roughly speaking, Rimokon is like your custom shell in the form of a telegram bot. Depending on
your config, Rimokon can execute commands (e.g. as if in an actual shell), simulate keyboard
events / type text, take screenshots, or perform any other action you can imagine - if you
enable a corresponding plugin.

Every **action** in Rimokon is represented as a pair: an **action name** is the word by which
you can call it and **action function** (typically imported from a plugin) is a python function
that performs the action. A user can also specify aliases (similar to shell aliases) that rely
on previously enabled actions.

Rimokon interprets every incoming message as a command, where the first word is an action name,
a **single** whitespace symbol
following the action name (if any) is considered a separator and ignored, and the rest of the
message is treated as an argument for the action. A concrete action function is free to
interpret the argument however it wants: for example, it may split it into an array of arguments
as a usual shell would do, interpret the argument as a literal string, or completely ignore
the argument.

**For the typing convenience, the leading whitespace, leading slash characters (/) and the case
of an action name are ignored when matching actions**. That is, the names `/Hello`, `hello`,
`///HeLLo` are all equivalent to each other. The rest of the message (given as an argument to
the action function) is not modified.

# First setup

After you clone the repository, there are a couple of steps you have to perform when running Rimokon
for the first time:

1.  Install the dependencies:
    ```shell
    pip3 install -r requirements.txt
    ```

2.  Register a Telegam bot via [@BotFather](https://t.me/BotFather): set the bot name/description/etc
    to anything you like and get the API Token in your bot settings.

3.  Write a config file (see the following section).

4.  Ready to run! Start the bot by running `rimokon_main.py` from the repo's root directory.

5.  Optionally, add Rimokon to your system's startup.

# Configuration

To run Rimokon, one must create the `Rimokon/config.py` file inside the repo's root directory.
The simplest way to do this is to copy `Rimokon/config.py.example` to `Rimokon/config.py` and then
edit it according to your preferences. This section explains all the config options in detail.

**NOTE**: Rimokon reads config only once - when it starts. If you make changes to your config
while Rimokon is running, you will have to restart it for the changes to take effect.

## `bot_token: str`

The telegram API Token for the bot that this device will be controlled through. Acquired via [@BotFather](https://t.me/BotFather)

## `admins_ids: List[int]`

The list of telegram user ids of users that are allowed to interact with the bot. If other users
attempt to run any action, they receive a corresponding error message
(the only exception is [Emergency Shutdown](#Emergency-Shutdown), see the corresponding section).

## `quick_access_cmds: List[List[str]]`

The list of frequently accessible commands for quick access through the Telegram keyboard (below the
message typing text box). It is refreshed in Rimokon when the config is reread (on every start),
but updated on the client side only when they use the `/start` command.

Each list in `quick_access_cmds` represents a keyboard row, each string in it represents a keyboard
button.

-  If `quick_access_cmds` is an empty list, no keyboard is created;
-  If an element of `quick_access_cmds` is empty (i.e. empty row), that's an error;
-  If an element of an element of `quick_access_cmds` is empty (i.e. empty button), that's an error.

For example, for the following config code produces the following keyboard:

```python
quick_access_cmds = [
        ['key Left', 'key space', 'key Right'],
        ['run light -U 5', 'run light -A 5']
]
```

<img alt="keyboard" src="https://github.com/kolayne/Rimokon/assets/23319866/b2eeff3c-67ab-4572-8efc-bacddfe9a875" width="400px;" />

## `emergency_shutdown_command: str`

The command that will trigger the emergency shutdown. See the
[Emergency Shutdown](#Emergency-Shutdown) section for more information.

**NOTE**: the emergency shutdown command is not an action name, so the general rules do not apply to
it. In particular:

-  Unlike action names, an emergency shutdown command may contain whitespaces;
-  Unlike action names, the leading slashes and the lower/upper case of an emergency shutdown
   command are important: it is only matched if the case and all the special characters match;
-  Like action names, the _leading_ and _trailing_ whitespace in an emergency shutdown command
   are ignored (both in the config variable and in the received message). That is, the command
   _will_ be matched regardless of leading and trailing whitespace.

## `emergency_shutdown_is_public: bool`

Configures whether the [emergency shutdown command](#emergency_shutdown_command-str) can be used by
users that are not admins. The recommended value is `True`. See the
[Emergency Shutdown](#Emergency-Shutdown) section for more information.

## `actions: Dict[str, ActionFunctionType]`

Describes the actions that your Rimokon instance is capable of performing. The keys are action names
and values are action functions, typically imported from a plugin. If you want to run your own
action function, refer to the
[Plugin Development Documentation](../Plugin-Development-Documentation).

For example:
```python
from .plugins.run_rawrun_shell import run, shell

actions = {
    'r4n': run,
    'sh3ll': shell
}
```

The above snippet in the config enables two actions: `r4n` and `sh3ll`. If a message starting with
that action name is received, the corresponding action function is called.

Remember that the leading slashes and the case (lower/upper) is ignored for action names, both in
the config and in the received messages (see the [How to use it?](#How-to-use-it) section above).

## `aliases: Dict[str, Union[str, ActionFunctionType]]`

Complements the set of actions that your Rimokon instance is capable of performing. The keys are
interpreted as action names, the values are either strings (for simple aliases) or action functions
(for callable aliases).

A **simple alias** (aka **string alias**) works much like aliases in your shell: when a received
message starts with an action name of a string alias, it is interpreted as if the corresponding
value was in the beginning of the message instead of that word.

**NOTE**: string alias can only rely on an action defined in `actions`. Alias to an alias is not
supported.

For example:

```python
aliases = {'hello': 'Shell echo Hi,'}
```

The above snippet enables an alias with the action name `hello`: if a message of the form
`hello followed by any text` is received, it is interpreted as if the message was
`Shell echo Hi, followed by any text`

A **complex alias** (aka **callable alias**) behaves exactly as if it was defined as a member of
[`actions`](#actions-Dictstr-ActionFunctionType). The only technical difference is that other
aliases can't rely on a complex alias.

# Emergency Shutdown

TODO: write this section

# Importing a custom plugin

TODO: write this section
