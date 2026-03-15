# Web Shogi - Project Overview

Web Shogi is a shogi app that runs in the browser. It supports offline matches (local 2-player) and online matches (using Firebase Realtime Database).

## Links

- **Repository**: https://github.com/hanarikedaruma/shogi-app

## Project Structure

```
shogi/
|-- public/              # Firebase Hosting public directory
|   |-- index.html       # Main HTML
|   |-- script.js        # Game logic (Shogi engine)
|   |-- style.css        # Stylesheet
|   |-- online.js        # Online match module (Firebase)
|   |-- 404.html         # 404 error page
|-- __mocks__/
|   |-- firebase-mock.js # Firebase mock for testing
|-- shogi.test.cjs       # Game logic tests
|-- shogi.extended.test.cjs  # Extended tests (checkmate, special rules)
|-- online.test.js       # Online feature tests
|-- firebase.json        # Firebase config
|-- package.json         # npm config
```

## Feature List

| Feature | Description |
|------|------|
| Offline Matches | Play with two people on the same device |
| Online Matches | Real-time matches via Firebase |
| Check Detection | Evaluate if the King is in check |
| Checkmate Detection | Detect no legal moves and determine win/loss |
| Piece Promotion | Select promotion in the promotion zone |
| Piece Drops | Use captured pieces from your hand |
| Nifu Prevention | Prohibit placing two Pawns on the same file |

### Shogi Rule Support

- Movement of all piece types (King, Rook, Bishop, Gold, Silver, Knight, Lance, Pawn)
- Movement of promoted pieces (Dragon, Horse, etc.)
- Piece drop system
- Check and illegal move prevention
- Checkmate detection
- Nifu prohibition
- Drop prohibition areas (Pawn/Lance on 1st rank, Knight on 1st-2nd ranks)

## How to Play Online

1. **Create a Room**: Click "Create Room" to generate a room ID.
2. **Share Room ID**: Tell the room ID to your opponent.
3. **Join**: The opponent enters the ID and clicks "Join".
4. **Start Match**: When both are connected, the match starts (Sides automatically assigned).

## Tests

```bash
npm test
```

| File | Content |
|---------|------|
| `shogi.test.cjs` | Basic game logic (movement, promotion, drops, check, etc.)|
| `shogi.extended.test.cjs` | Extended tests (checkmate, special rules, Nifu, etc.)|
| `online.test.js` | Online features (room creation, joining, sync)|

Total **38 tests** passed.

## Deployment

```bash
# Deploy to Firebase Hosting
npm run deploy

# Test & Deploy (All-in-one)
npm run test-deploy
```

## Development Environment

| Item | Content |
|------|------|
| Language | HTML / CSS / JavaScript (ESModule) |
| Test Framework | Jest 30.x + jest-environment-jsdom |
| Hosting | Firebase Hosting |
| Database | Firebase Realtime Database |

## Update History

| Version | Content |
|----------|------|
| v1.0.0 | Initial release (Shogi engine, online matches, Firebase Hosting support, test suite) |
