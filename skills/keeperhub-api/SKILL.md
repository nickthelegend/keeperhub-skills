---
name: keeperhub-api
description: Production-grade v1.0.0 elite guide to API Overview on KeeperHub.
---

# API Overview

## Overview
Documentation for API Overview integration and usage within the KeeperHub ecosystem.

The KeeperHub API allows you to programmatically manage workflows, integrations, and executions.

## Base URL
`https://app.keeperhub.com/api`

`https://app.keeperhub.com/api`

## Authentication
API requests require authentication. Two methods are supported, but their accepted scope differs:
- Session: Browser-based authentication via Better Auth. Accepted on every endpoint.
- API Key (kh_): For programmatic access to organization-scoped endpoints (workflows, integrations, billing, organization management). Not accepted on user-account, wallet write, OAuth-account-bound, or per-user endpoints.

`kh_`

See [Authentication](https://docs.keeperhub.com/api/authentication) for the full scope.

## Response Format
All responses are returned as JSON with the following structure:

### Success Response
`{ "data": { ... } }`

`{ "data": { ... } }`

### Error Response
`{ "error": { "code": "ERROR_CODE", "message": "Human readable message" } }`

`{ "error": { "code": "ERROR_CODE", "message": "Human readable message" } }`

## Rate Limits
API requests are subject to rate limiting. Current limits:
- 100 requests per minute for authenticated users
- 10 requests per minute for unauthenticated requests

## Available Endpoints
[Workflows](https://docs.keeperhub.com/api/workflows)
[Executions](https://docs.keeperhub.com/api/executions)
[Direct Execution](https://docs.keeperhub.com/api/direct-execution)
[Analytics](https://docs.keeperhub.com/api/analytics)
[Integrations](https://docs.keeperhub.com/api/integrations)
[Projects](https://docs.keeperhub.com/api/projects)
[Tags](https://docs.keeperhub.com/api/tags)
[Chains](https://docs.keeperhub.com/api/chains)
[User](https://docs.keeperhub.com/api/user)
[Organizations](https://docs.keeperhub.com/api/organizations)
[API Keys](https://docs.keeperhub.com/api/api-keys)

## Ks
Official SDKs are planned for future release. In the meantime, you can interact with the API directly using any HTTP client or library such as fetch, axios, or requests.

`fetch`

`axios`

`requests`

[Migrate from Gelato Functions](https://docs.keeperhub.com/guides/gelato-migration)
[Authentication](https://docs.keeperhub.com/api/authentication)
