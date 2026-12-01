### 使ったコマンド
基本的なコマンド  
git add .   
git commit  
git status  
git show  

ブランチ関連  
git branch -c ブランチ名  
git switch main  
git merge ブランチ名  

タグ付け  
git tag -a v1.0 -m "最初の完成版"  
git tag  

git log --oneline --graph --all  
(グラフの状況を確認)

git hub送信関連のコマンド  
git remote add origin URL.git  
git remote -v  
git push -u origin main  
(-uをつけると次回から git push だけで良くなる)  
git push origin --all
(全てのブランチを送る)
git push origin --tags  
(タグを送る)  



### 学んだこと
ブランチを新しく作成し、そのブランチで作業したい場合は
"git branch -c ブランチ名"
で作成するのがとても楽


コミットに関して
何故か毎回fast-forwardの形でグラフが作成されていたが
git commitコマンドからのテキストエディタでコメント入力してからだとマージコミットになる


マークダウン形式で改行させたい場合は末尾にスペースを二つ入れる


コンフリクト  
background-colorを
feature/style.cssのブランチでは薄い水色
mainブランチでは薄い黄緑色
にしてコンフリクトを起こして解決した