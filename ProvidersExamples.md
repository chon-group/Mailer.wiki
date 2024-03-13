To use the GMail service, you you need 2-Step Verification on your Google Account<sup>[\[1\]](https://support.google.com/accounts/answer/185833)</sup>. After that, you need proceed  the two bellow configurations: 
 1) Create a new APP password in your Google Account Panel<sup>[\[2\]](https://myaccount.google.com/apppasswords)</sup>.
 2) Enable IMAP conection<sup>[\[3\]](https://mail.google.com/mail/u/0/#settings/fwdandpop)</sup>.

```
/* Initial goals */
!googleMail.

/* Plans */
+!googleMail <-
    mailer.credentials("YOUR-GMAIL-NAME@gmail.com","THE APP PASSWORD");
    mailer.eMailService(["imap.gmail.com",imaps],["smtp.gmail.com",smtpOverTLS]).

```

## You aren't using IMAPS or SMTPOverTLS?
Case your e-mail provider don't use the protocols IMAPS or SMTPOverTLS, you can try use the advanced options. See more in [Advanced Internal Actions](https://github.com/chon-group/Mailer/wiki/Advanced-Internal-Actions)