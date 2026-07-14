# Dynamic Data Conventions

Content is delivered as JMS `MapMessage`s. This page explains how to interpret them: the message types, the state of a data stream, and the header properties that carry both. It is the companion reference to [[JMS Application Development|Develop-JMS]].

**Audience:** developers processing content in a JMS (or JDBC) application.

The `com.metafluent.jms.common.DynamicDataConventions` class defines every property name and type code described here; applications use those constants rather than literal strings or numbers.

---

## Map messages and data streams

Content arrives as JMS `MapMessage`s. Each message carries standard and MetaFluent-specific **properties** (in the JMS header) and a **map of named fields** (the data). Fields have primitive types - `double`, `long`, `String`, `boolean`, and so on - and an application reads them by iterating the map or accessing fields by name.

A **data stream** is the sequence of messages for one unit of content delivered to one subscriber. Each stream has an independent lifecycle and state. An application that subscribes to several topics receives several streams, each with its own state.

---

## Message types

Every message carries its type in the `JMS_METAFLUENT_MSG_TYPE` property. An application reads it and dispatches (as `SimpleSubscriber` does):

| Type | Meaning |
|------|---------|
| **IMAGE** | The complete set of initial field values for a stream, sent when the subscription is established. May also carry a data-condition indication. |
| **UPDATE** | A change arising from market activity; carries the subset of fields that changed. |
| **CORRECTION** | A change not arising from market activity. |
| **RESET** | A change from administrative activity - for example the daily close, which supplies new summary values and resets accumulators such as daily volume. |
| **STATUS** | A change in the data condition or stream state (see below). Carries no field data. |
| **STREAM_UPDATE** | On a multi-stream topic, signals a new stream or a change in ordering. Carries no field data; apply these in the order received. |

`UPDATE`, `CORRECTION`, and `RESET` never change a stream's state.

---

## Stream state

A stream's state is carried in the `JMS_METAFLUENT_STATE` property. It is optional; if absent, assume `OK`.

| State | Meaning |
|-------|---------|
| **OK** | The data for this stream is current. |
| **STALE** | The data is suspect (for example, the source has disconnected). The provider will try to recover the stream with a fresh image - **do not re-subscribe**. |
| **DENIED** | The requester is not entitled to the content. It can arrive on the initial request or later (entitlements changed). For a single-stream topic, close the subscription. |
| **INVALID** | The request is erroneous and can never be satisfied. Do not resubmit it. |
| **CLOSED** | The stream has been closed. It may become available later, so re-opening it at some later time is reasonable. |

Rules that always hold:

- On a stream that delivers an image, the image always arrives before any update.
- Updates may arrive on a stale stream.
- `JMS_METAFLUENT_TEXT` carries human-readable information about a status. Display it, but do not parse it as the basis for a decision - act on the state code.

---

## Header properties

| Property | Type | Purpose |
|----------|------|---------|
| `JMS_METAFLUENT_MSG_TYPE` | byte | The message type (above). Present on every content message. |
| `JMS_METAFLUENT_STATE` | byte | The stream state (above). Optional; absent means `OK`. |
| `JMS_METAFLUENT_TEXT` | String | Informational text about a status. May be empty but is never null. |
| `JMS_METAFLUENT_ID` | long | Identifies a stream within a multi-stream topic. Single-stream topics omit it. Treat the value as opaque. |
| `JMS_METAFLUENT_NEXT_ID` | long | In an ordered collection, the next stream's id (`-1` if last). Present only in `STREAM_UPDATE`. |
| `JMS_METAFLUENT_PREV_ID` | long | In an ordered collection, the previous stream's id (`-1` if first). Present only in `STREAM_UPDATE`. |
| `JMS_METAFLUENT_SYNC` | boolean | Appears once per multi-stream subscription, on a collection-level status message, to signal the collection is complete. |

---

## Multi-stream topics

A **multi-stream topic** delivers several data streams over a single subscription - a collection such as a portfolio, a yield curve, an order book, or the result of a query. Conceptually the streams are the rows of a table. Each stream still follows the state model independently.

Collections may be unordered or ordered. For an ordered collection, `STREAM_UPDATE` messages carry `JMS_METAFLUENT_NEXT_ID` / `JMS_METAFLUENT_PREV_ID` so the application can maintain the ordering, and `JMS_METAFLUENT_SYNC` marks the point at which the initial collection is complete. Each stream is identified by `JMS_METAFLUENT_ID`.

---

## Where to go next

- [[JMS Application Development|Develop-JMS]] - subscribing, contexts, and selectors.
- [[Glossary]] - definitions of the terms used here.
