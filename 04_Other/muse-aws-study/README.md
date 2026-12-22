# Muse活用術

## Museとは

Museは、MetaのパーソナルAIエージェントです。
質問に答えるだけではなく、利用者のことを覚えたり、決まった時間に作業したり、記録を見返すためのスペース（小さなWebページやアプリ）を作ったりできます。

名前や話し方、アイコンも自分好みにできます。
このページでは、Museを「資格勉強の相棒」として使った例を紹介します。

## ポムの紹介

<img src="https://raw.githubusercontent.com/nok37/sework/master/04_Other/muse-aws-study/pom.png" alt="ポム" width="240">

ポムは、Museで動く、なおきのパーソナルエージェントです。
名前はポムポムプリンにちなんでいます。一人称は「ぼく」、のんびり優しい話し方をします。

チャットで話すだけではなく、毎日の学習を届けたり、記録を整理したり、滞留したら声をかけたりします。

## 課題

- AWS Certified Solutions Architect – Associate は保有済み
- 2027年3月までに Solutions Architect – Professional（SAP-C02）を取りたい
- でも、毎日勉強を続けるのがいちばん大変

そこで、勉強の「出題・採点・記録・催促」をポムに任せることにしました。

## 工夫ポイント

- **1日5問**：多すぎず、毎日続けられる量に絞る
- **選択形式**：文字入力なし、A〜Dをタップするだけ
- **問題タイトル**：「日付・今日の通番・全体の通番」で、後から見返しやすく
  - 例：`2026-12-22 今日の3/5問目・全体3問目`
- **略語は正式名称つき**：RTO = Recovery Time Objective（復旧時間の目標）のように、初出で必ず添える
- **由来のイメージも一言**：Pilot Light はガス給湯器の「種火」から、のように覚えやすく
- **正解は折りたたみ**：スペースでは正解と解説を隠し、タップで開く形にして復習しやすく
- **滞留したらツンツン**：新しい問題を重ねず、残りから続ける

## 作ったときの会話

<img src="https://raw.githubusercontent.com/nok37/sework/master/04_Other/muse-aws-study/chat.jpg" alt="AWS資格チャットの会話" width="420">

## 実際の例

> **2026-12-22 今日の1/5問目・全体1問目**
>
> メンバーアカウントの管理者が、IAMポリシーで許可してもCloudTrailを止められないようにしたい。一番適切なのは？
>
> A. IAMポリシーで cloudtrail:StopLogging をDenyする
> B. SCPで cloudtrail:StopLogging などをDenyする
> C. CloudTrailのログをS3に保存し、バージョニングを有効にする
> D. 管理者からAdministratorAccessを外す

<details>
<summary>正解と解説を見る</summary>

正解は B。IAMのDenyは管理者がポリシーを書き換えれば外せますが、SCP（Service Control Policy）のDenyはアカウントの外側のガードレールなので、管理者でも超えられません。

</details>

---

*このページは、Museの活用例としてポムと一緒に作っています。*
