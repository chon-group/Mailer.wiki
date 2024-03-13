* .mailer.credentials(E,K) - set e-mail credentials.
* .mailer.eMailService([I,p],[O,q]) - set e-mail provider configurations.

Where:
* __p__ is a literal that represents the input protocol (only available option is: ___imaps___).
* __q__ is a literal that represents the output protocol (only available option is: ___smtpOverTLS___).
* __E__ is a string that represents the e-mail account (_e.g., "jomi@example.com"_);
* __I__ is a string that represents the FQDN of the input e-mail server (_e.g., "imap.example.com"_);
* __K__ is a string that represents the e-mail password;
* __O__ is a string that represents the FQDN of the output e-mail server(_e.g., "smtp.example.com"_);

## How to use?
### 1. An example in AgentSpeak(L), using Jason-CLI. 

[How to install the Jason-CLI ?](https://jason-lang.github.io/jason/jason-cli/readme.html)

#### i) In a terminal command, create a Multiagent System Project, using the command below:
```
jason app create multiAgentSystem --console
```

#### ii) Create a directory ___lib___ in the project folder and download the MailerAgent library into the library folder, using the command below:
```
wget https://github.com/chon-group/Mailer/releases/latest/download/MailerAgent.jar -P multiAgentSystem/lib/
```
#### iii) Change the file __multiAgentSystem/multiAgentSystem.mas2j__, including the content below: 
```
MAS multiAgentSystem {
    agents: alice agentArchClass jason.Mailer;
    aslSourcePath: "src/agt";
}
```

#### iv) Change the file __multiAgentSystem/src/agt/alice.asl__, including the content below and changing ___.mailer.credentials___ information.

In this example we are using a free [GMX Mail Account](https://www.gmx.com/mail/). To use others Service Email Provider, see [ProvidersExamples](ProvidersExamples)


```
// Agent alice in project multiAgentSystem
/* Initial beliefs and rules */

/* Initial goals */
!confEMail.

/* Plans */
+!confEMail<-
    /* The Account username and password */
    .mailer.credentials("INSERT-HERE-THE-EMAIL","INSERT-HERE-THE-PASS");

    /* The Provider configurations */
    .mailer.eMailService(["imap.gmx.com",imaps],["mail.gmx.com",smtpOverTLS]);                  /* To use GMX       */ 
    //.mailer.eMailService(["imap.gmail.com",imaps],["smtp.gmail.com",smtpOverTLS]);            /* To use GMail     */ 
    //.mailer.eMailService(["imap.mail.yahoo.com",imaps],["smtp.mail.yahoo.com",smtpOverTLS]);  /* To use Yahoo     */ 
    //.mailer.eMailService(["imap.fastmail.com",imaps],["smtp.fastmail.com",smtpOverTLS]);      /* To use FastMail  */ 
.

+greeting[source(Email)] <-
        .print("Hello ", Email," nice to meet you!");
        .mailer.sendEMail(Email,tell,aliceAgent(online));
        .print("Now, try to send me a plan...");
.

```

#### v) Execute the Multiagent System
```
jason multiAgentSystem/multiAgentSystem.mas2j
```
#### vi) If all is correct, the expected output is the follow.

![](.imgs/example_01.png)

### 2. An example of Human-Agent interaction. 
 
#### i) The humans can interact directly with a Jason Agent, over e-mail, since that e-mail be an KQML message.

+ The e-mail subject is interpreted as a KQML Illocutionary force;
+ The content is interpreted as AgentSpeak(L) code.

Below, the human is sending the belief (___greeting___) to the agent.

![](.imgs/example_02.png)

#### ii) The agent can send an e-mail to a human too
As the agent has a belief plan in your [initial code](Internal-Actions#iv-change-the-file-multiagentsystemsrcagtaliceasl-including-the-content-below-and-changing-mailercredentials-information) (___+greeting[source(Email)]...___), it can reply to a human.

![](.imgs/example_03.png)

#### iii) The message for a human is a KQML message
In this example, the agent sends a belief (___aliceAgent(online)___) for the human.

![](.imgs/example_04.png)

### 3. An example where a Human requests the execution of a specific plan for an Agent 
#### i) The human can teach the agent, sending a specific plan. 

![](.imgs/example_05.png)

#### ii) The human can request the execution of a plan for the Agent.

![](.imgs/example_06.png)

Below is shown the execution of the plan (___stopTest___), received from the human.

![](.imgs/example_07.png)