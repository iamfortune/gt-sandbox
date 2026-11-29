## Overview

A new **Customer Onboarding Form** is available for collecting customer details as part of the onboarding process. The form defines a set of fields that capture customer identity, contact information, account configuration, a callback destination, and optional free-text notes.

Use this form to gather the information required to onboard a new customer, including which fields are mandatory and which are optional.

## Configuration

| Field | Label | Type | Required | Allowed values | Default | Notes |
|---|---|---|---|---|---|---|
| `customerName` | Customer Name | `string` | Yes | Any string | Not documented | Identifies the customer being onboarded. |
| `contactEmail` | Contact Email | `string` (format `email`) | Yes | Any valid email address | Not documented | Must be a valid email address. |
| `accountTier` | Account Tier | `string` | No | `free`, `pro`, `enterprise` | `enterprise` | Determines the customer's account tier. |
| `callbackUrl` | Internal Callback URL | `string` (format `uri`) | No | Any valid URI | Not documented | Must be a valid URI. |
| `notes` | Notes | `string` | No | Any string, up to `500` characters (`maxLength`) | None | Free-text field for additional information. |

## Procedure

1. Open the Customer Onboarding Form.
2. Enter a value for `customerName`. This field is required.
3. Enter a valid email address for `contactEmail`. This field is required.
4. Optionally, select a value for `accountTier` from `free`, `pro`, or `enterprise`. If left unset, the form uses the default value `enterprise`.
5. Optionally, enter a valid URI for `callbackUrl`.
6. Optionally, enter any additional information in `notes`. This field accepts up to `500` characters (`maxLength`).
7. Submit the form.

## Verify your configuration

- Confirm that `customerName` and `contactEmail` are both filled in, since these fields are required.
- Confirm that `contactEmail` contains a validly formatted email address.
- If you set `accountTier`, confirm it is one of `free`, `pro`, or `enterprise`. If you did not set it, confirm the form applied the default value `enterprise`.
- If you set `callbackUrl`, confirm it contains a validly formatted URI.
- If you entered text in `notes`, confirm it does not exceed `500` characters.
- Confirm the form submits successfully without validation errors.