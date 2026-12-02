# Earmark / Mango maintenance patches

Based on upstream AMSMB2 4.0.3. This fork keeps the upstream license and API.

## 4.0.4: callback storage outlives timeout cleanup

A network timeout returned from `wait_for_reply` while libsmb2 still retained a pointer
to callback state on the Swift stack. Servicing a delayed response during reconnect
then crashed in `SMB2Client.generic_handler`.

Keep the callback pointer valid throughout the wait and destroy a failed context before
that scope exits. The next `connectShare` creates a fresh connection. Successful requests
and SMB error replies keep their existing behavior.

`TimeoutRecoveryTests` reproduces the old crash with a disposable Docker SMB fixture,
then verifies reconnect, directory listing and ranged reads after both echo and file-open
timeouts. Debug and optimized builds exercise the same lifetime rules.

The opt-in fixture listens at localhost:1446, share `qa`, test login `qa` / `fixture-only`,
and contains `AudioMoved/Network Endurance.wav` (any valid WAV). Mount generated files
read-only. Name the disposable container `library-endurance-qa-smb` and run:

```
SMB_TIMEOUT_TEST_CONTAINER=library-endurance-qa-smb swift test --filter TimeoutRecoveryTests
SMB_TIMEOUT_TEST_CONTAINER=library-endurance-qa-smb swift test -c release --filter TimeoutRecoveryTests
```

The tests pause and unpause only a container explicitly named with the
`library-endurance-qa-` prefix. Do not point them at a server used for other work.

## 4.0.5: guest shares with a blank login

A share that only allows guests could not be opened with a blank user and password. The
case that found it is a TP-Link BE9300 router sharing its USB disk over SMB 3.1.1; Finder
mounts it as Guest. `SMB2Client.password` handed libsmb2 an empty string rather than NULL,
so libsmb2 ran a full NTLMv2 exchange with an empty password and derived a non-zero session
key from it. The server took the session as a guest (`SMB2_SESSION_FLAG_IS_GUEST`), and the
key it holds for that session is not the one the client derived. On 3.1.1 libsmb2 always
signs TREE_CONNECT, so the server could not verify the request and refused every tree
connect, `IPC$` included, with STATUS_ACCESS_DENIED. User "" and "guest" failed alike, and
so did no credential at all, which AMSMB2 sends as "guest".

An empty password now reaches libsmb2 as NULL, as upstream does since 497ce6e ("fix: empty
password handling", Amir Abbas Mousavian). libsmb2 then sends an anonymous NTLMSSP
authenticate message, its session key stays all zeros, and the signed TREE_CONNECT is
accepted. Only that line is taken from 497ce6e; its `deinit`, `disconnect()`, manifest and
libsmb2 changes are not needed for this. `deinit` already copes with a destroyed context.

The failure also reached callers as "Error code 1: " (EPERM, no text), as did every failure
the server reported while connecting. libsmb2 closes the socket before it reports a failed
connect, and `generic_handler` dropped every callback that arrived after the socket closed.
The next read of the closed socket then failed with EBADF, `service` destroyed the context,
and the error was built after that, from an empty message. `generic_handler` now keeps a
negative status that arrives after the close, with libsmb2's message, and `wait_for_reply`
returns that instead of the read error. A share name the server doesn't have now throws
ENOENT "Tree Connect failed with (0xc00000cc) STATUS_BAD_NETWORK_NAME.", and a tree connect
the server refuses throws EACCES "Tree Connect failed with (0xc0000022)
STATUS_ACCESS_DENIED.". Callbacks from `smb2_destroy_context` arrive as SHUTDOWN (-1) or,
for a cancelled socket connect, as a positive status. Those are still ignored, so teardown
touches no callback storage it didn't touch before. The callbacks that are now kept run
inside `smb2_service` during `wait_for_reply`, while that storage is alive. A refused TCP
connection still reads "Error code 1: ": macOS reports it as POLLHUP, and no request
failure is reported before teardown.

Tested by hand against the router above, read only: with a blank login, with "guest" and an
empty password, and with no credential at all, `connectShare`, a directory listing, a 4 KB
ranged read and `listShares()` all succeed. On 4.0.4 each of those failed with "Error code
1: ". A share name the router doesn't have, and a made-up user with a password (still a
guest session with a derived key), now fail with the ENOENT and EACCES errors above; 4.0.4
gave "Error code 1: " for both. The same checks pass in a release build and in a debug
build under AddressSanitizer. There is no automated test yet: no disposable Samba fixture
has been confirmed to reproduce the failure on 4.0.4.
