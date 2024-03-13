In this page is shown an example of communication agent-agent over an Email Server 
To run this test, you need an email account for __each agent__.

## Creating the Agents' E-mails Accounts
You can use ___any___ email provider, since the provider uses ___imaps___ and ___smtpOverTLS___ protocols (other cases, consult [\[1\]](https://github.com/chon-group/Mailer/wiki/Advanced-Internal-Actions)). Below there are some instructions to use public email providers, like GMX, GMAIL, Yahoo, or FastMail:

+ __GMX__, to use the GMX Email Service, you only need to create the accounts in https://www.gmx.com/mail/. 
+ __GMAIL__, to use the Google Email Service, follow the steps below:
    <details><summary> Instructions to use the GMail </summary>

    To integrate your Mailer Agent with GMail, you need an _app password_, a 16-digit passcode. More information at https://support.google.com/accounts/answer/185833.
    + First, you need to create the accounts in https://support.google.com/mail/answer/56256;
    + After, you need to create an APP Password in https://myaccount.google.com/apppasswords;
    + Finally, you need to enable IMAP connection https://mail.google.com/mail/u/0/#settings/fwdandpop.
    </details>
+ __Yahoo__, to use the Yahoo Mail, follow the steps below:
    <details>
    <summary> Instructions to integrate with Yahoo </summary>

    To integrate the Mailer Agent with Yahoo, you need an _app password_, a long, randomly generated code. More information at https://help.yahoo.com/kb/SLN15241.html

    + First, you need to create the accounts in https://mail.yahoo.com
    + After, you need to create an APP PASSWORD in https://login.yahoo.com/myaccount/security/app-password/
    </details>
+ __FastMail__, to use the FastMail service, follow the steps below:
    <details>
    <summary> Instructions integrate with FastMail </summary>

    To integrate the Mailer Agent with FastMail, you need an _app password_, more information at https://www.fastmail.com/blog/whats-up-with-app-passwords/
    +  To use FastMail service, you need to configure the APP PASSWORD. 
    See more in https://app.fastmail.com/settings/security/integrations
    </details>

## Testing the Comunication over an Email Server
We are considering that you are using the Jason-CLI, to run this test. [How to install the Jason-CLI ?](https://jason-lang.github.io/jason/jason-cli/readme.html)

1) Download the project. In a terminal, execute the commands below: 

```
wget https://github.com/chon-group/Mailer/wiki/.files/testMailMiddleware.tar.gz
tar -zxvf testMailMiddleware.tar.gz 
cd testMailMiddleware/
```
2) Edit the .ASL alice file and change the beliefs ___aliceEmailAndPass___ and ___bobEmailAndPass___, including the e-mail credentials, like the figure below.

+ aliceEmailAndPass("___PUT-HERE-THE-ALICE-MAIL___","___PUT-HERE-THE-ALICE-PASS___").
+ bobEmailAndPass("___PUT-HERE-THE-BOB-MAIL___","___PUT-HERE-THE-BOB-PASS___").

![](.imgs/testMailMiddleware_01.png)

3) Execute the MultiAgent System, with the command below.
```
jason testMailMiddleware.mas2j 
```

4) If all is correct, the expected output is the follow.

![](.imgs/testMailMiddleware_02.png)
