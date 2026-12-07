1. Copy everything in this folder into the ROOT of your repo (keep the app/ folder).
2. In package.json, "scripts" must contain:
     "build": "next build"
   (NOT "opennextjs-cloudflare build", or the build will call itself forever)
3. git add . && git commit -m "Add VANTAGE shell" && git push
4. Cloudflare build command:  npx opennextjs-cloudflare build
