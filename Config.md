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

h2. Options

Connections is an associative array of connection_name : connection_settings key/value pairs.

connection_settings:

Required:
      * nick: the name of the bot.
      * server: the hostname of the irc server.
      * channels: channels to join. A list of strings. Can be []

Optional:
      * port: defaults to 6667. The port to connect to.
      * user: defaults to "skybot". (user@netmask)
      * realname: defaults to "Skybot - Python bot - http://bitbucket.org/Scaevolus/skybot" (Shown in whois)
      * server_password: the server password. Omit if not needed.
      * nickserv_password: defaults to "" (no login is performed)
      * nickserv_name: defaults to "nickserv" (standard on most networks)
      * nickserv_command: defaults to "IDENTIFY %s" (interpolated with password)
      * ssl: defaults to false. Set to true to connect to the server using SSL
      * ignore_cert: defaults to true. Set to false to validate the certificate that the remote host uses for the SSL connection.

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
