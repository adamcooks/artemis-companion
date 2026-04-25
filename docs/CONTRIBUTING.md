# Contributing to Artemis Companion

Thank you for wanting to help. This is a community project built around a watch designed for kids learning to code — contributions of all sizes are welcome.

## Ways to Contribute

### 1. Run the GATT Inspector and Share Your Dump

This is the most valuable thing you can do right now. The BLE protocol between the watch and a companion app is not officially documented, so we're building the documentation from community-submitted GATT dumps.

1. Open `tools/artemis-gatt-inspector.html` in Chrome
2. Connect to your watch
3. Click **READ ALL READABLE** then **DOWNLOAD JSON**
4. Open a new issue using the **GATT Dump** template and attach the file

If multiple people submit dumps from different firmware versions, we can track changes over time.

### 2. Report Bugs

Use the **Bug Report** issue template. Please include:

- Your OS and browser version
- Watch firmware version (visible in the watch settings or from a GATT dump)
- Steps to reproduce
- What you expected vs. what happened

### 3. Suggest Features

Use the **Feature Request** template. Keep the scope in mind — this app aims to do a small number of things very well, not everything Gadgetbridge does.

### 4. Submit Code

**Before starting significant work**, open an issue to discuss it. We don't want you to spend time on something that conflicts with the roadmap or that's already being worked on.

#### Setup

There's no build step right now — the tools and app are plain HTML/JS/CSS. Just open the files in Chrome.

For future PWA work:
```bash
git clone https://github.com/YOUR_USERNAME/artemis-companion
cd artemis-companion
# Serve locally (any static server works)
npx serve .
# Then open http://localhost:3000/app/ in Chrome
```

#### Code Style

- Plain HTML, CSS, and vanilla JavaScript — no frameworks required for the core app
- No build pipeline required for contributions (keep it accessible)
- Comments for anything non-obvious, especially BLE protocol details
- Every characteristic UUID that's reverse-engineered should be documented in `docs/BLE_PROTOCOL.md`

#### Pull Request Process

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make your changes
4. Test in Chrome on Android (primary target) and Chrome on desktop
5. Open a PR with a clear description of what changed and why
6. Reference any related issues

#### Commit Messages

Follow conventional commits loosely:
```
feat: add time sync on connect
fix: handle watch disconnect gracefully
docs: document notification characteristic UUID
tool: update GATT inspector to read descriptors
```

---

## What We're Not Looking For

- Dependencies on app stores or accounts of any kind
- Features that require a server or cloud backend
- Code that only works on one platform without a clear reason
- Anything that requires the user to be 13+ to run

## Code of Conduct

Be kind. This project exists partly because a parent wanted their kid to be able to use a watch they were given. Keep that spirit in mind.
