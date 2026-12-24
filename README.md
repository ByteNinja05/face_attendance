# Face Attendance API

A face-recognition attendance service built with **FastAPI**, **InsightFace** (`buffalo_l` model, CPU inference) and **MongoDB**. Employees register with five face images; attendance is then marked from a single image, verified against the stored face embeddings, and accepted only inside a small geofenced radius around the office. The first successful mark of the day records a punch-in, and a later mark the same day records the punch-out.

## Features

- **Face registration** — enrol a person from exactly 5 uploaded images; one L2-normalised embedding is extracted per image that contains a detectable face and stored in MongoDB.
- **Face-verified attendance** — a submitted image is matched against the enrolment's stored embeddings (Euclidean distance on normalised embeddings, threshold `0.6`).
- **Geofenced punch-in / punch-out** — attendance is accepted only within the configured radius of the office coordinates (currently hard-coded to 10 m in `app/utils/face_utils4.py`); latitude, longitude and address are stored with each entry.
- **Duplicate-registration guard** — an enrolment ID that already has registered face data is rejected.
- **CORS allowlist** — configured for local development origins and the production admin domains in `app/main.py`.
- **Docker support** — a `Dockerfile` is included for containerised deployment.

## Tech Stack

| Layer | Technology |
| --- | --- |
| API framework | FastAPI (served by Uvicorn on port `6998`) |
| Face detection / embeddings | InsightFace `buffalo_l` via ONNX Runtime (CPU) |
| Image handling | OpenCV, NumPy |
| Database | MongoDB (PyMongo) |
| Geofencing | GeoPy (`geodesic` distance) |
| Configuration | python-decouple (`.env` / environment variables) |
| Runtime | Python 3.9 (Docker image: `python:3.9-slim`) |

## How It Works

1. **Registration** (`POST /attendance/register-face`) — each of the 5 images is decoded with OpenCV, the first detected face's embedding is extracted with InsightFace and L2-normalised, and the embeddings are saved in the `faces_api` MongoDB collection under the person's `enrollment` ID.
2. **Attendance** (`POST /attendance/mark-attendance`) — the submitted image's embedding is compared with every stored embedding for that enrolment. If the closest distance is `<= 0.6` and the submitted coordinates are inside the allowed radius, attendance is written: punch-in if there is no entry for today, otherwise punch-out on today's entry. Entries are stored newest-first inside the person's document.

```text
Client ──multipart form──▶ FastAPI router (/attendance)
                              │
                              ├─▶ InsightFace (buffalo_l, CPU) ── embeddings
                              ├─▶ GeoPy geodesic check ── office geofence
                              └─▶ MongoDB (faces_api collection)
```

## Project Structure

```text
face_attendance/
├── app/
│   ├── main.py                    # FastAPI app, CORS, Uvicorn entry point (port 6998)
│   ├── db.py                      # MongoDB connection (DB_URI / DB_NAME from env)
│   ├── router/
│   │   └── attendance_apis.py     # /attendance/register-face, /attendance/mark-attendance
│   └── utils/
│       └── face_utils4.py         # Active face registration, matching, geofence logic
├── Dockerfile
├── requirements.txt
├── .gitignore / .dockerignore
│
│   # Legacy / experimental code (not used by the API — see Limitations):
├── face_utils.py, face_utils1.py  # Earlier API logic iterations (no geofence)
├── app/utils/face_utils2.py       # Earlier iteration (geofence, 50 m radius)
├── app/utils/face_utils3.py       # Earlier iteration (image enhancement + geofence)
├── t.py                           # Near-duplicate experiment of face_utils3
├── register_face.py               # Legacy webcam registration script (broken imports)
├── recognize_attendance.py        # Legacy webcam recognition script (broken imports)
└── utils.py                       # Legacy model loader for the webcam scripts
```

## Getting Started

### Prerequisites

- Python 3.9+
- A reachable MongoDB instance (local or Atlas)
- Internet access on first run so InsightFace can download the `buffalo_l` model pack

### Configuration

Create a `.env` file in the project root (it is git-ignored) or export the variables:

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `DB_URI` | Yes | MongoDB connection string | `mongodb://localhost:27017` |
| `DB_NAME` | Yes | Database name (the `faces_api` collection is created automatically) | `face_attendance` |

> The office coordinates, allowed radius (10 m) and match threshold (`0.6`) are currently constants in `app/utils/face_utils4.py` (`OFFICE_LAT`, `OFFICE_LON`, `ALLOWED_DISTANCE_KM`, `MATCH_THRESHOLD`) — update them for your site before deploying.

### Run Locally

```bash
git clone https://github.com/ByteNinja05/face_attendance.git
cd face_attendance
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
# create .env with DB_URI and DB_NAME (see above)
python app/main.py
```

The API starts on `http://localhost:6998`. Interactive docs are available at `http://localhost:6998/docs`.

> Note: run it exactly as `python app/main.py` from the repository root — the modules use top-level imports (`router`, `db`, `utils`) that resolve relative to the `app/` directory.

### Run with Docker

```bash
docker build -t face-attendance .
docker run --rm -p 6998:6998 --env-file .env face-attendance
```

## API Reference

All responses use the envelope `{ "success": bool, "status": int, "message": str, "data": [] }`. Handled business outcomes (including rejections such as a face mismatch) are returned with HTTP `200` and the outcome in the body's `status` field; malformed requests return HTTP `400`/`422`, and unexpected errors return HTTP `500`.

### `POST /attendance/register-face`

Registers face embeddings for a new enrolment. Content type: `multipart/form-data`.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Person's name |
| `enrollment` | string | Unique enrolment / employee ID |
| `images` | file × 5 | Exactly 5 face images |

```bash
curl -X POST http://localhost:6998/attendance/register-face \
  -F "name=Jane Doe" \
  -F "enrollment=EMP001" \
  -F "images=@face1.jpg" -F "images=@face2.jpg" -F "images=@face3.jpg" \
  -F "images=@face4.jpg" -F "images=@face5.jpg"
```

```json
{ "success": true, "status": 200, "message": "Face registered successfully for Jane Doe", "data": [] }
```

If the enrolment is already registered, the response body carries `"success": false, "status": 409`. Images in which no face is detected are skipped; registration fails with body status `400` only if no image yields a face.

### `POST /attendance/mark-attendance`

Verifies the face and location, then records punch-in or punch-out. Content type: `multipart/form-data`.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Person's name (required by the form; the stored record's name is used in responses) |
| `enrollment` | string | Enrolment / employee ID |
| `image` | file | A current face image |
| `lat` | float | Current latitude |
| `lng` | float | Current longitude |
| `address` | string | Human-readable address, stored with the entry |

```bash
curl -X POST http://localhost:6998/attendance/mark-attendance \
  -F "name=Jane Doe" \
  -F "enrollment=EMP001" \
  -F "image=@current.jpg" \
  -F "lat=28.5435" -F "lng=77.3291" \
  -F "address=Office address"
```

```json
{ "success": true, "status": 200, "message": "Punch-in recorded for Jane Doe", "data": [] }
```

Possible body statuses: `404` (no face detected / person not registered), `403` (face did not match, or outside the allowed office area), `200` (punch-in or punch-out recorded).

### Data Model

One document per person in the `faces_api` collection:

```json
{
  "name": "Jane Doe",
  "enrollment": "EMP001",
  "encodings": [[0.01, "..."], "..."],
  "attendance": [
    {
      "date": "2026-01-15",
      "time": "09:02:11",
      "status": { "punch_in": "09:02:11", "punch_out": "18:04:37" },
      "geo_tag": { "lat": 28.5435, "lon": 77.3291, "address": "Office address" }
    }
  ]
}
```

## Limitations & Roadmap

Known limitations of the current code, and the natural next steps:

- **No authentication or liveness detection** — endpoints are open and a photo of a registered face could pass; add auth (e.g. JWT) and anti-spoofing before production use.
- **Client-supplied location** — latitude/longitude/address are trusted as sent; the 10 m geofence radius is also tighter than typical phone GPS accuracy and may cause false rejections.
- **Hard-coded site configuration** — office coordinates, radius, match threshold and CORS origins live in code; move them to environment variables.
- **Debug images** — every attendance attempt is written to `debug_images/` on disk; this should be removed or made opt-in for privacy and disk usage.
- **Legacy code** — `face_utils.py`, `face_utils1.py`, `face_utils2.py`, `face_utils3.py`, `t.py` and the webcam scripts are earlier iterations that are not used by the API (the webcam scripts currently have broken imports); they should be archived or deleted so `face_utils4.py` is the single implementation.
- **No tests, health endpoint or pinned dependencies** — `requirements.txt` is unpinned, and there is no test suite yet.
- **Server-local timestamps** — attendance times use the server's local clock with no timezone handling.
- Roadmap ideas: attendance report/export endpoints, admin APIs to list or remove enrolments, structured logging, and CI.

## Author

**ByteNinja05** — [github.com/ByteNinja05](https://github.com/ByteNinja05)
