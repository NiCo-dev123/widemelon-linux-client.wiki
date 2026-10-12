[WideMelon DS](https://github.com/pruefsumme/widemelon) uses the websocket protocol to receive button inputs from the client.
The client is first authenticated with a code and the connection is created.

1. Connect to `ws://HOST_IP:PORT/bridge
2. Use the correct HTTP origin during the handshake
3. Authenticate :

```
{"v":2,"type":"auth","credential":"SECRET_CODE"}
```

4. Send commands :

```
{
  "v": 2,
  "type": "input",
  "seq": 1,
  "buttons": 1,
  "hotkeys": 0,
  "touch": {"active": false, "x": 0, "y": 0}
}
```

# Websocket connection

The WebSocket server listens on the same host and TCP port as the HTTP server.
The client must be on the selected private subnet; WideMelon accepts one paired
client at a time.

1. Open a WebSocket connection to `ws://HOST_IP:PORT/bridge`.
2. Send an HTTP `Origin` header equal to `http://HOST_IP:PORT` during the
   WebSocket handshake. WideMelon rejects another origin.
3. Send this text WebSocket message after the socket opens:

   ```json
   { "v": 2, "type": "auth", "credential": "SECRET_CODE" }
   ```

   `SECRET_CODE` is either the session secret contained in the QR-code URL or
   the ten-digit pairing code displayed by WideMelon. It is regenerated when
   the server starts or when pairing is revoked.

4. Wait for the text `hello` response before sending input. It confirms that
   authentication succeeded and contains the active controller layout.

   ```json
   {"v":2,"type":"hello","width":256,"height":192,"fps":30,"layout":{...}}
   ```

5. Send `input` messages as text WebSocket frames. Each message is a complete
   input snapshot, not a press/release event. Increment `seq` for every input
   message, starting at `1` for each new connection.

The client should send the current snapshot whenever a button changes and at
least once every 200 ms while connected. WideMelon releases remote inputs after
one second without an input snapshot.

The server also sends `ping` messages. Reply with the supplied value:

```json
{"v":2,"type":"pong","sent":PING_SENT_VALUE}
```

The current bridge also streams binary JPEG frames. An input-only client must
read them and reply with `frameAck` using the frame sequence from byte offsets
4--7 of the little-endian frame header, otherwise WideMelon eventually closes
the stalled connection.

# Button mapping

`buttons` is an unsigned 12-bit bitmask. Set a bit to `1` when that DS button
is pressed; combine simultaneous presses with bitwise OR. Set `buttons` to `0`
to release every DS button.

| DS button | Bit | Decimal value | Hex value |
| --------- | --: | ------------: | --------: |
| A         |   0 |             1 |   `0x001` |
| B         |   1 |             2 |   `0x002` |
| Select    |   2 |             4 |   `0x004` |
| Start     |   3 |             8 |   `0x008` |
| Right     |   4 |            16 |   `0x010` |
| Left      |   5 |            32 |   `0x020` |
| Up        |   6 |            64 |   `0x040` |
| Down      |   7 |           128 |   `0x080` |
| R         |   8 |           256 |   `0x100` |
| L         |   9 |           512 |   `0x200` |
| X         |  10 |          1024 |   `0x400` |
| Y         |  11 |          2048 |   `0x800` |

For example, A + Right is `buttons: 17` (`0x001 | 0x010`).

```json
{
  "v": 2,
  "type": "input",
  "seq": 12,
  "buttons": 17,
  "hotkeys": 0,
  "touch": { "active": false, "x": 0, "y": 0 }
}
```

`hotkeys` is a separate bitmask for emulator actions and should be `0` for the
initial controller client. `touch` must always be present; leave it inactive
until touchscreen support is implemented. When used, `x` is from 0 to 255 and
`y` is from 0 to 191.

# Touchscreen input

After the WebSocket handshake and the `hello` response, send a complete `input`
snapshot whenever the stylus moves, is pressed, or is released.

```json
{
  "v": 2,
  "type": "input",
  "seq": 12,
  "buttons": 0,
  "hotkeys": 0,
  "touch": { "active": true, "x": 128, "y": 96 }
}
```

- `touch.active`: `true` while the stylus is pressed; `false` to release it.
- `touch.x`: integer from `0` to `255`.
- `touch.y`: integer from `0` to `191`.
- `seq`: increment for every snapshot, including stylus movements.

To move the cursor without touching the screen, keep `active` set to `false`
and provide its current `x` and `y` coordinates.

```json
{
  "v": 2,
  "type": "input",
  "seq": 13,
  "buttons": 0,
  "hotkeys": 0,
  "touch": { "active": false, "x": 128, "y": 96 }
}
```

# Streaming the bottom screen output

To send the output of the bottom screen to the client, the host uses a websocket connection.
30 times per second, a jpeg (256\*192px) of the bottom screen is parsed and sent to the client. The client can then decode every picture as they arrive. A connection drop or a missing jpeg will not block the stream.

## Websocket parsing

Server \u2192 client: binary WebSocket frame

| Bytes   | Content                                                   |
| ------- | --------------------------------------------------------- |
| `0-3`   | `WMF2`                                                    |
| `4-7`   | frame sequence, `uint32` little-endian                    |
| `8-15`  | capture timestamp in microseconds, `uint64` little-endian |
| `16-17` | width, `uint16` little-endian: `256`                      |
| `18-19` | height, `uint16` little-endian: `192`                     |
| `20`    | image format: `1` (JPEG)                                  |
| `21-23` | `0x00 0x00 0x00`                                          |
| `24+`   | JPEG payload                                              |

## Client reply

Client \u2192 server: text WebSocket frame

```json
{"v":2,"type":"frameAck","seq":FRAME_SEQUENCE,"decodeMs":DECODE_TIME_MS}
```

If JPEG decoding fails:

```json
{"v":2,"type":"frameAck","seq":FRAME_SEQUENCE}
```
