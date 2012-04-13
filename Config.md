# Configuration

CloudBot uses a JSON-formatted configuration file to hold settings, named **config**.

## Default Config

On first run this file is created with default settings:

```json
{
          "connections":
          {
            "EsperNet":
            {
              "server": "irc.esper.net",
              "nick": "MyNewCloudBot",
              "user": "cloudbot",
              "realname": "CloudBot - http://git.io/cloudbot",
              "nickserv_password": "",
              "channels": ["#cloudbot"],
              "invitejoin": true,
              "autorejoin": false,
              "command_prefix": ".",
              "stayalive": false,
              "stayalive_delay": 20
            }
          },
          "disabled_plugins": [],
          "disabled_commands": [],
          "acls": {},
          "api_keys":
          {
            "geoip": "INSERT API KEY FROM ipinfodb.com HERE",
            "tvdb": "INSERT API KEY FROM thetvdb.com HERE",
            "bitly_user": "INSERT USERNAME FROM bitly.com HERE",
            "bitly_api": "INSERT API KEY FROM bitly.com HERE",
            "wolframalpha": "INSERT API KEY FROM wolframalpha.com HERE",
            "lastfm": "INSERT API KEY FROM lastfm HERE",
            "mc_user": "INSERT minecraft USERNAME HERE",
            "mc_pass": "INSERT minecraft PASSWORD HERE"
          },
          "plugins":
          {
            "factoids":
            {
              "prefix": false
            },
            "ignore":
            {
              "ignored": []
            }
          },
          "censored_strings":
          [
            "mypass",
            "mysecret"
          ],
          "admins": ["myuser@myhost", "mynick"]
}
```

## Options

### Connections

#### Required:

* server: The server to connect to (irc.esper.net)
* nick: The name of the bot (MyNewCloudBot)
* channels: A list of channels to join (#cloudbot)
* command_prefix: The prefix before bot commands (.)

#### Optional:

* port: The port to connect to (6667)
* user: The bot's username (cloudbot)
* realname: Real name for whois (CloudBot - http://git.io/cloudbot)
* server_password: Server password (None)
* invitejoin: Join channels on invite (True)
* autorejoin: Rejoin channels on kick (False)
* ssl: Enable/disable SSL (False)
* ignore_cert: Verify SSL certificate (True)
* nickserv_name: Name of network NickServ (nickserv)
* nickserv_command: Command used to identify to NickServ (IDENTIFY %S)
* nickserv_password: NickServ password (None)
* stayalive: Ping the server on a timer (False)
* stayalive_delay: Timer delay for stayalive (20)

##### Multiple Connections

You can clone this section, and add a coma to make a second connection.

```json
{
          "connections":
          {
            "Server1":
            {
              ...
              "stayalive": false,
              "stayalive_delay": 20
            },
            "Server2":
            {
              "server": "irc.my.net",
              "nick": "MyNewCloudBot",
              ...
            }
          },
          ...
}
```

### Disabled Plugins

An array of text, containing the names of plugins you do not want to use

### Disabled Commands

An array of text, containing the names of commands you do not want to use

### API Keys

A collection of various API keys to be used with various plugins

### Plugins

A collection of settings to be used with various plugins

#### Factoids

* prefix: Display a prefix ([factoidname]: ) when saying a factoid (False)

#### Ignore

* ignored: A list of ignored channels/nicks/hosts ([])

### Censored Strings

A collection of phrases that will be censored ([censored]) in the output

### Admins

A comma-separated list of bot admins (user@host, nick)

## Getting Help

If you need help with anything on this page, head on over to [#CloudBot](irc://irc.esper.net/cloudbot)!
