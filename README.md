# MONA-DRAWING
DESENHO

mkdir mona-drawing-android && cd mona-drawing-android
mkdir -p www .github/workflows
# Coloca o HTML da V3.9 Mobile em www/index.html
git init && git add . && git commit -m "chore: MONA DRAWING V3.9 Android Capacitor"
gh repo create mona-drawing-android --private --source=. --remote=origin --push

