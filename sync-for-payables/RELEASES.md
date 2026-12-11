

## 2024-09-13 15:28:49
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.396.7 (2.415.6) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v4.0.0] sync-for-payables
### Releases
- [NPM v4.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/4.0.0 - sync-for-payables

## 2024-10-02 13:11:12
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.405.9 (2.429.0) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v5.0.0] sync-for-payables
### Releases
- [NPM v5.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/5.0.0 - sync-for-payables

## 2024-10-29 14:19:16
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.423.1 (2.442.11) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v6.0.0] sync-for-payables
### Releases
- [NPM v6.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/6.0.0 - sync-for-payables

## 2024-10-30 13:38:03
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.423.3 (2.442.11) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v7.0.0] sync-for-payables
### Releases
- [NPM v7.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/7.0.0 - sync-for-payables

## 2024-10-31 13:36:39
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.423.5 (2.445.1) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v8.0.0] sync-for-payables
### Releases
- [NPM v8.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/8.0.0 - sync-for-payables

## 2024-11-26 17:08:17
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.447.0 (2.463.0) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.0.0] sync-for-payables
### Releases
- [NPM v9.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.0.0 - sync-for-payables

## 2024-11-26 18:30:59
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.447.0 (2.463.0) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.0.1] sync-for-payables
### Releases
- [NPM v9.0.1] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.0.1 - sync-for-payables

## 2025-11-24 15:27:11
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.660.0 (2.760.2) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.1.0] sync-for-payables
### Releases
- [NPM v9.1.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.1.0 - sync-for-payables

## 2026-01-09 13:33:12
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.683.1 (2.792.2) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.2.0] sync-for-payables
### Releases
- [NPM v9.2.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.2.0 - sync-for-payables

## 2026-02-09 13:58:05
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.709.1 (2.812.2) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.3.0] sync-for-payables
### Releases
- [NPM v9.3.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.3.0 - sync-for-payables

## 2026-03-23 11:36:03
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.759.1 (2.869.10) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.3.1] sync-for-payables
### Releases
- [NPM v9.3.1] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.3.1 - sync-for-payables

## 2026-04-15 09:48:40
### Changes
Based on:
- OpenAPI Doc  
- Speakeasy CLI 1.761.5 (2.879.13) https://github.com/speakeasy-api/speakeasy
### Generated
- [typescript v9.3.2] sync-for-payables
### Releases
- [NPM v9.3.2] https://www.npmjs.com/package/@codat/sync-for-payables/v/9.3.2 - sync-for-payables

## 2026-08-25
### Changes
Based on:
- OpenAPI Doc 3.0.0 https://raw.githubusercontent.com/codatio/oas/main/yaml/Codat-Sync-Payables.yaml
- Codat SDK Codegen
### Generated
- [typescript v10.0.0] sync-for-payables
### Releases
- [NPM v10.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/10.0.0 - sync-for-payables

### Notes
**Breaking:** only the paths listed in `exports` in `package.json` resolve now. Importing a file by its path inside the package, for example `@codat/sync-for-payables/sdk/models/shared/accountmappingoption.js`, no longer works - import from `@codat/sync-for-payables/sdk/models/shared` or the package root instead.

The zod validation schemas (`*$inboundSchema` / `*$outboundSchema`) are gone and zod is no longer a dependency. Each model now exports `AccountMappingOptionFromJSON`, `AccountMappingOptionToJSON` and `instanceOfAccountMappingOption`.

`SDKError.message` now holds the message on its own. The status code, the content type and the response body are still on the error, as `statusCode`, `contentType` and `body`.

## 2026-10-19 13:56:43
### Changes
Based on:
- OpenAPI Doc 3.0.0 https://raw.githubusercontent.com/codatio/oas/main/yaml/Codat-Sync-Payables.yaml
- codat sdk-codegen 7673baa1d48819dacf73940319858f8a84ab5a0a
### Generated
- [typescript v11.0.0] sync-for-payables
### Releases
- [NPM v11.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/11.0.0 - sync-for-payables

## 2026-12-11 15:29:58
### Changes
Based on:
- OpenAPI Doc 3.0.0 https://raw.githubusercontent.com/codatio/oas/main/yaml/Codat-Sync-Payables.yaml
- codat sdk-codegen 37cd85e664ae449d6a9dfb93ce3faebe488aa035
### Breaking changes
- `companies.list` now returns `CompanyListItem` items instead of `Company`. On list items, `redirect` and each data connection's `linkUrl` are optional.
- Removed the old list-item types `CompaniesCompany`, `CompaniesCompanyDetails`, `CompaniesListResponseCompany`, `CompaniesListResponseCompanyDetails`, `ListCompaniesResponseCompany`, `ListCompaniesResponseCompanyDetails` and the `CompaniesDataConnectionsDataConnection*` enums. Use `CompanyListItem` and `CompanyListItemConnection` instead.
### New
- `includeLinkUrls` option on `companies.list`. From 2 April 2027, List companies only returns `redirect` and `linkUrl` when it is `true`, so set it now if you use them. Earlier versions of this SDK type those fields as always present, but from that date they come back `undefined`.
- `redirectExpiryUtc` on companies and `linkUrlExpiryUtc` on data connections: optional UTC date-times for when the Link URL stops working. Absent when the URL does not expire.
### Generated
- [typescript v12.0.0] sync-for-payables
### Releases
- [NPM v12.0.0] https://www.npmjs.com/package/@codat/sync-for-payables/v/12.0.0 - sync-for-payables
