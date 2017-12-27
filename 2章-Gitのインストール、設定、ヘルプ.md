### Gitのインストール  

### Gitの設定  
```git config```コマンドを使って、メールアドレスやユーザ名を書き換える。  

名前の設定  
```$ git config --global user.name "katomasahiro10"```  

メールアドレスの設定  
```$ git config --global user.email "katomasahiro10@gmail.com"```  

この設定を確認するためには、  
```$git config --global --list```とすればよい。

また、Gitのユーザインタフェースの色を自動で色分けさせると便利。  
こうすれば良い  
```git config --global color.ui "auto"```  

### ヘルプへのアクセス  

コマンドラインからマニュアルを確認するには、  
```$ git help <command>```  
とすればよい。