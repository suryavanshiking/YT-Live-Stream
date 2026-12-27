# YT Live Stream 24/7 — Free YouTube Playlist & GDrive Live Streamer

Run a **24/7 YouTube Live stream** from your existing **YouTube Playlists** (zero storage) or **Google Drive MP4 videos** using **GitHub Actions** and **FFmpeg** — with zero server cost.

- **Live Web Studio:** [https://suryavanshiking.github.io/YT-Live-Stream/](https://suryavanshiking.github.io/YT-Live-Stream/)
- **Made by:** [Media Byte](https://mediabyte.in)
- **Developer:** Deep Suryavanshi
- **Contact:** [mediabyte247@gmail.com](mailto:mediabyte247@gmail.com)

---

## Features
- **YouTube Playlist Mode (Zero Storage):** Streams videos directly via `yt-dlp` + `FFmpeg (-c copy)` without downloading them to disk.
- **Google Drive Video Mode:** Downloads your shared MP4 video and loops it 24/7.
- **Free & Lightweight:** Runs on GitHub Actions so your PC does not need to stay on.
- **Privacy-First:** Stream keys stay encrypted inside **GitHub Repository Secrets** and never appear in logs or public code.
- **Mobile App Look & Desktop Website:** Responsive web generator ready for GitHub Pages.

---

## Quick Setup (3 Steps)

### 1. Fork This Repository
Click **Fork** (top-right) to copy this repository to your own GitHub account. Keep it **Public** if you want unlimited free GitHub Actions minutes.

### 2. Add Repository Secrets
Go to your forked repo → **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret Name | Value | Required |
| :--- | :--- | :--- |
| `YOUTUBE_STREAM_KEY` | Your YouTube Studio → Go Live Stream Key | Yes |
| `PLAYLIST_URL` | Your YouTube Playlist URL (Public or Unlisted) | For Playlist Mode |
| `GDRIVE_FILE_ID` | Google Drive MP4 File ID (`Anyone with the link`) | For GDrive Mode |

### 3. Start Live Stream
1. Open the **Actions** tab in your repository.
2. Select **YT Live Stream 24/7**.
3. Click **Run workflow**, choose `playlist` or `gdrive`, and click **Run workflow**.

---

## Enable GitHub Pages (Web App)
1. Go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Your studio will be live at `https://<your-username>.github.io/YT-Live-Stream/`.

## Optional: Enable "Sign in with Google"
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. Enable **YouTube Data API v3** and **Google Drive API**.
3. Configure the **OAuth consent screen** and create an **OAuth client ID (Web application)**.
4. Add `https://<your-username>.github.io` under **Authorized JavaScript origins**.
5. Replace `GOOGLE_CLIENT_ID` inside `index.html` with your Client ID.

---

## Security Note
Never paste your real YouTube Stream Key directly into `live.yml` or `index.html` when pushing to a public repository. Always store it inside **GitHub Secrets**.

---

## About Media Byte
**[Media Byte](https://mediabyte.in)** is a digital marketing, web development, YouTube growth, and creator-tools studio founded and developed by **Deep Suryavanshi**.

For support or custom automation: **mediabyte247@gmail.com**

## License
Released under the [MIT License](LICENSE).
