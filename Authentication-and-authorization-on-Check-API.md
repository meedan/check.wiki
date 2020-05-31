**Please note that this page is a work in progress, with some content and links missing**

_Before reading this, make sure you are familiar with [[Glossary of Check terms]]_
***

CheckAPI is the API service supporting [Check](https://checkmedia.org/) and the data is available through GraphQL queries.

## Authentication

To communicate with CheckAPI you'll need a token. If you are a workspace owner [send us a message through the help balloon on Check](https://checkmedia.org) to create a Bot and receive an API key token for your workspace.

The authentication token must be sent on header key `X-Check-Token` for all requests to the GraphQL endpoint: `https://check-api.checkmedia.org/api/graphql`.

After receiving your token you can validate the authentication with a simple query that should return the Bot name associated to the token:

```
curl -X POST \
     -H 'X-Check-Token: TOKEN' \
     -H 'Content-Type: application/json' \
     --data '{ "query": "query { me { name } }" }' \
     https://check-api.checkmedia.org/api/graphql
```
Please remember to replace `TOKEN` by the token you received.

## Authorization

The API key token is generated having `editor` permissions, authorizing the requestor to manage almost everything on your workspace scope.

When authenticated, CheckAPI will identify the token and allow the requestor to retrieve and send data to your workspace.

To confirm which workspace your token have access to, you can send this query:

```
curl -X POST \
     -H 'X-Check-Token: TOKEN' \
     -H 'Content-Type: application/json' \
     --data '{ "query": "query { me { teams { edges { node { name } } } } }" }' \
     http://localhost:3000/api/graphql
```
Please remember to replace `TOKEN` by the token you received.

## Additional reading:
* WIP: [[Check Types, Queries and Mutations]]
* WIP: [[Querying the database through Check API]]
* WIP: [[API Reference]]

***
If you have issues or questions about using Check API, create a topic on [Discourse under category "Developer Support"](https://meedan.discourse.group/c/developer-support/5) and use tag `graphql` to get help.
