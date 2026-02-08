# WebSockets — The Complete Guide: From Polling Hell to Full-Duplex Freedom

> [!NOTE]
> **Note on Resources**: The diagrams featured in this post were sourced from the excellent tutorials at **JavaScript Mastery**. These insights began as personal notes from their course, which I have since enhanced with additional research and organized using AI to ensure the best possible reading experience.

**Picture this**: You're at your favorite pizza place, stomach growling, staring at the kitchen door. In the classic HTTP world, you have only one way to know if your pizza is ready — keep bothering the waiter:

- “Is it done yet?”
- “No.”
- “What about now?”
- “No.”

This endless asking is **polling** — the default for early "real-time" web apps. Your browser pings the server every few seconds hoping for news.

**It's incredibly wasteful.**

Each poll carries a heavy HTTP request stuffed with headers (cookies, user-agent, accept rules, cache directives…), yet most responses are tiny "not yet" or empty.

<img src="public/polling.png"/>

Look at that diagram — huge overhead chasing almost no payload.

HTTP shines as a **request-response** protocol: perfect for loading pages, REST APIs, file downloads — ask once, get a full answer.

But for fast, ongoing conversations? It's painful.

Apps like Slack, Discord, Figma, Notion, multiplayer games, live tickers feel magical because they **don't poll**. They hold **one open connection** alive.

<img src="public/open-connection.png"/>

They achieve this via a **protocol upgrade**.

A **protocol** is simply the rulebook two computers follow to communicate.

<img src="public/protocol.png"/>

HTTP is strictly request-response.

<img src="public/request-response.png"/>

- Excellent for websites and APIs.
- Terrible for rapid two-way chatter.

Real-time needs a **permanent, bidirectional** pipe where either side can speak anytime — no asking permission first.

That's **full-duplex**.

<img src="public/permenent-two-connection.png"/>

Enter **WebSockets**.

The connection stays open. Client and server push messages freely. Server pushes typing indicators, live comments, player positions, notifications — instantly.

### Wait — isn't an always-open connection expensive?

Surprisingly, **WebSockets beat polling** in cost and efficiency.

Polling repeats massive headers endlessly.

<img src="public/large-http-headers-every-request.png"/>

WebSockets? After setup, messages are tiny — no header tax.

<img src="public/websocket-vs-polling-payload.png"/>

Servers love it too: spinning up/tearing down thousands of HTTP connections is CPU-heavy. Idle-but-alive WebSockets are cheap.

<img src="public/effeciency-websocket-vs-polling.png"/>

Mobile? Polling hammers battery by waking the radio repeatedly. One steady connection is far kinder.

<img src="public/ws-effecient-for-mobile.png"/>

**Verdict: WebSockets > Polling** — lower bandwidth, CPU, battery, latency.

**Quick Summary – The Real-Time Shift**

- Polling = wasteful header spam + constant asks
- HTTP = one-shot request-response (great for static content)
- WebSockets = persistent full-duplex tunnel → instant bidirectional pushes
- Wins: efficiency, battery, server load, real-time feel
- Always prefer WebSockets for two-way real-time

## The WebSocket Handshake — Where the Magic Begins

Every WebSocket starts life as a boring HTTP request — then asks to upgrade.
<img src="public/websocket-handshake.png"/>

The browser sends a GET with upgrade headers:

```http
GET /chat HTTP/1.1
Host: example.com
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: dkahfkdjfahDFwfZQ==
```

Server likes it? Replies:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

**HTTP dies. WebSocket tunnel is born.**

Open, persistent, bidirectional, real-time.

<img src="public/ws-tunnel.png"/>

Naming convention mirrors HTTP:

- `ws://` — plain (dev only — insecure!)
- `wss://` — TLS-encrypted (**production mandatory**)

**Quick Summary – Handshake**

- Starts as HTTP GET + special headers
- Server replies 101 → protocol switch
- Tunnel opens → full-duplex forever
- Use **wss://** in prod (security)

## WebSocket Connection Lifecycle — The Train Ride Analogy

A WebSocket isn't binary (on/off). It's a state machine — like boarding a high-speed train:

- Connect (buy ticket & board)
- Ride (send/receive freely)
- Check passengers (heartbeats)
- Clean exit (graceful close)

<img src="public/ws-life-cycle.png"/>

Four states:

1. **CONNECTING** (0) — Handshake in flight. No sending yet.
2. **OPEN** (1) — Tunnel live. Safe zone.
3. **CLOSING** (2) — Shutdown started. Stop new sends.
4. **CLOSED** (3) — Dead. Reconnect logic here.

Check anytime: `socket.readyState`

### Stateless HTTP vs Stateful WebSocket

HTTP forgets you after each response.

WebSocket keeps your socket reference in server memory → instant pushes possible.

<img src="public/state-http-vs-ws.png"/>

State creates **ghost connections**:

- Wi-Fi dies
- Phone battery drains
- Laptop lid closes
- NAT/firewall timeout

Server holds zombie sockets → memory leak → eventual crash.

**Fix: Heartbeat (Ping/Pong)**

Server pings periodically → client pongs back.  
No pong → close connection.

<img src="public/hearthbeat.png"/>

**Not polling** — tiny frames inside existing tunnel. No headers, no new TCP handshakes. Lighter, cheaper, battery-friendly.

**2025/2026 best practices**:

- Ping every 25–30 s (below typical 60 s idle timeout)
- Pong timeout 3–10 s
- Tolerate 2–3 misses (handles blips)

Many libs (ws, uWebSockets…) support this natively. Avoid relying only on TCP keep-alive — too coarse.

**Quick Summary – Lifecycle & Ghosts**

- States: 0=CONNECTING, 1=OPEN, 2=CLOSING, 3=CLOSED
- Stateful = instant push but risk of ghosts
- Heartbeat = ping → pong → detect dead clients
- Intervals: ping ~30s, timeout ~5–10s, 2–3 misses OK

## Data Transfer — Messages, Not Pages

WebSockets carry **messages**, not HTML.

Two flavors:

1. **Text** (JSON most common) — 99% use cases

   ```js
   socket.send(JSON.stringify({ userId: 42, status: "typing" }));
   ```

   Debug-friendly, perfect for chat, status, events.

2. **Binary** — serious workloads

   Audio chunks, video frames, game deltas, sensor streams, file uploads.

   Use `ArrayBuffer`, `Blob`, `TypedArray`. Smaller/faster than base64 JSON.

**Wire-level typing via opcodes** (4-bit frame labels):

- 0x1 = Text
- 0x2 = Binary
- 0x8 = Close
- 0x9 = Ping
- 0xA = Pong
- 0x0 = Continuation (fragmented messages)

<img src="public/opcode.png"/>

Libraries abstract this — but opcodes explain clean protocol behavior.

**Fragmentation** — big messages split (FIN bit = last chunk). Prevents blocking TCP stream.

**Masking** — client→server frames XOR-masked with 4-byte key (security vs proxy cache poisoning). Server→client unmasked.

**Backpressure** — critical in production

Fast server + slow client = buffer pile-up.

<img src="public/backpressure.png"/>

Monitor `socket.bufferedAmount` (client) or equivalent. High? Throttle sends, drop low-priority messages, notify user.

**Quick Summary – Data Flow**

- Text/JSON default; Binary for media/games
- Opcodes label frame type
- Fragmentation + masking = protocol internals
- Backpressure: watch buffer, throttle when needed

## Browser Client API — The Consumer Side

```js
const socket = new WebSocket("wss://example.com/chat");
```

States via `readyState` constants.

Events (prefer `addEventListener` for multiple handlers):

```js
socket.addEventListener("open", () => {
  console.log("Connected");
  socket.send("Hello server");
});

socket.addEventListener("message", (event) => {
  const data = JSON.parse(event.data); // or handle as binary
  console.log("New data:", data);
});

socket.addEventListener("close", (event) => {
  console.log("Disconnected", event.code, event.reason);
});

socket.addEventListener("error", (event) => {
  console.error("Error", event);
});
```

**addEventListener** vs `onopen = …`: multiple listeners possible (logging, UI, analytics).

**Quick Summary – Client API**

- `new WebSocket(url)`
- Check `readyState` before send
- Events: open, message, close, error
- Prefer addEventListener

## Server Side with `ws` Library (Node.js)

Basic setup:

```bash
npm init -y
npm install ws
```

Production server example (broadcast echo):

```js
import { WebSocketServer, WebSocket } from "ws";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (socket, request) => {
  const ip = request.socket.remoteAddress || "unknown";
  console.log(`Client joined: ${ip}`);

  socket.on("message", (rawData) => {
    const message = rawData.toString();
    console.log("Incoming:", message);

    wss.clients.forEach((client) => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(`Server broadcast: ${message}`);
      }
    });
  });

  socket.on("error", (err) => {
    console.error(`Socket error from ${ip}:`, err.message);
  });

  socket.on("close", () => {
    console.log(`Client disconnected: ${ip}`);
  });
});

console.log("WebSocket server live → ws://localhost:8080");
```

Testing:

- Browser console quick test
- `wscat -c ws://localhost:8080` (npm i -g wscat)
- Full HTML client with UI log

Network tab shows one pending WS connection — the tunnel.

**Quick Summary – Server Basics**

- `WebSocketServer({ port })` or attach to HTTP server
- Events: connection, message, error, close
- `wss.clients` for broadcast
- Always check `readyState === WebSocket.OPEN`

## Message Patterns — Production Design Skill

Raw `socket.send("hi")` = blind packet. Server has no idea what it means.

**Envelope Pattern** — mandatory for real apps

```js
{
  "type": "CHAT_MESSAGE",
  "id": "uuid-1234",
  "payload": { "text": "Hey everyone", "roomId": "general" },
  "metadata": { "sentAt": 1743220000000 }
}
```

Server routes via switch:

```js
socket.on("message", (raw) => {
  let msg;
  try {
    msg = JSON.parse(raw.toString());
  } catch {
    socket.close(1003, "Invalid JSON");
    return;
  }

  switch (msg.type) {
    case "CHAT_MESSAGE":
      handleChatMessage(msg.payload, socket);
      break;
    case "TYPING":
      handleTyping(msg.payload, socket);
      break;
    case "JOIN_ROOM":
      handleJoinRoom(msg.payload, socket);
      break;
    default:
      console.log(`Unknown: ${msg.type}`);
  }
});
```

Styles:

1. Type-based → fixed actions (chat, collab tools)
2. Topic-based → dynamic channels (stocks, games)

Delivery:

- **Broadcast** — all clients (announcements; careful at scale)
- **Unicast** — one client (DMs)

  <img src="public/unicast.png"/>

- **Multicast** — group/room

  <img src="public/multicast.png"/>

**ACKs** — WebSocket is fire-and-forget (no 200 OK)

Critical ops: add `id`, server replies `{type:"ACK", id, success}`. Timeout → resend.

<img src="public/fire-and-forgate.png"/>

**Pub/Sub** — subscribe only to interests

<img src="public/pub-sub.png"/>

Scale: multiple servers → use broker (Redis Pub/Sub, Kafka…)

<img src="public/message-broker.png"/>

**Quick Summary – Patterns**

- Envelope = {type, id, payload, metadata}
- Broadcast / Unicast / Multicast
- ACKs for reliability
- Pub/Sub + broker = scale to millions

## Beyond WebSockets — Real-Time Ecosystem Map

WebSockets excel at bidirectional messaging — but not everything.

4K video through WS? Server melts, latency explodes.

<img src="public/ws-video-streaming.png"/>
<img src="public/huge-binary-payload.png"/>

Alternatives:

- **WebRTC** — P2P media (audio/video/files). Signaling often via WS.

  <img src="public/direct-connection-web-rtc.png"/>
  <img src="public/peer-to-peer-flow.png"/>

- **WebTransport** (HTTP/3 + QUIC) — multi-stream, no HOL blocking, datagrams.

  <img src="public/tcp-pipe.png"/>
  <img src="public/quic-connection.png"/>

  2026 support: strong in Chrome/Edge (~97+), Firefox partial, Safari still limited.

- **SSE** — one-way server push over HTTP. Auto-reconnect, lightweight.

  <img src="public/server-send-events.png"/>

Decision table (2026):

| Need                             | Best Choice  | Why                            |
| -------------------------------- | ------------ | ------------------------------ |
| Two-way real-time                | WebSocket    | Full-duplex, mature            |
| One-way pushes                   | SSE          | Simple, auto-reconnect         |
| Heavy audio/video                | WebRTC       | P2P, low latency               |
| Ultra-low latency + multi-stream | WebTransport | QUIC, no HOL (limited support) |

Quick rule:

- Server push? SSE or WebSocket
- Client sends too? WebSocket
- Media/P2P? WebRTC

**Quick Summary – Ecosystem**

- WS = bidirectional workhorse
- WebRTC = media P2P
- WebTransport = future low-latency
- SSE = simple one-way

## Complete Demo Project: Real-Time Multi-Room Chat with Auth & Heartbeats

Let's build a realistic chat app covering **every concept**:

- Handshake + wss
- States & readyState checks
- Envelope pattern
- Rooms (multicast)
- Heartbeat
- Basic auth (token in query during handshake)
- ACKs for messages
- Backpressure awareness
- Reconnection hint

**Features map**:

- Users join named rooms
- Send/receive messages in room
- Typing indicators
- Server pings clients
- Invalid messages → close with code
- Auth via JWT-like token

**server.js** (Node.js + ws)

```js
import { WebSocketServer, WebSocket } from "ws";
import http from "http";
import url from "url";

// Fake token validation (in prod use real JWT)
function validateToken(token) {
  return token === "secret123"; // replace with real check
}

const server = http.createServer();
const wss = new WebSocketServer({ server });

const rooms = new Map(); // roomName → Set<WebSocket>
const clients = new Map(); // ws → { userId, room, isAlive }

wss.on("connection", (ws, req) => {
  const { query } = url.parse(req.url, true);
  const token = query.token;

  if (!validateToken(token)) {
    ws.close(1008, "Authentication failed"); // Policy violation
    return;
  }

  ws.isAlive = true;
  clients.set(ws, { userId: `user_${Date.now()}`, room: null });

  ws.on("pong", () => {
    ws.isAlive = true;
  });

  ws.on("message", (raw) => {
    let msg;
    try {
      msg = JSON.parse(raw.toString());
    } catch {
      ws.close(1003, "Invalid JSON");
      return;
    }

    const client = clients.get(ws);
    if (!client) return;

    switch (msg.type) {
      case "JOIN_ROOM":
        const room = msg.payload.room;
        if (!rooms.has(room)) rooms.set(room, new Set());
        rooms.get(room).add(ws);
        client.room = room;
        ws.send(JSON.stringify({ type: "ACK", id: msg.id, success: true }));
        break;

      case "CHAT_MESSAGE":
        if (!client.room) {
          ws.send(JSON.stringify({ type: "ERROR", reason: "Not in room" }));
          return;
        }
        const broadcastMsg = {
          type: "CHAT_MESSAGE",
          payload: { ...msg.payload, from: client.userId },
        };
        rooms.get(client.room).forEach((c) => {
          if (c.readyState === WebSocket.OPEN && c !== ws) {
            c.send(JSON.stringify(broadcastMsg));
          }
        });
        ws.send(JSON.stringify({ type: "ACK", id: msg.id, success: true }));
        break;

      case "TYPING":
        // similar multicast to room
        break;

      default:
        ws.send(JSON.stringify({ type: "ERROR", reason: "Unknown type" }));
    }
  });

  ws.on("close", () => {
    const info = clients.get(ws);
    if (info?.room && rooms.has(info.room)) {
      rooms.get(info.room).delete(ws);
      if (rooms.get(info.room).size === 0) rooms.delete(info.room);
    }
    clients.delete(ws);
  });
});

// Heartbeat every 30s
setInterval(() => {
  wss.clients.forEach((ws) => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);

server.listen(8080, () => {
  console.log("Server running on ws://localhost:8080");
});
```

**Client side** (browser):

- Connect with ?token=secret123
- Send envelopes with id
- Handle ACKs & retry on timeout
- Monitor readyState
- Reconnect on close (exponential backoff)

This demo ties together handshake auth, envelopes, rooms (multicast), heartbeats, states, ACKs — everything.

**Quick Summary – Full Guide**

- Master polling pain → WS superiority
- Handshake + tunnel lifecycle
- Stateful + heartbeat vs ghosts
- Text/binary + opcodes + backpressure
- Client/server API & events
- Envelope + patterns (broadcast/uni/multi/pubsub)
- Ecosystem (WebRTC/SSE/WebTransport)
- Production demo covers all major concepts
