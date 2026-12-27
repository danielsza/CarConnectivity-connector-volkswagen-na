

# CarConnectivity Connector for Volkswagen Config Options
The configuration for CarConnectivity is a .json file.
## Volkswagen Connector Options
These are the valid options for the Volkswagen North America Connector
```json
{
    "carConnectivity": {
        "connectors": [
            {
                "type": "volkswagen_na", // Definition for the Volkswagen Connector
                "config": {
                    "log_level": "error", // set the connectos log level
                    "interval": 300, // Interval in which the server is checked in seconds (default 300, at least 180)
                    "username": "test@test.de", // Username of your Volkswagen Account
                    "password": "testpassword123", // Username of your Volkswagen Account
                    "country": "us", // "us" (default) or "ca"
                    "spin": "1234", //S-Pin used for some special commands like locking/unlocking
                    "set_spin": false, // When VW refuses the S-PIN challenge (404 or 403), try to set the S-PIN given in "spin" on the account (default false)
                    "netrc": "~/.netr", // netrc file if to be used for passwords
                    "api_log_level": "debug", // Show debug information regarding the API
                    "max_age": 300, //Cache requests to the server vor MAX_AGE seconds
                    "hide_vins": ["19XFB2F90CE040211", "1G2ZH35N074252067"], // Don't fetch these vins
                    "token_source": "mqtt", // This fork: take the tokens from the VW Token Relay over MQTT instead of logging in
                    "mqtt_host": "localhost", // Relay mode: MQTT broker (default localhost)
                    "mqtt_port": 1883, // Relay mode: broker port (default 1883)
                    "mqtt_user": "your-mqtt-user", // Relay mode: broker user
                    "mqtt_pass": "your-mqtt-password", // Relay mode: broker password
                    "mqtt_token_topic": "vw/token_relay" // Relay mode: topic the tokens are published on (default vw/token_relay)
                }
            }
        ],
        "plugins": []
    }
}
```

The `token_source` and `mqtt_*` options exist only in this fork; the relay mode is described in the [README](../README.md#mqtt-token-relay-mode-this-fork). `max_age` defaults to `interval` minus one second.
