# Privacy Policy — Chandra

**Last Updated:** November 2026

This Privacy Policy explains what data **Chandra** ("the Bot") accesses and how it is used.

## 1. Data We Process (In-Memory Only)
To play music and manage queues, Chandra temporarily processes in memory:
- **Discord IDs:** Server (Guild) ID, Voice Channel ID, Text Channel ID, and User IDs of users who run music commands or click control buttons.
- **Playback State:** Current song queue, volume, loop mode, audio filter ("vibe"), and requester display name/avatar for the Now Playing embed.
- **Search Queries:** Song names or URLs entered in `/play` (including autocomplete).

## 2. Data We Do NOT Collect or Store
- Chandra **does not** read or store your Discord message content (it does not use the Message Content intent).
- Chandra **does not** record voice channel audio.
- Chandra **does not** maintain a persistent user database; queue and playback state are cleared from memory when playback stops or the Bot disconnects.

## 3. Third-Party Services
- Search queries and track URLs are sent to third-party media providers (YouTube / Spotify) solely to resolve and stream requested audio.
- Hosting infrastructure logs may temporarily record technical error diagnostics (e.g., playback errors) for maintenance.

## 4. Data Removal
Because no personal user profiles are stored persistently, leaving a voice channel or stopping playback clears your active queue data. For any privacy inquiries, email `guyexotic3@gmail.com` or open an issue at [github.com/mugazhvan/chandra-legal](https://github.com/mugazhvan/chandra-legal/issues).
