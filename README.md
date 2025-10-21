# ZED Quest Bridge

This repository packages a [MediaMTX](https://github.com/bluenviron/mediamtx) setup that listens for the ZED Explorer RTP broadcast on UDP port 30000 and makes it available to browsers through WebRTC.

## Prerequisites

- Docker and Docker Compose Plugin (v2+).
- A host that can run containers in host networking mode (Linux recommended).
- A ZED Explorer instance streaming RTP/H264 to `udp://<host>:30000`.

## Usage

1. Start the bridge:
   ```bash
   docker compose up -d
   ```
   The container runs MediaMTX with the configuration in `mediamtx/mediamtx.yml`.

2. Ensure ZED Explorer is publishing RTP to the machine running this bridge. MediaMTX listens on UDP/30000 and immediately republishes the feed.

3. Open the built-in WebRTC player:
   - Navigate to `http://<host>:8889/zed` from a WebRTC-capable browser on the same network.
   - Click **Play** to view the stream.

## Customization

- **Network access**: If you cannot use host networking, expose the following ports manually and adjust any firewall rules:
  - UDP `30000` (incoming RTP from ZED Explorer)
  - TCP `8889` (WebRTC HTTP endpoint)
  - UDP range used by WebRTC (configure `webrtc.localPortRange` in `mediamtx.yml` to a fixed set and expose it)
- **ICE servers**: Update the `webrtc.iceServers` array in `mediamtx/mediamtx.yml` to match the STUN/TURN services available in your environment.
- **Security**: Lock down the allowed HTTP origins (`webrtc.allowOrigin`) or add authentication in MediaMTX if the stream should not be publicly reachable.

## Administration

- View server metrics at `http://<host>:9998/metrics` (Prometheus format).
- Manage MediaMTX via its API at `http://<host>:9997`.
- Tail logs with:
  ```bash
  docker compose logs -f
  ```

Stop the stack with `docker compose down`.
