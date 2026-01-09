# RTSP Stream Simulator

A Docker Compose setup for simulating multiple RTSP streams from video files. Useful for testing video analytics pipelines, surveillance systems, and RTSP client applications without requiring physical cameras.

## Features

- **5 configurable RTSP streams** from local video files
- **Per-stream configuration** for FPS, resolution, bitrate, and quality
- **Automatic looping** - streams run continuously
- **Lightweight** - uses MediaMTX as the RTSP server
- **TCP transport** for reliable streaming

## Prerequisites

- Docker and Docker Compose
- Video files for streaming

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/blgnksy/rtsp-stream-simulator.git
   cd rtsp-stream-simulator
   ```

2. Create a `videos` directory and add your video files:
   ```bash
   mkdir videos
   cp /path/to/your/videos/*.mp4 videos/
   ```

3. Configure streams in `.env` (or use defaults):
   ```bash
   # Edit .env as needed
   ```

4. Start the services:
   ```bash
   docker compose up -d
   ```

5. Access your streams:
   ```
   rtsp://localhost:8554/stream1
   rtsp://localhost:8554/stream2
   rtsp://localhost:8554/stream3
   rtsp://localhost:8554/stream4
   rtsp://localhost:8554/stream5
   ```

## Configuration

Each stream can be independently configured via environment variables in `.env`:

| Variable             | Description                    | Default      |
|----------------------|--------------------------------|--------------|
| `VIDEO_DIR`          | Path to video files directory  | `./videos`   |
| `STREAMn_FILE`       | Video filename for stream n    | `videon.mp4` |
| `STREAMn_FPS`        | Output framerate               | `25`         |
| `STREAMn_RESOLUTION` | Output resolution (WxH)        | `1920x1080`  |
| `STREAMn_BITRATE`    | Target video bitrate           | `4M`         |
| `STREAMn_BUFSIZE`    | Rate control buffer size       | `8M`         |
| `STREAMn_QUALITY`    | CRF value (0-51, lower=better) | `23`         |
| `STREAMn_PRESET`     | x264 encoding preset           | `medium`     |
| `STREAMn_GOP`        | Keyframe interval (frames)     | `50`         |

### Encoding Presets

From fastest (lowest quality) to slowest (highest quality):
`ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`, `slower`, `veryslow`

### Example Configurations

**High quality 1080p30:**
```bash
STREAM1_FILE=video.mp4
STREAM1_FPS=30
STREAM1_RESOLUTION=1920x1080
STREAM1_BITRATE=8M
STREAM1_QUALITY=20
STREAM1_PRESET=slow
```

**Low latency 720p:**
```bash
STREAM2_FILE=video.mp4
STREAM2_FPS=30
STREAM2_RESOLUTION=1280x720
STREAM2_BITRATE=2M
STREAM2_QUALITY=26
STREAM2_PRESET=ultrafast
```

**Low bandwidth 480p:**
```bash
STREAM3_FILE=video.mp4
STREAM3_FPS=15
STREAM3_RESOLUTION=854x480
STREAM3_BITRATE=500k
STREAM3_QUALITY=30
STREAM3_PRESET=fast
```

## Testing Streams

**Using FFplay:**
```bash
ffplay rtsp://localhost:8554/stream1
```

**Using VLC:**
```bash
vlc rtsp://localhost:8554/stream1
```

**Using FFprobe (stream info):**
```bash
ffprobe -v quiet -print_format json -show_streams rtsp://localhost:8554/stream1
```

**Using GStreamer:**
```bash
gst-launch-1.0 rtspsrc location=rtsp://localhost:8554/stream1 ! decodebin ! autovideosink
```

## Available Ports

| Port | Protocol | Description         |
|------|----------|---------------------|
| 8554 | RTSP     | Primary RTSP access |
| 1935 | RTMP     | RTMP streaming      |
| 8888 | HTTP     | HLS streaming       |
| 8889 | HTTP     | WebRTC              |

## Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs
docker compose logs -f

# View specific stream logs
docker compose logs -f stream-1

# Restart a specific stream
docker compose restart stream-1

# Check service status
docker compose ps
```

## Troubleshooting

**Streams not starting:**
```bash
# Check if video files exist
ls -la videos/

# Check stream logs for errors
docker compose logs stream-1
```

**Connection refused:**
```bash
# Verify RTSP server is running
docker compose ps rtsp-server
docker compose logs rtsp-server
```

**Poor video quality:**
- Lower the CRF value (e.g., `STREAM1_QUALITY=18`)
- Increase bitrate (e.g., `STREAM1_BITRATE=8M`)
- Use a slower preset (e.g., `STREAM1_PRESET=slow`)

**High CPU usage:**
- Use a faster preset (e.g., `ultrafast` or `veryfast`)
- Reduce resolution or framerate
- Lower the number of active streams

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network                       │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │ stream-1 │  │ stream-2 │  │ stream-3 │  ...          │
│  │ (ffmpeg) │  │ (ffmpeg) │  │ (ffmpeg) │               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘               │
│       │             │             │                     │
│       └─────────────┼─────────────┘                     │
│                     ▼                                   │
│            ┌────────────────┐                           │
│            │  rtsp-server   │                           │
│            │  (MediaMTX)    │                           │
│            └───────┬────────┘                           │
│                    │                                    │
└────────────────────┼────────────────────────────────────┘
                     │
                     ▼ :8554
              RTSP Clients
```

## License
