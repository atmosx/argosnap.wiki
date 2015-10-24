# Introduction
Notifications is probably what you need, since running `argosnap` manually every now and then is not optimal. The configuration file is pretty straight forward. You have to enable the notification you're going to use and in the case of `smtp` (email) notification adjust the options.

## Email Notifications Setup

By default `argosnap` will try to use your system's `sendmail`. If you choose to `smtp` as a delivery method, you need to keep in mind that our SSL settings facilitate users who - *like me* - have their own mail server and self-signed SSL certificates. Argosnap has [`ssl: true, openssl_verify_mode: 0`](https://github.com/atmosx/argosnap/blob/master/lib/argosnap/notifications/mailer.rb#L88). 

If you need to verify the SSL certificate of our SMTPd, then you need to edit the code. If that's too much of a problem for you, [open a ticket](https://github.com/atmosx/argosnap/issues).

## Pushover Notifications

[Pushover](https://pushover.net/) notifications are extremely handy for argosnap. First you need to login or register at [pushover.net](https://pushover.net/). Once you enter your account register the application a [new application](https://pushover.net/apps) and get the **API Token/Key**. Now you need to enable pushover and add your *user key* and your *api token/key*:

```
  [...]
  threshold: 10
  [...]
  :notifications_pushover: true
  :pushover:
    :key: <user_key>
    :token: <api_token_key>
```

The `threshold` is the amount below which you need to be notified. In this example, when the picoUSD amount falls bellow 10 you'll be notified.
