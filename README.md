# UDP Message Exchange - WebRTC Demo

Two static HTML pages that enable message exchange using WebRTC Data Channels (which use UDP transport under the hood).

## 🚀 Features

- **Peer-to-peer communication** using WebRTC (UDP transport)
- **Mobile-responsive design** - works great on phones and tablets
- **No server required** for messaging (uses STUN for connection setup)
- **Beautiful modern UI** with gradient backgrounds
- **Real-time message delivery**

## 📱 Pages

### sender.html
- Send messages to the receiver
- Purple gradient theme
- Shows connection status

### receiver.html  
- Receive and display messages
- Pink gradient theme
- Shows message history with timestamps

## 🔧 How to Use

### Setup (One-time)

1. Open `sender.html` on one device/browser
2. Open `receiver.html` on another device/browser

### Connection Process

**On Sender:**
1. Click "Create Offer"
2. Copy the offer text that appears
3. Send it to the receiver (via email, chat, etc.)

**On Receiver:**
1. Paste the offer from sender
2. Click "Create Answer"
3. Copy the answer text that appears
4. Send it back to the sender

**On Sender:**
1. Paste the answer from receiver
2. Click "Submit Answer"
3. Connection established! ✅

### Sending Messages

Once connected, simply type your message in the sender page and click "Send Message" (or press Enter).

The message will appear instantly on the receiver page!

## 🌐 How It Works

- Uses **WebRTC Data Channels** for direct peer-to-peer communication
- Data channels use **UDP transport** by default (with TCP fallback)
- STUN servers help establish the connection through NAT/firewalls
- The offer/answer exchange is the "signaling" process
- After signaling, messages flow directly between peers

## 💻 Testing Locally

Simply open the HTML files in your browser:

```bash
# Open in your default browser
open sender.html
open receiver.html

# Or use a local server
python3 -m http.server 8000
# Then visit: http://localhost:8000/sender.html
```

## 📱 Mobile Testing

1. Host the files on a local server or upload to any web host
2. Access the URLs from your mobile devices
3. Follow the same connection process
4. Works great on iOS Safari and Android Chrome!

## 🔒 Privacy & Security

- All messages are sent **peer-to-peer** (not through a server)
- Connection is direct between the two browsers
- STUN servers only help with initial connection setup
- No message data is stored or logged

## 🛠 Technical Notes

- WebRTC Data Channels use UDP by default (SCTP over UDP)
- Falls back to TCP if UDP is blocked
- Works across different networks (using ICE/STUN)
- No external dependencies - pure HTML/CSS/JavaScript

Enjoy secure, real-time messaging! 🎉

