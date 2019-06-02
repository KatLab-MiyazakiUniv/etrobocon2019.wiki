## circleciにサインアップ（ログイン）

[circleci](https://circleci.com/)でログインする。

Login with GitHubでOK

## Add Projectsでetrobocon2019を追加
**Add Projects**を開く。

**左上のユーザ表示が自分のアカウントになっていることを確認！**（僕の場合はkorosuke613です。）

<img width="1680" alt="スクリーンショット 2019-06-01 22 50 44" src="https://user-images.githubusercontent.com/20027695/58749504-21606c80-84c2-11e9-8a8b-a03335bee2b3.png">

**etrobocon2019**の右の、**Set Up Project**をクリックする。

<img width="1680" alt="スクリーンショット 2019-06-01 22 51 15" src="https://user-images.githubusercontent.com/20027695/58749506-29b8a780-84c2-11e9-8504-77a142e63b19.png">

**Start Building**をクリックする。

<img width="1680" alt="スクリーンショット 2019-06-01 22 51 29" src="https://user-images.githubusercontent.com/20027695/58749507-29b8a780-84c2-11e9-92fe-cf671c5459e6.png">

## Codecovトークンを設定
右上の歯車をクリックする。

<img width="1680" alt="スクリーンショット 2019-06-01 22 53 22" src="https://user-images.githubusercontent.com/20027695/58749509-2a513e00-84c2-11e9-932f-5a4a5683afab.png">

**Environment Variables**をクリックする。

<img width="1680" alt="スクリーンショット 2019-06-01 22 53 51" src="https://user-images.githubusercontent.com/20027695/58749510-2a513e00-84c2-11e9-9e2f-15434d83d65a.png">

**Add Variable**をクリックして、`CODECOV_TOKEN`、`909ef50c-9ff6-48ce-b244-b2975618f59c`を追加する。

## 終わり
これで次のプルリクから自動でテストが始まります。
