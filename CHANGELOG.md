# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.4.0, 2026-12-31

- Added the `SpendByCurrency []SubOrganizationCurrencySpend` field to `SubOrganization`. It lists what the sub-organization has been charged this month in each currency it has a wallet in, and is empty if it has no wallet.
- Added the `SubOrganizationCurrencySpend` type with `Amount int` (smallest currency unit, such as cents) and `Currency string` (ISO 4217 code) fields.
- Breaking: `SubOrganization` now contains a slice, so it is no longer comparable. Code that compares `SubOrganization` values with `==`, or uses them as map keys, must change.
- Updated the doc comment of `SubOrganization.Spend` to say it is the amount charged in USD so far this month, in cents.

## v0.3.3, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12 and updated the development image in `Dockerfile.dev` to `golang:1.26.12-trixie`. This fixes the `net/http` vulnerabilities GO-2026-7049, GO-2026-7051 and GO-2026-7052 found by govulncheck.
- No exported identifiers were added, removed or changed.

## v0.3.2, 2026-12-01

- Documentation only. The regenerated `client.gen.go` adds doc comments from the upstream spec to the `Skip` and `Limit` fields of the `*ListParams` types, saying what each parameter does and its default (`Skip` defaults to 0, `Limit` to 10).
- Added doc comments to the `IdempotencyKey` field of the `*CreateParams` types, such as `CampaignsCreateParams` and `ChequesCreateParams`. They explain that a repeated key returns the original result and that keys last at least 24 hours.
- No exported identifiers were added, removed or changed.

## v0.3.1, 2026-11-18

- Added the optional `ImbEvents *[]OrderIMBEvent` and `StatusEvents *[]OrderStatusEvent` fields to `Letter`, `Postcard`, `Cheque`, `Box`, `SelfMailer` and `SnapPack`. They list every IMB scan and every status change of an order, oldest first. They are not included when listing orders.
- Added the `OrderIMBEvent` type with `Date`, `ScanCode`, `Status` and `ZipCode` fields, and the `OrderStatusEvent` type with `Date` and `Status` fields.
- Added the `TargetedListBuildAutocompleteFieldCityState` constant (`city_state`), so the targeted list autocomplete endpoint accepts the `cityStates` filter field as well as `industry`.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11 and updated the development image to match. This fixes the `net/http` vulnerability GO-2026-6859 found by govulncheck.

## v0.3.0, 2026-11-10

- Breaking: the `From` field changed from `ContactCreateOrID` to `*ContactCreateOrID` with `omitempty` on 17 create types, including `LetterCreateWithHTML`, `LetterCreateWithPDF`, `LetterCreateWithTemplate`, `ChequeCreate`, `BoxCreate`, `BoxChequeCreate`, `SelfMailerCreateWithHTML` and `SnapPackCreateWithHTML`. Callers that assign `From` must pass a pointer, for example `From: &contact`. The upstream spec now requires `from` only when `returnToMailbox` is not set.
- Added the optional `ReturnToMailbox *[]string` field to 22 create types, including `PostcardCreateWithHTML`, `PostcardCreateWithPDFURL`, `LetterCreateWithHTML`, `ChequeCreate`, `BoxCreate` and `SnapPackCreateWithPDF`. It takes one virtual mailbox ID as the return address and cannot be combined with `From`.

## v0.2.0, 2026-11-05

- Download the OpenAPI specification from PostGrid's public documentation instead of the unavailable Stainless bucket URL.
- Collapse singleton reference unions as well as repeated references, preserving direct access to mail creation response fields.
- Breaking: regenerated the current specification, retaining existing API paths and adding 15 paths. Several inline address union models and helper names changed with the upstream schema.

## v0.1.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `postgrid`, a REST client generated with oapi-codegen from PostGrid's OpenAPI document (PostGrid Address Verification API, spec version 1.0, OpenAPI 3.0.0). It includes every print and mail and address verification operation in the document.
- Unformatted number fields are `float64` instead of oapi-codegen's default `float32`.
- The spec patch also names the shared search parameter's inline string branch, avoiding undefined `N0` references while retaining text and structured search.
- `make generate` reads `openapi_spec_url` from `https://raw.githubusercontent.com/postgrid/postgrid-node/main/.stats.yml`, downloads the Stainless-hosted spec, collapses duplicate identical response unions and regenerates the client. The initial source is `https://storage.googleapis.com/stainless-sdk-openapi-specs/postgrid/postgrid-a1e82d54f9c6456622ef353b6864dd9ccc47c9b5cf6b5fbe98c123f2bdf30f34.yml`. The spec is not committed.
