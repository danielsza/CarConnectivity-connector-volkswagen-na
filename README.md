# CarConnectivity Connector for Volkswagen North American Vehicles

[![GitHub sourcecode](https://img.shields.io/badge/Source-GitHub-green)](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/zackcornelius/CarConnectivity-connector-volkswagen-na)](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/releases/latest)
[![GitHub](https://img.shields.io/github/license/zackcornelius/CarConnectivity-connector-volkswagen-na)](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/blob/master/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/zackcornelius/CarConnectivity-connector-volkswagen-na)](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/issues)
[![PyPI - Downloads](https://img.shields.io/pypi/dm/carconnectivity-connector-volkswagen-na?label=PyPI%20Downloads)](https://pypi.org/project/carconnectivity-connector-volkswagen-na/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/carconnectivity-connector-volkswagen-na)](https://pypi.org/project/carconnectivity-connector-volkswagen-na/)
[![Donate at PayPal](https://img.shields.io/badge/Donate-PayPal-2997d8)](https://www.paypal.com/donate?hosted_button_id=2BVFF5GJ9SXAJ)
[![Sponsor at Github](https://img.shields.io/badge/Sponsor-GitHub-28a745)](https://github.com/sponsors/tillsteinbach)

## CarConnectivity will become the successor of [WeConnect-python](https://github.com/tillsteinbach/WeConnect-python) in 2025 with similar functionality but support for other brands beyond Volkswagen!

[CarConnectivity](https://github.com/tillsteinbach/CarConnectivity) is a python API to connect to various car services. This connector enables the integration of volkswagen vehicles through the WeConnect API. Look at [CarConnectivity](https://github.com/tillsteinbach/CarConnectivity) for other supported brands.

## About this fork

This is [danielsza](https://github.com/danielsza)'s fork of [zackcornelius/CarConnectivity-connector-volkswagen-na](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na). The badges above belong to the upstream project. The fork's `main` branch split off at upstream 0.1.25 and has its own version numbers (1.0.x, see [CHANGELOG.md](CHANGELOG.md)). The [CarConnectivity add-on fork](https://github.com/danielsza/carconnectivity-addon) installs it from this repository at a fixed commit. It runs against the Canadian endpoint with one EV (ID. Buzz) and one ICE car (Atlas).

What this fork adds to upstream 0.1.25:

- **MQTT token relay mode** (`"token_source": "mqtt"`): the connector takes its tokens from the [VW Token Relay](https://github.com/danielsza/ha-vw-token-relay) add-on instead of logging in at VW itself, for accounts where VW's login asks for a Play Integrity attestation that a Python client cannot supply. See [MQTT token relay mode](#mqtt-token-relay-mode-this-fork) below.
- The range of an EV comes from the battery status. VW's general vehicle status carries a range for the ID. Buzz that does not change with the battery. Proposed upstream as [#95](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/pull/95).
- The climate target temperature is read and written in Celsius for Canadian accounts. Proposed upstream as [#96](https://github.com/zackcornelius/CarConnectivity-connector-volkswagen-na/pull/96).
- Commands report VW's HTTP errors instead of failing silently, and the background thread survives authentication and HTTP errors at start.

What upstream has and this fork's `main` does not (as of upstream 0.4.0, November 2026): a relay mode of its own, configured with `"play_integrity_mqtt"` and able to use the CarConnectivity MQTT plugin's broker connection, a `"play_integrity_token"` option, and remote engine start/stop for ICE and hybrid cars. The two relay modes are configured differently; the options described here are this fork's.

## Configuration

In your carconnectivity.json configuration add a section for the volkswagen connector like this:

```json
{
  "carConnectivity": {
    "connectors": [
      {
        "type": "volkswagen_na",
        "config": {
          "username": "test@test.de",
          "password": "testpassword123",
          "country": "us"
        }
      }
    ]
  }
}
```

Country is optional, and defaults to 'us'. Use 'ca' for a Canadian account (endpoint `b-h-s.spr.ca00.p.con-veh.net`); that is what this fork is run with.

### MQTT token relay mode (this fork)

With `"token_source": "mqtt"` the connector does not log in at VW. It subscribes to a topic on your MQTT broker and uses the tokens that the [VW Token Relay](https://github.com/danielsza/ha-vw-token-relay) add-on publishes there, captured from the official app on a phone:

```json
{
  "carConnectivity": {
    "connectors": [
      {
        "type": "volkswagen_na",
        "config": {
          "username": "test@test.de",
          "password": "testpassword123",
          "country": "ca",
          "token_source": "mqtt",
          "mqtt_host": "core-mosquitto",
          "mqtt_port": 1883,
          "mqtt_user": "your-mqtt-user",
          "mqtt_pass": "your-mqtt-password",
          "mqtt_token_topic": "vw/token_relay"
        }
      }
    ]
  }
}
```

| Option | Default | Meaning |
|--------|---------|---------|
| `token_source` | not set | `"mqtt"` switches the relay mode on. Anything else: the connector logs in itself |
| `mqtt_host` | `localhost` | MQTT broker |
| `mqtt_port` | `1883` | Broker port |
| `mqtt_user`, `mqtt_pass` | none | Broker credentials |
| `mqtt_token_topic` | `vw/token_relay` | Topic the relay publishes the tokens on (retained) |

How it behaves:

- At start the connector waits up to 120 seconds for a token on the topic. The relay publishes it retained, so a running relay answers at once.
- Every message with an `access_token` replaces the connector's token (`refresh_token`, `id_token`, `expires_in` and `scope` are taken along).
- When its token has expired, the connector publishes an empty message to `vw/cmd/wake_app`, which makes the relay bring the app to the front, and waits up to 90 seconds for a new token. It never calls VW's token endpoint.
- `username` and `password` (or a netrc entry) still have to be configured, because the connector refuses to start without them. In this mode it does not log in with them.
- The mode needs the `paho-mqtt` package, which is not among the connector's dependencies: `pip install paho-mqtt`. The add-on fork installs it.

In the [CarConnectivity add-on fork](https://github.com/danielsza/carconnectivity-addon) these options are set through the add-on's `token_relay` settings; see its documentation.

### Credentials

If you do not want to provide your username or password inside the configuration you have to create a ".netrc" file at the appropriate location (usually this is your home folder):

```
# For MyVW
machine volkswagen_na
login test@test.de
password testpassword123
```

In this case the configuration needs to look like this:

```json
{
  "carConnectivity": {
    "connectors": [
      {
        "type": "volkswagen_na",
        "config": {}
      }
    ]
  }
}
```

You can also provide the location of the netrc file in the configuration.

```json
{
  "carConnectivity": {
    "connectors": [
      {
        "type": "volkswagen_na",
        "config": {
          "netrc": "/some/path/on/your/filesystem"
        }
      }
    ]
  }
}
```

The optional S-PIN needed for some commands can be provided in the account section of the netrc:

```
# For WeConnect
machine volkswagen_na
login test@test.de
password testpassword123
account 1234
```

### Limitations

The connector is tested for US and CA based vehicles, and has the most support for EVs, but does support most (non-remote start) functionality for ICE vehicles as well.

