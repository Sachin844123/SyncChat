# SecureChat

A simple, secure chat application with end-to-end encryption. No accounts required - just share a link and start chatting privately.

## Features

- 🔐 **End-to-end encryption** - Your messages are private
- ⚡ **Real-time messaging** - Instant message delivery
- 🚫 **No registration** - Start chatting immediately
- �  **Mobile-friendly** - Works great on phones and tablets
- � **Shaire links** - Send a link to start a secure chat
- ⏰ **Auto-expire** - Sessions expire after 24 hours

## Quick Start

1. **Install Node.js** (if you don't have it)

2. **Download and run**
   ```bash
   npm install
   npm start
   ```

3. **Open your browser**
   ```
   http://localhost:3000
   ```

4. **Start chatting**
   - Click "Create New Chat"
   - Share the generated link with someone
   - Start your secure conversation

## How It Works

1. **Create a chat** - Generate a unique, secure link
2. **Share the link** - Send it to your chat partner
3. **Chat securely** - Messages are encrypted end-to-end
4. **Auto-cleanup** - Sessions expire automatically

## Security

- **AES-256 encryption** - Military-grade security
- **No message storage** - Messages never saved on server
- **Secure key exchange** - Keys generated in your browser
- **Private sessions** - Only 2 people per chat

## Mobile Experience

- **Fixed input bar** - Easy typing on mobile
- **Touch-friendly buttons** - Optimized for phones
- **Responsive design** - Works on all screen sizes
- **Smooth animations** - Modern mobile interface

## Project Files

```
├── server.js          # Main server
├── package.json       # Dependencies
└── public/
    ├── index.html     # Home page
    ├── chat.html      # Chat interface
    ├── styles.css     # Desktop styles
    ├── mobile_view.css # Mobile styles
    ├── chat.js        # Chat logic
    └── e2ee.js        # Encryption
```


## Technical Details

For developers who want to understand the encryption and technical implementation, see [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md).

## License

MIT License - Use it however you want!

---

**Simple. Secure. Private.**

