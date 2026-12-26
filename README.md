# VirendraBabuEdmKing — DJ Remix Portal (VS Code Ready)

## VS Code me kaise chalayein
1. `VirendraBabuEdmKing-VSCode.zip` extract karo.
2. VS Code open karo -> **File -> Open Folder...** -> extracted `VirendraBabuEdmKing` folder select karo.
3. Extensions me **Live Server** install karo (by Ritwick Dey).
4. `index.html` par right-click karo -> **Open with Live Server** (ya `start-windows.bat` double-click karo).
5. Direct Chrome/Edge/Phone browser me bhi `index.html` khol sakte ho — bina internet ke instantly load hota hai.

## Dusre phone par same Wi-Fi se kholna
1. Windows PC aur phone ko ek hi Wi-Fi network se connect karo.
2. PC par `start-phone-link.bat` double-click karo. Jo window khulegi usme `http://...:8000` link dikhega.
3. Wahi link phone ke browser me kholo. Server chalne tak PC on aur batch window open rehni chahiye. Firewall prompt aaye to **Private networks** par access allow karo.

Yeh link sirf same Wi-Fi/LAN ke liye hai; public internet link nahi hai. App ka current data browser ke local storage me hota hai, isliye doosre phone par songs/admin data automatically sync nahi honge. Har device apna local data rakhega. Kisi bhi internet connection se sab devices par same songs/data chahiye to cloud hosting ke saath shared database aur media storage bhi set up karna hoga.

## Public website / Google Search
GitHub Pages ke liye repository me `VirendraBabuEdmKing` folder ko jaisa hai waisa hi rakho aur default branch ko `main` ya `master` par push karo. `.github/workflows/pages.yml` automatic deploy workflow hai. GitHub repository me **Settings → Pages → Build and deployment → Source: GitHub Actions** select karne ke baad Actions tab me successful **Deploy DJ portal to GitHub Pages** run ka public URL milega. Is workflow ko workspace ke parent folder ko GitHub repository banakar use karne ke liye configure kiya gaya hai.

Public URL milne ke baad Google Search Console me site add karke ownership verify karo aur URL Inspection se homepage indexing request bhejo. Google me aana turant ya guaranteed nahi hota. Public deployment se app visitors ko dikhne lagega; is current static/local-storage version ka admin, songs aur uploads devices ke beech sync nahi hote, aur yeh private data host karne ka secure backend nahi hai.

## Files Included
- `index.html` — Complete single-file web app (User Panel, Remixer Folders, Add Remixer Portal, Song Upload Studio, Single-Owner Admin Panel, IndexedDB Media Vault, Mobile Download Engine, TV Mode).
- `database_schema.sql` — Optional PostgreSQL / Supabase backend schema.
- `.vscode/settings.json` & `.vscode/launch.json` — Live Server & Chrome F5 debug config (port 5500).
- `start-windows.bat` — Windows 1-click launcher.
- `start-phone-link.bat` / `start-phone-link.ps1` — Same Wi-Fi par phone se app kholne ke liye temporary local web server.
