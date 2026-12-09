# Unity Post — Discord / Bluesky の通知をUnityで構築したシーンに連携させる Unity スクリプト

- アプリ起動中だけ通知を受け取ります。
- 「リンゴが落ちる」「手紙が届く」「キラキラが出る」などの演出に振り分けます。
- クラウドなどのサーバー不要で、Unity単体で動きます。

[👉作業手順：「1. Unityに入れる」へジャンプ](https://github.com/toya-mimura/unity-post/tree/main#1-unity-%E3%81%AB%E5%85%A5%E3%82%8C%E3%82%8B)
- Discord、Blueskyのアカウントが無くても、デバッグパネルで「テスト送信」を行い挙動を確認することが可能です。

```
 Discord Gateway ──(WebSocket)──▶ DiscordGatewaySource ─┐
                                                        ├─▶ PetEventBus ─▶ PetEventHub ─▶ PetReactionRouter ─▶ 演出
 Bluesky API ──(30秒ごとに確認)──▶ BlueskyNotificationSource ┘    （ポスト）   （連打対策）    （ルールで振り分け）
```

| 役割 | ファイル | ひとこと |
|---|---|---|
| 手紙の形 | `Core/PetEvent.cs` | 受信元・種類・差出人。本文は持たない |
| ポスト | `Core/PetEventBus.cs` | どのスレッドからでも投函できる |
| 受信元の基底 | `Core/PetEventSource.cs` | 新しい受信元はこれを継承 |
| 配達係 | `Core/PetEventHub.cs` | 連打の間引き・同じ人のクールダウン・順番に配達 |
| 振り分け | `Core/PetReactionRouter.cs` | 「誰から・何が」でルールを作り、演出をランダム/全部/順番に実行 |
| 秘密情報 | `Core/PetPostConfig.cs` | トークンを Assets の外から読む |
| 秘密情報（Workers） | `Core/PetPostRemoteConfig.cs` | ローカルに無ければ cf-unity-hub から取得（メモリのみ） |
| Hub 経由の受信 | `Sources/Hub/HubPetEventSource.cs` | cf-unity-hub が監視した Bluesky の通知を受け取る（cf-unity-hub が無くてもコンパイルは通る） |
| Discord | `Sources/Discord/DiscordGatewaySource.cs` | 新メンバー・メンション・Bot宛てDM |
| Bluesky | `Sources/Bluesky/BlueskyNotificationSource.cs` | いいね・リポスト・フォロー・メンション・リプライ・引用 |
| 演出サンプル | `Reactions/*.cs` | プレハブ生成、パーティクル、Animator、効果音、差出人名の表示 |
| 確認用 | `Debug/PetPostDebugPanel.cs` | 接続状態の表示と、偽イベントの発火ボタン |
| デモ作成 | `Editor/PetPostDemoBuilder.cs` | メニュー「Unity Post > デモシーンを作る」 |
| おまけ素材 | `Samples/` | リンゴのメッシュ、ふわふわ飛ぶ手紙の演出（[説明](Samples/about-sample-objects.md)） |

---

## 1. Unity に入れる
- 想定環境：Unity 2022.3 / Unity 6、Windows スタンドアロン
  - Android（apk）で使う場合は、設定を cf-unity-hub から読む形にしてください（[手順5.5「Android（スマホ）で使う場合」](#androidスマホで使う場合)）

1. `Unity-post` フォルダごと `Assets/` に入れる。
2. **Newtonsoft JSON を入れる**：
   【Window】 → 【Package Manager】 → 左上の「＋」→ *Install package by name…* → `com.unity.nuget.newtonsoft-json` を検索
   - **一字一句そのまま**入力。`newtonsoft` だけだと見つかりません。
   - Version は空欄でOK
   - すでに入っているプロジェクトも多いです。Consoleに `Newtonsoft` のエラーが出なければOK。

## 2. 【任意】Discord Bot を用意する

[Discord Developer Portal](https://discord.com/developers/applications) で：

1. **New Application** → 名前を付ける（例：Unity-post）。
   
2. 左メニュー **【Bot】**
   - **Reset Token** → 表示されたトークンをコピー
     - 注意：あとで設定ファイルへ。再表示はできません。
   - 左メニュー **【Installation】** の **Install Link** を **None** にして保存する
     - これをしないと次で「プライベートアプリにはデフォルトの認証リンクを設定できません」と出て保存できません。
   - **Public Bot を OFF**（自分以外が招待できないようにする）。
   - **Privileged Gateway Intents** ： **Server Members Intent を ON**
     - 新メンバー検知に必要です。
     - Message Content Intent は **不要**（本文は読まないため）。

3. 左メニュー **【General Information】** の **Application ID** をコピー。

4. 次のURLの `<APP_ID>` を置き換えてブラウザで開き、自分が管理者であるサーバーを選んでbotを招待：
   ```
   https://discord.com/oauth2/authorize?client_id=<APP_ID>&scope=bot&permissions=0
   ```
   - `permissions=0` なので、Botは発言・削除・管理が一切できません。
   - 見えるのは `@everyone` が見られるチャンネルだけです
   - （非公開チャンネルも拾いたい場合は、そのチャンネルでBotに「チャンネルを見る」を許可）。

5. **自分のユーザーID**：Discordの ユーザー設定 → 詳細設定 → **開発者モード ON** → 自分のアイコンを右クリック → **ユーザーIDをコピー**。
   - サーバーを限定したいときは、サーバーアイコンを右クリック → サーバーIDをコピー → `guildIds` に入れる

## 3. 【任意】Bluesky のアプリパスワードを作る

- Bluesky の 設定 → プライバシーとセキュリティ → **アプリパスワード** → 追加。
  - 名前は「Unity-post」など。
  - 「DMへのアクセスを許可」は **OFF のまま** でOK。
  - 普段のパスワードは使わないでください（漏れても、アプリパスワードだけ削除すれば無効化できます）。

## 4. シーンを組む

### **手早く試したいとき**  
1. メニューの **【Unity Post】 > 【デモシーンを作る】**
   - 床・仮の樹・Apple プレハブ・生成エリア・ルールのつなぎ込みまで自動で組めます。
2. 【Window】 > 【Package Management】 > 【Package Manager】:  `com.unity.cloud.gltfast`を導入してください。
   - ✨新しいシーン（File > New Scene）で実行するのがおすすめです。
   - 📝Apple(リンゴオブジェクト）のテクスチャが表示されない（青くなってしまう）場合：
   - 「Assets/UnityPostDemo」内の「Apple」のPrefab Assetを開いてオブジェクトをクリックするなどしてみてください。シェーダーの適用が走ります。

### **手で組む場合の説明**
空の GameObject「UnityPost」を作り、次を付けます：
- `PetEventHub`（1つだけ）
- `PetReactionRouter`
- `DiscordGatewaySource`
- `BlueskyNotificationSource`
- `PetPostDebugPanel`（確認用。エディタと Development Build でだけ表示）

演出は、それぞれのオブジェクトに付けます：

| 演出 | 付けるもの | メモ |
|---|---|---|
| リンゴが落ちる | `SpawnPrefabReaction` | リンゴプレハブ（Rigidbody＋Collider）。樹の葉のあたりに BoxCollider（isTrigger）を置いて `spawnArea` に。地面にも Collider を |
| 手紙が届く | `SpawnPrefabReaction` | 手紙プレハブに `PetEventTextReceiver` を付け、`onSummary` → TextMeshPro の `text`（Dynamic string）につなぐと「〇〇さんがいいねしてくれたよ」が出る |
| キラキラ | `ParticleBurstReaction` | Looping OFF・Play On Awake OFF の ParticleSystem |
| ペットが跳ねる | `AnimatorTriggerReaction` | Animator に `React` などのトリガーを作っておく |
| 効果音 | `AudioReaction` | 複数のクリップからランダム、ピッチも少し揺れる |

### ルールの例（PetReactionRouter）

ルールは上から順に見て、一致したものを全部実行します（`stopAfterMatch` で打ち切り）。

| # | label | sources | kinds | actorIds | pick | 演出 |
|---|---|---|---|---|---|---|
| 1 | 仲良しさん | Everything | Everything | `123…,did:plc:…` | All | 手紙＋効果音（stopAfterMatch ON） |
| 2 | 新メンバー | Discord | MemberJoin | | All | 手紙＋ペットが跳ねる |
| 3 | 呼ばれた | Discord, Bluesky | Mention, DirectMessage | | WeightedRandom | リンゴ（重み9）／金のリンゴ（重み1） |
| 4 | いいね系 | Bluesky | Like, Repost | | WeightedRandom | キラキラ／リンゴ |
| 5 | フォロー | Bluesky | Follow | | All | 手紙 |

**演出の登録方法**：ルールの options の「＋」→ action の「＋」→ 演出を付けたオブジェクトをドラッグ → 関数一覧の **Dynamic PetEvent** にある `Play` を選ぶ。
（Static Parameters の `Play()` でも動きますが、手紙に差出人を渡すには Dynamic のほうを選んでください）

## 5. 設定ファイルを書く

1. 手順4のコンポーネントを付けてから一度 【▶再生】
   - 雛形が自動で作られ、Consoleに場所が出ます（コンポーネントがないと何も起きません）。
2. 再生を止めて値を書き、もう一度再生してください。デバッグパネルの「フォルダを開く」でも開けます。

- Windows：`%USERPROFILE%\AppData\LocalLow\<Company Name>\<Product Name>\petpost_config.json`
  - （Company Name / Product Name は Player Settings の値。変えると場所も変わります）

```json
{
    "discord": {
        "enabled": true,
        "botToken": "コピーしたBotトークン",
        "myUserId": "123456789012345678",
        "guildIds": []
    },
    "bluesky": {
        "enabled": true,
        "identifier": "yourname.bsky.social",
        "appPassword": "xxxx-xxxx-xxxx-xxxx",
        "service": "https://bsky.social"
    }
}
```

このファイルは **Assets の外** にあるので、ビルドにもGitにも入りません。  
**💫Assets の中にコピーしないでください。**

## 5.5 【任意】設定を cf-unity-hub（Cloudflare Workers）から読む

[cf-unity-hub](https://github.com/toya-mimura/cf-unity-hub) を使っている場合、秘密情報を Worker の **Secrets** に置き、どの端末からでも同じ設定で動かせます。

| | ローカル（手順5） | Workers（この手順） |
|---|---|---|
| Discord Bot トークン | `petpost_config.json` | Secrets → 端末ごとの **Service Token** で取得、メモリにだけ保持 |
| Bluesky アプリパスワード | `petpost_config.json` | Secrets から**出さない**。Worker が通知を監視して、Hub の WebSocket で届く |

**優先順位**：① ローカルの `petpost_config.json` があればそれを使う → ② 無ければ Workers から取得。

1. cf-unity-hub 側の準備（Secrets の登録、Service Token と `/device` 用 Access アプリ）は、cf-unity-hub の README「unity-post 連携」を参照
2. UnityPost オブジェクト（PetEventHub があるもの）に **PetPostRemoteConfig** を追加
   - `Hub Base Url`：cf-unity-hub の URL（例：`https://cf-unity-hub.xxxx.workers.dev`）
   - `Access Client Id` / `Access Client Secret`：**この端末用**の Service Token
     - エディタで使うだけなら、インスペクターに書かずに環境変数 `PETPOST_ACCESS_CLIENT_ID` / `PETPOST_ACCESS_CLIENT_SECRET` に入れておく方法もあります（シーンファイルに残らない）
3. Bluesky を Hub 経由で受け取る場合は、同じオブジェクトに **HubPetEventSource** も追加
   - シーンにある cf-unity-hub の `CloudflareHubClient` を自動で見つけてつなぎます（`Hub` 欄に直接入れても可）
   - cf-unity-hub の型を直接参照しない作りなので、cf-unity-hub を入れていないプロジェクトでもコンパイルエラーにはなりません
4. ▶再生すると、デバッグパネルに「設定: Workers（cf-unity-hub）から取得」と出ます

> ローカルの `petpost_config.json` が残っていると、そちらが優先されます。Workers 側の設定を試したいときは、ファイルを別名に変えるか、PetPostRemoteConfig の `Ignore Local File` をオンにしてください。
> ローカルで Bluesky を直接受信しているあいだは、Hub から届く Bluesky イベントは自動で捨てられます（二重反応の防止）。

### Android（スマホ）で使う場合

Android では `petpost_config.json` を端末に置くのが難しい（Android 11 以降は `Android/data/` を他のアプリから触りにくく、ダウンロードフォルダのファイルもアプリから直接は読めない）ため、**この手順（Workers から読む）を使ってください**。コードの変更は不要です。

- 端末にローカルの json が無いので、`PetPostRemoteConfig` があれば自動で Workers から取得します
- Android には環境変数が無いので、Service Token は **インスペクターに書く** 形になります（ビルドした APK に含まれます）
  - スマホ専用の Service Token を作る（例：`xperia`）。PC 用とは分ける
  - APK は配布しない。端末をなくしたら、その Service Token だけ Zero Trust で削除する
  - Service Token を書いたシーンは公開リポジトリにコミットしない（Android 用シーンを分ける、コミット前に値を消す など）
- ビルド設定のおすすめ：
  - Scripting Backend：**IL2CPP**、Target Architectures：**ARM64**
  - Internet Access：**Require**
  - `HubPetEventSource` はリフレクションで cf-unity-hub につなぐため、Managed Stripping Level を上げてつながらなくなった場合は、`link.xml` で cf-unity-hub のアセンブリを保持する
- アプリが裏に回る・画面が消えると接続が切れます（復帰すれば自動で再接続）。表示中にスリープさせたくない場合は `Screen.sleepTimeout = SleepTimeout.NeverSleep;` を設定
- デバッグパネルの「フォルダを開く」は Android では動きません。文字が小さいときは `uiScale` を上げてください

## 6. 動作確認

1. ▶再生 → 左上のパネルで、Discord / Bluesky が **緑●Connected** になるのを確認。
2. パネルの「テスト送信」ボタンで、本物と同じ形の偽イベントが流れます。
   - ルールと演出をここで調整。
   - 「同じ人がメンション×5」で、クールダウンにより1回だけ反応することも確認できます。
3. 本物で試す：
   - **Discord・Botへのメンション**：自分のサーバーで `@（Botの名前）` とBotをメンション → `botMentions` で反応。
   - **Discord・自分へのメンション**：自分で自分をメンションしても反応しません（仕様）。チャンネルの ウェブフック を作って、PowerShell から送ると試せます：
     ```powershell
     $url = "https://discord.com/api/webhooks/xxxx/yyyy"   # チャンネル設定 → 連携サービス → ウェブフック
     Invoke-RestMethod -Uri $url -Method Post -ContentType "application/json" -Body '{"content":"<@あなたのユーザーID> こんにちは"}'
     ```
     （ウェブフックのURLもトークンと同じく秘密です。試したら削除してOK）
   - **Bluesky**：自分の操作では通知が来ないので、別アカウントか友人に「いいね」してもらう。届くまで最大30秒ほどかかります。

## 7. 困ったとき

| 症状 | 原因と対処 |
|---|---|
| Discord が赤●「4004」 | トークンが違う。Portal で Reset Token して設定ファイルを更新 |
| Discord が赤●「4014」 | Server Members Intent が OFF。Portal の Bot 設定で ON |
| 新メンバーに反応しない | Botが参加しているサーバーか、`guildIds` の指定を確認 |
| メンションに反応しない | `myUserId` が正しいか。Botがそのチャンネルを見られるか |
| Bluesky が赤●「ログインに失敗」 | identifier（ハンドル）とアプリパスワードを確認。誤ったまま連打しないよう、自動では再試行しません |
| 再生しても Console に何も出ない | シーンに Unity Post のコンポーネントが付いていない（手順4） |
| デバッグパネルが小さすぎる | Game ビューが4Kなど高解像度。Full HD にするか `uiScale` を上げる |
| ボタンを押してもリンゴが落ちない | ルールの **Enabled** が OFF、または演出の **Weight** が 0。Console の `[UnityPost]` の警告に理由が出ます |
| 何も起きない | シーンに `PetEventHub` があるか。ルールの sources / kinds が Nothing になっていないか。Console の `[UnityPost]` ログ |
| 一斉に来ると演出が詰まる | Hub の `minSecondsBetweenEvents`（間隔）と `maxQueued`（上限）で調整 |

## 8. 受信元を増やす（Misskey、Gmail など）

1. `PetEvent.cs` の `PetEventSourceKind` に1行追加（例：`Misskey = 1 << 4,`）。必要なら `PetEventKind` にも。
2. `PetEventSource` を継承して、届いたら `Emit()` するだけ：

```csharp
using PetPost;

public class MisskeySource : PetEventSource
{
    public override string DisplayName => "Misskey";

    protected override void StartSource()
    {
        SetStatus(SourceStatus.Connecting);
        // ここで WebSocket 接続やポーリングを開始
        // 届いたら（別スレッドからでもOK）:
        // Emit(new PetEvent(PetEventSourceKind.Misskey, PetEventKind.Like, "reaction", userId, userName));
    }

    protected override void StopSource()
    {
        // 接続を止める
    }
}
```

受信元でなくても、どのスクリプトからでも `PetEventBus.Publish(...)` で投函できます（タイマーで「おやつの時間」を送る、など）。
トークン類は `PetPostConfig` にセクションを足して、同じファイルから読むのがおすすめです。

## 9. 安全メモ

- Botトークン・アプリパスワードは **設定ファイル（または cf-unity-hub の Secrets）にだけ** 書く。スクリーンショットや配信にも映さない。
- Workers から読む場合、Service Token は端末ごとに発行する。端末をなくしたら、その Service Token だけを Zero Trust で削除すれば、ほかの端末はそのまま使える。
- Service Token をインスペクターに書いたシーンは、公開リポジトリにコミットしない。
- 漏れたかも？と思ったら：Discord は Reset Token、Bluesky はアプリパスワードを削除して作り直し。
- このBotは **送信しない・権限ゼロ・コマンドなし** なので、ほかの人が操作する入口がありません。
- 友人に配る場合は、各自が自分のBotを作って自分の設定ファイルを用意する形になります（1つのBotトークンを配らないこと）。
