IMAGECRYPT

IMAGECRYPT is an offline-first Android app that encrypts text with PBKDF2 + AES-256-GCM and embeds the encrypted bytes in the RGB least-significant bits of a PNG image.


Features


Encrypt text into PNG images.

Decrypt from the original exported PNG with the same password.

PBKDF2-HMAC-SHA-256 key derivation (310,000 iterations).

AES-256-GCM authenticated encryption.

No network requests and no server-side storage.

Android file save/share using Capacitor plugins.


Important limitations


Use the original PNG output. Resizing, cropping, editing, screenshots, JPEG conversion, or messaging apps that recompress images can destroy the hidden data.

The image must have enough pixel capacity for the message.

Keep a backup of the exported PNG and password. There is no password recovery.

LSB steganography hides data but does not make the image undetectable to steganalysis.

This is a starter project. Arrange an independent security review before relying on it for high-value secrets.


Build APK using Android + GitHub


Extract this project on your Android phone.

Push the files to a GitHub repository on the main branch.

Open the repository's Actions tab.

Select Build IMAGECRYPT APK and tap Run workflow, or push a commit.

Wait for the workflow to finish successfully.

Open the completed run and download the IMAGECRYPT-debug-apk artifact.

Extract the artifact ZIP and install app-debug.apk. If Android blocks installation, allow your file manager/browser to install unknown apps for this one installation.


Local web preview in Termux

Install Node.js, then:


npm install
npm run dev -- --host 0.0.0.0

Open the local address printed by Vite in your phone browser.


Android project generation

The GitHub Actions workflow generates the native Android wrapper on every clean build. This avoids needing the Android SDK on your phone.


