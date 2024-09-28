# Preface
This is not really an API, but a bunch of endpoints that form what I call the "Francium API"
It's also why this server is called "francium-sigma" since it is a collation of all these APIs

# Getting Started
Unfortunately, these APIs aren't really production ready, and you WILL have to make your own adjustments should you wish to clone this repo.
However, the following is a list of the endpoints that I have currently, and though its not a lot I hope it may help you in some way.

## /francium
```js
// To send a request:
{
  method: "POST",
  body: JSON.stringify({
    message: <string>
  }),
  headers: {
    "Content-Type": "application/json"
  }
}
```
This endpoint will extract the `message` property of the body, and use it as a message to the LLM.

1. Create connections
The router establishes a connection with a locally hosted PostgreSQL database, with a pgvector extension.
A self-hosted Ollama instance is also created using LangChain.

2. RAG
The database is queried for additional information, to help provide some extra context to the prompt.
However, this may change in the future due to a new feature I discovered, called Tools.

3. First invocation
We will invoke the LLM once, to let it decide what tools it wants to use.

4. Check and apply tools
```js
for (const toolCall of result.tool_calls) {
  console.log('Calling tool:\n', toolCall); // verbose to see what the AI is trying to do with the tools
  const selectedTool = toolList[toolCall.name];
  try {
    const toolMessage = await selectedTool.invoke(toolCall);
    messages.push(toolMessage);
  } catch (error) {
    console.log(`Error invoking tool - ${error}`);
  }
}
```
After making its decision, we help process the tools, ensuring that the options the LLM generated are valid.
We use try catch blocks to handle these errors, ignoring the `toolCall` if the `args` are invalid.

5. Second invocation
Finally, we invoke the LLM again, this time with the tools called. (or, if the `args` weren't correct, we skip the invalid calls.)

6. Sending data
We will lastly send the data as a JSON, for the API user to extract the contents of.