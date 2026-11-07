# How Fast? - Internet Speed Testing Tool

**CS468 | Speed Testing Project**

## Project overview

How Fast? is a browser-based internet speed testing tool developed as a two-person CS468 project. It measures HTTP round-trip latency (ping), download throughput, and upload throughput between a user's browser and our cloud-hosted server. The interface shows live test progress, results with units, total transferred data, and test duration.

**Live website:** https://cs468-speed-test-frankfurt-1078670197950.europe-west3.run.app/

**Source code:** https://github.com/fatimasaab/cs468-speed-test

Our aim is to implement the core measurements ourselves, using a small amount of test data and completing each test quickly. Measurements are estimates of throughput to our server, not guaranteed maximum ISP speeds.

## How it works

Click **Start Test**. The browser runs three stages in sequence:

1. **Ping:** Time an HTTP request and response to `/api/ping` using the browser's high-resolution timer. The result is HTTP round-trip latency in milliseconds, not an ICMP ping.
2. **Download:** Request generated binary data from `/api/download?size=...`, count the bytes received, and time the transfers.
3. **Upload:** Send generated binary data to `/api/upload`, time the transfers, and check the server's reported received-byte count.

The interface updates its progress indicator and displays the completed measurements. The browser reports transferred application payload bytes; HTTP headers and transport overhead are not included in the displayed totals.

### Speed calculation

`Throughput (Mbps) = (transferred bytes × 8) / (elapsed seconds × 1,000,000)`

For parallel requests, the overall transfer interval is measured from before the requests start until all finish, rather than adding overlapping request durations. `MB` in the data usage display means decimal megabytes (1 MB = 1,000,000 bytes).

## Implementation

### Backend

The backend uses **Python, FastAPI, and Uvicorn**. Its API endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/ping` | Minimal response for latency timing |
| GET | `/api/download?size=1000000` | Stream a requested number of random bytes |
| POST | `/api/upload` | Accept binary data and return the byte count |

Download data is generated in chunks rather than allocating the entire response at once. The backend validates requested sizes and limits individual downloads and uploads to 25 MB. It also serves the frontend, so the interface and API are accessible from the same origin.

### Frontend

The frontend uses **HTML, CSS, and vanilla JavaScript**, including browser Fetch and XMLHttpRequest functionality. The interface was redesigned and renamed from NetPulse to **How Fast?**, with a charcoal, cream, and orange visual theme.

The browser-side implementation runs parallel transfers to better utilize available bandwidth. Download transfers are timed together, and upload test data is prepared before the timed upload phase to avoid including data generation in the measurement. Request progress is aggregated without double-counting bytes. The frontend verifies transfer sizes and handles failed requests and timeouts.

### Test sizes

| Download requests | Upload requests |
|---|---|
| 1 MB | 0.5 MB |
| 2 MB | 1 MB |
| 4 MB | 2 MB |
| **7 MB total** | **3.5 MB total** |

A successful test transfers **10.5 MB of test payload** in total, excluding request/response overhead. The relatively small data budget helps keep tests quick but can make measurements sensitive to startup delays and network variation.

## Cloud deployment

The application is containerized using **Docker** and deployed using **Google Cloud Run**. The Docker image installs the backend dependencies, copies the backend and frontend files, and starts Uvicorn using the port provided by the environment.

We initially tested a deployment in **Belgium (`europe-west1`)** and then moved to **Frankfurt (`europe-west3`)**. In one earlier comparison, Frankfurt gave lower latency and shorter test duration; performance may vary with network routing and load.

| Measurement | Belgium | Frankfurt |
|---|---:|---:|
| Ping | 83.0 ms | 72.5 ms |
| Download | 52.44 Mbps | 57.15 Mbps |
| Upload | 9.69 Mbps | 11.16 Mbps |
| Test duration | 4.40 s | 3.86 s |

The final public deployment is hosted in Frankfurt. Cloud Build and GitHub were used in the deployment workflow.

## Testing and limitations

We tested the tool on real connections and compared it with other services. One recorded comparison from earlier testing was:

| Service | Download | Upload | Ping |
|---|---:|---:|---:|
| How Fast?  | 59.71 Mbps | 11.23 Mbps | 90 ms |
| FAST.com | 77 Mbps | 11 Mbps | 35 ms (unloaded) |
| Speedtest.net | 91.76 Mbps | 17.29 Mbps | 30 ms |

In more recent informal tests on another connection, How Fast? typically measured **around 200 Mbps download**, compared with approximately **400 Mbps on Speedtest.net**, **300 Mbps on Hizlitesti**, and **250 Mbps on FAST.com**. These are approximate observations, not controlled benchmark averages. A separate cloud test screenshot showed **82 ms ping, 167.66 Mbps download, and 29.60 Mbps upload**, with 7 MB downloaded and 3.5 MB uploaded in 1.69 seconds.

**Why results differ:** These tools can use different servers, network routes, transfer sizes, connection counts, and test durations. Our test targets our Frankfurt server, while other tools may use closer servers. Short transfers can underrepresent sustained throughput, and cloud-server or routing limits can also affect results. We therefore do **not** claim that How Fast? exactly matches commercial tools or measures the full ISP line rate.

For a more rigorous comparison, run repeated tests on the same device and connection, close bandwidth-heavy applications, record the server used by each tool, and compare medians rather than one-off results.

## Run locally

**Requirements:** Python 3.9+ and pip. No Node.js or frontend build step is required.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

On Windows, activate the virtual environment using `.venv\Scripts\activate` instead.

Open **http://127.0.0.1:8000/** in a browser and click **Start Test**. When run locally, transfers occur between the browser and the local server; these results **do not measure internet throughput**. Use the public Cloud Run URL to test a real internet path.

## Project structure

```text
cs468-speed-test/
├── backend/
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── Dockerfile
├── README.md
└── .gitignore
```

## Challenges and lessons learned

- Integrating the frontend with FastAPI so the website and API work from one URL.
- Ensuring the downloaded and uploaded byte counts match the requested payloads.
- Moving from sequential transfers to parallel transfers and timing concurrent requests correctly.
- Tracking progress without double-counting bytes.
- Comparing server regions and recognizing that latency and throughput depend on the network path.
- Balancing measurement duration, accuracy, and transferred data.

## Conclusion

How Fast? implements its own browser-side speed measurements and cloud-hosted transfer endpoints. It displays latency, download and upload throughput, progress, transferred data, and test duration in a simple web interface. The project demonstrates practical network measurement, frontend/backend integration, and cloud deployment while acknowledging the accuracy limits of short HTTP-based tests.
