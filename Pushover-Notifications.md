[Pushover](https://pushover.net/) notifications are extremely handy because they land directly to your mobile phone. For mission critical things like back-up, IMHO is the preferred notification method.

First you need to register or login at [pushover.net](https://pushover.net/). Once you enter your account register a [new application](https://pushover.net/apps) and get the **API Token/Key**. Enable pushover and add your *user key* and your *api token/key* to the `config.yml`:

```
  [...]
  threshold: 10
  [...]
  :notifications_pushover: true
  :pushover:
    :key: <user_key>
    :token: <api_token_key>
```

The `threshold` is the amount below which you need to be notified.