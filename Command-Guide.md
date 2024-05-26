#### This Page Shows Guide for Each Command with Example for Each Command Option

Commands List :
   - AI
   - Web ( Requires [SearXNG](https://github.com/searxng/searxng) )
   - Document 
   - Image ( Requires [Automatic1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) )

<br>

## Common Command Option :-
This Options are Common between AI, Web, and Document Command

Reset-Session Option, Example [Here](https://github.com/ZeyoYT/AiLama/wiki/Command-Guide/_edit#reset-session-option--)
<br>
Model Option, Example [Here](https://github.com/ZeyoYT/AiLama/wiki/Command-Guide/_edit#model-option--)
<br>
Ephemeral Option, Example [Here](https://github.com/ZeyoYT/AiLama/wiki/Command-Guide/_edit#ephemeral-option--)

<br>

## Ai Command

This Command is used to for Getting AI Response from Ollama

<br>

Syntax :-

`/ai ask: <query> model: <model_name> web: <TRUE|FALSE> ephemeral: <TRUE|FALSE> url: <URL> reset-session: <TRUE|FALSE>`

Simple Example :- 

`/ai ask: write a essay on rain`

<br>

Command Options :-
   - Ask ( Required Option )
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

## Web Command
This command is Used for Searching the Web for updated content

<br>

Syntax :-

`/web search:<query> instructions:<instructions> limit:<limit> ephemeral:<TRUE|FALSE> model:<model_name> reset-session:<TRUE|FALSE>`

Simple Example :-


`/web search: what is the time in india`


<br>

> **Note** : Requires [SearXNG](https://github.com/searxng/searxng) with JSON Format Enabled

<br>

Command Options :-
   - Search ( Required Option )
   - Instructions
   - Limit 
   - For-Image
   - Ephemeral
   - Model
   - Reset-Session

<br>

### Instructions Option :-
Used to provide Additional Instructions to AI for more sophisticated result

<br>

> - Instruction Option will not affect the searching of web, it would affect the content got from searching
> - By Default, if no instruction is provided the Search Query would be the Instruction

<br>

Syntax :
`/web search: <query> instruction: <Instructions>`

Example :
`/web search:what is the time in india instruction:Provide date and time both`

<br>

### For-Image Option :-
Search for Images only

<br>

> - By Default only the first image result is shown, but Limit option can be used to fetch up-to 10 images

<br>

Syntax :
`/web search: <query> for-image: <TRUE|FALSE>`

Example :
`/web search:cat for-image:TRUE`

<br>

### Limit Option :-
Defines the Number of web Results to Scrape

<br>

> - By Default only the first web result is scraped, using this option you can define how many results you want to use for context
> - Max is 10, and Default value is 1

<br>

Syntax :
`/web search: <query> limit: <Number>`

Example :
`/web search:what is the time in india limit:4`

<br>

## Document Command
This command is Used for RAG, basically you can use a document and use it as a context

<br>

Syntax :-

`/document document:<attachment> instructions:<instructions> ephemeral:<TRUE|FALSE> model:<model_name> reset-session:<TRUE|FALSE>`

Simple Example :-


`/document document: Sample.txt`

> Sample.txt : hello my name is AiLama

<br>

> **Note** : Some Documents like video files wont work

<br>

Command Options :-
   - Document ( Required Option )
   - Instructions
   - Ephemeral
   - Model
   - Reset-Session

<br>

### Instructions Option :-
Used to provide Additional Instructions to AI for more sophisticated result

<br>

> **Note** : If No Instruction is Provided, the Default Instruction is `Summarize it and also show the actual content without modification`

<br>

Syntax :
`/document document: <attachment> instruction: <Instructions>`

Example :
`/document document:Sample.txt instruction:what is the name provided in the document`

> Sample.txt Content : Hello my name is AiLama

<br>

## Image Command
This command is Used for generating Image using Automatic1111

<br>

Syntax :-

`/image prompt:<attachment> improve_prompt:<TRUE|FALSE>`

Simple Example :-

`/image prompt: Owl`

<br>

> **Note** : the image is generated in resolution of 512x512

<br>

Command Options :-
   - Prompt ( Required Option )
   - Improve_Prompt
   - Ephemeral

<br>

### Improve Prompt Option :-
This Option will improve the user prompt by using AI

<br>

> **Note** : While using this option, it may slow down the response from the bot

<br>

Syntax :
`/image prompt: <prompt> improve_prompt: <TRUE|FALSE>`

Example :
`/image prompt:owl sitting on a branch of tree improve_prompt: TRUE`

<br>