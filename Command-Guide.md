#### This Page Shows Guide for Each Command with Example for Each Command Option

Commands List :
   - AI
   - Web ( Requires [SearXNG](https://github.com/searxng/searxng) )
   - Document 
   - Image ( Requires [Automatic1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) )

<br>

## Ai Command

This Command is used to for Getting AI Response from Ollama

<br>
Syntax :-

`/ai ask: <query> model: <model_name> web: <TRUE|FALSE> ephemeral: <TRUE|FALSE> url: <URL> reset-session: <TRUE|FALSE>`

<br>

Command Options :-
   - Model
   - Web ( Requires [SearXNG](https://github.com/searxng/searxng) )
   - Ephemeral
   - URL
   - Reset-Session

<br>

### Model Option :-
Used for Asking to a different model on fly without restarting the bot

<br>

> **Note** : this option does not change the default model, and if this option is not defined then the query will be asked to default model mentioned in config

<br>

Syntax :
`/ai ask: <query> model:<model_name>`

Example :
`/ai ask:why is the sky blue model:gemma:2b`

<br>

### Web Option :-
Use the Web to get updated information

<br>

> **Note** : this option Requires you to have [SearXNG](https://github.com/searxng/searxng) Running with JSON Format Enabled
<br>

Syntax :
`/ai ask: <query> web:<TRUE|FALSE>`

Example :
`/ai ask:why is the sky blue web:TRUE`

<br>

### Ephemeral Option :-
Allows you to get ephemeral or user only visible message

<br>

> **Note** : For User Install App Discord has forced enabled ephemeral messages for servers with more then 25 members
<br>

Syntax :
`/ai ask: <query> web:<TRUE|FALSE>`

Example :
`/ai ask:why is the sky blue web:TRUE`

<br>

### URL Option :-
Allows you use URL as RAG, where the provided URL if valid, will use the contents of the Website as Context

<br>

> **Note** : For User Install App Discord has forced enabled ephemeral messages for servers with more then 25 members
<br>

Syntax :
`/ai ask: <query> url:<URL>`

Example :
`/ai ask:what is this website about url:https://example.com`

<br>

### Reset Session Option :-
If you are using chat memory, this option can be used to reset the memory

<br>

> **Note** : By Default the Memory of the AI is 1 message
<br>

Syntax :
`/ai ask: <query> reset-session:<TRUE|FALSE>`

Example :
`/ai ask:what is my name reset-session:TRUE`

<br>