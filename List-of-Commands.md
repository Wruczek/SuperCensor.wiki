##### List of commands for SuperCensor 3.0
##### Click [here](http://dev.bukkit.org/bukkit-plugins/supercensor/files/35-super-censor-v2-8/#w-commands-and-permissions) for command and permissions for SuperCensor 2.*

This will be kept up-to-date.
<br>

> **TIP:** You can use TAB for tab completion.

![You can use TAB for tab completion](https://i.imgur.com/ivZLS8b.gif)<br><br>
> **Note:**
> * `[]` means that the argument inside is optional.
> * You can click on command to see full description, aliases and example usage.<br><br>

Command | Description
------------ | -------------
/supercensor (or /sc) | Shows help
[/sc clear \<own/all/\<playername\> [-a]](#sc-clear) | Allows to clear your own / other players chat
[/sc mute [-s] [\<reason\>]](#sc-mute) | Enables or disables chat. You can use -s to hide message
[/sc selfmute [\<playername\>]](#sc-selfmute) | Allows to hide other players chat. Useful for Streamers and Youtubers
[/sc ppm \<check/set\> \<player\> [amount]](#sc-ppm-penalitypoints-manager) | PenalityPoints manager
[/sc reload](#sc-reload) | Reloads the plugin
[/sc info](#sc-info) | Shows informations about plugin
[/sc perms](#sc-perms) | Shows list of permissions
[/sc setlang \<language code\>](#sc-setlang) | Allows to change plugin language on the fly
[/screport](#screport) | Makes new paste with latest error for easy error reporting
<br>
> **Note:** `Executor` is the player who runs the command.

### SC CLEAR
**Syntax:** `/sc clear <own/all/<playername> [-a]`<br>
**Command aliases:** `/sc cc`, `/sc clear`, `/sc clearchat`

**Description:** Allows to clear your own / other players chat. You can use -a argument to clear chat anonymously.<br>You can clear console by typing `/sc cc own` in console

**Example usage:**<br>`/sc cc Wruczek -a`<br>Clears chat of player named "Wruczek". Because of `-a` argument, name of Executor is hidden.

**Permissions related to this command:**<br>
* `supercensor.clearchat.clearown` - Access to `/sc clear own` command<br>
* `supercensor.clearchat.clearplayer` - Access to `/sc clear <playername>` command<br>
* `supercensor.clearchat.clearall` - Access to `/sc clear all` command<br>
* `supercensor.clearchat.exempt` - Players with this permission are exempted from `/sc clear <playername>` and `/sc clear all` commands - their chat will not be cleared.<br>
* `supercensor.clearchat.anonymous` - Access to anonymous chat cleaning (`-a` argument)

<br>
<br>
### SC MUTE
**Syntax:** `/sc mute [-s] [<reason>]`<br>
**Command aliases:** `/sc mc`, `/sc mute`, `/sc mutechat`

**Description:** Enables or disables chat. You can use `-s` argument to hide broadcast message.

**Example usage:**<br>`/sc mc -s Chat has been muted because of spam.`<br>Mutes the chat. Because of `-s` argument, message about it is not broadcasted other to players.

**Permissions related to this command:**<br>
* `supercensor.mutechat.toggle` - Access to `/sc mute` command<br>
* `supercensor.mutechat.exempt` - Players with this permissions can write even on disabled chat.

<br>
<br>
### SC SELFMUTE
**Syntax:** `/sc selfmute [<playername>]`<br>
**Command aliases:** `/sc sm`, `/sc selfmute`

**Description:** Allows to hide other players chat. Useful for Streamers and Youtubers. Use `<playername>` parameter to toggle SelfMute on other players

**Example usage:**<br>
`/sc sm`<br>Toggles SelfMute on Executor. Executor will no longer receive chat from other players.

`/sc sm Wruczek`<br>Toggles SelfMute on player named `Wruczek`. `Wruczek` will no longer receive chat from other players.

**Permissions related to this command:**<br>
* `supercensor.selfmute.toggle` - Access to `/sc selfmute` command<br>
* `supercensor.selfmute.toggle.other` - Allows to block other players chat by /sc selfmute.<br>
* `supercensor.selfmute.toggle.other.exempt` - 	Players with this permission cannot be SelfMuted by other administrators.

<br>
<br>
### SC PPM (PenalityPoints Manager)
**Syntax:** `/sc ppm <check/set> <player> [amount]`<br>
**Command aliases:** `/sc pp`, `/sc ppm`, `/sc penalitypoints`, `/sc penalitypointsmanager`

**Description:** Allows to manage and check amount of PenalityPoints. Every player receives appropriate amount of PenalityPoints after committing disallowed action like swearing or spamming. Amount of received PenalityPoints is configurable.

**Example usage:**<br>
`/sc ppm check`<br>Check amount of Executor's PenalityPoints.

`/sc ppm check Wruczek`<br>Check `Wruczek`'s amount of PenalityPoints.

`/sc ppm set Wruczek 10`<br>Sets `Wruczek`'s amount of PenalityPoints to `10`.

**Permissions related to this command:**<br>
* `supercensor.ppm` - Access to `/sc ppm` command<br>

<br>
<br>
### SC RELOAD
**Syntax:** `/sc reload`<br>
**Command aliases:** `/sc rl`, `/sc reload`

**Description:** Reloads the plugin, all configuration and rules files.

**Permissions related to this command:**<br>
* `supercensor.reload` - Access to `/sc reload` command

<br>
<br>
### SC INFO
**Syntax:** `/sc info [-dev]`<br>
**Command aliases:** `/sc info`, `/sc informations`, `/sc about`, `/sc author`, `/sc version`

**Description:** Shows informations about plugin and author. Gives a number of useful links. If AutoUpdater is enabled, this command indicates if current version is up-to-date.

**Permissions related to this command:**<br>
* `supercensor.info` - Access to `/sc info` command

<br>
<br>
### SC PERMS
**Syntax:** `/sc perms`<br>
**Command aliases:** `/sc perms`, `/sc permissions`

**Description:** Shows list of available permissions. You can find this list [here](https://github.com/Wruczek/SuperCensor/wiki/List-of-permissions) as well.

**Permissions related to this command:**<br>
* none.

<br>
<br>
### SC SETLANG
**Syntax:** `/sc setlang <language code>`<br>
**Command aliases:** `/sc setlang`, `/sc sl`

**Description:** Allows to change plugin language on the fly. Useful after installation. Please use language code (EN, DE, PL, RU) instead of the full language name. You can use `/sc setlang` command without argument to see available languages.

**Permissions related to this command:**<br>
* `supercensor.basicadmin` - Access to `/sc setlang` command

<br>
<br>
### SCREPORT
**Syntax:** `/screport`<br>
**Command aliases:** `/screport`

**Description:** Sends last plugin error to [HasteBin](http://hastebin.com/) and returns url to uploaded paste for easy error reporting. After getting link with error report, please [create new ticket](http://dev.bukkit.org/bukkit-plugins/supercensor/tickets/) on DevBukkit page.

**Permissions related to this command:**<br>
* `supercensor.basicadmin` - Access to `/screport` command