<div align="center">

<img src=".github/assets/banner.png" alt="Tinh Linh Khoi Nguyen" width="100%">

### Source code of the 2D online RPG **Tinh Linh Khởi Nguyên** (TLNT)

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="libGDX" src="https://img.shields.io/badge/libGDX-1.12.1-E74A45?style=for-the-badge">
  <img alt="Netty" src="https://img.shields.io/badge/Netty-4.1-2E7D32?style=for-the-badge">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
</p>
<p>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="Web" src="https://img.shields.io/badge/Web%20(HTML5)-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="iOS" src="https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white"></p>

[**Client**](TinhLinhKhoiNguyen-Client/) · [**Server**](TinhLinhKhoiNguyen-Server/) · [**Quick start**](#-quick-start) · [**Windows local setup**](#-local-test-on-windows) · [**Architecture**](#-architecture)

</div>

---

## 📦 What's inside

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 <a href="TinhLinhKhoiNguyen-Client/">TinhLinhKhoiNguyen-Client</a></h3>
      <p>libGDX client: one Java code base for <b>Windows PC, Android, Web (HTML5) and iOS</b>.</p>
      <ul>
        <li>Spine skeleton animation, encrypted asset packs</li>
        <li>Web build via TeaVM (JavaScript + WebAssembly)</li>
        <li>One-command release builds with <code>build.bat</code></li>
      </ul>
      <p>➡️ <a href="TinhLinhKhoiNguyen-Client/README.md">Client README</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🖥️ <a href="TinhLinhKhoiNguyen-Server/">TinhLinhKhoiNguyen-Server</a></h3>
      <p>Java 17 game server on <b>Netty</b> + <b>MySQL / MariaDB</b>, with the <code>DataGame</code> resource files.</p>
      <ul>
        <li>TCP for native clients, WebSocket for the browser</li>
        <li>Built-in web admin panel</li>
        <li>SQL setup files and an asset-key checker</li>
      </ul>
      <p>➡️ <a href="TinhLinhKhoiNguyen-Server/README.md">Server README</a></p>
    </td>
  </tr>
</table>

## ✨ Game features

| | | |
|---|---|---|
| ⚔️ **Combat & PvP**: skills, combos, critical hits, PK | 🐉 **World bosses**: altars, Thunder Field, Linh Mộc dungeon | 🏆 **Tournaments & rankings**: weekly top, arena |
| 🛡️ **Tribes**: tribe skills, emblems, logs | 🔨 **Forging**: upgrade, refine, elements, souls, brewing | 🐾 **Pets & badges** |
| 🎣 **Life skills**: fishing, farming, gathering, plants | 💰 **Economy**: market, trading, shops, mail | 📜 **Quests**: main story, daily quests, achievements |
| 🎁 **Events**: lucky wheel, gift codes, welfare, Mid-Autumn | 💤 **Offline training** and auto-play | 🛠️ **Admin panel**: edit data live, manage accounts |

## 🧭 Architecture

```mermaid
flowchart LR
    subgraph Players
        PC[🖥️ PC]
        AND[📱 Android]
        IOS[🍎 iOS]
        WEB[🌐 Browser]
    end

    subgraph Server["TinhLinhKhoiNguyen-Server"]
        GS[Game server<br/>Netty]
        ADM[Admin panel<br/>127.0.0.1:8090]
    end

    HTTP[(🗂️ DataGame<br/>nginx / CDN)]
    DB1[(tlnt_data<br/>static data)]
    DB2[(tlnt_server<br/>accounts & characters)]

    PC & AND & IOS -- "TCP 7502" --> GS
    WEB -- "WebSocket 7503" --> GS
    PC & AND & IOS & WEB -- "HTTP: data packs + asset zips" --> HTTP
    GS --> DB1
    GS --> DB2
    ADM --- GS
```

On connect, the server sends the client the **asset decryption keys**, the **DataGame URL** and the
**server list**. The client then downloads any data or resource packs it is missing over HTTP.

## 🚀 Quick start

### 🪟 Local test on Windows

This starts the database, game data web server, game server, and desktop client on one PC.

**Requirements:** Git, JDK 20, MySQL/MariaDB (XAMPP is fine), and Python 3. The first client/server launch downloads build dependencies, so it needs internet access.

1. Start MySQL in XAMPP, then open `http://localhost/phpmyadmin`. In the **SQL** tab, create the two databases:

   ```sql
   CREATE DATABASE tlnt_data CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE DATABASE tlnt_server CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. In phpMyAdmin, select `tlnt_data` → **Import** → choose `TinhLinhKhoiNguyen-Server/database/tlnt_data.sql` → **Go**. Repeat for `tlnt_server` with `tlnt_server_schema.sql`. The account schema is empty by design. Then select `tlnt_data` → **SQL** and enable the local server row:

   ```sql
   UPDATE server_list
   SET name = 'Local TLKN', host = '127.0.0.1', port = 7502, enabled = 1
   WHERE id = 1;
   ```

3. Open PowerShell in the repository folder and serve `DataGame` (leave this window open):

   ```powershell
   cd .\TinhLinhKhoiNguyen-Server
   py -m http.server 8080 --bind 127.0.0.1
   ```

4. In a second PowerShell window, configure and start the game server:

   ```powershell
   cd .\TinhLinhKhoiNguyen-Server\TLKN-Server
   Copy-Item server.properties.example server.properties
   notepad server.properties
   .\start.bat
   ```

   The example config already points to local MySQL on port `3306` with user `root` and no password, and to the local `DataGame` web server. If your MySQL credentials or port differ, update `db.user`, `db.password`, `db.url`, and `db.player.url` in `server.properties`.

5. In a third PowerShell window, launch the desktop client:

   ```powershell
   cd .\TinhLinhKhoiNguyen-Client
   .\gradlew.bat desktop:run
   ```

   Log in to the enabled local server. The database contains **no default account**: choose **Đăng ký**, enter a username (4–20 letters, digits, or `_`), password (6–32 characters), valid email, and the on-screen CAPTCHA. On first login, create a character name (5–16 letters/numbers; spaces and Vietnamese letters are supported).

For a Linux/macOS setup, production configuration, or troubleshooting, see the [Server README](TinhLinhKhoiNguyen-Server/README.md) and [Client README](TinhLinhKhoiNguyen-Client/README.md).

<details open>
<summary><b>1. Server</b> (JDK 17+, MySQL/MariaDB)</summary>

```bash
# create the databases (utf8mb4) and import the SQL files
mysql -u root -p -e "CREATE DATABASE tlnt_data CHARACTER SET utf8mb4; CREATE DATABASE tlnt_server CHARACTER SET utf8mb4;"
mysql -u root -p tlnt_data   < TinhLinhKhoiNguyen-Server/database/tlnt_data.sql
mysql -u root -p tlnt_server < TinhLinhKhoiNguyen-Server/database/tlnt_server_schema.sql

# serve DataGame over HTTP (local test, keep it running in its own terminal)
cd TinhLinhKhoiNguyen-Server
python -m http.server 8080

# in a second terminal: configure + run
cd TinhLinhKhoiNguyen-Server/TLKN-Server
cp server.properties.example server.properties
./start.sh            # Windows: start.bat
```

Full guide, including nginx/XAMPP setup, the server list and asset keys:
[Server README](TinhLinhKhoiNguyen-Server/README.md).
</details>

<details>
<summary><b>2. Client</b> (JDK 20)</summary>

```bash
cd TinhLinhKhoiNguyen-Client
gradlew desktop:run
```

Android, Web, iOS and release builds: [Client README](TinhLinhKhoiNguyen-Client/README.md).
</details>

## 🗂️ Repository layout

```
TinhLinhKhoiNguyen/
├── TinhLinhKhoiNguyen-Client/     libGDX client (core, desktop, android, web, ios)
└── TinhLinhKhoiNguyen-Server/
    ├── TLKN-Server/               Java game server (Maven)
    ├── DataGame/                  files the client downloads over HTTP
    ├── database/                  SQL: static data + empty account schema
    └── tools/                     asset-key checker
```

<div align="center">
<sub>Made with ☕ and libGDX</sub>
</div>
