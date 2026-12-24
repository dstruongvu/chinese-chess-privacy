# Privacy Policy for Chinese Chess P2P

**Effective Date:** December 24, 2026

[Developer/Company Name] ("we," "our," or "us") built **Chinese Chess P2P** as a free peer-to-peer board game application. This Privacy Policy explains how information is collected, used, and shared when you use our mobile application.

## 1. Information We Collect and Process

### A. Gameplay & Local Device Data
- **Display Name & Player Identifier:** The app generates a random local identifier (UUID) and stores your chosen display name and match progress locally on your device using SQLite so you can resume games and identify your seat in a room.
- **Peer-to-Peer Game & Chat Messages:** Moves, room presence, and in-room chat messages are transmitted directly between connected players using encrypted WebRTC peer-to-peer connections. We do not store your chat history or game boards on central servers.
- **Network Metadata (IP Address):** To establish direct peer-to-peer connections across networks, your device's IP address is temporarily processed by WebRTC signaling and STUN servers during matchmaking.

### B. App Diagnostics & Analytics
- We may collect anonymized usage events and crash diagnostics (such as app version, device model, OS version, and session errors) via **Google Analytics / PostHog** to diagnose bugs, measure performance, and improve gameplay stability.

### C. Advertising (Google AdMob)
- Future versions of the app may display advertisements served by **Google AdMob**. AdMob may collect and use device identifiers (such as the Android Advertising ID), IP address, and interaction data to serve and measure ads in accordance with [Google's Privacy Policy](https://google.com).

## 2. How We Use Information
We use the information described above strictly to:
- Connect players in real-time peer-to-peer Xiangqi matches and rooms.
- Save your local preferences and active match state on your device.
- Monitor app stability, fix connection issues, and prevent abuse.

## 3. Data Sharing and Third-Party Services
We do not sell your personal data. Data may be processed by the following third-party service providers solely to operate and improve the app:
- **Google Play Services / Google Analytics** (analytics and crash diagnostics)
- **Google AdMob** (advertising, when enabled)
- **Public WebRTC STUN / Signaling Infrastructure** (peer-to-peer connection establishment)

## 4. Data Retention & Deletion
- **Local Data:** Your profile, UUID, and match history remain stored locally on your device until you clear the app's data or uninstall the app.
- **Peer-to-Peer Traffic:** Match moves and room chat are ephemeral and are not retained on our servers after a session ends.

## 5. Children's Privacy
Chinese Chess P2P is intended for a general audience and is not directed to children under the age of 13. We do not knowingly collect personal information from children under 13.

## 6. Changes to This Privacy Policy
We may update this Privacy Policy from time to time. Any updates will be posted on this page with an updated effective date.

## 7. Contact Us
If you have any questions or requests regarding this Privacy Policy, please contact us at:
- **Email:** [truongvv@gmail.com]
