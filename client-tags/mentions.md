---
title: "`mentions` client tag"
layout: spec
work-in-progress: true
copyrights:
  -
    name: "meri 'furudean'"
    period: "2026"
    email: "meri@himawari.fun"
---

## Notes for implementing work-in-progress version

This is a work-in-progress specification.

Software implementing this work-in-progress specification MUST NOT use the
unprefixed `+mentions` tag name. Instead, implementations SHOULD use the
`+draft/mentions` tag name to be interoperable with other software implementing
a compatible work-in-progress version.

The final version of the specification will use an unprefixed tag name.

## Introduction

This specification defines a client-only message tag that lets the sender of a
message state which users the message is intended to mention.

## Motivation

Writing a user's nickname is a common way to get their attention, and clients
often respond by highlighting the message and notifying that user. To do so,
clients search the message text for the user's nickname and have to guess what
the sender intended, which is difficult given the ambiguity of written text.
Additionally, users with nicknames that are common words receive frequent
unwanted highlights, and users who want to talk about someone without notifying
them have resorted to workarounds such as inserting zero-width characters into
the nickname.

The sender is the only party that knows whether a nickname was meant as a
mention. The tag described in this document lets the sender communicate that
intent alongside the message.

## Architecture

### Dependencies

Clients wishing to use this tag MUST negotiate the [`message-tags`][tags]
capability with the server.

### Format

The mentions tag is sent by a client with the client-only prefix `+`. Its value
is either empty, which indicates that the message has no mentions, or a comma
(`,`) (0x2C) separated list of one or more mentions:

    +draft/mentions[=<nick>[,<nick>]*]

Clients implementing this specification MUST attach the mentions tag to every
`PRIVMSG` and `NOTICE` they send, including those without any mentions listed.

A message mentions each user whose nickname equals a listed `<nick>` using the
casemapping in use on the server. Receivers SHOULD treat a repeated nick as a
single mention.

In a mention, an at sign (`@`) (0x40) and any text following it are reserved for
future use. Senders MUST NOT include them. Receivers MUST remove them and treat
the remaining text as `<nick>`.

Mentions beginning with a dollar sign (`$`) (0x24) are reserved for future use.
Senders MUST NOT send these mentions. Receivers MUST ignore them entirely.

## Client implementation considerations

This section is non-normative.

A message with no `+draft/mentions` tag present carries no information about
user intent, and was sent from a client that does not support this
specification. In these cases, clients can fall back to searching the message
body for a nick to determine whether a message highlights or notifies it.

A listed nickname does not have to appear in the message body, so it may be
useful to also show a hint alongside the message, such as a pill at its start.

`<nick>` is the nickname at the time the message was sent. When evaluating older
messages, such as from history, clients that know the user's nickname at that
time can compare against it instead.

## Examples

This section is non-normative.

A message that mentions only alice:

    C: @+draft/mentions=alice PRIVMSG #channel :alice: did bob see this?

A message that mentions multiple users:

    C: @+draft/mentions=alice,carol PRIVMSG #channel :alice: did bob and carol see this?

A message that explicitly lists no mentions:

    C: @+draft/mentions PRIVMSG #channel :i was talking to bob earlier

A reply that mentions `alice` without the nickname present in the message body:

    C: @+reply=123;+draft/mentions=alice PRIVMSG #channel :sounds good to me

[tags]: ../extensions/message-tags.html
