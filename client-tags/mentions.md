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
message state which users the message is intended to mention, and where in the
message body each mention is.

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

    +draft/mentions[=<mention>[,<mention>]*]

    <mention>  ::= <start> '-' <end> ':' <nick>
    <start>    ::= <sequence of one or more ascii digits>
    <end>      ::= <sequence of one or more ascii digits>

`<start>` and `<end>` are zero-based byte offsets into the message body (the
last parameter of the `PRIVMSG` or `NOTICE`), with `<start>` inclusive and
`<end>` exclusive. For a [`multiline`][multiline] batch, the message body is its
combined message value.

`<nick>` is the nickname being mentioned, which need not match the text covered
by the mention. It is everything following the first colon (`:`) (0x3A) of the
mention. A mention refers to the user whose nickname equals `<nick>` using the
casemapping in use on the server.

Mentions MUST be listed in ascending order and MUST NOT overlap. For each
mention, `<start>` MUST be less than `<end>`, and `<end>` MUST NOT exceed the
length of the message body in bytes. Clients MUST ignore a mentions tag that
does not meet these requirements.

Clients implementing this specification SHOULD attach the mentions tag to every
`PRIVMSG` and `NOTICE` they send, including those without any mentions attached.

Clients that modify the message body before relaying it, such as bridges, MUST
either remove the mentions tag or recompute `<start>` and `<end>` against the
modified message body.

## Client implementation considerations

This section is non-normative.

Some programming languages index decoded strings by UTF-16 code units or code
points. Clients may need to convert `<start>` and `<end>` before using them on
decoded strings.

Clients can use the mentions tag in place of searching the message body for the
user's nickname to determine whether to highlight a message. If the tag is
absent on a message, it means the sender's client does not support `mentions`,
and searching the message body may remain a suitable way to determine what to
highlight.

`<nick>` is the nickname at the time the message was sent. When evaluating older
messages, such as from history, clients that know the user's nickname at that
time can compare against it instead.

Clients that keep their own message logs can store the tag alongside each
message, together with the message body as received, so that mentions are
evaluated and displayed the same way when the log is read back.

## Examples

This section is non-normative.

A message that mentions `alice`, and not `bob`:

    C: @+draft/mentions=0-5:alice PRIVMSG #channel :alice: did bob see this?

A message without any mentions attached, even though it contains `bob`:

    C: @+draft/mentions PRIVMSG #channel :i was talking to bob earlier

`13-18` covers bytes in the message body. Counted in code points, it would be
`11-16`, because the apostrophe (U+2019) is three bytes:

    C: @+draft/mentions=13-18:alice PRIVMSG #channel :isn’t sure alice saw this

For a multiline batch, offsets are into the combined message value, `i made way
too much curry again\n@alice want some?`:

    C: @+draft/mentions=33-38:alice BATCH +1 draft/multiline #channel
    C: @batch=1 PRIVMSG #channel :i made way too much curry again
    C: @batch=1 PRIVMSG #channel :@alice want some?
    C: BATCH -1

[tags]: ../extensions/message-tags.html
[multiline]: ../extensions/multiline.html
