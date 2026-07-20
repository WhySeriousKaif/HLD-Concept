If SSH is set up (recommended — your case)

git remote set-url origin git@github.com:WhySeriousKaif/REPO-NAME.git
git add .
git commit -m "your message"
git push -u origin main

If you prefer HTTPS
Create PAT: github.com/settings/tokens → scope repo

Push:

git push -u origin main
Username: WhySeriousKaif
Password: paste the token (not your GitHub password)
Clear bad cached creds (if push keeps failing):

printf "host=github.com\nprotocol=https\n\n" | git credential-osxkeychain erase
(Your erase failed because you need a blank line at the end — use printf as above.)

Security lesson
Never paste PATs in chat, Cursor, or terminal history logs.
If you do → revoke immediately at github.com/settings/tokens and create a new one.

