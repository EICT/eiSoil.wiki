# Mailer

## Use
The mailer plugin enables simple sending of plain-text emails.
Consider the following example to specify how to connect to a SMTP server:
```python

    MailerClass = pm.getService('mailer')
    # establish a connection to an open relay and specify the default_sender 'root@example.org'
    mailer = MailerClass('root@example.org', 'mail.example.org')
    # establish a TLS connection to a protected server (e.g. gmail)
    mailer = MailerClass('me@gmail.com', 'smtp.gmail.com', 587, True, 'me@gmail.com', 'password')
```

Typically you would create this mailer object once and then re-use it in your plugin.
In order to send mails do the following

```python

    # send a mail with the default sender
    mailer.sendMail("to.someone@example.org", "This is a mail from eiSoil", "Please note this important information.\nThe information even has two lines.\nBest regards\n  Tom")
    # or with a different sender (From: ) field.
    mailer.sendMail("to@example.org", "Some Subject", "Some Body.", "different@example.org")
    # or to multiple receipients (To: )
    mailer.sendMail(["one@example.org", "two@example.org"], "Some Subject", "Some Body.")
```

## Development

If you do not want to send messages during development or you simply do not care if the messages will be delivered, simply specify an invalid SMTP server when instanciating the mailer class (e.g. localhost with port 99999). The `sendMail` call will never raise an exception. It will return `False` if the mail could not be sent, `True` otherwise.

If the mail could not be send, you can see the whole message in the log.

## Considerations

The mailer class does not use the configuration database to automatically retrieve the connection data. This is up to the AM developer.
This way, one eiSoil instance can use multiple (different) SMTP servers.

Each time you call sendMail, the a new connection to the SMTP server will be opened and closed.

When sending many mails, please make sure to not block the RPC request for too long. As a rule of thumb: _If you send more than three mails, do it outside of the RPC call_.
One option to send mails outside of the RPC's scope is to use the [worker module](Worker).
