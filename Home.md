Welcome to the Makerspace wiki!

# Introduction

Makerspace, formerly known as ConstructControl, is a training and access control system for makerspaces to manage use of equipment via API-connected card reader devices. 

Makerspace was built originally for the RIT SHED. While the language in this wiki will attempt to remain unspecific to the SHED, certain descriptions will be describing the SHED's specific deployment environment.

# Technical Specifications

The Makerspace application contains a _server_ and _client_ subsystem. The server subsystem is a NodeJS express application that contains the SAML authentication control, Equipment API, and web service handled with GraphQL. The client subsystem is a React web application with admin and user views.

## Server

The server is written in TypeScript using NodeJS Express with Apollo server included as a GraphQL query handler. The server uses Knex as a database adapter and SQL queryer. 

### Shibboleth Authentication

### Machine API

### GraphQL Handler

### Web Service

### SQL-to-GraphQL Serving

### Knex Migrations


## Client

### Static Assets

### 

## Database