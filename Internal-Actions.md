## _Internal Actions_
* mailer.credentials(E,K) - set e-mail credentiais.
* mailer.eMailService([I,p],[O,q]) - set e-mail provider configurations.

Where:
* __p__ is a literal that represents the input protocol (only available option is: ___imaps___).
* __q__ is a literal that represents the output protocol (only available option is: ___smtpOverTLS___).
* __E__ is a string that represents the e-mail account (_e.g., "jomi@example.com"_);
* __I__ is a string that represents the FQDN of input e-mail server (_e.g., "imap.example.com"_);
* __K__ is a string that represents the e-mail password;
* __O__ is a string that represents the FQDN of output e-mail server(_e.g., "smtp.example.com"_);