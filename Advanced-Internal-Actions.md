* .mailer.credentials(E,K) - set e-mail credentiais.
* .mailer.receiveEMail - execute the getting email process manually.

_Receiving E-mail_
* .mailer.receivingHost(H,P,_c_) - set provider informations for read e-mail. 
* .mailer.receivingProperties(a,t,s,T,S);

_Sending E-mail_
* .mailer.sendingHost(H,P,_c_) - set provider informations for send e-mail.
* .mailer.sendingProperties(a,t,s,T,S);

Where:
* ___c___ is a number that represents the TCP port provider service;  
* __a__ is a boolean that represents if the provider uses AUTH<sup>[\[1\]](https://datatracker.ietf.org/doc/html/rfc5034#section-4) [\[2\]](https://datatracker.ietf.org/doc/html/rfc1731)</sup> authentication.
* __t__ is a boolean that represents if the provider uses STARTTLS<sup>[\[3\]](https://www.rfc-editor.org/rfc/rfc8314#section-3.2)</sup> command 
* __s__ is a boolean that represents if the provider use SSL to connect and use the SSL port by default<sup>[\[4\]](https://datatracker.ietf.org/doc/html/rfc2595#section-7)</sup>.
* __E__ is a string that represents the e-mail account (_e.g., "jomi@example.com"_);
* __H__ is a string that represents the FQDN provider server; 
* __K__ is a string that represents the e-mail password;
* __P__ is a string that represents the e-mail protocol<sup>[\[5\]](https://www.oracle.com/java/technologies/javamail-readme.html)</sup>;
* __T__ is a string that represents the trusted host. If set to _null_, all hosts are trusted.
* __S__ is a string that represents the SSL protocolm, when T is different of _null_