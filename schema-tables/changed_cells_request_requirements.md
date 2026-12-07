# Requirement cells changed: request requirements

529 cells in 49 tables.

### `docs/specification/common/ask/mcp.md` line 393

`extension_schema_fields['ucp.json#/$defs/response_ask_schema', 'common/ask/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/common/ask/rest.md` line 310

`extension_schema_fields['ucp.json#/$defs/response_ask_schema', 'common/ask/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/common/feed/index.md` line 178

`extension_schema_fields['feed.json#/$defs/feed_list', 'common/feed']{}`

| Field | Before | After |
| --- | --- | --- |
| `ucp` | **Required** | **Required**; omitted in requests |
| `feeds` | **Required** | **Required**; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |

### `docs/specification/common/feed/index.md` line 240

`extension_schema_fields['feed.json#/$defs/feed', 'common/feed']{}`

| Field | Before | After |
| --- | --- | --- |
| `id` | **Required** | **Required**; omitted in requests |
| `context` | **Required** | **Required**; omitted in requests |
| `format` | **Required** | **Required**; omitted in requests |
| `interval` | **Required** | **Required**; omitted in requests |
| `generated_at` | **Required** | **Required**; omitted in requests |
| `manifest` | **Required** | **Required**; omitted in requests |
| `extends` | Optional | Optional; omitted in requests |

### `docs/specification/common/feed/index.md` line 409

`extension_schema_fields['feed.json#/$defs/manifest', 'common/feed']{}`

| Field | Before | After |
| --- | --- | --- |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `format` | **Required** | **Required**; omitted in requests |
| `context` | **Required** | **Required**; omitted in requests |
| `extends` | Optional | Optional; omitted in requests |
| `generated_at` | **Required** | **Required**; omitted in requests |
| `expires_at` | **Required** | **Required**; omitted in requests |
| `files` | **Required** | **Required**; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |

### `docs/specification/common/feed/index.md` line 440

`extension_schema_fields['feed.json#/$defs/file', 'common/feed']{}`

| Field | Before | After |
| --- | --- | --- |
| `url` | **Required** | **Required**; omitted in requests |
| `digest` | Optional | Optional; omitted in requests |

### `docs/specification/common/location/index.md` line 226

`extension_schema_fields['types/location.json#/$defs/amenity', 'common/location']{}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |

### `docs/specification/common/location/mcp.md` line 232

`extension_schema_fields['types/location.json#/$defs/amenity', 'common/location/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |

### `docs/specification/common/location/mcp.md` line 236

`extension_schema_fields['location_lookup.json#/$defs/lookup_location', 'common/location/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `name` | **Required** | **Required**; omitted in requests |
| `address` | Optional | Optional; omitted in requests |
| `media` | Optional | Optional; omitted in requests |
| `geo` | Optional | Optional; omitted in requests |
| `amenities` | Optional | Optional; omitted in requests |
| `hours` | Optional | Optional; omitted in requests |
| `exception_hours` | Optional | Optional; omitted in requests |
| `timezone` | Optional | Optional; omitted in requests |
| `inputs` | **Required** | **Required**; omitted in requests |

### `docs/specification/common/location/rest.md` line 204

`extension_schema_fields['ucp.json#/$defs/response_location_schema', 'common/location/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/common/location/rest.md` line 212

`extension_schema_fields['types/location.json#/$defs/amenity', 'common/location/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |

### `docs/specification/common/location/rest.md` line 220

`extension_schema_fields['location_lookup.json#/$defs/lookup_location', 'common/location/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `name` | **Required** | **Required**; omitted in requests |
| `address` | Optional | Optional; omitted in requests |
| `media` | Optional | Optional; omitted in requests |
| `geo` | Optional | Optional; omitted in requests |
| `amenities` | Optional | Optional; omitted in requests |
| `hours` | Optional | Optional; omitted in requests |
| `exception_hours` | Optional | Optional; omitted in requests |
| `timezone` | Optional | Optional; omitted in requests |
| `inputs` | **Required** | **Required**; omitted in requests |

### `docs/specification/payment/extensions/ap2-mandates.md` line 280

`extension_schema_fields['payment_ap2_mandate.json#/$defs/dev.ucp.shopping.checkout', 'payment/extensions/ap2-mandates']{}`

| Field | Before | After |
| --- | --- | --- |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ap2` | Optional | Optional; omitted on create & update, required on complete |

### `docs/specification/payment/extensions/ap2-mandates.md` line 370

`extension_schema_fields['payment_ap2_mandate.json#/$defs/ap2_with_checkout_mandate', 'payment/extensions/ap2-mandates']{}`

| Field | Before | After |
| --- | --- | --- |
| `checkout_mandate` | Optional | Optional; omitted on create & update, required on complete |

### `docs/specification/payment/extensions/ap2-mandates.md` line 464

`extension_schema_fields['payment_ap2_mandate.json#/$defs/ap2_with_merchant_authorization', 'payment/extensions/ap2-mandates']{}`

| Field | Before | After |
| --- | --- | --- |
| `merchant_authorization` | Optional | Optional; omitted in requests |

### `docs/specification/payment/extensions/ap2-mandates.md` line 474

`extension_schema_fields['payment_ap2_mandate.json#/$defs/ap2_with_checkout_mandate', 'payment/extensions/ap2-mandates']{}`

| Field | Before | After |
| --- | --- | --- |
| `checkout_mandate` | Optional | Optional; omitted on create & update, required on complete |

### `docs/specification/payment/extensions/terms.md` line 302

`extension_schema_fields['payment_terms.json#/$defs/payment', 'payment/extensions/terms']{}`

| Field | Before | After |
| --- | --- | --- |
| `terms` | Optional | Optional; omitted in requests |
| `selected_term_id` | Optional | Optional; omitted on create & complete |

### `docs/specification/reference.md` line 26

`auto_generate_schema_reference['.', 'reference']{'include_extensions': False, 'base_dir': 'source/schemas/shopping'}`

| Field | Before | After |
| --- | --- | --- |
| `cart_id` | Optional; omitted on update & complete | Omitted in responses; optional on create |

### `docs/specification/reference.md` line 30

`auto_generate_schema_reference['.', 'reference']{'include_extensions': False, 'base_dir': 'source/schemas/food'}`

| Field | Before | After |
| --- | --- | --- |
| `cart_id` | Optional; omitted on update & complete | Omitted in responses; optional on create |

### `docs/specification/reference.md` line 34

`auto_generate_schema_reference['types', 'reference']{'include_extensions': False, 'base_dir': 'source/schemas/common'}`

| Field | Before | After |
| --- | --- | --- |
| `token` | **Required** | Omitted in responses; required in requests |

### `docs/specification/reference.md` line 68

`auto_generate_schema_reference['.', 'reference']{'include_capability': False, 'base_dir': 'source/schemas/common'}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |
| `loyalty` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `loyalty` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `loyalty` | Optional | Optional; omitted in requests |
| `merchant_authorization` | Optional | Optional; omitted in requests |
| `checkout_mandate` | Optional | Optional; omitted on create & update, required on complete |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ap2` | Optional | Optional; omitted on create & update, required on complete |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `status` | **Required** | **Required**; omitted in requests |
| `property` | **Required** | **Required**; omitted on complete |
| `stays` | **Required** | **Required**; omitted on complete |
| `booker` | Optional | Optional; omitted on complete |
| `guests` | Optional | Optional; omitted on complete |
| `travel_purpose` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `confirmation` | Optional | Optional; omitted in requests |
| `ap2` | Optional | Optional; omitted on create & update, required on complete |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `food_establishment` | **Required** | **Required**; optional on create, omitted on complete |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ap2` | Optional | Optional; omitted on create & update, required on complete |
| `actions` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `status` | **Required** | **Required**; omitted in requests |
| `property` | **Required** | **Required**; omitted on complete |
| `stays` | **Required** | **Required**; omitted on complete |
| `booker` | Optional | Optional; omitted on complete |
| `guests` | Optional | Optional; omitted on complete |
| `travel_purpose` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `confirmation` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `food_establishment` | **Required** | **Required**; optional on create, omitted on complete |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `status` | **Required** | **Required**; omitted in requests |
| `property` | **Required** | **Required**; omitted on complete |
| `stays` | **Required** | **Required**; omitted on complete |
| `booker` | Optional | Optional; omitted on complete |
| `guests` | Optional | Optional; omitted on complete |
| `travel_purpose` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `confirmation` | Optional | Optional; omitted in requests |
| `terms` | Optional | Optional; omitted in requests |
| `selected_term_id` | Optional | Optional; omitted on create & complete |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `status` | **Required** | **Required**; omitted in requests |
| `property` | **Required** | **Required**; omitted on complete |
| `stays` | **Required** | **Required**; omitted on complete |
| `booker` | Optional | Optional; omitted on complete |
| `guests` | Optional | Optional; omitted on complete |
| `travel_purpose` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `confirmation` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 70

`auto_generate_schema_reference['.', 'reference']{'include_capability': False, 'base_dir': 'source/schemas/shopping'}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `description` | **Required** | **Required**; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `applied` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `discounts` | Optional | Optional; omitted on complete |
| `id` | **Required** | **Required**; omitted in requests |
| `title` | **Required** | **Required**; omitted in requests |
| `description` | Optional | Optional; omitted in requests |
| `carrier` | Optional | Optional; omitted in requests |
| `earliest_fulfillment_time` | Optional | Optional; omitted in requests |
| `latest_fulfillment_time` | Optional | Optional; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted on create |
| `line_item_ids` | **Required** | **Required**; omitted in requests |
| `options` | Optional | Optional; omitted in requests |
| `id` | **Required** | **Required**; omitted on create, optional on update |
| `type` | **Required** | **Required**; optional on update |
| `line_item_ids` | **Required** | **Required**; omitted on create |
| `destinations` | Optional | Optional; omitted in requests |
| `type` | **Required** | **Required**; omitted in requests |
| `line_item_ids` | **Required** | **Required**; omitted in requests |
| `fulfillable_on` | Optional | Optional; omitted in requests |
| `description` | Optional | Optional; omitted in requests |
| `available_methods` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `fulfillment` | Optional | Optional; omitted on complete |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `purchase_options` | Optional | Optional; omitted in requests |
| `purchase_options` | Optional | Optional; omitted in requests |
| `purchase_options` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `id` | **Required** | **Required**; omitted on create, optional on update |
| `totals` | **Required** | **Required**; omitted in requests |
| `parent_id` | Optional | Optional; omitted on create |
| `purchase_options` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | Optional | Optional; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 72

`auto_generate_schema_reference['.', 'reference']{'include_capability': False, 'base_dir': 'source/schemas/lodging'}`

| Field | Before | After |
| --- | --- | --- |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `status` | **Required** | **Required**; omitted in requests |
| `property` | **Required** | **Required**; omitted on complete |
| `stays` | **Required** | **Required**; omitted on complete |
| `booker` | Optional | Optional; omitted on complete |
| `guests` | Optional | Optional; omitted on complete |
| `travel_purpose` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `confirmation` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 74

`auto_generate_schema_reference['.', 'reference']{'include_capability': False, 'base_dir': 'source/schemas/food'}`

| Field | Before | After |
| --- | --- | --- |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `food_establishment` | **Required** | **Required**; optional on create, omitted on complete |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `fulfillment` | Optional | Optional; omitted on complete |
| `ucp` | **Required** | **Required**; omitted in requests |
| `id` | **Required** | **Required**; omitted in requests |
| `food_establishment` | **Required** | **Required**; optional on create, omitted on complete |
| `line_items` | **Required** | **Required**; optional on create, omitted on complete |
| `buyer` | Optional | Optional; omitted on complete |
| `context` | Optional | Optional; omitted on complete |
| `status` | **Required** | **Required**; omitted in requests |
| `currency` | **Required** | **Required**; omitted in requests |
| `totals` | **Required** | **Required**; omitted in requests |
| `actions` | Optional | Optional; omitted in requests |
| `messages` | Optional | Optional; omitted in requests |
| `links` | **Required** | **Required**; omitted in requests |
| `policies` | Optional | Optional; omitted in requests |
| `expires_at` | Optional | Optional; omitted in requests |
| `continue_url` | Optional | Optional; omitted in requests |
| `payment` | Optional | Optional; required on complete |
| `order` | Optional | Optional; omitted in requests |
| `tip` | Optional | Optional; omitted on complete |

### `docs/specification/reference.md` line 85

`extension_schema_fields['ucp.json#/$defs/platform_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 91

`extension_schema_fields['ucp.json#/$defs/business_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 97

`extension_schema_fields['ucp.json#/$defs/response_checkout_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 103

`extension_schema_fields['ucp.json#/$defs/response_cart_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 109

`extension_schema_fields['ucp.json#/$defs/response_catalog_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 115

`extension_schema_fields['ucp.json#/$defs/response_order_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 121

`extension_schema_fields['ucp.json#/$defs/response_location_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/reference.md` line 127

`extension_schema_fields['ucp.json#/$defs/response_booking_schema', 'reference']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/cart/index.md` line 238

`extension_schema_fields['ucp.json#/$defs/response_cart_schema', 'shopping/cart']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/lookup.md` line 108

`extension_schema_fields['catalog_lookup.json#/$defs/lookup_response', 'shopping/catalog']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/lookup.md` line 200

`extension_schema_fields['catalog_lookup.json#/$defs/get_product_response', 'shopping/catalog']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/mcp.md` line 116

`extension_schema_fields['catalog_search.json#/$defs/search_response', 'shopping/catalog/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/mcp.md` line 276

`extension_schema_fields['catalog_lookup.json#/$defs/lookup_response', 'shopping/catalog/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/mcp.md` line 466

`extension_schema_fields['catalog_lookup.json#/$defs/get_product_response', 'shopping/catalog/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/mcp.md` line 784

`extension_schema_fields['catalog_lookup.json#/$defs/get_product_response', 'shopping/catalog/mcp']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/rest.md` line 669

`extension_schema_fields['ucp.json#/$defs/response_catalog_schema', 'shopping/catalog/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/rest.md` line 677

`extension_schema_fields['catalog_lookup.json#/$defs/get_product_response', 'shopping/catalog/rest']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/catalog/search.md` line 36

`extension_schema_fields['catalog_search.json#/$defs/search_response', 'shopping/catalog']{}`

| Field | Before | After |
| --- | --- | --- |
| `actions` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/checkout/index.md` line 1456

`extension_schema_fields['ucp.json#/$defs/response_checkout_schema', 'shopping/checkout']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/extensions/buyer-consent.md` line 107

`extension_schema_fields['buyer_consent.json#/$defs/consent_purpose', 'shopping/extensions/buyer-consent']{}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |
| `links` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/extensions/buyer-consent.md` line 111

`extension_schema_fields['buyer_consent.json#/$defs/consent_segment', 'shopping/extensions/buyer-consent']{}`

| Field | Before | After |
| --- | --- | --- |
| `description` | **Required** | **Required**; omitted in requests |
| `links` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/extensions/discount.md` line 71

`extension_schema_fields['discount.json#/$defs/discounts_object', 'shopping/extensions/discount']{}`

| Field | Before | After |
| --- | --- | --- |
| `applied` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/extensions/purchase-options.md` line 108

`extension_schema_fields['purchase_options.json#/$defs/variant_purchase_options', 'shopping/extensions/purchase-options']{}`

| Field | Before | After |
| --- | --- | --- |
| `purchase_options` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/extensions/purchase-options.md` line 112

`extension_schema_fields['purchase_options.json#/$defs/line_item', 'shopping/extensions/purchase-options']{}`

| Field | Before | After |
| --- | --- | --- |
| `id` | **Required** | **Required**; omitted on create, optional on update |
| `totals` | **Required** | **Required**; omitted in requests |
| `parent_id` | Optional | Optional; omitted on create |
| `purchase_options` | Optional | Optional; omitted in requests |

### `docs/specification/shopping/order/index.md` line 868

`extension_schema_fields['ucp.json#/$defs/response_order_schema', 'shopping/order']{}`

| Field | Before | After |
| --- | --- | --- |
| `map_order` | Optional | Optional; omitted in requests |
