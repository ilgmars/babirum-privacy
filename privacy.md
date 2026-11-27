# Privacy Policy — Babirum

**Last updated:** 2026-11-22
**Effective date:** 2026-11-22

Babirum ("we", "our", "us") is a self-hosted, local-first nursery monitoring application for households. This privacy policy describes what data Babirum processes, on whose behalf, where it is stored, who has access to it, and how to exercise your rights under the EU General Data Protection Regulation (GDPR) and the Google Play Store data-safety requirements.

Babirum is operated by the household administrator (the **"operator"**). End users are parents and caregivers (the **"subjects"**) of infants being monitored. There is no Babirum-owned backend, no first-party analytics, and no central account system. Every piece of processing happens either on the operator's own server in their home or via the explicitly enabled integrations listed below.

By installing or operating Babirum you acknowledge that the household administrator is the **data controller** under GDPR Article 4(7). If that is not your intent, do not install the app.

---

## 1. Data Controller and Contact

- **Data controller:** The household administrator who installs and configures Babirum on their own server. The developer of Babirum is not a data controller for end-user data.
- **Operator contact:** Configurable in the household dashboard under **Settings > Operator contact**. If empty, the policy applies but no formal contact channel is published.
- **DPO / supervisory authority:** The supervisory authority of the operator's habitual residence applies. The Babirum developer is not a point of contact for data-subject requests concerning household data because the developer never receives that data.

---

## 2. Data Babirum Processes

Babirum processes four categories of data. The fourth category (FCM push token) is the only category that ever leaves the operator's network.

### 2.1 Camera and audio data (stays on the operator's server)

- RTSP video stream from a configured camera, processed locally.
- Audio from the camera, processed locally.
- Detector outputs (breathing rate, motion, crying events, occupancy state).
- Reduced-resolution JPEG stills (only when external analysis is explicitly enabled — see §3).
- 10-second event clips retained on the local NVR (default retention 7 days).

These data never leave the operator's network unless an explicitly enabled integration (§3) sends them. The Babirum developer does not have access to them.

### 2.2 Configuration and credentials (stays on the operator's server)

- Operator-configured values: camera URL, detector thresholds, integration endpoints.
- Paired-device tokens for the mobile app.
- WireGuard configuration if remote access is enabled.
- API keys for external integrations, stored mode-0600 in `secrets/llm_api_key` and mounted at `/run/secrets/llm_api_key`.

### 2.3 Push notifications (sent to Google / Firebase)

- A single Firebase Cloud Messaging (FCM) device token, used solely to deliver safety alerts (crying, hazard detection, position change) to the paired mobile app.
- The token is device-specific, is not linked to a name, email, or account, and is not used for advertising, analytics, or cross-app tracking.
- The token is revoked by uninstalling the app or revoking the paired device in the dashboard.

**No other data is sent to Firebase or Google.** No advertising ID (GAID) is collected. No Google Analytics SDK is bundled. No Google Play Services other than FCM are linked.

### 2.4 Care tracking, baby profile, and notification snapshots (local only)

- **Infant profile details:** Name or nickname, biological sex, and birth date/age used for WHO growth standards calculations.
- **Care logs:** Feeding sessions (nursing side/duration, bottle volume), diaper changes (wet, dirty, consistency notes), out-of-crib nap timers, and weight measurements.
- **Notification snapshots:** Warning and danger alerts may include a camera snapshot frame. Snapshots are loaded directly from the operator's local server over LAN or secure WireGuard tunnel. Users can disable camera images in notifications at any time via **Settings > Notification snapshots**.

All care logs and baby profile entries remain strictly on the local device (and local household server when paired). No care data is ever uploaded to any developer server, third-party analytics provider, or ad network.

### 2.5 Ad-Hoc Dual-Phone P2P Mode and On-Device Edge AI (local & peer-to-peer only)

- **Direct device-to-device streaming:** When a user operates one Android phone as a **Crib Camera** and a second Android phone as a **Monitor** (Ad-Hoc P2P Mode), all video and audio streams travel directly between the two phones over an end-to-end encrypted WebRTC DTLS-SRTP connection pinned to the SHA-256 fingerprint of the camera phone's certificate.
- **Zero central media relay:** When the two phones are on different networks, a stateless WebSocket signaling coordinator (`wss://`) helps exchange encrypted connection parameters. The signaling payload is encrypted on-device with AES-256-GCM using a 256-bit key exchanged out-of-band via QR code or local mDNS. The signaling server rejects media frames (`media_relay: false`) and never sees, decrypts, or stores any video, audio, or images.
- **On-device Edge AI:** Pose estimation, airway occlusion checks, chest optical-flow breathing estimation, audio cry classification, and optional Android AICore (Gemini Nano) scene descriptions run 100% locally in RAM on the capturing phone using bundled quantized models (`assets/models/`). No camera frames or audio samples are uploaded to the cloud in Ad-Hoc mode.

### 2.6 Wear OS Smartwatch Companion (local Bluetooth & Wi-Fi relay)

- When a Wear OS smartwatch is paired to the Monitor phone, live status metrics and AI-cropped WebP video frames (`240x240` over Bluetooth or `360x360` over local Wi-Fi) are relayed directly between the phone and watch via Android Wearable `ChannelClient` / `MessageClient`. No watch data is sent to external servers.

---

## 3. Optional External Integrations (opt-in, off by default)

The following are **off** until the operator explicitly enables them. When off, no data is transmitted to the corresponding service.

### 3.1 External scene analysis (LLM)

When the operator runs `scripts/configure-llm.sh enable` and confirms frame-sharing acknowledgement, Babirum sends:

- A reduced-resolution JPEG still of the monitored area at the configured cadence (default: one frame per minute, max 250 requests per 24 hours).
- No audio. No continuous video. No prior events. No names. No API credentials. No WireGuard configuration. No household account data.

What happens to those frames is governed by the chosen provider's own terms, retention, and privacy policy. The provider is the operator's choice and the operator's responsibility. Babirum warns at 80% of the rolling quota and stops at exhaustion. On provider unavailability, Babirum continues with the configured local fallback and does not retry excessively.

To stop external calls: `scripts/configure-llm.sh disable` — or delete `secrets/llm_api_key`. The API key is never logged, never sent in error reports, and never leaves the operator's server.

### 3.2 Home Assistant integration (opt-in, MQTT)

If enabled, detector state is published over local MQTT. No data leaves the household LAN.

### 3.3 Cloudflare Tunnel for remote caregiver access (opt-in)

If enabled, an outbound tunnel to Cloudflare is established from the operator's server. The optional family-view tunnel is separately restricted to the silent current-frame page and cannot reach audio, history, controls, or API credentials. Cloudflare's own privacy policy applies to traffic that transits their network.

---

## 4. Legal Bases under GDPR

| Processing | Article 6 basis | Notes |
|---|---|---|
| Local camera / audio processing on the operator's server | Legitimate interest (Art. 6(1)(f)) — household safety and childcare by the data controller | The operator is the controller; no third-party recipient. |
| Local NVR event retention | Legitimate interest (Art. 6(1)(f)) | Default 7-day retention is configurable. |
| FCM push token delivery | Performance of a service the subject has requested (Art. 6(1)(b)) — delivering safety alerts the caregiver subscribed to | Token is the minimum necessary; revocable on uninstall. |
| External LLM scene analysis (opt-in) | Consent (Art. 6(1)(a)) | Operator confirms in the dashboard before enabling. |
| Cloudflare Tunnel (opt-in) | Consent (Art. 6(1)(a)) | Operator enables explicitly; traffic is end-to-end encrypted over the tunnel. |
| Home Assistant MQTT (opt-in) | Legitimate interest (Art. 6(1)(f)) — household automation | Local LAN only. |

---

## 5. Children's Data

Babirum is **operated by adults** and monitors **infants under the care of those adults**. Babirum does not collect data directly from children. The operator is responsible for ensuring that all subjects (caregivers, infants, household members) have consented to monitoring where required by local law.

Google Play's **target audience** is set to **18 and older**. The app is **not** directed at children. COPPA and equivalent child-privacy frameworks are not applicable because the app is not marketed to or used by children themselves.

If you are a household member who has not consented to be included in camera or audio monitoring, contact the operator to request exclusion (camera angle adjustment, scheduling, or pausing the detector).

---

## 6. Data Retention

| Data | Retention | Where |
|---|---|---|
| Live RTSP / audio | Not retained after detector processing unless an event triggers a clip | Local server, RAM |
| 10-second event clips | 7 days default (operator-configurable) | Local NVR disk |
| Detector state history | 30 days default (operator-configurable) | Local SQLite |
| FCM device token | Until app uninstall or paired-device revocation | Google Firebase |
| External LLM frames | Per the LLM provider's own retention policy | Provider's infrastructure |
| Operator logs | 14 days default (operator-configurable) | Local server |

---

## 7. International Transfers

- **Operator's server:** located wherever the operator chooses to host it. No data leaves that host unless an explicitly enabled integration (§3) sends it.
- **Firebase / Google (FCM):** The FCM service is operated by Google LLC and its subprocessors. Transfers to Google are governed by Google's Data Processing Addendum for Firebase. The operator acknowledges that FCM traffic may transit regions outside the EEA when Google routes it. Google's standard contractual clauses apply.
- **External LLM provider:** When enabled, frames are sent to the operator's chosen provider under that provider's own data-transfer regime.

---

## 8. Your Rights (GDPR Articles 12–22)

As a data subject you have the right to:

- **Access** (Art. 15) — request a copy of data processed about you.
- **Rectification** (Art. 16) — correct inaccurate data.
- **Erasure / "right to be forgotten"** (Art. 17) — request deletion.
- **Restriction** (Art. 18) — request processing pause.
- **Portability** (Art. 20) — receive data in a machine-readable format.
- **Object** (Art. 21) — object to processing based on legitimate interest.
- **Withdraw consent** (Art. 7(3)) — where processing is consent-based (§3 integrations).
- **Lodge a complaint** (Art. 77) — with the supervisory authority of your habitual residence.

Because the Babirum developer is not the data controller for end-user data, **all of these requests must be addressed to the household operator**, who is the only party holding the data. The developer can only help with the source code and integration contracts.

If you do not know who the operator is, uninstall the app — this revokes the FCM token and stops further push delivery to your device.

---

## 9. Security Measures

- **Encryption in transit:** TLS 1.2+ on all outbound HTTPS; WireGuard for any remote caregiver access; HLS over LAN for video.
- **Encryption at rest:** Optional LUKS on the operator's server (operator's choice); no persistent data on the mobile device beyond the FCM token and the app binary.
- **Access control:** Operator-only dashboard behind local credentials and optional two-factor via WireGuard pairing.
- **Credential storage:** API keys in `secrets/llm_api_key` (mode 0600, mounted at `/run/secrets/llm_api_key`).
- **No third-party tracking SDKs** are bundled.
- **Vulnerability reporting:** See [`SECURITY.md`](../SECURITY.md).

---

## 10. Data Safety Form Summary (for Google Play)

This section mirrors what is declared in Google Play Console under **Data Safety**.

- **Data collected:**
  - App info and performance → FCM device token only.
  - Device or other IDs → FCM device token only.
  - Personal info / Care logs (name, sex, feeding, diapering, sleep, growth) → Processed and stored exclusively on user's device and local household server; zero external transmission.
- **Data shared with third parties:** None.
- **Data processing purposes:** App functionality (real-time video and sound monitoring, care journaling, safety push delivery).
- **Encryption in transit:** Yes (TLS 1.2+, WireGuard).
- **Encryption at rest:** Sandboxed app-private storage on device; optional LUKS on server.
- **Account deletion:** Yes — clearing app data or uninstalling completely removes all local care logs, cached tokens, and profile data.
- **User controls:**
  - Optional external LLM is opt-in and disabled by default.
  - Notification snapshots with camera pictures can be toggled on/off in Settings.
- **Children:** Not designed for or directed at children. Intended for adult parents and caregivers.
- **Health:** Not a medical device. Informational care log and safety monitoring only.
- **Financial:** No payments handled.
- **Location:** Not collected.
- **Ads:** None.

---

## 11. Changes to This Policy

Material changes (new integration, new data type, new third-party recipient) bump the effective date and are surfaced in the operator dashboard at next login. Operators are responsible for re-confirming and informing subjects as required by local law.

The current source of this policy is `docs/privacy.md` in the public Babirum repository. Operators may self-host a copy at their own URL; that self-hosted copy supersedes the source for that operator's users.

---

## 12. Jurisdiction

This policy is written for compliance with EU GDPR and Google Play Store data-safety requirements. Operators and subjects in other jurisdictions should consult local counsel; the policy describes the data flows regardless of jurisdiction.

---

*This policy applies to the Babirum mobile app and the Babirum self-hosted server. The developer's contact for code or integration questions is the public issue tracker; for personal-data requests, contact the household operator.*
