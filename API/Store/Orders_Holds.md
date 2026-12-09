# Orders Holds
[Home](../../index.md) > [API](../index.md) > [Store](index.md)
## Intro
Manages Orders Holds
## Endpoints
The below endpoints are available with this API

| Endpoint | Method | Description | |
| --- | --- | --- | --- |
| /orders/:order/holds/ | POST | This allows you to hold an order; a cancelled or closed order can't be held. Placing a hold the order already has (the same type, owner, source and reason, not yet released) adds nothing and returns the hold already there. The marketplace's own hold is the order's status, so it is never placed here | [Details](#create-order-holds) |
| /orders/:order/holds/:hold/ | PUT | This allows you to release holds. Only the hold's owner can release it, a hold its Resolution Centre issue placed is released only once the issue is resolved, and a released hold stays as the order's hold history | [Details](#release-order-hold) |
| /orders/holds/ | PUT | This allows you to release holds. Only the hold's owner can release it, a hold its Resolution Centre issue placed is released only once the issue is resolved, and a released hold stays as the order's hold history | [Details](#release-order-hold) |
| /orders/holds/ | GET | This allows you to list the holds placed on orders. An order is held while its status is hold (the marketplace's own hold) or it has a hold not yet released | [Details](#view-holds) |
| /orders/:order/holds/ | GET | This allows you to list the holds placed on orders. An order is held while its status is hold (the marketplace's own hold) or it has a hold not yet released | [Details](#view-holds) |
| /orders/:order/holds/:hold/ | GET | This allows you to list the holds placed on orders. An order is held while its status is hold (the marketplace's own hold) or it has a hold not yet released | [Details](#view-holds) |

## Create Order Holds
This allows you to hold an order; a cancelled or closed order can't be held. Placing a hold the order already has (the same type, owner, source and reason, not yet released) adds nothing and returns the hold already there. The marketplace's own hold is the order's status, so it is never placed here

**URL** : `/orders/:order/holds/`

**Method** : `POST`

| Field | Description | Type | Requirements | Default | Required? | Conditional? |
| --- | --- | --- | --- | --- | --- | --- |
| note | Why the hold is placed; required when its reason needs a note, or when an administrator places a hold of a type without reasons | String | Up to 255 characters long | NULL | N | Y |
| owner_id | The ID of who places the hold: the fulfillment service for a provider, the order's marketplace for a marketplace (the order's when not given), none for the store; required with owner_type provider, unless a fulfillment service is calling (then it is that one) | Integer |  | NULL | N | Y |
| owner_type | The kind of party placing the hold; only it can release it. A marketplace places only cancellation holds, a provider only fulfillment holds; required with owner_id | String | One of the following values: `marketplace`, `provider`, `store` | store | N | Y |
| placed_by_id | The ID of the administrator placing the hold; required with placed_by_type admin | Integer |  | NULL | N | Y |
| placed_by_type | Whether an administrator or the system is placing the hold; required with placed_by_id | String | One of the following values: `admin`, `bot` | bot | N | Y |
| reason_id | The ID of a reason from the store's list for the type (fulfillment and manual holds by the store only); the list's default when not given | Integer |  | NULL | N | N |
| source_id | The ID of the record placing the hold: an open issue for an address, customs, instructions or risk hold, the order's own customer for an account hold, a watchlist entry for a monitored or risk hold; required with source_type. A hold an issue placed is released once the issue is resolved | Integer |  | NULL | N | Y |
| source_type | The kind of record placing the hold, e.g. an address, customs, instructions or risk Resolution Centre issue; required with source_id | String | One of the following values: `customer`, `issue`, `watchlist` | NULL | N | Y |
| type | The kind of hold; account holds need their source, and so do customs holds the system places. A fulfillment hold is the provider's when any of the order's lines go to one | String | One of the following values: `account`, `address`, `cancellation`, `customs`, `fulfillment`, `instructions`, `manual`, `monitored`, `risk` | manual | Y | N |

## Release Order Hold
This allows you to release holds. Only the hold's owner can release it, a hold its Resolution Centre issue placed is released only once the issue is resolved, and a released hold stays as the order's hold history

**URL** : `/orders/:order/holds/:hold/`

**URL** : `/orders/holds/`

**Method** : `PUT`

| Field | Description | Type | Requirements | Default | Required? | Conditional? |
| --- | --- | --- | --- | --- | --- | --- |
| is_released | Set to 1 to release the hold; a released hold can't be placed again, place a new one | Boolean |  | false | Y | N |
| owner_id | The ID of who is releasing the hold, as it was placed: the fulfillment service for a provider, the marketplace for a marketplace, none for the store; required with owner_type provider (unless a fulfillment service is calling, then it is that one) or marketplace | Integer |  | NULL | N | Y |
| owner_type | The kind of party releasing the hold; must be the one that placed it; required with owner_id | String | One of the following values: `marketplace`, `provider`, `store` | store | N | Y |
| released_by_id | The ID of the administrator releasing the hold; required with released_by_type admin | Integer |  | NULL | N | Y |
| released_by_type | Whether an administrator or the system is releasing the hold; required with released_by_id | String | One of the following values: `admin`, `bot` | bot | N | Y |

## View Holds
This allows you to list the holds placed on orders. An order is held while its status is hold (the marketplace's own hold) or it has a hold not yet released

**URL** : `/orders/holds/`

**URL** : `/orders/:order/holds/`

**URL** : `/orders/:order/holds/:hold/`

**Method** : `GET`

| Field | Description | Type | Validation |
| --- | --- | --- | --- |
| created_at | A UTC datetime of when the hold was placed | Datetime |  |
| is_released | Whether the hold has been released | Boolean |  |
| note | Why the hold was placed, in the placer's words | String | Up to 255 characters long |
| owner_id | The ID of who placed the hold: the fulfillment service for a provider, the marketplace for a marketplace, 0 for the store | Integer |  |
| owner_type | The kind of party that placed the hold; only it can release it | String | One of the following values: `marketplace`, `provider`, `store` |
| placed_by | The name of who placed the hold: the administrator, or Bot when placed by the system | String |  |
| placed_by_id | The ID of the administrator who placed the hold, 0 when placed by the system | Integer |  |
| placed_by_type | Whether an administrator or the system placed the hold | String | One of the following values: `admin`, `bot` |
| reason | The name of the hold's reason | String | Up to 100 characters long |
| reason_id | The ID of the hold's reason, 0 when it has none | Integer |  |
| released_at | A UTC datetime of when the hold was released | Datetime |  |
| released_by | The name of who released the hold: the administrator, or Bot when released by the system | String |  |
| released_by_id | The ID of the administrator who released the hold, 0 when not released or released by the system | Integer |  |
| released_by_type | Whether an administrator or the system released the hold, blank when not released | String | One of the following values: `admin`, `bot` |
| source_id | The ID of the record that placed the hold | Integer |  |
| source_type | The kind of record that placed the hold, e.g. a customs Resolution Centre issue | String | One of the following values: `customer`, `issue`, `watchlist` |
| type | The kind of hold | String | One of the following values: `account`, `address`, `cancellation`, `customs`, `fulfillment`, `instructions`, `manual`, `monitored`, `risk` |
