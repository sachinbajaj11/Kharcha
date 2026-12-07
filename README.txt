KHARCHA - BUILD THE APK (free, about 5 minutes, done on a computer)

1. Make a free account at github.com and create a new repository
   (any name, e.g. kharcha). Keep it Private if you like.
2. Open the repository, click "Add file" > "Upload files", and drag in
   EVERYTHING from this folder, including the hidden ".github" folder,
   "www", package.json, capacitor.config.json and .gitignore.
   Click "Commit changes". (Branch must be "main".)
3. Click the "Actions" tab. If asked, click "I understand my workflows,
   go ahead and enable them". Open "Build APK" and click "Run workflow".
4. Wait about 5 minutes until it shows a green tick. Open that run and
   download "kharcha-apk" from the Artifacts section at the bottom.
5. Unzip it. You get app-debug.apk. Send it to your phone (WhatsApp to
   yourself, Google Drive, USB).
6. On the phone, tap the file and allow "Install unknown apps" when asked.
   If Play Protect warns you, choose "Install anyway" (the app is
   self-signed, it is your own app).

Note: the app keeps its data inside the app on your phone. It starts with
HDFC 55,084 and BOB 968.79, separate from the web version.
