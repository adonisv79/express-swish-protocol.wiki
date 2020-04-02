# Setup
Before proceeding, you are expected to know how to use ExpressJS and have a basic grasp of how it handles its middlewares. Make sure to create a new expressJS project and start with the following 'index.ts' template

```
import bodyParser = require('body-parser');
import express = require('express');
const port = 3000;
const app = express();
app.use(bodyParser.json());

app.post('/test/success', (req, res) => {
  res.send({ status: 'success' });
});

app.post('/test/err', (req, res) => {
  res.status(403).send({ status: 'error', message: 'THIS IS A TESTERROR' });
});

app.listen(port, () => console.log(`Example app listening on port ${port}!`));
```

install the express-swish-protocol
```
npm i express-swish-protocol --save
```

Nothing special about this yet so lets start adding our middleware. As mentioned, swish allows you to handle your session so we need to tell it what session id is generated when it needs one and what is the session object value when it needs to read/write into it. We can use databases or a memory store like Redis and memcache. but to simplify things, let's use a basic in-memory solution...

Add the following
```
const sess: any = {};

function onSessionCreate(): string {
  const d = new Date();
  const sessionId = d.getTime().toString();
  sess[sessionId] = { sessionId };
  return sess[sessionId];
}

function onSessionRetrieve(sessionId: string): object {
  return sess[sessionId];
}

function onSessionDestroy(sessionId: string): void {
  delete sess[sessionId];
}
```
* The 'sess' object will contain our 'unique' session keys and values
* onSessionCreate represents a function callback that gets triggered whenever the swish middleware received a handshake (new user connection). here we just generate a timestamp as a session id and return it.
* onSessionRetrieve represents a function callback that gets triggered whenever the swish middleware needs to validate and retrieve session data
* onSessionDestroy represents a function callback that gets triggered whenever the swish middleware was given (by the client) a request to destroy the session. This ensures that the KILL request comes from the client and not anyone else.
