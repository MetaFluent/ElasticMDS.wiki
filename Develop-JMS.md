# JMS Application Development

This guide shows how to build a JMS application that subscribes to content from Elastic MDS. Elastic MDS is a JMS provider: you use the standard `javax.jms` API, and the MetaFluent provider supplies the connection factory, connection, session, and subscriptions.

**Audience:** Java developers (the same model applies to the .NET and C bindings). No prior MetaFluent knowledge assumed.

Applications written for MetaFluent v5 run unchanged - see [Compatibility with v5](#compatibility-with-v5).

---

## The SDK

The provider and the example applications ship in the **MetaFluent JMS SDK** (`jms-sdk`). Clone the `stable` branch:

```
git clone --depth 1 -b stable git@github.com:MetaFluent/jms-sdk.git
```

It contains:

- `lib/metafluent.jms.jar` - the JMS provider. Add this one jar to your classpath to build against Elastic MDS. (It includes the `javax.jms` and `jakarta.jms` interfaces, so you do not need a separate JMS API jar.)
- `examples/src/...` - the source for the example applications, including `SimpleSubscriber`.
- `bin/*.jar` - the examples prebuilt, so you can run them without building.

---

## A first subscription

`SimpleSubscriber` (in the SDK) is a complete, console-based subscriber. Its structure is the standard JMS pattern:

1. Create a `TopicConnectionFactory` from the MetaFluent provider, given the address of the session server.
2. Set the **context** the session will use (see [Addressing content](#addressing-content-contexts-and-topic-names)).
3. Create a `TopicConnection` and a `TopicSession`.
4. For each topic, create a `Topic` and a `TopicSubscriber`, and register a `MessageListener`.
5. Start the connection.

Run the prebuilt subscriber against a running deployment (the [[Quick Start|Quick-Start]] brings one up), subscribing to one instrument:

```
java -cp "bin/SimpleSubscriberApplication.jar:lib/*" \
     com.metafluent.examples.simplesub.SimpleSubscriber \
     -connect localhost:8900 -context com.metafluent.jms_context.mds RDF.VOD.L
```

The subscriber prints an `Image:` line (the initial field values) followed by `UPDATE:` lines as the values change. Read `SimpleSubscriber.java` for the full, commented source.

---

## Addressing content: contexts and topic names

An application names the content it wants with a JMS **topic**. How a topic name is interpreted is decided by the **context** the application selects - the value passed as `-context` (or set as the `com.metafluent.jms.client.Properties.ContextName` system property). The context you choose selects the topic-naming convention.

There are two conventions.

### The v5 convention (default, compatible)

Pass `com.metafluent.jms_context.mds` (or leave the context unset - the provider's built-in default is `com.metafluent.jms_context.mds-2`). Topic names use the v5 `feed.symbol` form, and the `Quotes` schema is implied:

| Topic | Resolves to |
|-------|-------------|
| `RDF.VOD.L` | schema `Quotes`, feed `RDF`, key `VOD.L` |
| `chain.RDF.0#.FTSE` | schema `Chains`, feed `RDF`, chain `0#.FTSE` |

This is exactly the v5 grammar. Existing applications keep working with no change.

### The MarketData convention (explicit, generic)

Pass `MarketData-6.0.0`. Topic names are schema-qualified - you name the schema explicitly - in exchange for the full generic addressing model:

| Topic | Resolves to |
|-------|-------------|
| `Quotes.RDF.VOD.L` | schema `Quotes`, table `RDF`, key `VOD.L` |
| `Chains.RDF.0#.FTSE` | schema `Chains`, table `RDF`, chain `0#.FTSE` |
| `Quotes.RDF.?KEY_=VOD.L,BT.A,BARC.L` | one subscription covering several keys (multi-stream) |

Under this convention you can address arbitrary schemas, tables, and views - not only `Quotes` and `Chains` - and subscribe to several keys in one topic.

> **Note.** The bare-feed shorthand (`RDF.VOD.L`, `chain.RDF.0#.FTSE`) is understood **only** under the v5 convention. Under `MarketData-6.0.0` you must write the schema-qualified form (`Quotes.RDF.VOD.L`); the bare form would be read as `schema.table.key` and would not name the same content.

---

## Selectors

A subscription can carry a **selector** that controls what you receive - selecting or renaming fields, computing derived fields, and controlling update delivery (for example, conflating updates on a timer). The selector is passed when the subscriber is created (the `-selector` option in `SimpleSubscriber`, for example `-selector "BID, ASK"` to receive just those fields).

Selectors work the same way under either context convention, so a v5 application on the `com.metafluent.jms_context.mds` context can use them without moving to the MarketData convention.

---

## Message types

Content is delivered as JMS `MapMessage`s. Each message carries a type, which the application reads from a message property and dispatches on (as `SimpleSubscriber` does):

- **Image** - the initial, complete set of field values for a topic, sent when the subscription is established.
- **Update** - a subsequent change to one or more field values.
- **Status** - a change in the state of the data stream: `OK`, `STALE` (the source may be disconnected), `CLOSED`, `DENIED` (not entitled), or `INVALID` (the request could not be satisfied).

The `com.metafluent.jms.common.DynamicDataConventions` class defines the property names and type codes.

---

## Compatibility with v5

Applications written for MetaFluent v5 run unchanged. Keep passing the `com.metafluent.jms_context.mds` context (or leave it unset) and the v5 `feed.symbol` topic grammar applies exactly as before. There is one parser, and the v5 grammar is a strict part of it - it does not drift.

What v6 adds is available on your terms:

- **Selectors** work with the v5 context, so you can adopt them without changing anything else.
- The **MarketData convention** is an explicit opt-in for schema-qualified, generic addressing (arbitrary schemas, tables, views, and multi-key subscriptions).

---

## Where to go next

- [[Architecture: Basics|Architecture-Basics]] - the model behind the API.
- [[Glossary]] - definitions of the terms used here.
- [[JDBC Application Development|Develop-JDBC]] - query the same content over JDBC.
