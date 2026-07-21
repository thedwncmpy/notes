[TOC]

---

# getting started

### running codex

```javascript
codex //optional initial prompted can be passed in as a "quote"
```

launches a tui (terminal user interface) in interactive mode can read the repository make edits, continue reading for the rest.



you can send prompts, code snippets, or images—can also run the command with an initial prompt.

### global flags

> [!NOTE]


### slash commands

> [!NOTE]


### basic commands

> slash or / commands are very powerful; unlock certain functionality



*up* and *down arrows* — navigate history 



!*terminal command* — run command outside of codex sandbox



*<ctrl>g* — want to use editor to type prompt



*<ctrl>l* or */copy* — will wipe the terminal and start fresh



*<ctrl>c* or */exit* — exit



*/copy* — copies the latest completed output even if something is current running



*/model* or *codex —model gpt-5.4* — change the current model you are using 



*/status* — gives information about current session



*/theme* — change the tui coloring and syntax highlighting



*/review* — if we want to review the changes in our code.

> [!NOTE]

  - **Review against a base branch** lets you pick a local branch; Codex finds the merge base against its upstream, diffs your work, and highlights the biggest risks before you open a pull request.

  - **Review uncommitted changes** inspects everything that’s staged, not staged, or not tracked so you can address issues before committing.

  - **Review a commit** lists recent commits and has Codex read the exact change set for the SHA you choose.

  - **Custom review instructions** accepts your own wording (for example, “Focus on accessibility regressions”) and runs the same reviewer with that prompt.

### managing sessions

**interactive**

*codex resume* — launches a picker of recent interactive sessions



*codex resume —all* — shows sessions outside of the current scope



*codex resume —last* — skips picker goes to latest session from cod (current working directory)



*codex resume <session_id>* — targets a specific session 



**noninteractive**

*codex exec resume —last “…”* - this will run whatever prompt you give in the the last session for the directory



> override the sessions current working directory with —cd or add extra directories via —add-dir



### remote into a tui session

in the event that you may want to connect from another device, or limit access to the codebase you can create a websocket server that you can connect to. easiest is a local connection, vpn is still quite simple for tailscale just type in the machines magicdns (you just need to bind the server to 0.0.0.0 so that it is reachable).



**creating app server**

local

*codex app-server --listen ws://127.0.0.1:4500*



nonlocal

*codex app-server --listen ws://0.0.0.0:4500*



**connecting to app server**

local

*codex --remote ws://127.0.0.1:4500*



nonlocal

*codex --remote ws://*magicdns or ip*:4500*



**authentication methods**

*capability token*

long, complex password that exist on the same machine that hosts the server (when you deploy the server you will point to a file that holds that password. from the client you need to have that same string stored in an environment variable. when you connect if the strings match you’re in.





*signed bearer token*

both the client and the server have a password. in this authentication method instead of sending the password over the internet (unsafe) we take that password and encrypt it. that encrypted password is then compared to the servers copy (it is also encrypted in the same fashion) if they match we good to go. 



```mermaid
flowchart TD
    %% Node Definitions
    subgraph Host_Machine [Host Machine]
        direction TB
        PW_FILE[("/path/to/password.txt")]
        SERVER[Server Application]
    end

    subgraph Client_Side [Client Side]
        direction TB
        ENV_VAR[[ENV: SERVER_PASSWORD]]
        CLIENT[Client Application]
    end

    %% Flow
    START((START)) --> INIT[1. Generate Password]
    
    INIT -.-> PW_FILE
    INIT -.-> ENV_VAR

    DEPLOY["2. Deploy (Point to File)"] --> SERVER
    SERVER --- PW_FILE

    CONNECT["3. Connect (Use ENV)"] --> CLIENT
    CLIENT -->|"Send String"| SERVER

    CHECK{Match?}
    SERVER --> CHECK

    CHECK -- Yes --> GRANTED
    CHECK -- No --> DENIED

    %% Simplified Styling to prevent Lexical Errors
    classDef secret fill:#2c3e50,stroke:#fff,color:#fff;
    classDef machine fill:#9370db,stroke:#333,color:#fff;
    classDef status fill:#e1f5fe,stroke:#0277bd,color:#000;
    classDef success fill:#c8e6c9,stroke:#2e7d32,color:#000;
    classDef failure fill:#ffcdd2,stroke:#c62828,color:#000;

    class PW_FILE,ENV_VAR secret;
    class Host_Machine,Client_Side machine;
    class INIT,SERVER,CLIENT,DEPLOY,CONNECT,CHECK status;
    class GRANTED success;
    class DENIED failure;

```



> what do i mean by encryption?
>
> we are taking the payload that consist of metadata and encrypting it with a secret key to create a signing key the can only be made with these inputs



```mermaid
flowchart TD
    %% Define Nodes
    KEY[("SHARED SECRET KEY")]
    
    PAYLOAD_C[Client Metadata]
    HMAC_C(1. Sign with Key)
    
    PAYLOAD_S[Received Metadata]
    SIG_S[Received Signature]
    HMAC_S(2. Re-Sign with Key)
    
    %% Connections
    START((Start Auth)) --> PAYLOAD_C
    KEY -.-> HMAC_C
    KEY -.-> HMAC_S
    
    PAYLOAD_C --> HMAC_C
    HMAC_C --> REQUEST["Send Payload + Signature"]
    
    REQUEST --> PAYLOAD_S
    REQUEST --> SIG_S
    
    PAYLOAD_S --> HMAC_S
    HMAC_S --> COMPARE{3. Match?}
    SIG_S -.-> COMPARE
    
    %% Outcomes
    COMPARE -- Yes --> VALID[4. Access GRANTED]
    COMPARE -- No --> INVALID[4. Access DENIED]

    %% Styling
    classDef highlight fill:#2c3e50,stroke:#fff,stroke-width:2px,color:#fff;
    classDef shared fill:#9370db,stroke:#333,color:#fff;
    classDef process fill:#e1f5fe,stroke:#0277bd;

    class KEY shared;
    class PAYLOAD_C,PAYLOAD_S highlight;
    class HMAC_C,HMAC_S process;
    class VALID fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px;
    class INVALID fill:#ffcdd2,stroke:#c62828,stroke-width:2px;

```



### subagents

allows you to configure ai to different specifications so that behave in different manners and scopes. allow work to happen in parallel.



### images

*usage*

codex -i screenshot.png "Explain this error”

codex --image img1.png,img2.jpg "Summarize these diagrams”



### approval modes

the level of permission that the ai has to edit codebase. 

> [!NOTE]

  - **Auto** (default) lets Codex read files, edit, and run commands within the working directory. It still asks before touching anything outside that scope or using the network.

  - **Read-only** keeps Codex in a consultative mode. It can browse files but won’t make changes or run commands until you approve a plan.

  - **Full Access** grants Codex the ability to work across your machine, including network access, without asking. Use it sparingly and only when you trust the repository and task.



### scripting

*codex exec “command”*

we can run codex in a non-interactive mode and the output will be piped to stdout. 



## codex: **Building agents**

section covers useful tips cover useful tips and information from the https://developers.openai.com/tracks/building-agents.

> [!NOTE] What is an agent?

  An AI system that has instructions (what it *should *do), guardrails (what it *should not *do), and access to tools (what it *can *do) to take action on the user’s behalf



### building agents

https://developers.openai.com/api/docs/guides/agents/quickstart

```javascript
import { Agent, run } from "@openai/agents";

const agent = new Agent({
  name: "History tutor",
  instructions:
    "You answer history questions clearly and concisely.",
  model: "gpt-5.5",
});

const result = await run(agent, "When did the Roman Empire fall?");
console.log(result.finalOutput);
```



### models

depending on your task it will dictate the model you need to use. 

**reasoning vs non-reasoning**

> Reasoning models trade latency and cost for reliability and often have adjustable levers (e.g., reasoning effort) that influence how hard the model “thinks.” Use a reasoning model when dealing with complex tasks, like planning, math, code generation, or multi‑tool workflows.
>
> Non‑reasoning models are faster and usually cheaper, which makes them great for chatlike user experiences (with lots of back-and-forth) and simpler tasks where latency matters.

### tools

to give the agents more useful you can augment them with tools, tools describe specific functionality, allow them to interact with external tools, or databases. Tools range from anywhere from granting internet search access, accessing internal data banks, image generation or even in more complex cases allowing a the ai to mimic human behavior (ex. clicking on a webpage and filling out a form).



### orchestration

> **Orchestration** is the concept of handling multiple steps, tool use, handoffs between different agents, guardrails, and context. Put simply, it’s how you manage the conversation flow.




### guardrails and structure

do the the black box nature of LLMs they can at times be inconsistent so there are steps we can take to reduce variability. (1) we want to control the inputs. don’t want to end up in a scenario where the chatbot is used to answer irrelevant questions or question about other topics and you are stuck footing the bill. (2) you can structure the output so that responses are consistent especially if you are using the response programmatically.
