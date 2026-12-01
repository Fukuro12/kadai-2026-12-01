### 使ったコマンド
git add .   
git commit  
git status  
git show  

git branch -c ブランチ名  
git switch main  
git merge ブランチ名  

git tag -a v1.0 -m "最初の完成版"  
git tag  

git log --oneline --graph --all  





### 学んだこと
ブランチを新しく作成し、そのブランチで作業したい場合は
"git branch -c ブランチ名"
で作成するのがとても楽


コミットに関して
何故か毎回fast-forwardの形でグラフが作成されていたが
git commitコマンドからのテキストエディタでコメント入力してからだとマージコミットになる


マークダウン形式で改行させたい場合は末尾にスペースを二つ入れる
