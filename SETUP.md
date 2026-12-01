# Putting coletrainstudios.com online (GitHub Pages, free)

1. Google Group link is already in (https://groups.google.com/g/raid-the-realm).

2. Make a new PUBLIC repo on GitHub
   - New repository, name it: coletrainstudios-site  (Public; keep Raid_the_Realm private)
   - "uploading an existing file" -> drag in EVERYTHING from this folder, including the img folder,
     CNAME and app-ads.txt -> Commit changes.

3. Turn on Pages
   - Repo Settings -> Pages -> Source: Deploy from a branch -> Branch: main, folder: / (root) -> Save.
   - Custom domain should already show coletrainstudios.com (from the CNAME file). Save it if not.

4. Namecheap DNS (Domain List -> Manage -> Advanced DNS)
   - Delete the existing URL Redirect / parking records for @ and www.
   - Add 4 "A Record"s, Host: @, Value:
       185.199.108.153
       185.199.109.153
       185.199.110.153
       185.199.111.153
   - Add a "CNAME Record", Host: www, Value: jrcole08-coder.github.io.

5. Wait (10 minutes to a few hours), then in Settings -> Pages tick "Enforce HTTPS".

6. Point Google at it
   - Play Console -> Policy -> App content -> Privacy policy: https://coletrainstudios.com/privacy.html
   - Play Console -> Store presence -> Store settings -> Website: https://coletrainstudios.com
   - AdMob -> Apps -> app-ads.txt will be found at https://coletrainstudios.com/app-ads.txt

Testers link to send people: https://coletrainstudios.com
