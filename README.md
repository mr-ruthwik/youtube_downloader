# YT Downloader

A web-based YouTube downloader application that allows users to download videos as MP3 (audio) or MP4 (video) formats with real-time progress tracking via Server-Sent Events (SSE).

---

## File Structure & Usage

| File | Purpose |
|------|---------|
| **index.html** | Frontend UI that provides the input form, download buttons, and real-time queue management with progress tracking. |
| **style.css** | Stylesheet with dark theme design system, responsive layout, animations, and progress bar color gradients. |
| **server.js** | Express.js backend that handles YouTube URL validation, spawns yt-dlp processes, manages SSE streams, and sends file data to clients. |
| **package.json** | Node.js project manifest defining dependencies (express, dotenv) and project metadata. |
| **package-lock.json** | Locked dependency versions ensuring reproducible installs across environments. |
| **nixpacks.toml** | Deployment configuration that installs yt-dlp and ffmpeg as system dependencies for production environments. |
| **.gitignore** | Specifies files/folders to exclude from version control (e.g., temp files, node_modules). |
| **yt-dlp.exe** | Windows executable binary for extracting video metadata and downloading YouTube content. |
| **ffmpeg.exe** | Windows executable binary for audio/video transcoding and MP3 conversion. |
| **ffprobe.exe** | Windows executable binary for analyzing media file properties and streams. |

---

## Prerequisites

- **Node.js** (v14 or higher)
- **npm** (Node Package Manager)
- **yt-dlp** & **ffmpeg** (included in this project for Windows; Linux/Mac users should install via package manager)

---

## Installation & Execution Steps

### Step 1: Install Node Dependencies
```bash
npm install
```
This installs Express.js and dotenv from package.json.

### Step 2: Set Environment Variables (Optional)
Create a `.env` file in the project root:
```
PORT=3000
```
Default port is 3000 if not specified.

### Step 3: Start the Server
```bash
node server.js
```
Expected output:
```
Server running on port 3000
```

### Step 4: Access the Application
Open your web browser and navigate to:
```
http://localhost:3000
```

### Step 5: Download a Video
1. Paste a YouTube URL into the input field
2. Click **"Download MP4"** for video or **"Download MP3"** for audio
3. Monitor real-time progress in the download queue
4. File downloads automatically when complete
5. Click **"Cancel"** to stop an active download or **"Clear done"** to remove completed items

---

## How It Works

### Frontend (index.html + style.css)
- User enters a YouTube URL and selects format (MP4 or MP3)
- Opens a Server-Sent Events (SSE) connection to `/start` endpoint
- Receives real-time messages: fetching, progress updates, metadata (speed/ETA), and file data
- Displays responsive queue with color-coded progress bars
- Auto-downloads file as blob when complete

### Backend (server.js)
- **Rate Limiting**: Limits each IP to 10 requests per minute
- **URL Validation**: Ensures valid YouTube URLs only
- **Title Fetching**: Retrieves video title using yt-dlp
- **Download Process**: 
  - MP3: Extracts audio and converts to MP3 via ffmpeg
  - MP4: Downloads best available video + audio streams and merges them
- **Progress Streaming**: Sends real-time updates via SSE
- **File Delivery**: Encodes completed file as base64 and sends to frontend for browser download
- **Cleanup**: Automatically deletes temporary files after download

---

## Features

✅ Download YouTube videos as MP4 (video) or MP3 (audio)  
✅ Real-time progress tracking with visual progress bars  
✅ Color-coded progress (red → orange → yellow → green)  
✅ Download speed and ETA display  
✅ Multiple simultaneous downloads  
✅ Cancel in-progress downloads  
✅ Rate limiting (10 requests/min per IP)  
✅ URL validation to prevent invalid requests  
✅ Responsive dark UI optimized for mobile and desktop  
✅ Automatic file cleanup and blob-based downloads  

---

## Deployment

### Using Nixpacks (Recommended for Production)
The included `nixpacks.toml` automatically installs yt-dlp and ffmpeg:
```bash
nixpacks build .
```

### Using Docker
```dockerfile
FROM node:18-alpine
RUN apk add --no-cache yt-dlp ffmpeg
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["node", "server.js"]
```

### Environment Variables for Production
Set `PORT` environment variable before running:
```bash
PORT=8080 node server.js
```

---

## Error Handling

| Error | Cause | Solution |
|-------|-------|----------|
| "Invalid YouTube URL" | Malformed or non-YouTube URL | Paste valid YouTube link |
| "Title fetch failed" | Video is private/age-restricted/unavailable | Try different video |
| "Download failed" | Network issue or video unavailable | Check connection, try again |
| "Connection lost" | Client disconnected during download | Restart download |
| "Too many requests" | Rate limit exceeded (>10/min) | Wait 1 minute before retrying |

---

## Technical Stack

- **Frontend**: Vanilla HTML, CSS, JavaScript with EventSource API
- **Backend**: Node.js + Express.js
- **Media Tools**: yt-dlp (downloading), ffmpeg (transcoding)
- **Deployment**: Nixpacks, Docker compatible
- **Communication**: Server-Sent Events (SSE) for real-time updates

---

## License

ISC
