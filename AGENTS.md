After adding something, push to Github: $user = gh api user -q .login; `
git init -b main; `
git add .; `
git commit -m "Initial commit"; `
gh repo create iPSC-Review-Interactive-Map --public --source=. --remote=origin --push; `
'{"source":{"branch":"main","path":"/"}}' | gh api -X POST "repos/$user/iPSC-Review-Interactive-Map/pages" --input -
 (This is a powershell command. You can change it as you like.)