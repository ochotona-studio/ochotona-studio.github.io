---
layout: page
title: HayDo 개인정보처리방침
permalink: /privacy/haydo/
policy_languages: true
---

<section id="ko" lang="ko" data-policy-title="HayDo 개인정보처리방침" markdown="1">

**수정일: 2026년 12월 23일** · [이용약관]({{ '/terms/haydo/' | relative_url }}?lang=ko)

Ochotona Studio(이하 “스튜디오”)는 헤이두(HayDo)에서 이용자가 선택한 기능에 따라 아래와 같이 정보를 처리합니다. **기기 캘린더 읽기와 Google 캘린더 내보내기는 서로 다른 기능입니다.** 하나를 켜도 다른 기능이 자동으로 켜지지 않습니다.

## 1. 기기 저장과 계정 연동

- **기기 저장:** 로그인 없이도 일정, TO-DO, D-Day, 카테고리 및 앱 설정을 기기에 저장할 수 있습니다. 기기 기록과 연동 계정별 기록은 구분됩니다.
- **Google 로그인:** 계정 확인과 세션 관리를 위해 Google 및 Firebase Authentication을 이용합니다. 사용자 식별자(UID), 이메일 주소, 로그인 제공자, 연동 시점 등을 처리합니다.
- **기기 기록 가져오기:** 로그인만으로 기기 기록이 계정에 합쳐지지 않습니다. 가져오기를 확인하면 선택한 계정에 없는 일정·카테고리·TO-DO를 복사합니다. 원본은 기기에 남고, 동기화를 사용하면 복사본도 서버에 전송됩니다.

## 2. 계정 동기화

구독 또는 프로모션으로 동기화를 사용하면 기기 간 변경사항을 반영하기 위해 다음 정보를 Google의 Cloud Firestore에 저장하고 앱이 닫힌 뒤에도 갱신을 시도할 수 있습니다.

- 일정의 제목·설명, 시작·종료 일시, 종일 여부, 마감일, 반복 규칙 및 예외, 알림, 완료 상태, 기존 하위 작업
- TO-DO와 중요 표시, D-Day의 제목·목표일·매년 반복·사전 알림, 항목 간 연결, 카테고리·색상, 테마·언어·기본 화면 등 일부 설정
- 변경 시각과 삭제 표시 등 동기화 정보. 삭제한 항목이 다른 기기에서 다시 나타나지 않도록 삭제 표시가 된 기록에 일부 내용이 남을 수 있습니다.

연동 기능을 위해 오늘 일정의 건수·완료율과 최대 30건의 요약(식별자, 제목, 시간, 마감일, 완료·반복 여부)이 별도로 저장될 수 있습니다. 이는 공개 목록이 아니며 본인과 접근 권한이 부여된 이용자만 조회할 수 있습니다.

## 3. 기기 캘린더 읽기 (선택)

Android에서 읽기 권한을 허용하면 선택한 캘린더의 이름·식별자·계정·색상, 일정 제목·설명·장소·시작 및 종료 시각·시간대·종일 및 반복 여부 등을 앱, 위젯, 잠금화면 표시와 자동 갱신에 사용합니다.

기기에서 읽은 일정은 **기기 안에서만 처리하며 Firebase나 스튜디오 서버로 보내거나 Google 캘린더 내보내기에 포함하지 않습니다.** 이 권한으로 일정을 작성·수정·삭제하지 않습니다. 기기 설정에서 권한을 철회하면 이후 읽기가 중단됩니다. 이미 만들어진 배경 이미지는 따로 교체해야 할 수 있습니다.

## 4. Google 캘린더 내보내기 (선택)

동기화 이용자가 별도로 승인하면 Android 기기에서 Google Calendar API를 사용합니다. `openid`로 연동 계정과 승인 계정이 일치하는지 확인하고, `calendar.app.created`로 앱이 만든 ‘HayDo’ 전용 캘린더와 그 일정을 조회·생성·수정·삭제합니다.

- **전송 항목:** 기본적으로 미완료 일반·반복 일정, 선택 시 완료 일정과 D-Day의 제목, 시작·종료 날짜와 시간, 시간대, 종일 여부, 반복 규칙·예외, 사본을 구분할 식별 정보입니다. 기기 캘린더 일정, 독립된 TO-DO, 설명, 하위 작업, HayDo 알림 설정은 내보내지 않습니다.
- **갱신:** Google의 사본과 식별자·상태·일정 내용을 비교해 HayDo 원본에 맞춥니다. Google에서 수정·삭제해도 원본은 바뀌지 않고 다음 동기화 때 사본이 복원될 수 있습니다. 기기 간 중복 처리를 막기 위해 전용 캘린더 ID, 소유 계정 식별 정보, 내보내기 선택 및 동기화 상태를 Firestore에 저장합니다.
- **중지 및 삭제:** 연결 해제는 해당 기기의 갱신만 중지합니다. 중복 표시 방지용 식별 정보는 기기에 남을 수 있습니다. 다른 기기의 갱신도 중지하려면 각 기기에서 연결을 해제하세요. [Google 계정 연결 관리](https://myaccount.google.com/connections)에서 권한을 철회할 수 있습니다. 이미 내보낸 사본은 Google 캘린더에서 별도로 삭제하세요.

Google API에서 받은 정보는 계정 확인과 요청한 연동 기능 제공에만 사용하며 광고에 이용하거나 판매하지 않습니다. 이 정보의 사용과 다른 앱으로의 전송은 제한적 사용(Limited Use) 요건을 포함한 [Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)을 준수합니다.

## 5. 알림, 위젯, 잠금화면 및 사진

알림 예약과 화면 갱신을 위해 일정·D-Day의 제목, 일시, 표시 설정 등을 기기에 저장합니다. 알림 및 정확한 알람 권한은 기기 설정에서 관리할 수 있습니다. **알림, 위젯과 잠금화면은 다른 사람에게도 보일 수 있습니다.** 일정 제목을 숨겨도 D-Day 제목이 표시될 수 있으므로 적용 전에 미리보기를 확인하세요.

선택한 잠금화면 사진은 앱 전용 저장공간에 복사하며 Firebase나 스튜디오 서버로 보내지 않습니다. 기본 배경으로 전환해도 사진 사본이 기기에 남을 수 있습니다. 자동 갱신 중지나 앱 삭제만으로 이미 적용한 배경이나 갤러리에 저장한 이미지가 삭제되지는 않습니다. 기기 설정에서 배경을 바꾸고 저장한 파일은 갤러리에서 삭제하세요.

## 6. 구매, 광고 및 외부 서비스

- **구매와 혜택:** Google Play가 결제를 처리하며 스튜디오는 카드 번호를 직접 받지 않습니다. 광고 제거·동기화 구독 확인, 복원, 부정 사용 방지에 Google Play, Firebase Functions와 Firestore를 이용합니다. 구매 유형에 따라 구매 토큰 및 해시값, 계정 식별자, 상품·요금제·주문 번호, 구독 상태·자동 갱신 여부·만료 및 확인 시점을 처리합니다. 프로모션 이용 시 UID, 이메일, 코드, 혜택과 사용 시점을 처리합니다.
- **광고:** Google AdMob은 광고 제공·측정과 부정 사용 방지를 위해 IP 주소와 이에 기반한 대략적인 위치, 광고 ID 등 기기 식별자, 앱 사용 및 광고 상호작용, 진단 정보를 처리할 수 있습니다. HayDo는 기본 기능에 정밀 위치 권한을 요청하지 않으며 현재 Google Analytics for Firebase 및 Firebase Crashlytics를 사용하지 않습니다.
- **보호 및 제공:** 계정 인증, 접근 권한 제한, Firebase App Check와 Play Integrity 등을 사용합니다. 기기 캘린더 정보와 선택한 사진을 판매하지 않습니다. 위 기능에 필요한 처리 외에는 법령에 따른 요구, 권리·안전 보호 또는 부정 이용 조사에 필요한 범위에서만 정보를 제공할 수 있습니다.

Google 서비스 이용 시 정보가 거주 국가 외에서 처리될 수 있습니다. 각 서비스의 처리 및 보관에 관해서는 [Google 개인정보처리방침](https://policies.google.com/privacy?hl=ko), [Firebase 개인정보 보호](https://firebase.google.com/support/privacy?hl=ko), [AdMob 안내](https://support.google.com/admob/answer/6128543?hl=ko)를 참고하세요.

## 7. 보관, 삭제 및 이용자의 권리

기기 내 기록·설정·표시용 캐시·사진 사본은 해당 데이터를 삭제하거나 앱 데이터를 지우거나 앱을 제거할 때까지 남을 수 있습니다. 계정 정보와 동기화 기록은 계정 유지 중 보관할 수 있습니다. **로그아웃, 구독 만료, 앱 삭제만으로 서버 기록이 삭제되지는 않습니다.**

본인이나 법정대리인은 열람·정정·삭제·처리 정지를 요청할 수 있습니다. [계정 및 데이터 삭제 안내]({{ '/account-deletion/haydo/' | relative_url }}?lang=ko)를 확인하거나 아래 이메일로 연동한 Google 이메일 주소 또는 UID와 요청 내용을 보내 주세요. 비밀번호는 보내지 마세요.

계정 삭제 요청은 본인 확인 후 계정과 연결된 동기화 기록, 공유용 요약 및 연동 정보를 삭제하는 절차입니다. 법령 준수, 결제 분쟁 처리, 보안 및 부정 사용 방지를 위해 필요한 일부 정보는 해당 목적에 필요한 기간 동안 보관할 수 있습니다. Google 계정, 내보낸 캘린더 사본, 별도 저장한 이미지와 Google Play 구독은 별도로 관리해야 합니다.

## 8. 아동, 변경 안내 및 문의

HayDo는 만 13세 미만 아동을 대상으로 하지 않으며 이들의 개인정보를 고의로 수집하지 않습니다. 해당 정보의 수집을 알게 되면 신속하게 삭제합니다. 방침이 변경되면 이 페이지에 변경 내용과 수정일을 게시합니다.

이전 방침 시행일: 2026년 8월 14일

**개인정보 문의:** Ochotona Studio · [by.ochotona@gmail.com](mailto:by.ochotona@gmail.com)

</section>

<section id="en" lang="en" data-policy-title="HayDo Privacy Policy" markdown="1">

**Updated December 23, 2026** · [Terms & Conditions]({{ '/terms/haydo/' | relative_url }}?lang=en)

Ochotona Studio (“we”) processes the following information depending on which HayDo features you use. **Reading device calendars and exporting to Google Calendar are separate features.** Enabling one does not enable the other.

## 1. Local storage and account linking

- **On your device:** You can save schedules, TO-DOs, D-Days, categories and preferences without signing in. Device records are kept separate from each linked account’s records.
- **Google sign-in:** We use Google and Firebase Authentication to verify your account and manage sessions. We process your user ID (UID), email address, sign-in provider and account linking time.
- **Importing device records:** Signing in does not merge your records. If you confirm an import, HayDo copies schedules, categories and TO-DOs missing from the selected account. Originals stay on your device. If sync is enabled, the copies are also uploaded.

## 2. Account sync

If you use sync through a subscription or promotion, HayDo stores the following data in Google’s Cloud Firestore to propagate changes across devices. Updates may run even after you close the app.

- Event titles and descriptions, start and end dates and times, all-day status, deadlines, recurrence rules and exceptions, reminders, completion status and existing subtasks.
- TO-DOs, stars, D-Day titles, target dates, annual repeats and advance reminders, links between items, categories, colors and some preferences such as theme, language and start screen.
- Sync information such as modification times and deletion markers. Records marked as deleted may retain some content to prevent items from reappearing on other devices.

For integrations, HayDo may also store today’s event counts and completion rate and summaries of up to 30 items (ID, title, time, deadline, completion and recurrence status). This is not a public list. Only you and authorized viewers can read it.

## 3. Reading device calendars (optional)

With Android read permission, HayDo can access selected calendar names, IDs, accounts and colors, as well as event titles, descriptions, locations, start and end times, time zones, all-day status and recurrence. This is used for display and automatic refresh in the app, widgets and lock screen.

Events read this way **stay on the device. They are not sent to Firebase or our servers or included in Google Calendar export.** This permission does not allow HayDo to create, edit or delete events. Revoking it in device settings stops future reads. You may need to replace wallpaper images already created.

## 4. Google Calendar export (optional)

With separate authorization from a sync user, HayDo uses the Google Calendar API on Android. It uses `openid` to check that the authorized account matches the linked account and `calendar.app.created` to access and manage the dedicated “HayDo” calendar it creates, including reading, creating, editing and deleting events.

- **What is sent:** Incomplete regular and recurring events by default, with completed events and D-Days as options. HayDo sends titles, start and end dates and times, time zones, all-day status, recurrence rules and exceptions and identifiers to match copies. Device calendar events, standalone TO-DOs, descriptions, subtasks and HayDo reminder settings are excluded.
- **Updates:** HayDo compares Google copies, including identifiers, status and event details, with the originals. Edits or deletions in Google do not change the originals. The next sync may restore the copies. Firestore stores the dedicated calendar ID, owner identifiers, export preferences and sync state to coordinate devices and avoid duplicates.
- **Stopping export and removing copies:** Disconnecting stops updates from that device only. Identifiers used to prevent duplicate display may remain on it. Disconnect every linked device to stop updates from all devices. You can revoke access in [Google Account connections](https://myaccount.google.com/connections). Delete existing copies separately in Google Calendar.

We use Google API data only for account verification and the integrations you request. We do not sell it or use it for advertising. Our use and transfer of this data to other apps adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 5. Notifications, widgets, lock screen and photos

HayDo stores event and D-Day titles, dates, times and display preferences locally to schedule reminders and refresh displays. Manage notification and exact alarm permissions in device settings. **Others may see your notifications, widgets and lock screen.** Hiding event titles may not hide D-Day titles. Check the preview before applying a wallpaper.

HayDo copies a selected lock screen photo into app-specific storage without sending it to Firebase or our servers. The copy may remain after you switch to a default background. Stopping refresh or uninstalling the app does not necessarily remove applied wallpapers or images saved to your gallery. Replace your wallpaper in device settings and delete saved images in your gallery.

## 6. Purchases, advertising and service providers

- **Purchases and benefits:** Google Play processes payments; we do not receive your card number. We use Google Play, Firebase Functions and Firestore to verify and restore ad removal and sync subscriptions and prevent fraud. Depending on the purchase, we process purchase tokens and their hashes, account identifiers, product, plan and order IDs, subscription and renewal status, expiration and verification times. Promotions may involve your UID, email, code, benefits and redemption time.
- **Advertising:** Google AdMob may process IP addresses and approximate location derived from them, device identifiers such as advertising IDs, app activity, ad interactions and diagnostics to serve and measure ads and prevent fraud. HayDo does not request precise location for its core features and currently does not use Google Analytics for Firebase or Firebase Crashlytics.
- **Protection and disclosure:** We use account authentication, access controls, Firebase App Check and Play Integrity. We do not sell device calendar data or selected photos. Beyond the processing described above, we may disclose information only as necessary to comply with legal obligations, protect rights or safety or investigate fraud.

Google services may process information outside your country. For details on processing and retention, see [Google’s Privacy Policy](https://policies.google.com/privacy?hl=en), [Firebase privacy information](https://firebase.google.com/support/privacy?hl=en) and [AdMob information](https://support.google.com/admob/answer/6128543?hl=en).

## 7. Retention, deletion and your rights

Local records, preferences, cached display data and photo copies may remain until you delete them, clear app data or uninstall HayDo. Account information and synced records may be retained while your account is active. **Signing out, subscription expiry or uninstalling does not erase server records.**

You or your legal representative may request access, correction, deletion or restriction of processing. See the [account and data deletion instructions]({{ '/account-deletion/haydo/' | relative_url }}?lang=en) or email your request with your linked Google email address or UID to the address below. Do not send passwords.

After verifying your identity, we process account deletion requests by deleting the account and its associated sync records, sharing summaries and integration data. Some information may be retained as needed for legal obligations, payment disputes, security or fraud prevention. Manage your Google account, Google Calendar copies, separately saved images and Google Play subscription separately.

## 8. Children, changes and contact

HayDo is not directed at children under 13. We do not knowingly collect their personal information and will delete it promptly if we learn we have collected it. We will post any changes to this policy and the updated date here.

Previous policy effective date: August 14, 2026

**Privacy contact:** Ochotona Studio · [by.ochotona@gmail.com](mailto:by.ochotona@gmail.com)

</section>

<section id="ja" lang="ja" data-policy-title="HayDo プライバシーポリシー" markdown="1">

**更新日：2026年12月23日** · [利用規約]({{ '/terms/haydo/' | relative_url }}?lang=ja)

Ochotona Studio（以下「当スタジオ」）は、HayDo でご利用になる機能に応じて、以下の情報を取り扱います。**端末のカレンダーの読み取りと Google カレンダーへの書き出しは別の機能です。** 一方を有効にしても、もう一方は自動で有効になりません。

## 1. 端末への保存とアカウント連携

- **端末への保存：** ログインしなくても予定、TO-DO、D-Day、カテゴリー、アプリの設定を端末に保存できます。端末の記録と連携した各アカウントの記録は区別して管理します。
- **Google ログイン：** アカウントの確認とセッション管理に Google と Firebase Authentication を利用し、ユーザー識別子（UID）、メールアドレス、ログインプロバイダ、連携日時などを取り扱います。
- **端末の記録の取り込み：** ログインだけでは記録は統合されません。取り込みを承認すると、選択したアカウントにまだない予定・カテゴリー・TO-DO がコピーされます。元の記録は端末に残り、同期が有効な場合はコピーもサーバーに送信されます。

## 2. アカウントの同期

定期購入またはプロモーションで同期を利用する場合、端末間で変更を反映するため、以下の情報を Google の Cloud Firestore に保存します。アプリを閉じた後も更新を試みることがあります。

- 予定のタイトル・説明、開始・終了日時、終日設定、期限、繰り返しルールと例外、通知、完了状態、既存のサブタスク
- TO-DO、重要マーク、D-Day のタイトル・対象日・毎年の繰り返し・事前通知、項目間の関連付け、カテゴリーと色、テーマ・言語・初期画面など一部の設定
- 更新日時や削除フラグなどの同期情報。他の端末で削除済みの項目が再表示されないように、削除フラグの付いた記録に一部の内容が残ることがあります。

連携機能のため、当日の予定件数・完了率と最大30件の概要（識別子、タイトル、時刻、期限、完了・繰り返しの有無）を別途保存する場合があります。一般公開はされず、ご本人と閲覧権限を持つ利用者だけが確認できます。

## 3. 端末のカレンダーの読み取り（任意）

Android で読み取りを許可すると、選択したカレンダーの名前・識別子・アカウント・色、予定のタイトル・説明・場所・開始および終了日時・タイムゾーン・終日設定・繰り返しの有無などを、アプリ、ウィジェット、ロック画面の表示と自動更新に使用します。

読み取った予定は**端末内でのみ処理し、Firebase や当スタジオのサーバーには送信せず、Google カレンダーへの書き出しにも含めません。** この権限で予定を作成・変更・削除することはありません。端末の設定で許可を取り消すと、以後の読み取りが停止します。作成済みの壁紙は別途変更が必要な場合があります。

## 4. Google カレンダーへの書き出し（任意）

同期を利用する方が別途承認すると、Android 端末から Google Calendar API を使用します。`openid` で連携先と承認したアカウントが一致することを確認し、`calendar.app.created` でアプリが作成した「HayDo」専用カレンダーとその予定の取得・作成・更新・削除を行います。

- **送信内容：** 初期設定では未完了の通常の予定と繰り返しの予定が対象で、完了済みの予定と D-Day も選択できます。タイトル、開始・終了日時、タイムゾーン、終日設定、繰り返しルールと例外、コピーの照合用の識別情報を送信します。端末から読み取った予定、独立した TO-DO、説明、サブタスク、HayDo の通知設定は含めません。
- **更新：** Google 側のコピーの識別子・状態・予定内容を元の記録と照合します。Google 側の編集・削除は元の記録には反映されず、次回の同期でコピーが元に戻る場合があります。端末間で処理が重複しないように専用カレンダー ID、所有者の識別情報、書き出し設定、同期状態を Firestore に保存します。
- **停止と削除：** 接続を解除すると、その端末からの更新だけが止まります。重複表示を防ぐ識別情報が端末に残る場合があります。全端末で停止するには各端末で接続を解除してください。[Google アカウントの接続管理](https://myaccount.google.com/connections)で権限を取り消すこともできます。書き出し済みのコピーは Google カレンダーで別途削除してください。

Google API から取得した情報はアカウント確認とご希望の連携機能にのみ利用し、広告への利用や販売は行いません。この情報の利用および他のアプリへの転送は、限定使用（Limited Use）の要件を含む [Google API サービスのユーザーデータポリシー](https://developers.google.com/terms/api-services-user-data-policy)に準拠します。

## 5. 通知、ウィジェット、ロック画面、写真

通知の予約や表示の更新のため、予定や D-Day のタイトル・日時・表示設定などを端末に保存します。通知や正確なアラームの権限は端末の設定で管理できます。**通知、ウィジェット、ロック画面は他の人にも見える場合があります。** 予定のタイトルを非表示にしても D-Day のタイトルが表示される場合があるため、適用前にプレビューをご確認ください。

選択したロック画面用の写真はアプリ専用領域にコピーし、Firebase や当スタジオのサーバーには送信しません。標準の背景に切り替えてもコピーが端末に残る場合があります。自動更新の停止やアプリの削除だけでは、適用した壁紙やギャラリーに保存した画像が残ることがあります。端末の設定で壁紙を変更し、保存した画像はギャラリーで削除してください。

## 6. 購入、広告、外部サービス

- **購入と特典：** Google Play が決済を行い、当スタジオはカード番号を直接受け取りません。広告削除や同期の定期購入の確認・復元、不正利用防止に Google Play、Firebase Functions、Firestore を利用します。購入の種類に応じて購入トークンとハッシュ値、アカウント識別子、商品・プラン・注文の ID、契約状態・自動更新の有無・有効期限・確認日時を取り扱います。プロモーションでは UID、メールアドレス、コード、特典、利用日時を取り扱います。
- **広告：** Google AdMob は広告の配信・測定と不正防止のため、IP アドレスとそれに基づくおおよその位置、広告 ID などの端末識別子、アプリの利用状況、広告への操作、診断情報を処理する場合があります。HayDo は基本機能に正確な位置情報の権限を求めず、現在 Google Analytics for Firebase と Firebase Crashlytics は使用していません。
- **保護と提供：** アカウント認証、アクセス制御、Firebase App Check、Play Integrity などを利用します。端末のカレンダー情報や選択した写真は販売しません。上記の処理以外では、法令上の要求への対応、権利・安全の保護、不正利用の調査に必要な範囲でのみ情報を提供する場合があります。

Google のサービスでは、お住まいの国以外で情報が処理される場合があります。各サービスの処理・保管については [Google プライバシーポリシー](https://policies.google.com/privacy?hl=ja)、[Firebase のプライバシー情報](https://firebase.google.com/support/privacy?hl=ja)、[AdMob のご案内](https://support.google.com/admob/answer/6128543?hl=ja)をご覧ください。

## 7. 保管、削除、利用者の権利

端末の記録、設定、表示用キャッシュ、写真のコピーは、該当データの削除、アプリデータの消去、またはアンインストールまで端末に残る場合があります。アカウント情報や同期した記録はアカウントの存続中に保管する場合があります。**ログアウト、定期購入の終了、アンインストールだけではサーバーの記録は消えません。**

ご本人または法定代理人は開示・訂正・削除・利用停止を請求できます。[アカウントとデータの削除案内]({{ '/account-deletion/haydo/' | relative_url }}?lang=ja)をご確認いただくか、連携した Google アカウントのメールアドレスまたは UID とご依頼の内容を下記のメールアドレス宛にお送りください。パスワードは送らないでください。

アカウント削除の依頼を受けた場合、本人確認後、アカウントとそれに紐づく同期記録、共有用の概要、連携情報を削除します。法令の遵守、決済に関する紛争への対応、安全確保、不正防止のために一部の情報を必要な期間保管する場合があります。Google アカウント、書き出したコピー、別途保存した画像、Google Play の定期購入は個別に管理してください。

## 8. お子様、変更のお知らせ、お問い合わせ

HayDo は13歳未満のお子様を対象としておらず、その個人情報を意図的に収集しません。収集したことが判明した場合は速やかに削除します。本ポリシーを変更する際は、このページに変更内容と更新日を掲載します。

改定前の方針の施行日：2026年8月14日

**個人情報に関するお問い合わせ：** Ochotona Studio · [by.ochotona@gmail.com](mailto:by.ochotona@gmail.com)

</section>
