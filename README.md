# SafeSight

Real-time workplace safety monitor using computer vision. Detects helmet and vest violations, restricted-zone intrusion, and near-machinery hazards from existing camera feeds.

---

## Overview

Workplaces such as construction sites, warehouses, and factories have mandatory safety rules. Enforcement today relies on manual supervisors or random inspections, which are inconsistent, expensive, and reactive. Existing CCTV systems only record; they do not understand what they are seeing.

SafeSight watches existing camera feeds and detects safety violations in real time. It combines object detection, a configurable rule engine, a false-positive classifier, and an alerting dashboard. The system does not replace supervisors; it gives them a live list of what needs attention, with evidence.

---

## Problem

- Safety rule enforcement depends on manual supervision or random inspection.
- Violations are usually discovered after an accident, not before.
- CCTV systems record but do not analyze.
- False alarms from naive detection systems reduce trust and adoption.

---

## Solution

SafeSight processes video frames through four stages:

1. **Detection** — a lightweight object detector identifies people, helmets, vests, and hazardous zones in each frame.
2. **Rule engine** — configurable rules flag violations such as person without helmet, person without vest, person inside a restricted zone, and person near moving machinery.
3. **False-positive classifier** — a small ML model distinguishes genuine violations from ambiguous cases such as a person holding a helmet rather than wearing it.
4. **Alerting and analytics** — violations persisting beyond a configurable duration are logged with a timestamp and snapshot, shown on a dashboard, and summarized in weekly trend reports.

---

## Features

- Real-time detection from webcam or recorded video
- Configurable safety rules (helmet, vest, restricted zone, machinery proximity)
- Persistence threshold to reduce transient false alarms
- False-positive classifier trained on a small labeled set
- Alert dashboard with timestamps and snapshots
- Weekly violation analytics by zone, time of day, and worker group
- Runs on a standard laptop without a GPU cluster

---

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Video Input │────▶│  Detector    │────▶│  Rule Engine │
│  (webcam /   │     │  (YOLOv8)    │     │  (config)    │
│   recorded)  │     └──────────────┘     └──────┬───────┘
└──────────────┘                                  │
                                                  ▼
                                       ┌─────────────────────┐
                                       │ False-Positive      │
                                       │ Classifier          │
                                       └──────────┬──────────┘
                                                  │
                                                  ▼
                                       ┌─────────────────────┐
                                       │ Alert Store +       │
                                       │ Dashboard           │
                                       └─────────────────────┘
```

**Components:**

- **Video input** — OpenCV capture from webcam or file
- **Detector** — YOLOv8-nano for person, helmet, vest, and zone detection
- **Rule engine** — JSON-configured rules evaluated per frame
- **False-positive classifier** — scikit-learn or small CNN trained on labeled crops
- **Alert store** — SQLite for events and snapshot paths
- **Dashboard** — Streamlit for live alerts and weekly analytics

---

## Quick Start

```bash
git clone https://github.com/<your-username>/safesight.git
cd safesight
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Run detection on a recorded video:

```bash
python detect.py --source data/sample.mp4 --rules config/rules.json
```

Run detection on a webcam:

```bash
python detect.py --source 0 --rules config/rules.json
```

Start the dashboard:

```bash
streamlit run dashboard/app.py
```

---

## Project Structure

```
safesight/
├── detect.py                # Main detection loop
├── config/
│   └── rules.json           # Safety rule definitions
├── models/
│   └── fp_classifier.pkl    # False-positive classifier
├── app/
│   ├── api.py               # FastAPI backend
│   └── store.py             # SQLite event store
├── dashboard/
│   └── app.py               # Streamlit dashboard
├── training/
│   └── train_fp_classifier.py
├── data/
│   └── sample.mp4
├── tests/
│   └── test_rules.py
├── requirements.txt
└── README.md
```

---

## Rule Configuration Example

```json
{
  "rules": [
    {"name": "no_helmet", "condition": "person AND NOT helmet", "threshold_sec": 3},
    {"name": "no_vest", "condition": "person AND NOT vest", "threshold_sec": 3},
    {"name": "restricted_zone", "condition": "person IN zone_A", "threshold_sec": 1},
    {"name": "near_machinery", "condition": "person WITHIN 2m OF machinery", "threshold_sec": 2}
  ]
}
```

---

## Evaluation Metrics

| Metric | Description |
|--------|-------------|
| Detection precision | Fraction of flagged violations that are genuine |
| Detection recall | Fraction of genuine violations that are flagged |
| False alarm rate | Violations per hour that a supervisor confirms as incorrect |
| Alert latency | Time from violation start to alert display |

---

## Roadmap

- [x] v0.1 — detection and rule engine on recorded video
- [x] v0.2 — alert store and basic dashboard
- [ ] v0.3 — false-positive classifier
- [ ] v0.4 — weekly analytics and trend reports
- [ ] v0.5 — multi-camera support
- [ ] v1.0 — zone configuration UI and worker group analytics

---

## Testing

```bash
pytest tests/ -v
```

---

## Disclaimer

SafeSight is a decision-support tool. It does not replace qualified safety supervisors and should not be used as the sole basis for disciplinary or regulatory action.

---

## License

MIT License. See `LICENSE` for details.

---

## Acknowledgements

- Ultralytics YOLOv8
- OpenCV
- Streamlit
