# Android ARM64 LAN suitability notes

Reviewed at Goldberg revision `e7d3b8ea26291f4a30944f2d6e7c2586218c7697`.
This is an integration assessment for the AoE2HD recomp project; no emulator
behavior is changed by this note.

## LAN layers in this source tree

- `dll/network.cpp` discovers IPv4 subnet broadcasts, sends UDP announcements,
  and creates TCP/UDP peer connections. It owns message delivery, reliability,
  retries, and connection state.
- `dll/steam_matchmaking.cpp` implements lobby records, search callbacks,
  create/join, member data, and lobby messages on top of that network object.
- `dll/steam_networking.cpp` exposes the P2P API backed by the internal network
  object. That API accepts Steam IDs and routes messages through Goldberg's
  identity/session model; it is not a neutral socket interface.

## Android ARM64 assessment

The project CMake chooses Windows or Unix target names and uses the Unix branch
on non-Apple Unix-like systems. This source selection does not demonstrate an
Android NDK build. The shared library also depends on protobuf, socket APIs,
interface enumeration, configuration storage, and broad Steam interface
implementation. A native ARM64 build needs a dedicated NDK build/test and
Android multicast handling. Eendor's documented guest-module method instead
lifts a Windows x86 DLL into ARM64; it still requires compatible guest imports
and does not make Goldberg's Steam results ownership-valid.

## Ownership boundary

`SteamAPI_RestartAppIfNecessary` in `dll/dll.cpp` documents launch-through-Steam
semantics but its implementation returns `false`; `SteamAPI_Init` constructs the
local emulator client and returns `true`. These functions are emulator behavior,
not Steam entitlement checks. They must not be surfaced as proof that the player
owns the game. Any future LAN-only reuse must preserve a separate verified
ownership/session gate and must not fake auth tickets, app ownership, or user
authentication.

The AoE2HD project currently implements an identity-free UDP multicast beacon
outside this repository. That discovery primitive does not call Goldberg APIs,
create Steam IDs, open lobbies, or forward game traffic. This fork remains an
upstream-compatible source evaluation at this revision; it is not currently
linked into the Android application.

License: this repository is distributed under LGPL-3.0; see `LICENSE` and
`CREDITS.md` for upstream and third-party notices. Any code reuse must retain
the applicable notices and comply with LGPL source/relinking requirements.
