# comandos git

git config --global user.name "Bernardo Antunes Heckler"

git config --global user.email bernaheckler1@gmail.com

git config --global init.default branch main

git init

git add .

git status

git commit -m "Primeiro commit - Todos os arquivos"

git restore hamburger.jpg

git mv hamburger.jpg hamburger2.jpg

git mv hamburger2.jpg hamburger.jpg

git log --oneline

git commit -m "Alterei a data de fundacao da empresa para 1880" --amend

git log -p

git config alias.log1 "log --oneline"

git add .

git reset --hard 470dbaf

git branch

git branch AddMenu

git switch AddMenu

git switch master

git merge -m "Merge da Branch AddMenu para a Master" AddMenu

git branch -d AddMenu

git remote add origin https://github.com/bernardoHeckler/curso-git.git

git branch -M main

git push -u origin main

git switch -c AddItem

git push --all

git merge -m "Merge da Branch AddItem a Branch Main - Adicionando um item ao menu" AddItem

git pull