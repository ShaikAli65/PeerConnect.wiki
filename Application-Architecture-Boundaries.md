# Application Architecture Boundaries

This page defines the boundaries used when writing PeerConnect application code. The goal is to keep networking, transfer orchestration, user interaction, and UI delivery independent enough that each part can change without pulling the others with it.

## Core Rule

Core code must not know about the web UI or the frontend.

Code in `src/core`, `src/managers`, `src/net`, and `src/transfers` should not import `webpage`, `WebFrontend`, `DataWeaver`, websocket classes, or UI event codecs. UI-specific translation belongs in `src/conduit`.

## Main Boundaries

### Protocol and I/O

`src/net` owns low-level networking: sockets, connections, datagram transport, connection routing, and request dispatching.

`src/transfers` owns transfer protocols: sender/receiver handles, file metadata exchange, chunking, directory transfer protocol, big-file transfer mechanics, and transfer states.

These layers should not ask users questions, persist user choices, or publish UI messages.

### Application Services

`src/managers` coordinates application workflows.

Examples:

- `ConnectionManager` routes accepted connections to registered handlers.
- `TransferManager` creates transfer handles, attaches connections, runs transfer lifecycle, and updates transfer bookkeeping.

Managers may depend on application-level ports such as `UserPrompts`, `TransferEvents`, or `AppEventsBus` adapters. They should not depend on a frontend implementation.

### Application Events

`src/core/app_events.py` is the one-way event bus for application facts.

Use it when something happened, like:

- peer status changed
- transfer updates

Events are facts, not commands and not prompts. Publishing an event must not require an immediate response from the UI.

### User Prompts

`src/core/user_prompts.py` defines request/response interactions with the user.

Use `UserPrompts` when core logic needs an answer before it can continue:

Current usage:
- discovery needs a peer host/name
- incoming transfer needs accept/reject

Do not model prompts as normal app events unless the event bus grows explicit request/reply semantics with correlation IDs, timeout handling, cancellation, and exactly-one response ownership.

### Conduit Layer

`src/conduit` is the UI boundary.

It is responsible for:

- converting app events into UI notifications
- sending prompts to the frontend and decoding replies
- adapting typed UI events to websocket messages
- keeping UI transport details out of core code

`WebUserPrompts` is a conduit implementation of `UserPrompts`. It may use `frontend.send_prompt_and_get_response(...)`.

`app_event_subs.py` subscribes to app events and forwards them to the frontend.

## Event vs Prompt Decision

Use this rule:

| Need | Use |
| --- | --- |
| Announce that something happened | `AppEventsBus.publish(...)` |
| UI may display/update state but no answer is needed | App event + conduit subscriber |
| Core must wait for user input | `UserPrompts` |

## Contributor Guidelines

- Recommended not to import `src.conduit.webpage` from core or managers.
- Add new UI notifications as app events first, then map them in `src/conduit/app_event_subs.py`.
- Add new user questions to `UserPrompts`, then implement them in the conduit layer.
- Keep app events small and serializable enough to translate cleanly into UI events.

## Extensions
App event bus is also useful if there is a scope for extensions in PeerConnect, this provides a 
powerful and flexible way to let extensions respond to application events.
