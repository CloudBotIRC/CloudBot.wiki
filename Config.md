# Configuration

CloudBot uses a JSON configuration file to hold settings: `config`

On first run this file is created with default settings:

```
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
              "invitejoin": "True",
              "autorejoin": "False",
              "command_prefix": ".",
              "stayalive": "",
              "stayalive_delay": "20"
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
            "mc_user": "INSERT MINECRAFT USERNAME HERE (used to check login servers in mctools.py)",
            "mc_pass": "INSERT MINECRAFT PASSWORD HERE (used to check login servers in mctools.py)"
          },
          "censored_strings":
          [
            "DCC SEND",
            "1nj3ct",
            "thewrestlinggame",
            "startkeylogger",
            "hybux",
            "\\0",
            "\\x01",
            "!coz",
            "!tell /x"
          ],
          "admins": ["myname"]
```

## Options

### Connections

Required:

    * server: The serer to connect to (irc.esper.net)
    * nick: The name of the bot (MyNewCloudBot)
    * channels: A list of channels to join (#cloudbot)
    * command_prefix: The prefix before bot commands (.)

Optional:

    * port: The port to connect to (6667) The port to connect to.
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

h2. Examples

A single skybot instance can have multiple connections and multiple channels:

```xml
{
  "connections":
  {
    "public bot":
    {
      "server": "irc.example.org",
      "nick": "publicbot",
      "channels": ["#main"]
    },
    "private bot":
    {
      "server": "irc.example.org",
      "nick": "privatebot",
      "channels": ["#secret", "#admin"]
    }
  }
}
```

The user and realname can be set.

  * user: defaults to "skybot"
  * realname: defaults to "Skybot - Python bot - http://bitbucket.org/Scaevolus/skybot"

```xml
{
  "connections":
  {
    "poker irc":
    {
      "server": "irc.poker.example.com",
      "nick": "pokerbot",
      "channels": ["#poker"]
      "user": "pokerbot",
      "realname": "Pokerbot - a fork of Skybot",
    }
  }
}
```

Automatic identification is possible.

  * nickserv_password: defaults to "" (no login is performed)
  * nickserv_name: defaults to "nickserv" (standard on most networks)
  * nickserv_command: defaults to "IDENTIFY %s" (interpolated with password)

```xml
{
  "connections":
  {
    "poker irc":
    {
      "server": "irc.poker.example.com",
      "nick": "pokerbot",
      "nickserv_password": "aceofspades",
      "channels": ["#poker"]
    }
  }
}
```
