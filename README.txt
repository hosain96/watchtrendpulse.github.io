Business Poster web pages for TikTok (AG1/AG2, 27 November 2026)
==================================================================

What this folder is: the 3 pages TikTok needs (home, terms, privacy) for your free site https://watchtrendpulse.github.io/
TikTok checks that you own every web address in the app, so they live on a site you control (the Blogger pages stay for Meta and YouTube).

Files in this folder
  index.html          -> UPLOAD (home page)
  terms.html          -> UPLOAD (Terms of Service)
  privacy.html        -> UPLOAD (Privacy Policy)
  app_icon_1024.png   -> do NOT upload to GitHub; upload it in TikTok's app form (App icon)
  README.txt          -> do NOT upload (this note)

Steps (about 10 minutes, in your normal browser)
  1. github.com > sign in (or create a free account). The account name must be watchtrendpulse, because the site address
     https://watchtrendpulse.github.io/ comes from the account name.
  2. Top right "+" > New repository. Repository name exactly: watchtrendpulse.github.io   Public. Tick "Add a README file". Create repository.
  3. In the new repository: "Add file" > "Upload files". From this folder drag the three files together:
        index.html, terms.html, privacy.html
     (order does not matter when you drag them together; if you upload one at a time, do index.html first).
     At the bottom press "Commit changes".
  4. Settings (top of the repository) > Pages (left menu). Under "Build and deployment": Source = "Deploy from a branch",
     Branch = main, folder = / (root) > Save. (For a repository named <account>.github.io it is usually already set.)
  5. Wait 1-2 minutes, then open these 3 addresses; each must show its page:
        https://watchtrendpulse.github.io/
        https://watchtrendpulse.github.io/terms.html
        https://watchtrendpulse.github.io/privacy.html
  6. TikTok address check (URL prefix): developers.tiktok.com > Manage apps > Business Poster > URL properties > Verify properties >
     URL prefix > type https://watchtrendpulse.github.io/ > Download the signature file TikTok gives you.
     Back in GitHub: "Add file" > "Upload files" > drag that downloaded file (keep its name exactly) > Commit changes.
     Wait 1-2 minutes, then in TikTok press Verify.
  7. In the TikTok app form use exactly:
        Terms of Service URL   https://watchtrendpulse.github.io/terms.html
        Privacy Policy URL     https://watchtrendpulse.github.io/privacy.html
        Desktop URL (website)  https://watchtrendpulse.github.io/

If a page changes later: the hub updates the file in this folder; you upload it again the same way (GitHub replaces the old one).
No secret, password or key is ever put in these files.
