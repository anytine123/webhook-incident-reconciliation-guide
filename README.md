# Stripe Checkout webhook reconciliation

Did Checkout complete with no fulfilment recorded by your deadline? Did a retried delivery produce two fulfilments? You can investigate the first question with one observed Checkout delivery and merchant records complete through your cutoff. Compare normalized `checkout.session.completed` deliveries with your fulfilment records. The report identifies repeated deliveries, possible duplicate effects, missing observations by your cutoff, and gaps in the evidence you supplied.

**A completed supported report costs $1**, including a no-issue or inconclusive result. On 4 December 2026, the Store included the platform costs for running the Actor in that price. Your plan may charge separately for storage and retrieval after the run. [Current Apify pricing](https://apify.com/satisfied_laptop/webhook-incident-reconciliation/pricing) This service analyzes supplied records; it never connects to Stripe, retries a payment, replays a webhook or triggers fulfilment.

**Was the file sent?** [Try the free dispatch check](https://github.com/anytine123/webhook-incident-reconciliation-guide/releases/tag/dispatch-check-v1) before resending a digital order. Extract the ZIP and open **Check dispatch.html** locally. Choose answers without uploading records. The check cannot send files or start a paid report.

[Open the Actor and input schema](https://apify.com/satisfied_laptop/webhook-incident-reconciliation) · [Connect your agent via MCP](https://apify.com/satisfied_laptop/webhook-incident-reconciliation/api/mcp)

Agents can check the current offer without an Apify token before deciding whether to order. The public Actor metadata lists the effective event price. If it omits the platform-usage setting, use the Store pricing tab above. [Read the public offer](https://api.apify.com/v2/actors/hdt5vxJrFT8dwlaIf) · [Import the report’s OpenAPI definition](https://raw.githubusercontent.com/anytine123/webhook-incident-reconciliation-guide/main/openapi.json)

### Prepare a Stripe Checkout incident

[Download the free CSV preparation kit](https://github.com/anytine123/webhook-incident-reconciliation-guide/releases/tag/buyer-kit-v1) if you have Checkout delivery logs and the corresponding fulfilment records. The kit includes a fictional example and runs locally. It prepares the input without uploading data or starting an order.

Want help checking a real missing order? [Opt in to the free local trial](https://github.com/anytine123/webhook-incident-reconciliation-guide/issues/new?title=Missing-order%20trial). Say whether you have an observed completed Checkout delivery, complete order or entitlement records through a passed cutoff, and a way to match the records to the same Checkout Session. Keep incident records, IDs and credentials private. The hosted report is optional and costs $1 when completed.

For a real incident, review the prepared input, enable Restricted access and authorize one report. The $1 fee also applies to a completed no-issue or inconclusive report.

## Try the mock quickstart

[Download the mock quickstart ZIP](https://github.com/anytine123/webhook-incident-reconciliation-guide/releases/download/mock-quickstart-v1/webhook-mock-quickstart.zip).

Extract the Webhook mock quickstart ZIP, open the extracted folder and run:

```sh
python3 demo.py
```

The mock uses synthetic input and needs no API key, network access or payment. It prints three traces:

- An intentional mock order with a matched original report and completion receipt.
- A delayed receipt that is retrieved with GETs from the same original store.
- An ambiguous POST that stops after one attempt. Recover the original run ID before considering another real order.

A real order uses the current offer above.

## Inspect the fixed example

The example has two deliveries for the same checkout event and one successful effect. Run the exact unchanged input below to inspect the demonstration: it requests zero product-fee events. Check your plan’s post-run storage and retrieval terms. Its result is one `SYNTHETIC_EXAMPLE` dataset row, not a paid `REPORT` or `OUTPUT` receipt. Modified inputs with `exampleOnly: true` are refused.

```json
{
  "exampleOnly": true,
  "requestId": "synthetic_repeated_001",
  "incidentJson": "{\"cutoff_utc\":\"2026-11-13T08:00:00Z\",\"deliveries\":[{\"created_utc\":\"2026-11-13T06:00:00Z\",\"delivery_id\":\"del_1\",\"event_id\":\"evt_1\",\"event_type\":\"checkout.session.completed\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:01:00Z\",\"snapshot_status\":\"complete\"},{\"created_utc\":\"2026-11-13T06:00:00Z\",\"delivery_id\":\"del_2\",\"event_id\":\"evt_1\",\"event_type\":\"checkout.session.completed\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:01:00Z\",\"snapshot_status\":\"complete\"}],\"deliveries_complete\":true,\"effects\":[{\"effect_id\":\"fx_1\",\"event_id\":\"evt_1\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:02:00Z\",\"status\":\"succeeded\"}],\"effects_complete\":true,\"objects\":[{\"effect_deadline_utc\":\"2026-11-13T07:00:00Z\",\"eligible\":true,\"expected_effects\":1,\"object_id\":\"obj_1\"}],\"schema_version\":\"webhook-incident.input.v1\"}",
  "privateAccessAcknowledged": false
}
```

## Prepare your own report

1. Set **Restricted** general-resource access before uploading input, and keep the run and its default storage unshared. An acknowledgement alone does not change access settings.
2. Supply only normalized `checkout.session.completed` deliveries and corresponding effects using opaque references. Exclude raw webhook payloads, signatures, credentials, names, emails and personal data.
3. Set `exampleOnly` to JSON `false` or omit it. Set `privateAccessAcknowledged` to JSON `true` only after Restricted access is enabled. Supply `requestId` and `incidentJson`; no additional input fields are supported.
4. `incidentJson` is a JSON **string**, not a nested object. Use 1–100 object policies, at most 100 deliveries and at most 100 effects. Raw UTF-8 and canonical parsed content each must be at most 131072 bytes. The inner object uses `schema_version: "webhook-incident.input.v1"`, caller-defined cutoff and completeness flags, timezone-aware timestamps, eligibility `true`, `false` or `null`, and `expected_effects: 1`.
5. Review the current offer and authorize one potentially billable run. A repeated `requestId` does not prevent a second run from being a new order. The ID must be 8–80 ASCII letters, digits, underscores or hyphens.

## Retrieve the original result

Keep the original run ID. Read that run's `defaultKeyValueStoreId`, then retrieve `REPORT` and `OUTPUT` from that same store. `REPORT` is written before charging, so its presence alone does not prove paid completion. Verify matching run/request/report bindings, `OUTPUT.status: "COMPLETE"`, and an exact integer `billing.confirmed_event_count: 1`. Missing or uncertain charging information is not proof of zero charge.

Use authenticated reads and export results before your plan's storage expiry. Never start another run just to retrieve a report. If the initial request times out or its response is lost, reconcile your existing run history before doing anything else; do not blindly repeat the order.

## Agent and API use

Start with the [product-specific MCP setup page](https://apify.com/satisfied_laptop/webhook-incident-reconciliation/api/mcp). Inspect the connected server's current tools and schemas, then obtain the buyer's permission before a new run. Keep execution limits in the call options, not in the Actor input. Independent live API/MCP buyer fulfilment has not yet been measured.

For REST, use an existing authorized buyer token in the Authorization header, never a URL or log. One intentional order uses:

```text
POST https://api.apify.com/v2/actors/hdt5vxJrFT8dwlaIf/runs?build=qa-r6&memory=256&timeout=120&maxTotalChargeUsd=1
Content-Type: application/json
Authorization: Bearer <BUYER_APIFY_TOKEN>
```

Persist the returned `data.id` immediately. Retrieve only that original run and its store:

```text
GET https://api.apify.com/v2/actor-runs/<ORIGINAL_RUN_ID>
GET https://api.apify.com/v2/key-value-stores/<ORIGINAL_DEFAULT_KVS_ID>/records/REPORT
GET https://api.apify.com/v2/key-value-stores/<ORIGINAL_DEFAULT_KVS_ID>/records/OUTPUT
```

Read the original `ERROR` record if needed. A charge-started or uncertain charge state must be reconciled against the original transaction; it is not permission to charge again. Refund requests require individual review and are never issued automatically by this Actor.

## Schemas

The Actor input schema is also available on its Store input page. The full schemas below cover the outer request, normalized incident, original report and completion receipt. Runtime validation additionally enforces the semantic constraints described in each schema.

<details>
<summary>Outer Actor input</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Webhook incident hosted request",
  "description": "Either the exact fixed synthetic example (no completion event), or the original real-report request with optional exampleOnly false. Real reports retain restricted-access and USD1 completion terms.",
  "oneOf": [
    {
      "const": {
        "requestId": "synthetic_repeated_001",
        "incidentJson": "{\"cutoff_utc\":\"2026-11-13T08:00:00Z\",\"deliveries\":[{\"created_utc\":\"2026-11-13T06:00:00Z\",\"delivery_id\":\"del_1\",\"event_id\":\"evt_1\",\"event_type\":\"checkout.session.completed\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:01:00Z\",\"snapshot_status\":\"complete\"},{\"created_utc\":\"2026-11-13T06:00:00Z\",\"delivery_id\":\"del_2\",\"event_id\":\"evt_1\",\"event_type\":\"checkout.session.completed\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:01:00Z\",\"snapshot_status\":\"complete\"}],\"deliveries_complete\":true,\"effects\":[{\"effect_id\":\"fx_1\",\"event_id\":\"evt_1\",\"object_id\":\"obj_1\",\"observed_utc\":\"2026-11-13T06:02:00Z\",\"status\":\"succeeded\"}],\"effects_complete\":true,\"objects\":[{\"effect_deadline_utc\":\"2026-11-13T07:00:00Z\",\"eligible\":true,\"expected_effects\":1,\"object_id\":\"obj_1\"}],\"schema_version\":\"webhook-incident.input.v1\"}",
        "privateAccessAcknowledged": false,
        "exampleOnly": true
      }
    },
    {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "requestId": {
          "type": "string",
          "minLength": 8,
          "maxLength": 80,
          "pattern": "^[A-Za-z0-9_-]{8,80}$"
        },
        "incidentJson": {
          "type": "string",
          "minLength": 1,
          "maxLength": 131072,
          "contentMediaType": "application/json",
          "description": "Exact normalized JSON text, at most 131072 UTF-8 bytes; schema in incident.schema.json. Runtime also checks duplicate keys, semantic identities and byte length. Whitespace changes produce a different body hash."
        },
        "privateAccessAcknowledged": {
          "type": "boolean",
          "const": true
        },
        "exampleOnly": {
          "type": "boolean",
          "const": false
        }
      },
      "required": [
        "requestId",
        "incidentJson",
        "privateAccessAcknowledged"
      ]
    }
  ]
}
```

</details>

<details>
<summary>Normalized incident inside incidentJson</summary>

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "schema_version": {
      "const": "webhook-incident.input.v1"
    },
    "cutoff_utc": {
      "type": "string",
      "minLength": 1,
      "maxLength": 40,
      "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
    },
    "deliveries_complete": {
      "type": "boolean"
    },
    "effects_complete": {
      "type": "boolean"
    },
    "objects": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "object_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "eligible": {
            "type": [
              "boolean",
              "null"
            ]
          },
          "expected_effects": {
            "type": "integer",
            "const": 1
          },
          "effect_deadline_utc": {
            "type": "string",
            "minLength": 1,
            "maxLength": 40,
            "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
          }
        },
        "required": [
          "object_id",
          "eligible",
          "expected_effects",
          "effect_deadline_utc"
        ]
      },
      "minItems": 1,
      "maxItems": 100
    },
    "deliveries": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "delivery_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "event_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "object_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "event_type": {
            "const": "checkout.session.completed"
          },
          "created_utc": {
            "type": "string",
            "minLength": 1,
            "maxLength": 40,
            "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
          },
          "observed_utc": {
            "type": "string",
            "minLength": 1,
            "maxLength": 40,
            "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
          },
          "snapshot_status": {
            "enum": [
              "complete",
              "open",
              "expired",
              "unknown"
            ]
          }
        },
        "required": [
          "delivery_id",
          "event_id",
          "object_id",
          "event_type",
          "created_utc",
          "observed_utc",
          "snapshot_status"
        ]
      },
      "maxItems": 100
    },
    "effects": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "effect_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "object_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 80,
            "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
          },
          "event_id": {
            "anyOf": [
              {
                "type": "string",
                "minLength": 1,
                "maxLength": 80,
                "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
              },
              {
                "type": "null"
              }
            ]
          },
          "status": {
            "enum": [
              "succeeded",
              "failed",
              "pending"
            ]
          },
          "observed_utc": {
            "type": "string",
            "minLength": 1,
            "maxLength": 40,
            "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
          }
        },
        "required": [
          "effect_id",
          "object_id",
          "event_id",
          "status",
          "observed_utc"
        ]
      },
      "maxItems": 100
    }
  },
  "required": [
    "schema_version",
    "cutoff_utc",
    "deliveries_complete",
    "effects_complete",
    "objects",
    "deliveries",
    "effects"
  ],
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Normalized incident v1",
  "description": "Strict parsed incident. The raw incidentJson and canonical parsed JSON must each fit 131072 UTF-8 bytes. Duplicate JSON keys, nonfinite values, duplicate IDs, missing references and conflicting event definitions are additionally rejected by the runtime. This schema alone cannot establish these semantic constraints."
}
```

</details>

<details>
<summary>Original REPORT record</summary>

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "schema_version": {
      "const": "webhook-incident.hosted-report.v1"
    },
    "run_id": {
      "type": "string",
      "pattern": "^[A-Za-z0-9_-]{1,100}$"
    },
    "request_id": {
      "type": "string",
      "minLength": 8,
      "maxLength": 80,
      "pattern": "^[A-Za-z0-9_-]{8,80}$"
    },
    "request_sha256": {
      "type": "string",
      "pattern": "^[a-f0-9]{64}$"
    },
    "body_sha256": {
      "type": "string",
      "pattern": "^[a-f0-9]{64}$"
    },
    "result_status": {
      "enum": [
        "completed",
        "completed_with_findings"
      ]
    },
    "billable": {
      "const": true
    },
    "proof": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "schema_version": {
          "const": "webhook-incident.proof.v1"
        },
        "request_sha256": {
          "type": "string",
          "pattern": "^[a-f0-9]{64}$"
        },
        "status": {
          "enum": [
            "completed",
            "completed_with_findings"
          ]
        },
        "cutoff_utc": {
          "type": "string",
          "minLength": 1,
          "maxLength": 40,
          "description": "ISO timestamp with explicit timezone; interpreted by the accepted core. Use RFC3339 UTC, for example 2026-11-13T08:00:00Z."
        },
        "objects": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "object_id": {
                "type": "string",
                "minLength": 1,
                "maxLength": 80,
                "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
              },
              "policy_reference": {
                "type": "string",
                "pattern": "^/(objects|deliveries|effects)/[0-9]+$"
              },
              "disposition": {
                "enum": [
                  "potential_duplicate_effect",
                  "one_recorded_successful_effect",
                  "unresolved_eligibility",
                  "ineligible_by_supplied_policy",
                  "pending_before_deadline",
                  "insufficient_effect_observation",
                  "no_recorded_successful_effect_by_cutoff",
                  "no_recorded_effect_by_cutoff"
                ]
              },
              "observed_delivery_count": {
                "type": "integer",
                "minimum": 0,
                "maximum": 100
              },
              "observed_distinct_event_count": {
                "type": "integer",
                "minimum": 0,
                "maximum": 100
              },
              "successful_effect_count": {
                "type": "integer",
                "minimum": 0,
                "maximum": 100
              },
              "effect_references": {
                "type": "array",
                "items": {
                  "type": "string",
                  "pattern": "^/(objects|deliveries|effects)/[0-9]+$"
                },
                "maxItems": 100
              },
              "snapshot_states_observed": {
                "type": "array",
                "items": {
                  "enum": [
                    "complete",
                    "open",
                    "expired"
                  ]
                },
                "uniqueItems": true,
                "maxItems": 3
              },
              "event_ordering": {
                "const": "not_inferred_from_created_timestamps"
              }
            },
            "required": [
              "object_id",
              "policy_reference",
              "disposition",
              "observed_delivery_count",
              "observed_distinct_event_count",
              "successful_effect_count",
              "effect_references",
              "snapshot_states_observed",
              "event_ordering"
            ]
          },
          "minItems": 1,
          "maxItems": 100
        },
        "findings": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "code": {
                "enum": [
                  "conflicting_supplied_snapshots",
                  "duplicate_delivery_observed",
                  "ineligible_by_supplied_policy",
                  "insufficient_effect_observation",
                  "no_recorded_effect_by_cutoff",
                  "no_recorded_successful_effect_by_cutoff",
                  "one_recorded_successful_effect",
                  "pending_before_deadline",
                  "potential_duplicate_effect",
                  "unresolved_eligibility",
                  "unresolved_event_reference"
                ]
              },
              "object_id": {
                "type": "string",
                "minLength": 1,
                "maxLength": 80,
                "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
              },
              "event_id": {
                "type": "string",
                "minLength": 1,
                "maxLength": 80,
                "pattern": "^[A-Za-z0-9_.:-]{1,80}$"
              },
              "references": {
                "type": "array",
                "items": {
                  "type": "string",
                  "pattern": "^/(objects|deliveries|effects)/[0-9]+$"
                },
                "minItems": 1
              }
            },
            "required": [
              "code",
              "object_id",
              "references"
            ]
          }
        },
        "excluded_after_cutoff_references": {
          "type": "array",
          "items": {
            "type": "string",
            "pattern": "^/(objects|deliveries|effects)/[0-9]+$"
          },
          "maxItems": 200
        },
        "completeness_declarations": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "deliveries_complete": {
              "type": "boolean"
            },
            "effects_complete": {
              "type": "boolean"
            }
          },
          "required": [
            "deliveries_complete",
            "effects_complete"
          ]
        },
        "limitations": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "minItems": 4,
          "maxItems": 4
        }
      },
      "required": [
        "schema_version",
        "request_sha256",
        "status",
        "cutoff_utc",
        "objects",
        "findings",
        "excluded_after_cutoff_references",
        "completeness_declarations",
        "limitations"
      ]
    },
    "synthetic_regression_pattern": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "synthetic": {
          "const": true
        },
        "marker": {
          "const": "synthetic-not-customer-evidence"
        },
        "codes": {
          "type": "array",
          "items": {
            "enum": [
              "conflicting_supplied_snapshots",
              "duplicate_delivery_observed",
              "ineligible_by_supplied_policy",
              "insufficient_effect_observation",
              "no_recorded_effect_by_cutoff",
              "no_recorded_successful_effect_by_cutoff",
              "one_recorded_successful_effect",
              "pending_before_deadline",
              "potential_duplicate_effect",
              "unresolved_eligibility",
              "unresolved_event_reference"
            ]
          },
          "uniqueItems": true
        }
      },
      "required": [
        "synthetic",
        "marker",
        "codes"
      ]
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "report_id": {
      "type": "string",
      "pattern": "^[a-f0-9]{64}$"
    }
  },
  "required": [
    "schema_version",
    "run_id",
    "request_id",
    "request_sha256",
    "body_sha256",
    "result_status",
    "billable",
    "proof",
    "synthetic_regression_pattern",
    "limitations",
    "report_id"
  ],
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Hosted incident report v1",
  "description": "Original run report. body_sha256 hashes exact incidentJson UTF-8 bytes; request_sha256 hashes canonical {requestId,body_sha256,proof}. report_id hashes the canonical wrapper excluding report_id. The core proof.request_sha256 hashes canonical normalized incident. Synthetic pattern codes are sorted unique finding/disposition assertions; they do not execute a handler or replay events."
}
```

</details>

<details>
<summary>Original OUTPUT completion receipt</summary>

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "status": {
      "const": "COMPLETE"
    },
    "report": {
      "$ref": "report.schema.json"
    },
    "billing": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "event": {
          "const": "incident-report"
        },
        "confirmed_event_count": {
          "const": 1
        },
        "event_price_usd": {
          "const": "1.00"
        },
        "product_event_usd": {
          "const": "1.00"
        },
        "scope": {
          "type": "string"
        }
      },
      "required": [
        "event",
        "confirmed_event_count",
        "event_price_usd",
        "product_event_usd",
        "scope"
      ]
    },
    "recovery": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "run_id": {
          "type": "string",
          "pattern": "^[A-Za-z0-9_-]{1,100}$"
        },
        "record_key": {
          "const": "OUTPUT"
        },
        "instruction": {
          "type": "string"
        }
      },
      "required": [
        "run_id",
        "record_key",
        "instruction"
      ]
    }
  },
  "required": [
    "status",
    "report",
    "billing",
    "recovery"
  ],
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Hosted incident completion receipt v1"
}
```

</details>
