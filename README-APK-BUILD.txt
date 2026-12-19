B SUPPLIER LIST - ANDROID APK BUILD

Upload/merge these files into the ROOT of your existing b-supplier-list repository:
- package.json
- capacitor.config.json
- www/ (folder and its files)
- .github/workflows/build-apk.yml

Keep your existing GitHub Pages files (index.html, manifest.json, sw.js, icons) as they are.

After committing, open the repository's Actions tab.
Choose "Build B Supplier List APK" if needed, then open the latest successful run.
Download the artifact named "B-Supplier-List-APK".
Extract the ZIP artifact and install app-debug.apk on your Android phone.
