# 「気血調和」プライバシーポリシー

制定日: 2026年12月27日
改定日: 2027年1月2日

sesame TeamChimera Kochikun(以下「開発者」)は、健康記録アプリ「気血調和」(英語名 Kiketsu。以下「本アプリ」)における利用者の情報の取り扱いについて、次のとおり定めます。

## 1. 開発者が収集する情報

**開発者は、本アプリを通じて、利用者の情報を収集しません。**

- 本アプリ独自のアカウント登録はありません。
- 開発者が運営するサーバーはありません。
- 広告と購入には、次の Google、Apple のサービスを使います(8、9)。開発者による利用状況の解析やクラッシュ収集は行いません。

## 2. 端末内に保存する情報

血圧、脈拍、体重、体温、左右の別、気分、体調、メモ、設定は、利用者の端末の中に保存します(5 の Google ドライブを使う場合を除き、端末の外に出ません)。iPhone では、記録を iCloud バックアップに含めません。Android では、自動バックアップを使いません。

## 3. カメラ、写真

血圧計や体重計、体温計の表示、血圧の印刷物の数字を読み取るためだけに使います。読み取りは端末の中で行い、写真を外部に送りません。

アプリで撮った写真は、アルバムに残りません。撮影後に「写真を保存」を押した場合にだけ、端末に保存します(バージョン 1.1.0 以降。保存先は 6)。

## 4. ヘルス系アプリとの連携(HealthKit / Health Connect)

利用者が連携をオンにした場合にだけ、次の値を扱います。

- 読み込み: 血圧、脈拍、心拍数、血中酸素、体重、体温
- 書き出し: 本アプリで記録した血圧、脈拍、体重、体温

読み込んだ値は、本アプリで記録とグラフを表示するためだけに使います。第三者への提供、広告、分析には使いません。Health Connect から得たデータの利用は、Health Connect の権限に関するポリシー(限定的な使用の要件を含む)に従います。連携は「設定」→「ヘルス連携」でいつでもやめられます。

## 5. Google ドライブへのバックアップ(使う場合だけ)

利用者が Google ドライブに接続した場合にだけ、次のとおり扱います。接続しなくても、ほかの機能はすべて使えます。

- 使う権限は、Google ドライブの「アプリ専用の領域」(`drive.appdata`)だけです。利用者のほかのファイルは読めません。
- 保存の操作をしたときに、記録と設定のバックアップを利用者自身の Google ドライブに送ります。復元の操作をしたときに、それを読み込みます。
- 開発者は、このデータを受け取らず、見ることもできません。
- Google から受け取った情報の利用と移転は、[Google API サービスのユーザーデータに関するポリシー](https://developers.google.com/terms/api-services-user-data-policy)(限定的な使用の要件を含む)に従います。
- 「記録と設定のバックアップ」から、ドライブのバックアップの削除と、接続の解除ができます。

## 6. 利用者が作るファイル

バックアップ、CSV、PDF、「写真を保存」で残す写真は、利用者が操作したときにだけ、端末の決まったフォルダに作ります(iPhone は「ファイル」の「このiPhone内 → 気血調和」、Android は「ダウンロード → Kiketsu」。古い Android では保存先を選びます)。暗号化していません。写真には、撮影した場所の周りが写ることがあります。保存先や渡す相手に気をつけてください。

## 7. 削除

「記録と設定のバックアップ」→「すべてのデータを削除」、または本アプリの削除で、アプリ内の記録は消えます。Google ドライブのバックアップ(「ドライブのバックアップを削除」で消せます)、保存したファイル、ヘルス系アプリに書き出した値は残ります。

## 8. 広告(バージョン 1.1.0 以降)

本アプリは、Google の広告配信サービス(Google AdMob)を使って広告を表示します。表示するのは、利用者を追跡しない広告(非パーソナライズ広告)です。

- 広告の配信、表示回数の集計、不正の防止、不具合の調査のために、IP アドレス(おおよその地域の推定に使われます)、端末の識別子(広告IDは使いません)、端末と OS の情報、広告の表示や操作の記録、動作状況と不具合の情報が Google に送られます。
- **血圧、体重、体温などの記録と、ヘルスケア・Health Connect から読み込んだ値は、広告のためには一切使わず、送りません。**
- Google によるデータの使い方は「[Google のサービスを使用するサイトやアプリから収集した情報の Google による使用](https://policies.google.com/technologies/partner-sites?hl=ja)」をご覧ください。
- 同意が必要な地域では、最初に同意の画面を表示します。選択は「設定」→「広告のプライバシー設定」で変えられます。
- 有料の「気血調和プラス」に加入すると、広告は表示されず、広告のための送信も行いません。

## 9. 購入(気血調和プラス、バージョン 1.1.0 以降)

支払いは Apple または Google が行います。開発者は、氏名、住所、カード番号を受け取りません。加入しているかどうかは、アプリがストアに問い合わせて確かめ、端末の中に保存します。解約は、各ストアの定期購入の管理画面で行います。

## 10. 本ポリシーの変更

情報の取り扱いが変わる場合は、本ポリシーを改定し、このページに掲載します。

## 11. お問い合わせ

- メール: kiketsu-support@googlegroups.com

お問い合わせで送っていただいたメールアドレス、本文、写真は、お返事と、読み取りの改善(読み取りの学習と確認を含む)にだけ使います。写真を改善に使うのは、同意をいただいた場合に限ります。第三者に提供しません。削除を希望する場合は、同じアドレスへご連絡ください。メールは Google グループで受け取ります。

写真を送るフォームは Google フォームを使います。写真を添付するには Google へのログインが必要で、Google アカウントの名前とメールアドレスが記録されます。写真は開発者の Google ドライブに保存します。扱いはメールと同じです。

---

# Kiketsu Privacy Policy

The developer (sesame TeamChimera Kochikun) does not collect any information through this app. The app has no account of its own and there is no developer server. It shows ads and offers a subscription through the services described below.

- **Stored data:** blood pressure, pulse, weight, temperature, side, mood, condition, memo and settings are stored on your device.
- **Google Drive backup (optional):** only when you connect Google Drive and save, a backup is sent to the app’s private area (`drive.appdata`) in your own Drive. The app cannot read your other files, and the developer never receives the data. Use and transfer of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements. You can delete the Drive backup and disconnect in the app.
- **Camera and photos:** used only to read numbers on a monitor, scale, thermometer or printout, on your device. Photos taken in the app are not added to your album. A photo is stored on your device only if you tap "Save photo" (version 1.1.0 and later).
- **Health apps (HealthKit / Health Connect):** only when you turn the link on, the app reads blood pressure, pulse, heart rate, blood oxygen, weight and body temperature, and writes the blood pressure, pulse, weight and temperature you record. The values are used only to show your records and charts, never shared or used for advertising. Use of data from Health Connect follows the Health Connect permissions policy, including the Limited Use requirements.
- **Ads (version 1.1.0 and later):** the app shows non-personalized banner ads through Google AdMob. To serve and measure ads, prevent fraud and diagnose problems, Google receives your IP address (used to estimate a general location), device identifiers (the advertising ID is not used), device and OS information, ad views and taps, and performance and crash data. Your health records and values read from your health app are never used for or sent with ads. See [how Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). Where consent is required, a consent screen is shown, and you can change your choice in Settings → Ad privacy settings. With Kiketsu Plus, no ads are shown.
- **Purchases:** payments are handled by Apple or Google. The developer receives no name, address or card number. You can cancel in the store’s subscription settings.
- **Files you make:** backups, CSV, PDF files and saved photos are created only when you ask, in a fixed folder on your device (iPhone: Files → On My iPhone → Kiketsu; Android: Downloads → Kiketsu; on older Android you choose the place). They are not encrypted.
- **Deletion:** use "Delete all data" or delete the app. Saved files and values in your health app remain.
- **Contact:** kiketsu-support@googlegroups.com
- **Emails you send us:** your address, message and photos are used only to reply and, if you agree, to improve reading (including training and testing it). They are not shared. Ask us to delete them at any time. Emails are received through Google Groups.
- **Photo form:** the form uses Google Forms. Attaching a photo requires a Google sign-in, which records the name and email address of your Google account. Photos are stored in the developer’s Google Drive and handled the same way as emails.
