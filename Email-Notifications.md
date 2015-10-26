## Email Notifications

### Install Gems

To use email notifications install the `mail` gem:
    
    $ gem install mechanize mail argosnap

If you want to receive HTML emails, install `haml` too:

    $ gem install mechanize mail haml argosnap

### Configure
Enable email notifications by changing `notifications_email: false` to `notifications_email: true` in the `config.yml`.

Most `smtp` settings are self explanatory:

    [...]
    smtp: {
      email_delivery_method: 'smtp', 
      smtpd_user: 'username',
      smtpd_password: 'password',
      smtpd_address: "gmail.google.com", 
      smtpd_port: 587, 
      smtpd_from: 'user@host.domain.com', 
      smtpd_to: 'your@email.com', 
      format: 'txt'},
    [...]

There are two `email_delivery_method:` options:

* `sendmail` - Best option if the host has a properly working [MTA](https://en.wikipedia.org/wiki/Message_transfer_agent).
* `smtp`  - requires `smtpd_user`, `smtpd_password`, `smtpd_port`, etc.

By default `argosnap` will try to use the `sendmail` binary. If you choose to `smtp` as a delivery method, you need to keep in mind that our SSL settings facilitate users who have their own mail server and self-signed SSL certificates. Argosnap has [`ssl: true, openssl_verify_mode: 0`](https://github.com/atmosx/argosnap/blob/master/lib/argosnap/notifications/mailer.rb#L88). 

If you need to verify the SSL certificate you must set `openssl_verify_mode: 1`.