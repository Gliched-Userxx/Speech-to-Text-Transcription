# 🌐 Audio Transcriber Website - Setup Guide

A beautiful, easy-to-use web interface for transcribing audio files.

---

## 📋 What You Need

- Python 3.7+
- Internet connection (for Google Speech API)
- Web browser (Chrome, Firefox, Safari, Edge)

---

## 🚀 Quick Start (5 minutes)

### Step 1: Download Files

Download these files to your "Speech to text transcription" folder:
- `app.py` - Backend server
- `templates/index.html` - Web interface (create `templates` folder if needed)
- `requirements.txt` - Dependencies

### Step 2: Install Libraries

Open terminal/command prompt in your folder:

```bash
pip install Flask SpeechRecognition pydub
```

Or use requirements file:
```bash
pip install -r requirements.txt
```

### Step 3: Run the Server

```bash
python app.py
```

You'll see:
```
🎙️ AUDIO TRANSCRIBER - WEB VERSION
✅ Server starting...
📍 Open your browser: http://localhost:5000
🎤 Upload audio file and click Transcribe
Press Ctrl+C to stop the server
```

### Step 4: Open in Browser

Click or copy-paste: **http://localhost:5000**

---

## 💻 How to Use

### 1. Upload Audio File
- Click the upload box OR drag & drop your file
- Supported: WAV, MP3, FLAC, OGG (Max 25 MB)

### 2. Transcribe
- Click the "Transcribe" button
- Wait for processing (30 seconds for 1 minute audio)

### 3. Get Results
- Transcription appears on screen
- Copy to clipboard or download as .txt file

---

## 🎨 Features

✅ **Drag & Drop** - Easily upload files  
✅ **Live Preview** - See file info before transcribing  
✅ **Beautiful UI** - Modern, responsive design  
✅ **Copy to Clipboard** - One-click copy  
✅ **Download** - Save as text file  
✅ **Error Messages** - Clear, helpful errors  
✅ **Mobile Friendly** - Works on phones & tablets  

---

## 📁 Folder Structure

```
Speech to text transcription/
├── app.py                 ← Main server
├── requirements.txt       ← Dependencies
├── templates/
│   └── index.html        ← Web interface
└── uploads/              ← (Created automatically)
```

---

## 🛠️ Troubleshooting

### "ModuleNotFoundError: No module named 'flask'"
```bash
pip install Flask
```

### "No module named 'speech_recognition'"
```bash
pip install SpeechRecognition
```

### "Port 5000 already in use"

Change port in `app.py` line 86:
```python
app.run(debug=True, host='localhost', port=5001)  # Use 5001 instead
```

Then visit: http://localhost:5001

### "Speech not recognized"
- Try clearer audio
- Reduce background noise
- Speak clearly and close to microphone

### "API Error: Forbidden"
- Check internet connection
- Google API may be rate-limited
- Wait a minute and try again

---

## 📊 Supported Audio Formats

| Format | Works | Notes |
|--------|-------|-------|
| WAV    | ✅    | Recommended |
| MP3    | ✅    | May need FFmpeg |
| FLAC   | ✅    | May need FFmpeg |
| OGG    | ✅    | May need FFmpeg |
| M4A    | ✅    | May need FFmpeg |

**To support MP3/FLAC/OGG, install FFmpeg:**

macOS:
```bash
brew install ffmpeg
```

Ubuntu/Debian:
```bash
sudo apt install ffmpeg
```

Windows:
Download from https://ffmpeg.org/download.html

---

## 🔧 Customization

### Change Server Port
Edit `app.py`, line 86:
```python
app.run(debug=True, host='localhost', port=8000)  # Use 8000
```

### Disable Debug Mode (for production)
Edit `app.py`, line 86:
```python
app.run(debug=False, host='0.0.0.0', port=5000)
```

### Change Upload Folder Size Limit
Edit `app.py`, line 15:
```python
MAX_FILE_SIZE = 50 * 1024 * 1024  # 50 MB instead of 25 MB
```

### Change Colors/Styling
Edit `templates/index.html`, CSS section:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  /* Change colors */
```

---

## 📱 Access from Other Devices

Want to use it on your phone or another computer?

### On Local Network

In `app.py`, change line 86:
```python
app.run(debug=True, host='0.0.0.0', port=5000)
```

Find your computer's IP:
- **Windows:** `ipconfig` → find IPv4 Address
- **Mac/Linux:** `ifconfig` → find inet address

Then on other device, visit: `http://YOUR_IP:5000`

Example: `http://192.168.1.100:5000`

---

## 🔒 Security Notes

⚠️ **For Local Use Only**

The default setup is for local/network use. For internet exposure:
- Add authentication
- Use HTTPS
- Add CORS headers
- Validate file types strictly

---

## 📖 API Endpoints

If you want to build your own frontend:

### POST `/api/transcribe`

Upload audio and get transcription:

```bash
curl -X POST \
  -F "audio_file=@recording.wav" \
  http://localhost:5000/api/transcribe
```

Response (success):
```json
{
  "status": "success",
  "transcription": "Hello, this is a test recording."
}
```

Response (error):
```json
{
  "status": "error",
  "message": "Could not understand audio. Try clearer recording."
}
```

### GET `/api/health`

Check if server is running:
```bash
curl http://localhost:5000/api/health
```

Response:
```json
{
  "status": "ok"
}
```

---

## ⚡ Performance Tips

### For Faster Transcription
1. Use **WAV format** (faster than MP3)
2. **Mono audio** (faster than stereo)
3. **Clear speech** (faster processing)
4. **Shorter files** (split long audio into parts)

### For Better Accuracy
1. **Quiet environment** (less background noise)
2. **Clear pronunciation** (speak clearly)
3. **Normal speed** (not too fast, not too slow)
4. **Close microphone** (record at good volume)

---

## 🎓 Next Steps

### Learn More
- Read `app.py` code (well-commented)
- Explore `templates/index.html` (frontend code)
- Check example usage

### Improve It
- Add language selection
- Support multiple files
- Add audio preview
- Connect to database

### Deploy It
- Use Heroku, Railway, or PythonAnywhere
- Add Docker support
- Set up continuous deployment

---

## 📞 Common Questions

**Q: Can I run this on my phone?**
A: Not directly. You can access it from phone browser if server is on same network.

**Q: How long does transcription take?**
A: ~30 seconds for 1 minute of audio (depends on audio quality & internet)

**Q: Is it free?**
A: Yes! Uses Google's free Speech API tier.

**Q: Can I use this offline?**
A: No, requires internet for Google API. Use Sphinx library for offline.

**Q: How accurate is transcription?**
A: 85-95% for clear audio. Varies by audio quality.

---

## 🎉 You're All Set!

```bash
python app.py
# Then visit http://localhost:5000
```

Enjoy! 🚀
