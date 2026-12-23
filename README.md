<p align="center">
  <img src="https://i.imgur.com/LyHic3i.gif" width="45%"/>
  <img src="https://i.imgur.com/LyHic3i.gif" width="45%"/>
</p>

<!-- ANIME BANNER IMAGE -->
<p align="center">
  <img src="watermarked_img_11788058825071019366.jpg" alt="SANTA-V1 bot Anime Banner" width="85%" style="border-radius: 15px;"/>
</p>

<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=35&duration=3000&pause=1000&color=FF2A2A&center=true&vCenter=true&width=500&lines=%F0%9F%8E%85+SANTA-V1+bot+%F0%9F%8E%85;MADE+BY+KID+SANCHO;VERSION+%3A+TEST" alt="SANTA-V1 bot Glowing Title" />
</h1>

<p align="center">
  <a href="https://toxxic-site.vercel.app/">
    <img src="https://img.shields.io/badge/WEBSITE-TOXXIC--SITE-00FF88?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D1117" alt="Website"/>
  </a>
  <a href="https://github.com/Kidsancho98-oss/Santa-V1-test">
    <img src="https://img.shields.io/badge/REPO-SANTA--V1%20bot-FFFFFF?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="Repo"/>
  </a>
  <img src="https://img.shields.io/badge/BOT%20NAME-SANTA--V1%20bot-FF2A2A?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=0D1117" alt="Bot Name"/>
  <img src="https://img.shields.io/badge/OWNER-KID%20SANCHO-00E5FF?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="Owner"/>
  <img src="https://img.shields.io/badge/VERSION-TEST-FFD700?style=for-the-badge&logo=semanticrelease&logoColor=white&labelColor=0D1117" alt="Version"/>
</p>

<p align="center">
  <img src="https://i.imgur.com/LyHic3i.gif" width="100%"/>
</p>

---

### 📱 TERMUX DEPLOYMENT

Copy and paste these commands into **Termux** one step at a time:

```bash
# 1. Update packages & install required dependencies
pkg update && pkg upgrade -y
pkg install -y git nodejs-lts ffmpeg imagemagick

# 2. Clone the repository
git clone [https://github.com/Kidsancho98-oss/Santa-V1-test.git](https://github.com/Kidsancho98-oss/Santa-V1-test.git)
cd Santa-V1-test

# 3. Install Node packages
npm install

# 4. Configure your session / environment (if your bot uses a .env or config file)
cp .env.example .env 2>/dev/null || true
nano .env

# 5. Start SANTA-V1 bot (scan QR or enter pairing code when prompted)
npm start
