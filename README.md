# Glean TypeScript API Client

The Glean TypeScript SDK provides convenient access to the Glean REST API in both browser and Node.js environments. It offers full TypeScript types, modern async/await support, and uses the [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) API under the hood.

## Unified SDK Architecture

This SDK combines both the Client and Indexing API namespaces into a single unified package:

- **Client API**: Used for search, retrieval, and end-user interactions with Glean content
- **Indexing API**: Used for indexing content, permissions, and other administrative operations

Each namespace has its own authentication requirements and access patterns. While they serve different purposes, having them in a single SDK provides a consistent developer experience across all Glean API interactions.

```typescript
// Example of accessing Client namespace
const glean = new Glean({
  serverURL: "https://mycompany-be.glean.com",
  apiToken: 'client-token'
});

await glean.client.search.query({ 
  query: 'search term' 
});

// Example of accessing Indexing namespace 
const glean = new Glean({
  serverURL: "https://mycompany-be.glean.com",
  apiToken: 'indexing-token'
});

await glean.indexing.documents.index({ 
  /* document data */ 
});
```

Remember that each namespace requires its own authentication token type as described in the [Authentication Methods](#authentication-methods) section.

<!-- Start Summary [summary] -->
## Summary

Glean API: # Introduction
In addition to the data sources that Glean has built-in support for, Glean also provides a REST API that enables customers to put arbitrary content in the search index. This is useful, for example, for doing permissions-aware search over content in internal tools that reside on-prem as well as for searching over applications that Glean does not currently support first class. In addition these APIs allow the customer to push organization data (people info, organization structure etc) into Glean.

# Usage guidelines
This API is evolving fast. Glean will provide advance notice of any planned backwards incompatible changes along
with a 6-month sunset period for anything that requires developers to adopt the new versions.

# API Clients
Official API clients for the Glean Indexing API are available in multiple languages:

- [Python](https://github.com/gleanwork/api-client-python)
- [TypeScript](https://github.com/gleanwork/api-client-typescript)
- [Go](https://github.com/gleanwork/api-client-go)
- [Java](https://github.com/gleanwork/api-client-java)

These API clients provide type-safe, idiomatic interfaces for working with Glean IndexingAPIs in your language of choice.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [Glean TypeScript API Client](#glean-typescript-api-client)
  * [Unified SDK Architecture](#unified-sdk-architecture)
* [Usage guidelines](#usage-guidelines)
* [API Clients](#api-clients)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [React hooks with TanStack Query](#react-hooks-with-tanstack-query)
  * [Server-sent event streaming](#server-sent-event-streaming)
  * [File uploads](#file-uploads)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
  * [Experimental Features and Deprecation Testing](#experimental-features-and-deprecation-testing)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @gleanwork/api-client
# Install optional peer dependencies if you plan to use React hooks
npm add @tanstack/react-query react react-dom
```

### PNPM

```bash
pnpm add @gleanwork/api-client
# Install optional peer dependencies if you plan to use React hooks
pnpm add @tanstack/react-query react react-dom
```

### Bun

```bash
bun add @gleanwork/api-client
# Install optional peer dependencies if you plan to use React hooks
bun add @tanstack/react-query react react-dom
```

### Yarn

```bash
yarn add @gleanwork/api-client
# Install optional peer dependencies if you plan to use React hooks
yarn add @tanstack/react-query react react-dom
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { Glean } from "@gleanwork/api-client/node";

const sdk = new Glean();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example 1

```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.client.chat.create({
    messages: [
      {
        fragments: [
          {
            text: "What are the company holidays this year?",
          },
        ],
      },
    ],
  });

  console.log(result);
}

run();

```

### Example 2

```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.client.chat.createStream({
    messages: [
      {
        fragments: [
          {
            text: "What are the company holidays this year?",
          },
        ],
      },
    ],
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name       | Type | Scheme      | Environment Variable |
| ---------- | ---- | ----------- | -------------------- |
| `apiToken` | http | HTTP Bearer | `GLEAN_API_TOKEN`    |

To authenticate with the API the `apiToken` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.create({
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

### Authentication Methods

Glean supports different authentication methods depending on which API namespace you're using:

#### Client Namespace

The Client namespace supports two authentication methods:

1. **Manually Provisioned API Tokens**
   - Can be created by an Admin or a user with the API Token Creator role
   - Used for server-to-server integrations

2. **OAuth**
   - Requires OAuth setup to be completed by an Admin
   - Used for user-based authentication flows

#### Indexing Namespace

The Indexing namespace supports only one authentication method:

1. **Manually Provisioned API Tokens**
   - Can be created by an Admin or a user with the API Token Creator role
   - Used for secure document indexing operations

> [!IMPORTANT]
> Client tokens **will not work** for Indexing operations, and Indexing tokens **will not work** for Client operations. You must use the appropriate token type for the namespace you're accessing.

For more information on obtaining the appropriate token type, please contact your Glean administrator.

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Admin.Agents](docs/sdks/adminagents/README.md)

* [list](docs/sdks/adminagents/README.md#list) - List all agents

### [Admin.Idpgroups](docs/sdks/idpgroups/README.md)

* [list](docs/sdks/idpgroups/README.md#list) - List IdP groups
* [get](docs/sdks/idpgroups/README.md#get) - Get an IdP group

### [Admin.Oauth.Clients](docs/sdks/clients/README.md)

* [list](docs/sdks/clients/README.md#list) - List OAuth clients
* [get](docs/sdks/clients/README.md#get) - Get an OAuth client

### [Admin.Usage](docs/sdks/usage/README.md)

* [getPools](docs/sdks/usage/README.md#getpools) - Get pooled budget settings and capacity
* [updatePools](docs/sdks/usage/README.md#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts

### [Agents](docs/sdks/agents/README.md)

* [create](docs/sdks/agents/README.md#create) - Create agent
* [search](docs/sdks/agents/README.md#search) - Search agents
* [get](docs/sdks/agents/README.md#get) - Get agent
* [update](docs/sdks/agents/README.md#update) - Update agent
* [delete](docs/sdks/agents/README.md#delete) - Delete agent
* [getSchemas](docs/sdks/agents/README.md#getschemas) - Get agent schemas
* [listRuns](docs/sdks/agents/README.md#listruns) - List agent runs
* [createRun](docs/sdks/agents/README.md#createrun) - Create agent run
* [getRun](docs/sdks/agents/README.md#getrun) - Get agent run
* [cancelRun](docs/sdks/agents/README.md#cancelrun) - Cancel an agent run
* [respondToRun](docs/sdks/agents/README.md#respondtorun) - Respond to agent run approvals
* [listVersions](docs/sdks/agents/README.md#listversions) - List agent versions
* [createVersion](docs/sdks/agents/README.md#createversion) - Create agent version
* [getVersion](docs/sdks/agents/README.md#getversion) - Get agent version
* [deleteVersion](docs/sdks/agents/README.md#deleteversion) - Delete agent version
* [createRunStream](docs/sdks/agents/README.md#createrunstream) - Create a streaming agent run

### [Anonymousauthtokens](docs/sdks/anonymousauthtokens/README.md)

* [create](docs/sdks/anonymousauthtokens/README.md#create) - Create an anonymous auth token

### [Chat](docs/sdks/chat/README.md)

* [create](docs/sdks/chat/README.md#create) - Create a chat response
* [update](docs/sdks/chat/README.md#update) - Update a chat
* [resume](docs/sdks/chat/README.md#resume) - Resume a chat stream
* [cancel](docs/sdks/chat/README.md#cancel) - Cancel a chat
* [createStream](docs/sdks/chat/README.md#createstream) - Create a streaming chat response

### [Client.Activity](docs/sdks/activity/README.md)

* [report](docs/sdks/activity/README.md#report) - Report document activity
* [feedback](docs/sdks/activity/README.md#feedback) - Report client activity

### [Client.Agents](docs/sdks/clientagents/README.md)

* [create](docs/sdks/clientagents/README.md#create) - Create an agent
* [~~retrieve~~](docs/sdks/clientagents/README.md#retrieve) - Retrieve an agent :warning: **Deprecated**
* [update](docs/sdks/clientagents/README.md#update) - Edit an agent
* [~~retrieveSchemas~~](docs/sdks/clientagents/README.md#retrieveschemas) - List an agent's schemas :warning: **Deprecated**
* [import](docs/sdks/clientagents/README.md#import) - Import an agent
* [~~list~~](docs/sdks/clientagents/README.md#list) - Search agents :warning: **Deprecated**
* [~~runStream~~](docs/sdks/clientagents/README.md#runstream) - Create an agent run and stream the response :warning: **Deprecated**
* [~~run~~](docs/sdks/clientagents/README.md#run) - Create an agent run and wait for the response :warning: **Deprecated**

#### [Client.Agents.Guardrails.Violations](docs/sdks/violations/README.md)

* [create](docs/sdks/violations/README.md#create) - Creates guardrails violations export
* [list](docs/sdks/violations/README.md#list) - Lists guardrails violations exports
* [retrieve](docs/sdks/violations/README.md#retrieve) - Gets guardrails violations export
* [download](docs/sdks/violations/README.md#download) - Downloads guardrails violations export

### [Client.Announcements](docs/sdks/announcements/README.md)

* [create](docs/sdks/announcements/README.md#create) - Create Announcement
* [delete](docs/sdks/announcements/README.md#delete) - Delete Announcement
* [update](docs/sdks/announcements/README.md#update) - Update Announcement

### [Client.Answers](docs/sdks/answers/README.md)

* [create](docs/sdks/answers/README.md#create) - Create Answer
* [delete](docs/sdks/answers/README.md#delete) - Delete Answer
* [update](docs/sdks/answers/README.md#update) - Update Answer
* [retrieve](docs/sdks/answers/README.md#retrieve) - Read Answer
* [~~list~~](docs/sdks/answers/README.md#list) - List Answers :warning: **Deprecated**

### [Client.Authentication](docs/sdks/clientauthentication/README.md)

* [checkDatasourceAuth](docs/sdks/clientauthentication/README.md#checkdatasourceauth) - Check datasource authorization
* [createToken](docs/sdks/clientauthentication/README.md#createtoken) - Create authentication token

### [Client.Chat](docs/sdks/clientchat/README.md)

* [create](docs/sdks/clientchat/README.md#create) - Chat
* [deleteAll](docs/sdks/clientchat/README.md#deleteall) - Deletes all saved Chats owned by a user
* [delete](docs/sdks/clientchat/README.md#delete) - Deletes saved Chats
* [retrieve](docs/sdks/clientchat/README.md#retrieve) - Retrieves a Chat
* [list](docs/sdks/clientchat/README.md#list) - Retrieves all saved Chats
* [retrieveApplication](docs/sdks/clientchat/README.md#retrieveapplication) - Gets the metadata for a custom Chat application
* [uploadFiles](docs/sdks/clientchat/README.md#uploadfiles) - Upload files for Chat
* [retrieveFiles](docs/sdks/clientchat/README.md#retrievefiles) - Get files uploaded by a user for Chat
* [deleteFiles](docs/sdks/clientchat/README.md#deletefiles) - Delete files uploaded by a user for chat
* [retrieveFile](docs/sdks/clientchat/README.md#retrievefile) - Download a chat file
* [retrieveImage](docs/sdks/clientchat/README.md#retrieveimage) - Download a document image
* [createStream](docs/sdks/clientchat/README.md#createstream) - Chat

### [Client.Collections](docs/sdks/collections/README.md)

* [addItems](docs/sdks/collections/README.md#additems) - Add Collection item
* [create](docs/sdks/collections/README.md#create) - Create Collection
* [delete](docs/sdks/collections/README.md#delete) - Delete Collection
* [deleteItem](docs/sdks/collections/README.md#deleteitem) - Delete Collection item
* [update](docs/sdks/collections/README.md#update) - Update Collection
* [updateItem](docs/sdks/collections/README.md#updateitem) - Update Collection item
* [retrieve](docs/sdks/collections/README.md#retrieve) - Read Collection
* [list](docs/sdks/collections/README.md#list) - List Collections

### [Client.Datasources](docs/sdks/clientdatasources/README.md)

* [retrieveConfiguration](docs/sdks/clientdatasources/README.md#retrieveconfiguration) - Get datasource instance configuration
* [updateConfiguration](docs/sdks/clientdatasources/README.md#updateconfiguration) - Update datasource instance configuration
* [retrieveCredentialStatus](docs/sdks/clientdatasources/README.md#retrievecredentialstatus) - Get datasource instance credential status
* [rotateCredentials](docs/sdks/clientdatasources/README.md#rotatecredentials) - Rotate datasource instance credentials

### [Client.Documents](docs/sdks/clientdocuments/README.md)

* [retrievePermissions](docs/sdks/clientdocuments/README.md#retrievepermissions) - Read document permissions
* [retrieve](docs/sdks/clientdocuments/README.md#retrieve) - Read documents
* [retrieveByFacets](docs/sdks/clientdocuments/README.md#retrievebyfacets) - Read documents by facets
* [summarize](docs/sdks/clientdocuments/README.md#summarize) - Summarize documents

### [Client.Entities](docs/sdks/entities/README.md)

* [list](docs/sdks/entities/README.md#list) - List entities
* [readPeople](docs/sdks/entities/README.md#readpeople) - Read people
* [retrievePersonPhoto](docs/sdks/entities/README.md#retrievepersonphoto) - Get person photo

### [Client.Governance.Data.Findings](docs/sdks/findings/README.md)

* [create](docs/sdks/findings/README.md#create) - Creates findings export
* [list](docs/sdks/findings/README.md#list) - Lists findings exports
* [download](docs/sdks/findings/README.md#download) - Downloads findings export
* [delete](docs/sdks/findings/README.md#delete) - Deletes findings export

### [Client.Governance.Data.Policies](docs/sdks/policies/README.md)

* [retrieve](docs/sdks/policies/README.md#retrieve) - Gets specified policy
* [update](docs/sdks/policies/README.md#update) - Updates an existing policy
* [list](docs/sdks/policies/README.md#list) - Lists policies
* [create](docs/sdks/policies/README.md#create) - Creates new policy
* [download](docs/sdks/policies/README.md#download) - Downloads violations CSV for policy

### [Client.Governance.Data.Reports](docs/sdks/reports/README.md)

* [create](docs/sdks/reports/README.md#create) - Creates new one-time report
* [download](docs/sdks/reports/README.md#download) - Downloads violations CSV for report
* [status](docs/sdks/reports/README.md#status) - Fetches report run status

### [Client.Governance.Documents.Visibilityoverrides](docs/sdks/visibilityoverrides/README.md)

* [list](docs/sdks/visibilityoverrides/README.md#list) - Fetches documents visibility
* [create](docs/sdks/visibilityoverrides/README.md#create) - Hide or unhide docs

### [Client.Insights](docs/sdks/insights/README.md)

* [retrieve](docs/sdks/insights/README.md#retrieve) - Get insights

### [Client.Messages](docs/sdks/messages/README.md)

* [retrieve](docs/sdks/messages/README.md#retrieve) - Read messages

### [Client.Pins](docs/sdks/pins/README.md)

* [update](docs/sdks/pins/README.md#update) - Update pin
* [retrieve](docs/sdks/pins/README.md#retrieve) - Read pin
* [list](docs/sdks/pins/README.md#list) - List pins
* [create](docs/sdks/pins/README.md#create) - Create pin
* [remove](docs/sdks/pins/README.md#remove) - Delete pin

### [Client.Search](docs/sdks/clientsearch/README.md)

* [queryAsAdmin](docs/sdks/clientsearch/README.md#queryasadmin) - Search the index (admin)
* [autocomplete](docs/sdks/clientsearch/README.md#autocomplete) - Autocomplete
* [retrieveFeed](docs/sdks/clientsearch/README.md#retrievefeed) - Feed of documents and events
* [recommendations](docs/sdks/clientsearch/README.md#recommendations) - Recommend documents
* [query](docs/sdks/clientsearch/README.md#query) - Search

### [Client.Shortcuts](docs/sdks/clientshortcuts/README.md)

* [create](docs/sdks/clientshortcuts/README.md#create) - Create shortcut
* [delete](docs/sdks/clientshortcuts/README.md#delete) - Delete shortcut
* [retrieve](docs/sdks/clientshortcuts/README.md#retrieve) - Read shortcut
* [list](docs/sdks/clientshortcuts/README.md#list) - List shortcuts
* [update](docs/sdks/clientshortcuts/README.md#update) - Update shortcut

### [Client.Tools](docs/sdks/tools/README.md)

* [list](docs/sdks/tools/README.md#list) - List available tools
* [run](docs/sdks/tools/README.md#run) - Execute the specified tool
* [retrieveActionPackAuthStatus](docs/sdks/tools/README.md#retrieveactionpackauthstatus) - Get end-user authentication status for an action pack.
* [authorizeActionPack](docs/sdks/tools/README.md#authorizeactionpack) - Start the OAuth authorization flow for an action pack.
* [retrieveToolServerAuthStatus](docs/sdks/tools/README.md#retrievetoolserverauthstatus) - Get end-user authentication status for a tool server.
* [authorizeToolServer](docs/sdks/tools/README.md#authorizetoolserver) - Start the OAuth authorization flow for a tool server.
* [getToolServerTools](docs/sdks/tools/README.md#gettoolservertools) - Get tool definitions from a tool server.

### [Client.Verification](docs/sdks/verification/README.md)

* [addReminder](docs/sdks/verification/README.md#addreminder) - Create verification
* [list](docs/sdks/verification/README.md#list) - List verifications
* [verify](docs/sdks/verification/README.md#verify) - Update verification

### [Departments](docs/sdks/departments/README.md)

* [list](docs/sdks/departments/README.md#list) - List departments
* [get](docs/sdks/departments/README.md#get) - Get a department

### [Documents](docs/sdks/documents/README.md)

* [getByUrl](docs/sdks/documents/README.md#getbyurl) - Get document by URL
* [getById](docs/sdks/documents/README.md#getbyid) - Get document by ID
* [batch](docs/sdks/documents/README.md#batch) - Batch get documents

### [Indexing.Authentication](docs/sdks/indexingauthentication/README.md)

* [rotateToken](docs/sdks/indexingauthentication/README.md#rotatetoken) - Rotate token

### [Indexing.CustomMetadata](docs/sdks/custommetadata/README.md)

* [upsert](docs/sdks/custommetadata/README.md#upsert) - Add or update custom metadata
* [delete](docs/sdks/custommetadata/README.md#delete) - Remove custom metadata
* [getSchema](docs/sdks/custommetadata/README.md#getschema) - Retrieve metadata schema
* [upsertSchema](docs/sdks/custommetadata/README.md#upsertschema) - Create or update metadata schema
* [deleteSchema](docs/sdks/custommetadata/README.md#deleteschema) - Remove metadata schema

### [Indexing.Datasource](docs/sdks/datasource/README.md)

* [status](docs/sdks/datasource/README.md#status) - Get datasource status


### [Indexing.Datasources](docs/sdks/indexingdatasources/README.md)

* [add](docs/sdks/indexingdatasources/README.md#add) - Add or update datasource
* [retrieveConfig](docs/sdks/indexingdatasources/README.md#retrieveconfig) - Get datasource config
* [submit](docs/sdks/indexingdatasources/README.md#submit) - Submit datasource data

### [Indexing.Documents](docs/sdks/indexingdocuments/README.md)

* [addOrUpdate](docs/sdks/indexingdocuments/README.md#addorupdate) - Index document
* [index](docs/sdks/indexingdocuments/README.md#index) - Index documents
* [bulkIndex](docs/sdks/indexingdocuments/README.md#bulkindex) - Bulk index documents
* [processAll](docs/sdks/indexingdocuments/README.md#processall) - Schedules the processing of uploaded documents
* [delete](docs/sdks/indexingdocuments/README.md#delete) - Delete document
* [debug](docs/sdks/indexingdocuments/README.md#debug) - Get document information

* [debugMany](docs/sdks/indexingdocuments/README.md#debugmany) - Get information of a batch of documents

* [checkAccess](docs/sdks/indexingdocuments/README.md#checkaccess) - Check document access
* [~~status~~](docs/sdks/indexingdocuments/README.md#status) - Get document upload and indexing status :warning: **Deprecated**
* [~~count~~](docs/sdks/indexingdocuments/README.md#count) - Get document count :warning: **Deprecated**
* [debugEvents](docs/sdks/indexingdocuments/README.md#debugevents) - Get document lifecycle events


### [Indexing.People](docs/sdks/people/README.md)

* [debug](docs/sdks/people/README.md#debug) - Get user information

* [~~count~~](docs/sdks/people/README.md#count) - Get user count :warning: **Deprecated**
* [index](docs/sdks/people/README.md#index) - Index employee
* [~~bulkIndex~~](docs/sdks/people/README.md#bulkindex) - Bulk index employees :warning: **Deprecated**
* [processAllEmployeesAndTeams](docs/sdks/people/README.md#processallemployeesandteams) - Schedules the processing of uploaded employees and teams
* [delete](docs/sdks/people/README.md#delete) - Delete employee
* [indexTeam](docs/sdks/people/README.md#indexteam) - Index team
* [deleteTeam](docs/sdks/people/README.md#deleteteam) - Delete team
* [bulkIndexTeams](docs/sdks/people/README.md#bulkindexteams) - Bulk index teams

### [Indexing.Permissions](docs/sdks/permissions/README.md)

* [updatePermissions](docs/sdks/permissions/README.md#updatepermissions) - Update document permissions
* [indexUser](docs/sdks/permissions/README.md#indexuser) - Index user
* [bulkIndexUsers](docs/sdks/permissions/README.md#bulkindexusers) - Bulk index users
* [indexGroup](docs/sdks/permissions/README.md#indexgroup) - Index group
* [bulkIndexGroups](docs/sdks/permissions/README.md#bulkindexgroups) - Bulk index groups
* [indexMembership](docs/sdks/permissions/README.md#indexmembership) - Index membership
* [bulkIndexMemberships](docs/sdks/permissions/README.md#bulkindexmemberships) - Bulk index memberships for a group
* [processMemberships](docs/sdks/permissions/README.md#processmemberships) - Schedules the processing of group memberships
* [deleteUser](docs/sdks/permissions/README.md#deleteuser) - Delete user
* [deleteGroup](docs/sdks/permissions/README.md#deletegroup) - Delete group
* [deleteMembership](docs/sdks/permissions/README.md#deletemembership) - Delete membership
* [authorizeBetaUsers](docs/sdks/permissions/README.md#authorizebetausers) - Beta users

### [Indexing.Shortcuts](docs/sdks/indexingshortcuts/README.md)

* [bulkIndex](docs/sdks/indexingshortcuts/README.md#bulkindex) - Bulk index external shortcuts
* [upload](docs/sdks/indexingshortcuts/README.md#upload) - Upload shortcuts

### [Models](docs/sdks/models/README.md)

* [list](docs/sdks/models/README.md#list) - List models

### [Search](docs/sdks/search/README.md)

* [query](docs/sdks/search/README.md#query) - Search
* [listFilters](docs/sdks/search/README.md#listfilters) - List search filters

### [Skills](docs/sdks/skills/README.md)

* [create](docs/sdks/skills/README.md#create) - Create skill
* [list](docs/sdks/skills/README.md#list) - List skills
* [import](docs/sdks/skills/README.md#import) - Import skills from GitHub
* [validate](docs/sdks/skills/README.md#validate) - Validate skill bundle
* [previewSource](docs/sdks/skills/README.md#previewsource) - Preview a GitHub skill source
* [update](docs/sdks/skills/README.md#update) - Update skill
* [delete](docs/sdks/skills/README.md#delete) - Delete skill
* [retrieve](docs/sdks/skills/README.md#retrieve) - Retrieve skill
* [retrieveContent](docs/sdks/skills/README.md#retrievecontent) - Download skill content
* [sync](docs/sdks/skills/README.md#sync) - Sync a GitHub-imported skill
* [createVersion](docs/sdks/skills/README.md#createversion) - Create skill version
* [listVersions](docs/sdks/skills/README.md#listversions) - List skill versions
* [retrieveVersion](docs/sdks/skills/README.md#retrieveversion) - Retrieve skill version
* [retrieveVersionContent](docs/sdks/skills/README.md#retrieveversioncontent) - Download skill version content
* [previewSourceStream](docs/sdks/skills/README.md#previewsourcestream) - Preview a GitHub skill source as events

### [Triggers](docs/sdks/triggers/README.md)

* [create](docs/sdks/triggers/README.md#create) - Create trigger
* [list](docs/sdks/triggers/README.md#list) - List triggers
* [get](docs/sdks/triggers/README.md#get) - Get trigger
* [update](docs/sdks/triggers/README.md#update) - Update trigger
* [delete](docs/sdks/triggers/README.md#delete) - Delete trigger
* [searchEvents](docs/sdks/triggers/README.md#searchevents) - Search events for a trigger
* [listPresets](docs/sdks/triggers/README.md#listpresets) - List trigger presets
* [getPreset](docs/sdks/triggers/README.md#getpreset) - Get trigger preset
* [listPresetInputValues](docs/sdks/triggers/README.md#listpresetinputvalues) - Search trigger preset input values
* [searchPresetEvents](docs/sdks/triggers/README.md#searchpresetevents) - Search events for a trigger preset

### [Users](docs/sdks/users/README.md)

* [list](docs/sdks/users/README.md#list) - List users
* [get](docs/sdks/users/README.md#get) - Get user

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`adminAgentsList`](docs/sdks/adminagents/README.md#list) - List all agents
- [`adminIdpgroupsGet`](docs/sdks/idpgroups/README.md#get) - Get an IdP group
- [`adminIdpgroupsList`](docs/sdks/idpgroups/README.md#list) - List IdP groups
- [`adminOauthClientsGet`](docs/sdks/clients/README.md#get) - Get an OAuth client
- [`adminOauthClientsList`](docs/sdks/clients/README.md#list) - List OAuth clients
- [`adminUsageGetPools`](docs/sdks/usage/README.md#getpools) - Get pooled budget settings and capacity
- [`adminUsageUpdatePools`](docs/sdks/usage/README.md#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts
- [`agentsCancelRun`](docs/sdks/agents/README.md#cancelrun) - Cancel an agent run
- [`agentsCreate`](docs/sdks/agents/README.md#create) - Create agent
- [`agentsCreateRun`](docs/sdks/agents/README.md#createrun) - Create agent run
- [`agentsCreateRunStream`](docs/sdks/agents/README.md#createrunstream) - Create a streaming agent run
- [`agentsCreateVersion`](docs/sdks/agents/README.md#createversion) - Create agent version
- [`agentsDelete`](docs/sdks/agents/README.md#delete) - Delete agent
- [`agentsDeleteVersion`](docs/sdks/agents/README.md#deleteversion) - Delete agent version
- [`agentsGet`](docs/sdks/agents/README.md#get) - Get agent
- [`agentsGetRun`](docs/sdks/agents/README.md#getrun) - Get agent run
- [`agentsGetSchemas`](docs/sdks/agents/README.md#getschemas) - Get agent schemas
- [`agentsGetVersion`](docs/sdks/agents/README.md#getversion) - Get agent version
- [`agentsListRuns`](docs/sdks/agents/README.md#listruns) - List agent runs
- [`agentsListVersions`](docs/sdks/agents/README.md#listversions) - List agent versions
- [`agentsRespondToRun`](docs/sdks/agents/README.md#respondtorun) - Respond to agent run approvals
- [`agentsSearch`](docs/sdks/agents/README.md#search) - Search agents
- [`agentsUpdate`](docs/sdks/agents/README.md#update) - Update agent
- [`anonymousauthtokensCreate`](docs/sdks/anonymousauthtokens/README.md#create) - Create an anonymous auth token
- [`chatCancel`](docs/sdks/chat/README.md#cancel) - Cancel a chat
- [`chatCreate`](docs/sdks/chat/README.md#create) - Create a chat response
- [`chatCreateStream`](docs/sdks/chat/README.md#createstream) - Create a streaming chat response
- [`chatResume`](docs/sdks/chat/README.md#resume) - Resume a chat stream
- [`chatUpdate`](docs/sdks/chat/README.md#update) - Update a chat
- [`clientActivityFeedback`](docs/sdks/activity/README.md#feedback) - Report client activity
- [`clientActivityReport`](docs/sdks/activity/README.md#report) - Report document activity
- [`clientAgentsCreate`](docs/sdks/clientagents/README.md#create) - Create an agent
- [`clientAgentsGuardrailsViolationsCreate`](docs/sdks/violations/README.md#create) - Creates guardrails violations export
- [`clientAgentsGuardrailsViolationsDownload`](docs/sdks/violations/README.md#download) - Downloads guardrails violations export
- [`clientAgentsGuardrailsViolationsList`](docs/sdks/violations/README.md#list) - Lists guardrails violations exports
- [`clientAgentsGuardrailsViolationsRetrieve`](docs/sdks/violations/README.md#retrieve) - Gets guardrails violations export
- [`clientAgentsImport`](docs/sdks/clientagents/README.md#import) - Import an agent
- [`clientAgentsUpdate`](docs/sdks/clientagents/README.md#update) - Edit an agent
- [`clientAnnouncementsCreate`](docs/sdks/announcements/README.md#create) - Create Announcement
- [`clientAnnouncementsDelete`](docs/sdks/announcements/README.md#delete) - Delete Announcement
- [`clientAnnouncementsUpdate`](docs/sdks/announcements/README.md#update) - Update Announcement
- [`clientAnswersCreate`](docs/sdks/answers/README.md#create) - Create Answer
- [`clientAnswersDelete`](docs/sdks/answers/README.md#delete) - Delete Answer
- [`clientAnswersRetrieve`](docs/sdks/answers/README.md#retrieve) - Read Answer
- [`clientAnswersUpdate`](docs/sdks/answers/README.md#update) - Update Answer
- [`clientAuthenticationCheckDatasourceAuth`](docs/sdks/clientauthentication/README.md#checkdatasourceauth) - Check datasource authorization
- [`clientAuthenticationCreateToken`](docs/sdks/clientauthentication/README.md#createtoken) - Create authentication token
- [`clientChatCreate`](docs/sdks/clientchat/README.md#create) - Chat
- [`clientChatCreateStream`](docs/sdks/clientchat/README.md#createstream) - Chat
- [`clientChatDelete`](docs/sdks/clientchat/README.md#delete) - Deletes saved Chats
- [`clientChatDeleteAll`](docs/sdks/clientchat/README.md#deleteall) - Deletes all saved Chats owned by a user
- [`clientChatDeleteFiles`](docs/sdks/clientchat/README.md#deletefiles) - Delete files uploaded by a user for chat
- [`clientChatList`](docs/sdks/clientchat/README.md#list) - Retrieves all saved Chats
- [`clientChatRetrieve`](docs/sdks/clientchat/README.md#retrieve) - Retrieves a Chat
- [`clientChatRetrieveApplication`](docs/sdks/clientchat/README.md#retrieveapplication) - Gets the metadata for a custom Chat application
- [`clientChatRetrieveFile`](docs/sdks/clientchat/README.md#retrievefile) - Download a chat file
- [`clientChatRetrieveFiles`](docs/sdks/clientchat/README.md#retrievefiles) - Get files uploaded by a user for Chat
- [`clientChatRetrieveImage`](docs/sdks/clientchat/README.md#retrieveimage) - Download a document image
- [`clientChatUploadFiles`](docs/sdks/clientchat/README.md#uploadfiles) - Upload files for Chat
- [`clientCollectionsAddItems`](docs/sdks/collections/README.md#additems) - Add Collection item
- [`clientCollectionsCreate`](docs/sdks/collections/README.md#create) - Create Collection
- [`clientCollectionsDelete`](docs/sdks/collections/README.md#delete) - Delete Collection
- [`clientCollectionsDeleteItem`](docs/sdks/collections/README.md#deleteitem) - Delete Collection item
- [`clientCollectionsList`](docs/sdks/collections/README.md#list) - List Collections
- [`clientCollectionsRetrieve`](docs/sdks/collections/README.md#retrieve) - Read Collection
- [`clientCollectionsUpdate`](docs/sdks/collections/README.md#update) - Update Collection
- [`clientCollectionsUpdateItem`](docs/sdks/collections/README.md#updateitem) - Update Collection item
- [`clientDatasourcesRetrieveConfiguration`](docs/sdks/clientdatasources/README.md#retrieveconfiguration) - Get datasource instance configuration
- [`clientDatasourcesRetrieveCredentialStatus`](docs/sdks/clientdatasources/README.md#retrievecredentialstatus) - Get datasource instance credential status
- [`clientDatasourcesRotateCredentials`](docs/sdks/clientdatasources/README.md#rotatecredentials) - Rotate datasource instance credentials
- [`clientDatasourcesUpdateConfiguration`](docs/sdks/clientdatasources/README.md#updateconfiguration) - Update datasource instance configuration
- [`clientDocumentsRetrieve`](docs/sdks/clientdocuments/README.md#retrieve) - Read documents
- [`clientDocumentsRetrieveByFacets`](docs/sdks/clientdocuments/README.md#retrievebyfacets) - Read documents by facets
- [`clientDocumentsRetrievePermissions`](docs/sdks/clientdocuments/README.md#retrievepermissions) - Read document permissions
- [`clientDocumentsSummarize`](docs/sdks/clientdocuments/README.md#summarize) - Summarize documents
- [`clientEntitiesList`](docs/sdks/entities/README.md#list) - List entities
- [`clientEntitiesReadPeople`](docs/sdks/entities/README.md#readpeople) - Read people
- [`clientEntitiesRetrievePersonPhoto`](docs/sdks/entities/README.md#retrievepersonphoto) - Get person photo
- [`clientGovernanceDataFindingsCreate`](docs/sdks/findings/README.md#create) - Creates findings export
- [`clientGovernanceDataFindingsDelete`](docs/sdks/findings/README.md#delete) - Deletes findings export
- [`clientGovernanceDataFindingsDownload`](docs/sdks/findings/README.md#download) - Downloads findings export
- [`clientGovernanceDataFindingsList`](docs/sdks/findings/README.md#list) - Lists findings exports
- [`clientGovernanceDataPoliciesCreate`](docs/sdks/policies/README.md#create) - Creates new policy
- [`clientGovernanceDataPoliciesDownload`](docs/sdks/policies/README.md#download) - Downloads violations CSV for policy
- [`clientGovernanceDataPoliciesList`](docs/sdks/policies/README.md#list) - Lists policies
- [`clientGovernanceDataPoliciesRetrieve`](docs/sdks/policies/README.md#retrieve) - Gets specified policy
- [`clientGovernanceDataPoliciesUpdate`](docs/sdks/policies/README.md#update) - Updates an existing policy
- [`clientGovernanceDataReportsCreate`](docs/sdks/reports/README.md#create) - Creates new one-time report
- [`clientGovernanceDataReportsDownload`](docs/sdks/reports/README.md#download) - Downloads violations CSV for report
- [`clientGovernanceDataReportsStatus`](docs/sdks/reports/README.md#status) - Fetches report run status
- [`clientGovernanceDocumentsVisibilityoverridesCreate`](docs/sdks/visibilityoverrides/README.md#create) - Hide or unhide docs
- [`clientGovernanceDocumentsVisibilityoverridesList`](docs/sdks/visibilityoverrides/README.md#list) - Fetches documents visibility
- [`clientInsightsRetrieve`](docs/sdks/insights/README.md#retrieve) - Get insights
- [`clientMessagesRetrieve`](docs/sdks/messages/README.md#retrieve) - Read messages
- [`clientPinsCreate`](docs/sdks/pins/README.md#create) - Create pin
- [`clientPinsList`](docs/sdks/pins/README.md#list) - List pins
- [`clientPinsRemove`](docs/sdks/pins/README.md#remove) - Delete pin
- [`clientPinsRetrieve`](docs/sdks/pins/README.md#retrieve) - Read pin
- [`clientPinsUpdate`](docs/sdks/pins/README.md#update) - Update pin
- [`clientSearchAutocomplete`](docs/sdks/clientsearch/README.md#autocomplete) - Autocomplete
- [`clientSearchQuery`](docs/sdks/clientsearch/README.md#query) - Search
- [`clientSearchQueryAsAdmin`](docs/sdks/clientsearch/README.md#queryasadmin) - Search the index (admin)
- [`clientSearchRecommendations`](docs/sdks/clientsearch/README.md#recommendations) - Recommend documents
- [`clientSearchRetrieveFeed`](docs/sdks/clientsearch/README.md#retrievefeed) - Feed of documents and events
- [`clientShortcutsCreate`](docs/sdks/clientshortcuts/README.md#create) - Create shortcut
- [`clientShortcutsDelete`](docs/sdks/clientshortcuts/README.md#delete) - Delete shortcut
- [`clientShortcutsList`](docs/sdks/clientshortcuts/README.md#list) - List shortcuts
- [`clientShortcutsRetrieve`](docs/sdks/clientshortcuts/README.md#retrieve) - Read shortcut
- [`clientShortcutsUpdate`](docs/sdks/clientshortcuts/README.md#update) - Update shortcut
- [`clientToolsAuthorizeActionPack`](docs/sdks/tools/README.md#authorizeactionpack) - Start the OAuth authorization flow for an action pack.
- [`clientToolsAuthorizeToolServer`](docs/sdks/tools/README.md#authorizetoolserver) - Start the OAuth authorization flow for a tool server.
- [`clientToolsGetToolServerTools`](docs/sdks/tools/README.md#gettoolservertools) - Get tool definitions from a tool server.
- [`clientToolsList`](docs/sdks/tools/README.md#list) - List available tools
- [`clientToolsRetrieveActionPackAuthStatus`](docs/sdks/tools/README.md#retrieveactionpackauthstatus) - Get end-user authentication status for an action pack.
- [`clientToolsRetrieveToolServerAuthStatus`](docs/sdks/tools/README.md#retrievetoolserverauthstatus) - Get end-user authentication status for a tool server.
- [`clientToolsRun`](docs/sdks/tools/README.md#run) - Execute the specified tool
- [`clientVerificationAddReminder`](docs/sdks/verification/README.md#addreminder) - Create verification
- [`clientVerificationList`](docs/sdks/verification/README.md#list) - List verifications
- [`clientVerificationVerify`](docs/sdks/verification/README.md#verify) - Update verification
- [`departmentsGet`](docs/sdks/departments/README.md#get) - Get a department
- [`departmentsList`](docs/sdks/departments/README.md#list) - List departments
- [`documentsBatch`](docs/sdks/documents/README.md#batch) - Batch get documents
- [`documentsGetById`](docs/sdks/documents/README.md#getbyid) - Get document by ID
- [`documentsGetByUrl`](docs/sdks/documents/README.md#getbyurl) - Get document by URL
- [`indexingAuthenticationRotateToken`](docs/sdks/indexingauthentication/README.md#rotatetoken) - Rotate token
- [`indexingCustomMetadataDelete`](docs/sdks/custommetadata/README.md#delete) - Remove custom metadata
- [`indexingCustomMetadataDeleteSchema`](docs/sdks/custommetadata/README.md#deleteschema) - Remove metadata schema
- [`indexingCustomMetadataGetSchema`](docs/sdks/custommetadata/README.md#getschema) - Retrieve metadata schema
- [`indexingCustomMetadataUpsert`](docs/sdks/custommetadata/README.md#upsert) - Add or update custom metadata
- [`indexingCustomMetadataUpsertSchema`](docs/sdks/custommetadata/README.md#upsertschema) - Create or update metadata schema
- [`indexingDatasourcesAdd`](docs/sdks/indexingdatasources/README.md#add) - Add or update datasource
- [`indexingDatasourcesRetrieveConfig`](docs/sdks/indexingdatasources/README.md#retrieveconfig) - Get datasource config
- [`indexingDatasourcesSubmit`](docs/sdks/indexingdatasources/README.md#submit) - Submit datasource data
- [`indexingDatasourceStatus`](docs/sdks/datasource/README.md#status) - Get datasource status

- [`indexingDocumentsAddOrUpdate`](docs/sdks/indexingdocuments/README.md#addorupdate) - Index document
- [`indexingDocumentsBulkIndex`](docs/sdks/indexingdocuments/README.md#bulkindex) - Bulk index documents
- [`indexingDocumentsCheckAccess`](docs/sdks/indexingdocuments/README.md#checkaccess) - Check document access
- [`indexingDocumentsDebug`](docs/sdks/indexingdocuments/README.md#debug) - Get document information

- [`indexingDocumentsDebugEvents`](docs/sdks/indexingdocuments/README.md#debugevents) - Get document lifecycle events

- [`indexingDocumentsDebugMany`](docs/sdks/indexingdocuments/README.md#debugmany) - Get information of a batch of documents

- [`indexingDocumentsDelete`](docs/sdks/indexingdocuments/README.md#delete) - Delete document
- [`indexingDocumentsIndex`](docs/sdks/indexingdocuments/README.md#index) - Index documents
- [`indexingDocumentsProcessAll`](docs/sdks/indexingdocuments/README.md#processall) - Schedules the processing of uploaded documents
- [`indexingPeopleBulkIndexTeams`](docs/sdks/people/README.md#bulkindexteams) - Bulk index teams
- [`indexingPeopleDebug`](docs/sdks/people/README.md#debug) - Get user information

- [`indexingPeopleDelete`](docs/sdks/people/README.md#delete) - Delete employee
- [`indexingPeopleDeleteTeam`](docs/sdks/people/README.md#deleteteam) - Delete team
- [`indexingPeopleIndex`](docs/sdks/people/README.md#index) - Index employee
- [`indexingPeopleIndexTeam`](docs/sdks/people/README.md#indexteam) - Index team
- [`indexingPeopleProcessAllEmployeesAndTeams`](docs/sdks/people/README.md#processallemployeesandteams) - Schedules the processing of uploaded employees and teams
- [`indexingPermissionsAuthorizeBetaUsers`](docs/sdks/permissions/README.md#authorizebetausers) - Beta users
- [`indexingPermissionsBulkIndexGroups`](docs/sdks/permissions/README.md#bulkindexgroups) - Bulk index groups
- [`indexingPermissionsBulkIndexMemberships`](docs/sdks/permissions/README.md#bulkindexmemberships) - Bulk index memberships for a group
- [`indexingPermissionsBulkIndexUsers`](docs/sdks/permissions/README.md#bulkindexusers) - Bulk index users
- [`indexingPermissionsDeleteGroup`](docs/sdks/permissions/README.md#deletegroup) - Delete group
- [`indexingPermissionsDeleteMembership`](docs/sdks/permissions/README.md#deletemembership) - Delete membership
- [`indexingPermissionsDeleteUser`](docs/sdks/permissions/README.md#deleteuser) - Delete user
- [`indexingPermissionsIndexGroup`](docs/sdks/permissions/README.md#indexgroup) - Index group
- [`indexingPermissionsIndexMembership`](docs/sdks/permissions/README.md#indexmembership) - Index membership
- [`indexingPermissionsIndexUser`](docs/sdks/permissions/README.md#indexuser) - Index user
- [`indexingPermissionsProcessMemberships`](docs/sdks/permissions/README.md#processmemberships) - Schedules the processing of group memberships
- [`indexingPermissionsUpdatePermissions`](docs/sdks/permissions/README.md#updatepermissions) - Update document permissions
- [`indexingShortcutsBulkIndex`](docs/sdks/indexingshortcuts/README.md#bulkindex) - Bulk index external shortcuts
- [`indexingShortcutsUpload`](docs/sdks/indexingshortcuts/README.md#upload) - Upload shortcuts
- [`modelsList`](docs/sdks/models/README.md#list) - List models
- [`searchListFilters`](docs/sdks/search/README.md#listfilters) - List search filters
- [`searchQuery`](docs/sdks/search/README.md#query) - Search
- [`skillsCreate`](docs/sdks/skills/README.md#create) - Create skill
- [`skillsCreateVersion`](docs/sdks/skills/README.md#createversion) - Create skill version
- [`skillsDelete`](docs/sdks/skills/README.md#delete) - Delete skill
- [`skillsImport`](docs/sdks/skills/README.md#import) - Import skills from GitHub
- [`skillsList`](docs/sdks/skills/README.md#list) - List skills
- [`skillsListVersions`](docs/sdks/skills/README.md#listversions) - List skill versions
- [`skillsPreviewSource`](docs/sdks/skills/README.md#previewsource) - Preview a GitHub skill source
- [`skillsPreviewSourceStream`](docs/sdks/skills/README.md#previewsourcestream) - Preview a GitHub skill source as events
- [`skillsRetrieve`](docs/sdks/skills/README.md#retrieve) - Retrieve skill
- [`skillsRetrieveContent`](docs/sdks/skills/README.md#retrievecontent) - Download skill content
- [`skillsRetrieveVersion`](docs/sdks/skills/README.md#retrieveversion) - Retrieve skill version
- [`skillsRetrieveVersionContent`](docs/sdks/skills/README.md#retrieveversioncontent) - Download skill version content
- [`skillsSync`](docs/sdks/skills/README.md#sync) - Sync a GitHub-imported skill
- [`skillsUpdate`](docs/sdks/skills/README.md#update) - Update skill
- [`skillsValidate`](docs/sdks/skills/README.md#validate) - Validate skill bundle
- [`triggersCreate`](docs/sdks/triggers/README.md#create) - Create trigger
- [`triggersDelete`](docs/sdks/triggers/README.md#delete) - Delete trigger
- [`triggersGet`](docs/sdks/triggers/README.md#get) - Get trigger
- [`triggersGetPreset`](docs/sdks/triggers/README.md#getpreset) - Get trigger preset
- [`triggersList`](docs/sdks/triggers/README.md#list) - List triggers
- [`triggersListPresetInputValues`](docs/sdks/triggers/README.md#listpresetinputvalues) - Search trigger preset input values
- [`triggersListPresets`](docs/sdks/triggers/README.md#listpresets) - List trigger presets
- [`triggersSearchEvents`](docs/sdks/triggers/README.md#searchevents) - Search events for a trigger
- [`triggersSearchPresetEvents`](docs/sdks/triggers/README.md#searchpresetevents) - Search events for a trigger preset
- [`triggersUpdate`](docs/sdks/triggers/README.md#update) - Update trigger
- [`usersGet`](docs/sdks/users/README.md#get) - Get user
- [`usersList`](docs/sdks/users/README.md#list) - List users
- ~~[`clientAgentsList`](docs/sdks/clientagents/README.md#list)~~ - Search agents :warning: **Deprecated**
- ~~[`clientAgentsRetrieve`](docs/sdks/clientagents/README.md#retrieve)~~ - Retrieve an agent :warning: **Deprecated**
- ~~[`clientAgentsRetrieveSchemas`](docs/sdks/clientagents/README.md#retrieveschemas)~~ - List an agent's schemas :warning: **Deprecated**
- ~~[`clientAgentsRun`](docs/sdks/clientagents/README.md#run)~~ - Create an agent run and wait for the response :warning: **Deprecated**
- ~~[`clientAgentsRunStream`](docs/sdks/clientagents/README.md#runstream)~~ - Create an agent run and stream the response :warning: **Deprecated**
- ~~[`clientAnswersList`](docs/sdks/answers/README.md#list)~~ - List Answers :warning: **Deprecated**
- ~~[`indexingDocumentsCount`](docs/sdks/indexingdocuments/README.md#count)~~ - Get document count :warning: **Deprecated**
- ~~[`indexingDocumentsStatus`](docs/sdks/indexingdocuments/README.md#status)~~ - Get document upload and indexing status :warning: **Deprecated**
- ~~[`indexingPeopleBulkIndex`](docs/sdks/people/README.md#bulkindex)~~ - Bulk index employees :warning: **Deprecated**
- ~~[`indexingPeopleCount`](docs/sdks/people/README.md#count)~~ - Get user count :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start React hooks with TanStack Query [react-query] -->
## React hooks with TanStack Query

React hooks built on [TanStack Query][tanstack-query] are included in this SDK.
These hooks and the utility functions provided alongside them can be used to
build rich applications that pull data from the API using one of the most
popular asynchronous state management library.

[tanstack-query]: https://tanstack.com/query/v5/docs/framework/react/overview

To learn about this feature and how to get started, check
[REACT_QUERY.md](./REACT_QUERY.md).

> [!WARNING]
>
> This feature is currently in **preview** and is subject to breaking changes
> within the current major version of the SDK as we gather user feedback on it.

<details>

<summary>Available React hooks</summary>

- [`useAdminAgentsList`](docs/sdks/adminagents/README.md#list) - List all agents
- [`useAdminIdpgroupsGet`](docs/sdks/idpgroups/README.md#get) - Get an IdP group
- [`useAdminIdpgroupsList`](docs/sdks/idpgroups/README.md#list) - List IdP groups
- [`useAdminOauthClientsGet`](docs/sdks/clients/README.md#get) - Get an OAuth client
- [`useAdminOauthClientsList`](docs/sdks/clients/README.md#list) - List OAuth clients
- [`useAdminUsageGetPools`](docs/sdks/usage/README.md#getpools) - Get pooled budget settings and capacity
- [`useAdminUsageUpdatePoolsMutation`](docs/sdks/usage/README.md#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts
- [`useAgentsCancelRunMutation`](docs/sdks/agents/README.md#cancelrun) - Cancel an agent run
- [`useAgentsCreateMutation`](docs/sdks/agents/README.md#create) - Create agent
- [`useAgentsCreateRunMutation`](docs/sdks/agents/README.md#createrun) - Create agent run
- [`useAgentsCreateRunStreamMutation`](docs/sdks/agents/README.md#createrunstream) - Create a streaming agent run
- [`useAgentsCreateVersionMutation`](docs/sdks/agents/README.md#createversion) - Create agent version
- [`useAgentsDeleteMutation`](docs/sdks/agents/README.md#delete) - Delete agent
- [`useAgentsDeleteVersionMutation`](docs/sdks/agents/README.md#deleteversion) - Delete agent version
- [`useAgentsGet`](docs/sdks/agents/README.md#get) - Get agent
- [`useAgentsGetRun`](docs/sdks/agents/README.md#getrun) - Get agent run
- [`useAgentsGetSchemas`](docs/sdks/agents/README.md#getschemas) - Get agent schemas
- [`useAgentsGetVersion`](docs/sdks/agents/README.md#getversion) - Get agent version
- [`useAgentsListRuns`](docs/sdks/agents/README.md#listruns) - List agent runs
- [`useAgentsListVersions`](docs/sdks/agents/README.md#listversions) - List agent versions
- [`useAgentsRespondToRunMutation`](docs/sdks/agents/README.md#respondtorun) - Respond to agent run approvals
- [`useAgentsSearchMutation`](docs/sdks/agents/README.md#search) - Search agents
- [`useAgentsUpdateMutation`](docs/sdks/agents/README.md#update) - Update agent
- [`useAnonymousauthtokensCreateMutation`](docs/sdks/anonymousauthtokens/README.md#create) - Create an anonymous auth token
- [`useChatCancelMutation`](docs/sdks/chat/README.md#cancel) - Cancel a chat
- [`useChatCreateMutation`](docs/sdks/chat/README.md#create) - Create a chat response
- [`useChatCreateStreamMutation`](docs/sdks/chat/README.md#createstream) - Create a streaming chat response
- [`useChatResume`](docs/sdks/chat/README.md#resume) - Resume a chat stream
- [`useChatUpdateMutation`](docs/sdks/chat/README.md#update) - Update a chat
- [`useClientActivityFeedbackMutation`](docs/sdks/activity/README.md#feedback) - Report client activity
- [`useClientActivityReportMutation`](docs/sdks/activity/README.md#report) - Report document activity
- [`useClientAgentsCreateMutation`](docs/sdks/clientagents/README.md#create) - Create an agent
- [`useClientAgentsGuardrailsViolationsCreateMutation`](docs/sdks/violations/README.md#create) - Creates guardrails violations export
- [`useClientAgentsGuardrailsViolationsDownload`](docs/sdks/violations/README.md#download) - Downloads guardrails violations export
- [`useClientAgentsGuardrailsViolationsList`](docs/sdks/violations/README.md#list) - Lists guardrails violations exports
- [`useClientAgentsGuardrailsViolationsRetrieve`](docs/sdks/violations/README.md#retrieve) - Gets guardrails violations export
- [`useClientAgentsImportMutation`](docs/sdks/clientagents/README.md#import) - Import an agent
- [`useClientAgentsUpdateMutation`](docs/sdks/clientagents/README.md#update) - Edit an agent
- [`useClientAnnouncementsCreateMutation`](docs/sdks/announcements/README.md#create) - Create Announcement
- [`useClientAnnouncementsDeleteMutation`](docs/sdks/announcements/README.md#delete) - Delete Announcement
- [`useClientAnnouncementsUpdateMutation`](docs/sdks/announcements/README.md#update) - Update Announcement
- [`useClientAnswersCreateMutation`](docs/sdks/answers/README.md#create) - Create Answer
- [`useClientAnswersDeleteMutation`](docs/sdks/answers/README.md#delete) - Delete Answer
- [`useClientAnswersRetrieveMutation`](docs/sdks/answers/README.md#retrieve) - Read Answer
- [`useClientAnswersUpdateMutation`](docs/sdks/answers/README.md#update) - Update Answer
- [`useClientAuthenticationCheckDatasourceAuthMutation`](docs/sdks/clientauthentication/README.md#checkdatasourceauth) - Check datasource authorization
- [`useClientAuthenticationCreateTokenMutation`](docs/sdks/clientauthentication/README.md#createtoken) - Create authentication token
- [`useClientChatCreateMutation`](docs/sdks/clientchat/README.md#create) - Chat
- [`useClientChatCreateStreamMutation`](docs/sdks/clientchat/README.md#createstream) - Chat
- [`useClientChatDeleteAllMutation`](docs/sdks/clientchat/README.md#deleteall) - Deletes all saved Chats owned by a user
- [`useClientChatDeleteFilesMutation`](docs/sdks/clientchat/README.md#deletefiles) - Delete files uploaded by a user for chat
- [`useClientChatDeleteMutation`](docs/sdks/clientchat/README.md#delete) - Deletes saved Chats
- [`useClientChatListMutation`](docs/sdks/clientchat/README.md#list) - Retrieves all saved Chats
- [`useClientChatRetrieveApplicationMutation`](docs/sdks/clientchat/README.md#retrieveapplication) - Gets the metadata for a custom Chat application
- [`useClientChatRetrieveFile`](docs/sdks/clientchat/README.md#retrievefile) - Download a chat file
- [`useClientChatRetrieveFilesMutation`](docs/sdks/clientchat/README.md#retrievefiles) - Get files uploaded by a user for Chat
- [`useClientChatRetrieveImage`](docs/sdks/clientchat/README.md#retrieveimage) - Download a document image
- [`useClientChatRetrieveMutation`](docs/sdks/clientchat/README.md#retrieve) - Retrieves a Chat
- [`useClientChatUploadFilesMutation`](docs/sdks/clientchat/README.md#uploadfiles) - Upload files for Chat
- [`useClientCollectionsAddItemsMutation`](docs/sdks/collections/README.md#additems) - Add Collection item
- [`useClientCollectionsCreateMutation`](docs/sdks/collections/README.md#create) - Create Collection
- [`useClientCollectionsDeleteItemMutation`](docs/sdks/collections/README.md#deleteitem) - Delete Collection item
- [`useClientCollectionsDeleteMutation`](docs/sdks/collections/README.md#delete) - Delete Collection
- [`useClientCollectionsListMutation`](docs/sdks/collections/README.md#list) - List Collections
- [`useClientCollectionsRetrieveMutation`](docs/sdks/collections/README.md#retrieve) - Read Collection
- [`useClientCollectionsUpdateItemMutation`](docs/sdks/collections/README.md#updateitem) - Update Collection item
- [`useClientCollectionsUpdateMutation`](docs/sdks/collections/README.md#update) - Update Collection
- [`useClientDatasourcesRetrieveConfiguration`](docs/sdks/clientdatasources/README.md#retrieveconfiguration) - Get datasource instance configuration
- [`useClientDatasourcesRetrieveCredentialStatus`](docs/sdks/clientdatasources/README.md#retrievecredentialstatus) - Get datasource instance credential status
- [`useClientDatasourcesRotateCredentialsMutation`](docs/sdks/clientdatasources/README.md#rotatecredentials) - Rotate datasource instance credentials
- [`useClientDatasourcesUpdateConfigurationMutation`](docs/sdks/clientdatasources/README.md#updateconfiguration) - Update datasource instance configuration
- [`useClientDocumentsRetrieveByFacetsMutation`](docs/sdks/clientdocuments/README.md#retrievebyfacets) - Read documents by facets
- [`useClientDocumentsRetrieveMutation`](docs/sdks/clientdocuments/README.md#retrieve) - Read documents
- [`useClientDocumentsRetrievePermissionsMutation`](docs/sdks/clientdocuments/README.md#retrievepermissions) - Read document permissions
- [`useClientDocumentsSummarizeMutation`](docs/sdks/clientdocuments/README.md#summarize) - Summarize documents
- [`useClientEntitiesListMutation`](docs/sdks/entities/README.md#list) - List entities
- [`useClientEntitiesReadPeopleMutation`](docs/sdks/entities/README.md#readpeople) - Read people
- [`useClientEntitiesRetrievePersonPhoto`](docs/sdks/entities/README.md#retrievepersonphoto) - Get person photo
- [`useClientGovernanceDataFindingsCreateMutation`](docs/sdks/findings/README.md#create) - Creates findings export
- [`useClientGovernanceDataFindingsDeleteMutation`](docs/sdks/findings/README.md#delete) - Deletes findings export
- [`useClientGovernanceDataFindingsDownload`](docs/sdks/findings/README.md#download) - Downloads findings export
- [`useClientGovernanceDataFindingsList`](docs/sdks/findings/README.md#list) - Lists findings exports
- [`useClientGovernanceDataPoliciesCreateMutation`](docs/sdks/policies/README.md#create) - Creates new policy
- [`useClientGovernanceDataPoliciesDownload`](docs/sdks/policies/README.md#download) - Downloads violations CSV for policy
- [`useClientGovernanceDataPoliciesList`](docs/sdks/policies/README.md#list) - Lists policies
- [`useClientGovernanceDataPoliciesRetrieve`](docs/sdks/policies/README.md#retrieve) - Gets specified policy
- [`useClientGovernanceDataPoliciesUpdateMutation`](docs/sdks/policies/README.md#update) - Updates an existing policy
- [`useClientGovernanceDataReportsCreateMutation`](docs/sdks/reports/README.md#create) - Creates new one-time report
- [`useClientGovernanceDataReportsDownload`](docs/sdks/reports/README.md#download) - Downloads violations CSV for report
- [`useClientGovernanceDataReportsStatus`](docs/sdks/reports/README.md#status) - Fetches report run status
- [`useClientGovernanceDocumentsVisibilityoverridesCreateMutation`](docs/sdks/visibilityoverrides/README.md#create) - Hide or unhide docs
- [`useClientGovernanceDocumentsVisibilityoverridesList`](docs/sdks/visibilityoverrides/README.md#list) - Fetches documents visibility
- [`useClientInsightsRetrieveMutation`](docs/sdks/insights/README.md#retrieve) - Get insights
- [`useClientMessagesRetrieveMutation`](docs/sdks/messages/README.md#retrieve) - Read messages
- [`useClientPinsCreateMutation`](docs/sdks/pins/README.md#create) - Create pin
- [`useClientPinsListMutation`](docs/sdks/pins/README.md#list) - List pins
- [`useClientPinsRemoveMutation`](docs/sdks/pins/README.md#remove) - Delete pin
- [`useClientPinsRetrieveMutation`](docs/sdks/pins/README.md#retrieve) - Read pin
- [`useClientPinsUpdateMutation`](docs/sdks/pins/README.md#update) - Update pin
- [`useClientSearchAutocompleteMutation`](docs/sdks/clientsearch/README.md#autocomplete) - Autocomplete
- [`useClientSearchQueryAsAdminMutation`](docs/sdks/clientsearch/README.md#queryasadmin) - Search the index (admin)
- [`useClientSearchQueryMutation`](docs/sdks/clientsearch/README.md#query) - Search
- [`useClientSearchRecommendationsMutation`](docs/sdks/clientsearch/README.md#recommendations) - Recommend documents
- [`useClientSearchRetrieveFeedMutation`](docs/sdks/clientsearch/README.md#retrievefeed) - Feed of documents and events
- [`useClientShortcutsCreateMutation`](docs/sdks/clientshortcuts/README.md#create) - Create shortcut
- [`useClientShortcutsDeleteMutation`](docs/sdks/clientshortcuts/README.md#delete) - Delete shortcut
- [`useClientShortcutsListMutation`](docs/sdks/clientshortcuts/README.md#list) - List shortcuts
- [`useClientShortcutsRetrieveMutation`](docs/sdks/clientshortcuts/README.md#retrieve) - Read shortcut
- [`useClientShortcutsUpdateMutation`](docs/sdks/clientshortcuts/README.md#update) - Update shortcut
- [`useClientToolsAuthorizeActionPackMutation`](docs/sdks/tools/README.md#authorizeactionpack) - Start the OAuth authorization flow for an action pack.
- [`useClientToolsAuthorizeToolServerMutation`](docs/sdks/tools/README.md#authorizetoolserver) - Start the OAuth authorization flow for a tool server.
- [`useClientToolsGetToolServerTools`](docs/sdks/tools/README.md#gettoolservertools) - Get tool definitions from a tool server.
- [`useClientToolsList`](docs/sdks/tools/README.md#list) - List available tools
- [`useClientToolsRetrieveActionPackAuthStatus`](docs/sdks/tools/README.md#retrieveactionpackauthstatus) - Get end-user authentication status for an action pack.
- [`useClientToolsRetrieveToolServerAuthStatus`](docs/sdks/tools/README.md#retrievetoolserverauthstatus) - Get end-user authentication status for a tool server.
- [`useClientToolsRunMutation`](docs/sdks/tools/README.md#run) - Execute the specified tool
- [`useClientVerificationAddReminderMutation`](docs/sdks/verification/README.md#addreminder) - Create verification
- [`useClientVerificationListMutation`](docs/sdks/verification/README.md#list) - List verifications
- [`useClientVerificationVerifyMutation`](docs/sdks/verification/README.md#verify) - Update verification
- [`useDepartmentsGet`](docs/sdks/departments/README.md#get) - Get a department
- [`useDepartmentsList`](docs/sdks/departments/README.md#list) - List departments
- [`useDocumentsBatchMutation`](docs/sdks/documents/README.md#batch) - Batch get documents
- [`useDocumentsGetById`](docs/sdks/documents/README.md#getbyid) - Get document by ID
- [`useDocumentsGetByUrl`](docs/sdks/documents/README.md#getbyurl) - Get document by URL
- [`useIndexingAuthenticationRotateTokenMutation`](docs/sdks/indexingauthentication/README.md#rotatetoken) - Rotate token
- [`useIndexingCustomMetadataDeleteMutation`](docs/sdks/custommetadata/README.md#delete) - Remove custom metadata
- [`useIndexingCustomMetadataDeleteSchemaMutation`](docs/sdks/custommetadata/README.md#deleteschema) - Remove metadata schema
- [`useIndexingCustomMetadataGetSchema`](docs/sdks/custommetadata/README.md#getschema) - Retrieve metadata schema
- [`useIndexingCustomMetadataUpsertMutation`](docs/sdks/custommetadata/README.md#upsert) - Add or update custom metadata
- [`useIndexingCustomMetadataUpsertSchemaMutation`](docs/sdks/custommetadata/README.md#upsertschema) - Create or update metadata schema
- [`useIndexingDatasourcesAddMutation`](docs/sdks/indexingdatasources/README.md#add) - Add or update datasource
- [`useIndexingDatasourcesRetrieveConfigMutation`](docs/sdks/indexingdatasources/README.md#retrieveconfig) - Get datasource config
- [`useIndexingDatasourcesSubmitMutation`](docs/sdks/indexingdatasources/README.md#submit) - Submit datasource data
- [`useIndexingDatasourceStatusMutation`](docs/sdks/datasource/README.md#status) - Get datasource status

- [`useIndexingDocumentsAddOrUpdateMutation`](docs/sdks/indexingdocuments/README.md#addorupdate) - Index document
- [`useIndexingDocumentsBulkIndexMutation`](docs/sdks/indexingdocuments/README.md#bulkindex) - Bulk index documents
- [`useIndexingDocumentsCheckAccessMutation`](docs/sdks/indexingdocuments/README.md#checkaccess) - Check document access
- [`useIndexingDocumentsDebugEventsMutation`](docs/sdks/indexingdocuments/README.md#debugevents) - Get document lifecycle events

- [`useIndexingDocumentsDebugManyMutation`](docs/sdks/indexingdocuments/README.md#debugmany) - Get information of a batch of documents

- [`useIndexingDocumentsDebugMutation`](docs/sdks/indexingdocuments/README.md#debug) - Get document information

- [`useIndexingDocumentsDeleteMutation`](docs/sdks/indexingdocuments/README.md#delete) - Delete document
- [`useIndexingDocumentsIndexMutation`](docs/sdks/indexingdocuments/README.md#index) - Index documents
- [`useIndexingDocumentsProcessAllMutation`](docs/sdks/indexingdocuments/README.md#processall) - Schedules the processing of uploaded documents
- [`useIndexingPeopleBulkIndexTeamsMutation`](docs/sdks/people/README.md#bulkindexteams) - Bulk index teams
- [`useIndexingPeopleDebugMutation`](docs/sdks/people/README.md#debug) - Get user information

- [`useIndexingPeopleDeleteMutation`](docs/sdks/people/README.md#delete) - Delete employee
- [`useIndexingPeopleDeleteTeamMutation`](docs/sdks/people/README.md#deleteteam) - Delete team
- [`useIndexingPeopleIndexMutation`](docs/sdks/people/README.md#index) - Index employee
- [`useIndexingPeopleIndexTeamMutation`](docs/sdks/people/README.md#indexteam) - Index team
- [`useIndexingPeopleProcessAllEmployeesAndTeamsMutation`](docs/sdks/people/README.md#processallemployeesandteams) - Schedules the processing of uploaded employees and teams
- [`useIndexingPermissionsAuthorizeBetaUsersMutation`](docs/sdks/permissions/README.md#authorizebetausers) - Beta users
- [`useIndexingPermissionsBulkIndexGroupsMutation`](docs/sdks/permissions/README.md#bulkindexgroups) - Bulk index groups
- [`useIndexingPermissionsBulkIndexMembershipsMutation`](docs/sdks/permissions/README.md#bulkindexmemberships) - Bulk index memberships for a group
- [`useIndexingPermissionsBulkIndexUsersMutation`](docs/sdks/permissions/README.md#bulkindexusers) - Bulk index users
- [`useIndexingPermissionsDeleteGroupMutation`](docs/sdks/permissions/README.md#deletegroup) - Delete group
- [`useIndexingPermissionsDeleteMembershipMutation`](docs/sdks/permissions/README.md#deletemembership) - Delete membership
- [`useIndexingPermissionsDeleteUserMutation`](docs/sdks/permissions/README.md#deleteuser) - Delete user
- [`useIndexingPermissionsIndexGroupMutation`](docs/sdks/permissions/README.md#indexgroup) - Index group
- [`useIndexingPermissionsIndexMembershipMutation`](docs/sdks/permissions/README.md#indexmembership) - Index membership
- [`useIndexingPermissionsIndexUserMutation`](docs/sdks/permissions/README.md#indexuser) - Index user
- [`useIndexingPermissionsProcessMembershipsMutation`](docs/sdks/permissions/README.md#processmemberships) - Schedules the processing of group memberships
- [`useIndexingPermissionsUpdatePermissionsMutation`](docs/sdks/permissions/README.md#updatepermissions) - Update document permissions
- [`useIndexingShortcutsBulkIndexMutation`](docs/sdks/indexingshortcuts/README.md#bulkindex) - Bulk index external shortcuts
- [`useIndexingShortcutsUploadMutation`](docs/sdks/indexingshortcuts/README.md#upload) - Upload shortcuts
- [`useModelsList`](docs/sdks/models/README.md#list) - List models
- [`useSearchListFilters`](docs/sdks/search/README.md#listfilters) - List search filters
- [`useSearchQueryMutation`](docs/sdks/search/README.md#query) - Search
- [`useSkillsCreateMutation`](docs/sdks/skills/README.md#create) - Create skill
- [`useSkillsCreateVersionMutation`](docs/sdks/skills/README.md#createversion) - Create skill version
- [`useSkillsDeleteMutation`](docs/sdks/skills/README.md#delete) - Delete skill
- [`useSkillsImportMutation`](docs/sdks/skills/README.md#import) - Import skills from GitHub
- [`useSkillsList`](docs/sdks/skills/README.md#list) - List skills
- [`useSkillsListVersions`](docs/sdks/skills/README.md#listversions) - List skill versions
- [`useSkillsPreviewSourceMutation`](docs/sdks/skills/README.md#previewsource) - Preview a GitHub skill source
- [`useSkillsPreviewSourceStreamMutation`](docs/sdks/skills/README.md#previewsourcestream) - Preview a GitHub skill source as events
- [`useSkillsRetrieve`](docs/sdks/skills/README.md#retrieve) - Retrieve skill
- [`useSkillsRetrieveContent`](docs/sdks/skills/README.md#retrievecontent) - Download skill content
- [`useSkillsRetrieveVersion`](docs/sdks/skills/README.md#retrieveversion) - Retrieve skill version
- [`useSkillsRetrieveVersionContent`](docs/sdks/skills/README.md#retrieveversioncontent) - Download skill version content
- [`useSkillsSyncMutation`](docs/sdks/skills/README.md#sync) - Sync a GitHub-imported skill
- [`useSkillsUpdateMutation`](docs/sdks/skills/README.md#update) - Update skill
- [`useSkillsValidateMutation`](docs/sdks/skills/README.md#validate) - Validate skill bundle
- [`useTriggersCreateMutation`](docs/sdks/triggers/README.md#create) - Create trigger
- [`useTriggersDeleteMutation`](docs/sdks/triggers/README.md#delete) - Delete trigger
- [`useTriggersGet`](docs/sdks/triggers/README.md#get) - Get trigger
- [`useTriggersGetPreset`](docs/sdks/triggers/README.md#getpreset) - Get trigger preset
- [`useTriggersList`](docs/sdks/triggers/README.md#list) - List triggers
- [`useTriggersListPresetInputValues`](docs/sdks/triggers/README.md#listpresetinputvalues) - Search trigger preset input values
- [`useTriggersListPresets`](docs/sdks/triggers/README.md#listpresets) - List trigger presets
- [`useTriggersSearchEventsMutation`](docs/sdks/triggers/README.md#searchevents) - Search events for a trigger
- [`useTriggersSearchPresetEventsMutation`](docs/sdks/triggers/README.md#searchpresetevents) - Search events for a trigger preset
- [`useTriggersUpdateMutation`](docs/sdks/triggers/README.md#update) - Update trigger
- [`useUsersGet`](docs/sdks/users/README.md#get) - Get user
- [`useUsersList`](docs/sdks/users/README.md#list) - List users
- ~~[`useClientAgentsListMutation`](docs/sdks/clientagents/README.md#list)~~ - Search agents :warning: **Deprecated**
- ~~[`useClientAgentsRetrieve`](docs/sdks/clientagents/README.md#retrieve)~~ - Retrieve an agent :warning: **Deprecated**
- ~~[`useClientAgentsRetrieveSchemas`](docs/sdks/clientagents/README.md#retrieveschemas)~~ - List an agent's schemas :warning: **Deprecated**
- ~~[`useClientAgentsRunMutation`](docs/sdks/clientagents/README.md#run)~~ - Create an agent run and wait for the response :warning: **Deprecated**
- ~~[`useClientAgentsRunStreamMutation`](docs/sdks/clientagents/README.md#runstream)~~ - Create an agent run and stream the response :warning: **Deprecated**
- ~~[`useClientAnswersListMutation`](docs/sdks/answers/README.md#list)~~ - List Answers :warning: **Deprecated**
- ~~[`useIndexingDocumentsCountMutation`](docs/sdks/indexingdocuments/README.md#count)~~ - Get document count :warning: **Deprecated**
- ~~[`useIndexingDocumentsStatusMutation`](docs/sdks/indexingdocuments/README.md#status)~~ - Get document upload and indexing status :warning: **Deprecated**
- ~~[`useIndexingPeopleBulkIndexMutation`](docs/sdks/people/README.md#bulkindex)~~ - Bulk index employees :warning: **Deprecated**
- ~~[`useIndexingPeopleCountMutation`](docs/sdks/people/README.md#count)~~ - Get user count :warning: **Deprecated**

</details>
<!-- End React hooks with TanStack Query [react-query] -->

<!-- Start Server-sent event streaming [eventstream] -->
## Server-sent event streaming

[Server-sent events][mdn-sse] are used to stream content from certain
operations. These operations will expose the stream as an async iterable that
can be consumed using a [`for await...of`][mdn-for-await-of] loop. The loop will
terminate when the server no longer has any events to send and closes the
underlying connection.

```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.createRunStream({
    messages: [
      {
        role: "USER",
        content: [
          {
            text: "What is our parental leave policy?",
            type: "text",
          },
        ],
      },
    ],
  }, "{agent_id}");

  for await (const event of result) {
    console.log(event);
  }
}

run();

```

[mdn-sse]: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
[mdn-for-await-of]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of
<!-- End Server-sent event streaming [eventstream] -->

<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept files as part of a multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> Depending on your JavaScript runtime, there are convenient utilities that return a handle to a file without reading the entire contents into memory:
>
> - **Node.js v20+:** Since v20, Node.js comes with a native `openAsBlob` function in [`node:fs`](https://nodejs.org/docs/latest-v20.x/api/fs.html#fsopenasblobpath-options).
> - **Bun:** The native [`Bun.file`](https://bun.sh/docs/api/file-io#reading-files-bun-file) function produces a file handle that can be used for streaming file uploads.
> - **Browsers:** All supported browsers return an instance to a [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) when reading the value from an `<input type="file">` element.
> - **Node.js v18:** A file stream can be created using the `fileFrom` helper from [`fetch-blob/from.js`](https://www.npmjs.com/package/fetch-blob).

```typescript
import { Glean } from "@gleanwork/api-client";
import { openAsBlob } from "node:fs";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.skills.create({
    file: await openAsBlob("example.file"),
  });

  console.log(result);
}

run();

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.create({
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.create({
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  });

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

## Error Handling

The following errors may be thrown by the SDK:

| Status Code | Description             | Error Type             | Content Type     |
| ----------- | ----------------------- | ---------------------- | ---------------- |
| 400         | Invalid Request         | errors.GleanError      | \*/\*            |
| 401         | Not Authorized          | errors.GleanError      | \*/\*            |
| 403         | Permission Denied       | errors.GleanDataError  | application/json |
| 408         | Request Timeout         | errors.GleanError      | \*/\*            |
| 422         | Invalid Query           | errors.GleanDataError  | application/json |
| 429         | Too Many Requests       | errors.GleanError      | \*/\*            |
| 4XX         | Other Client Errors     | errors.GleanError      | \*/\*            |
| 5XX         | Internal Server Errors  | errors.GleanError      | \*/\*            |

### Example

```typescript
import { Glean } from "@gleanwork/api-client";****
import { GleanDataError, GleanError } from "glean/models/errors";

const glean = new Glean({
  apiToken: process.env["GLEAN_BEARER_AUTH"] ?? "",
});

try {
  const data = await glean.client.search.execute({
    query: "What are the company holidays this year?",
  });
  console.log(data);
} catch (error) {
  if (error instanceof GleanError) {
    console.error(error.message);
    console.error(error.statusCode);
    console.error(error.rawResponse);
    console.error(error.body);
  }

  // If the server returned structured data
  if (error instanceof GleanDataError) {
    console.error(error.errorMessages);
    console.error(error.invalidOperators);
  }

  throw error;
}
```

### Advanced Error Handling

Validation errors can also occur when either method arguments or data returned from the server do not match the expected format. The `SDKValidationError` that is thrown as a result will capture the raw value that failed validation in an attribute called `rawValue`. Additionally, a `pretty()` method is available on this error that can be used to log a nicely formatted multi-line string since validation errors can list many issues and the plain error string may be difficult read when debugging.

In some rare cases, the SDK can fail to get a response from the server or even make the request due to unexpected circumstances such as network conditions. These types of errors are captured in the `models/errors/httpclienterrors.ts` module:

| HTTP Client Error                                    | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- |
| RequestAbortedError                                  | HTTP request was aborted by the client               |
| RequestTimeoutError                                  | HTTP request timed out due to an AbortSignal signal  |
| ConnectionError                                      | HTTP client was unable to make a request to a server |
| InvalidRequestError                                  | Any input used to create a request is invalid        |
| UnexpectedClientError                                | Unrecognised or unexpected error                     |
<!-- No Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Server Variables

The default server `https://{instance}-be.glean.com` contains variables and is set to `https://instance-name-be.glean.com` by default. To override default values, the following parameters are available when initializing the SDK client instance:

| Variable   | Parameter          | Default           | Description                                                                                            |
| ---------- | ------------------ | ----------------- | ------------------------------------------------------------------------------------------------------ |
| `instance` | `instance: string` | `"instance-name"` | The instance name (typically the email domain without the TLD) that determines the deployment backend. |

#### Example

```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  serverIdx: 0,
  instance: "instance-name",
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.create({
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  });

  console.log(result);
}

run();

```

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  serverURL: "https://instance-name-be.glean.com",
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.agents.create({
    name: "HR Policy Agent",
    instructions: "Answer employee questions about HR policies and benefits.",
  });

  console.log(result);
}

run();

```

### Override Server URL Per-Operation

The server URL can also be overridden on a per-operation basis, provided a server list was specified for the operation. For example:
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.indexing.datasources.submit(
    {
      "key": "<value>",
      "key1": "<value>",
      "key2": "<value>",
    },
    "<value>",
    "<value>",
    {
      serverURL: "https://instance-name-be.glean.com",
    },
  );

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { Glean } from "@gleanwork/api-client";
import { ProxyAgent } from "undici";
import { HTTPClient } from "@gleanwork/api-client/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new Glean({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { Glean } from "@gleanwork/api-client";

const sdk = new Glean({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `GLEAN_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

## Experimental Features and Deprecation Testing

The SDK provides options to test upcoming API changes before they become the default behavior. This is useful for:

- **Testing beta features** before they are generally available
- **Preparing for deprecations** by excluding deprecated endpoints ahead of their removal

### Configuration Options

You can configure these options either via environment variables or SDK constructor options:

#### Using Environment Variables

```typescript
// Set environment variables before initializing the SDK
process.env.X_GLEAN_EXCLUDE_DEPRECATED_AFTER = '2026-10-15';
process.env.X_GLEAN_INCLUDE_BETA = 'true';

import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
  serverURL: "https://mycompany-be.glean.com",
});
```

#### Using SDK Constructor Options

```typescript
import { Glean } from "@gleanwork/api-client";
import type { SDKOptions } from "@gleanwork/api-client";
import type { XGleanOptions } from "@gleanwork/api-client/hooks/x-glean-options.js";

const opts = {
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
  serverURL: "https://mycompany-be.glean.com",
  excludeDeprecatedAfter: "2026-10-15",
  includeBeta: true,
} satisfies SDKOptions & XGleanOptions;

const glean = new Glean(opts);
```

### Option Reference

| Option | Environment Variable | Type | Description |
| ------ | -------------------- | ---- | ----------- |
| `excludeDeprecatedAfter` | `X_GLEAN_EXCLUDE_DEPRECATED_AFTER` | `string` (date) | Exclude API endpoints that will be deprecated after this date (format: `YYYY-MM-DD`). Use this to test your integration against upcoming deprecations. |
| `includeBeta` | `X_GLEAN_INCLUDE_BETA` | `boolean` | When `true`, enables beta API features that are not yet generally available. Use this to preview and test new functionality. |
| `includeExperimental` | `X_GLEAN_INCLUDE_EXPERIMENTAL` | `boolean` | Alias of `includeBeta`. Existing code that uses it keeps working. |

> [!NOTE]
> Environment variables take precedence over SDK constructor options when both are set. A boolean environment variable set to `true` (case-insensitive) enables its option, and any other non-empty value disables it.
>
> `includeBeta` and `includeExperimental` are resolved separately, and either one enables beta features. Disabling one does not disable the other. Both send the `X-Glean-Include-Experimental: true` header.

> [!WARNING]
> Beta features may change or be removed without notice. Do not rely on beta features in production environments.

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=glean&utm_campaign=typescript)
