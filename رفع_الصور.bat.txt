@echo off
cd /d "%~dp0"
if not exist ".git" (
    git init
    git branch -M main
    git remote add origin https://github.com/hnapp2026-byte/naz-assets.git
)
git add .
git commit -m "update images"
git push -u origin main
echo ==========================================
echo   DONE! ALL IMAGES UPLOADED SUCCESSFULLY
echo ==========================================
pause