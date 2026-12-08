# SquareDeviant

宗教組織「Messiah」が開発した装置により、全人類の体が強制的に四角になってしまう事件が起きた世界を舞台にした2Dアクションゲームです。プレイヤーはこの事態を止めるため、研究所へと乗り込みます。
現在、Steamでのリリースを目指して個人開発中です。

[<img width="640" alt="SquareDeviant プレイ動画" src="https://img.youtube.com/vi/XPA6sUci-JA/maxresdefault.jpg" />](https://youtu.be/XPA6sUci-JA)

※画像をクリックするとYouTubeでプレイ動画（約1分50秒）が再生されます。

## 概要

| 項目 | 内容 |
| --- | --- |
| ジャンル | 2Dアクション / 弾幕シューティング |
| 開発期間 | 1年 |
| 開発人数 | 1人（企画・設計・イラスト・実装まで全工程） |
| 開発状況 | デモ版 |
| 使用技術 | Unity 6000.3.10f1 (URP) / C# / UniTask / DOTween / Input System / ibisPaint |

## 遊び方

[unityroom](https://unityroom.com/games/square-deviant) で、ブラウザからそのまま遊べます。

- 動作環境：PC のブラウザ（Windows / Mac。Chrome 推奨）。キーボードとマウスが必要です。スマートフォンには対応していません。

| 操作 | キー | Rifleist | Sharp |
| --- | --- | --- | --- |
| 移動 | WASD | | |
| 攻撃1 / 攻撃2 | 左クリック / 右クリック | | |
| サブアクション1 | Q | ブロック崩しを開始 | 敵の怯み中に追撃 |
| サブアクション2 | E | 90°回転 | 回復アイテムを使用 |
| 必殺技 | Space | | |
| ポーズ | Esc | | |

## テーマ：爽快感

『BIOHAZARD RE:4』（Sharp編のアクション）、東方ProjectとUndertale（Rifleist編の弾幕シューティング）に強く影響を受け、「爽快感」をテーマに制作しました。
本作には、プレイスタイルの異なる2人のプレイアブルキャラクターが存在します。

### Sharp：誰でも簡単に爽快になれるパリィアクション

- **パリィから始まる爽快感の連鎖**：パリィ成功後に追撃を行うと敵が吹き飛び、吹き飛んだ敵同士や、壁にぶつかってダメージを与えます。
- **演出の重ね掛け**：判定をプレイヤー有利に調整しつつ、成功時の専用エフェクト、カメラシェイク、サウンドを組み合わせ、映画のようなスタイリッシュな手触りを目指しました。
- **敵の構成とレベルデザイン**：敵ごとに所持する武器に合わせた行動パターンを明確にし、種族の違いも考慮しています。ステージを進めても新しい体験が続くよう、ステージごとに敵の出現構成を決めています。

### Rifleist：ブロック崩しを組み込んだ弾幕シューティング

- **ブロック崩しの統合**：ブロック崩しの板に球を当てることでブーストが発動し、敵のバリア貫通、当てることで敵への大ダメージやプレイヤーの体力回復といった明確なメリットが得られます。避けるだけではない、攻めの選択肢がある弾幕シューティングにしました。
- **テーマを持った敵**：科学、建築、清掃など、敵ごとに明確なテーマを決め、それぞれ個性とインパクトのある攻撃パターンを実装しました。
- **面白くないものは作り直す**：アイデアメモをもとに実装した攻撃でも、面白くない、またはインパクトに欠けると感じたものは、魅せ方や攻撃方法そのものを考え直しました。作り直した攻撃パターンはこれまでに4つほどあります。
- **派手な必殺技**：敵のバリアや弾を消滅させる効果もあり、ここぞという場面での爽快感を演出しています。

### キャラクターデザイン

まだゲームには登場させられていませんが、異形種の敵も実装中です。デザインは、自分なりの独特な表現を目指して描いています。Spriteフォルダのデザインもぜひご覧ください。

**一例**

<img width="250" height="250" alt="StillHuman1" src="https://github.com/user-attachments/assets/f77025c7-e922-4343-a033-ef37392942e3" />

このデザインは、同じ世界観を共有する次作『CaringFailures』で、Blenderを使って3Dモデルとして作り直しました。

## 設計：失敗からの大規模リファクタリング

開発初期は、思いついた機能を次々に付け足していった結果、次の問題が起きました。

- コードが複雑化し、新しい機能を追加しにくくなった
- 敵のステート管理をEnumとif文で行っていたため、条件分岐が膨れ上がりバグが頻発した
- 弾や敵のオブジェクトを生成・破棄し続けることで、処理落ち（スパイク）が発生した

そこで、設計の限界を感じた段階でプロジェクト全体の大規模なリファクタリングを行いました。

### 1. ステートマシンによる敵AIの作り直し

Enumとif文で制御していた敵の行動を、ステートマシンパターンで一から作り直しました。状態ごとに処理が分かれるため、バグの発生箇所を限定できるようになりました。

- [`CommandoController.cs`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/Enemies/S/Commando/CommandoController.cs) / [`CommandoStates.cs`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/Enemies/S/Commando/CommandoStates.cs)：近接攻撃、射撃、特殊攻撃、必殺技など、最も複雑な行動パターンを持つボス敵（Commando）のAI制御です。
- [`S_EnemyBaseController.cs`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/Enemies/S/S_EnemyBaseController.cs)：プレイヤーや壁の検知など、Sharp編のすべての敵に共通する処理をまとめた基底クラスです。

### 2. 継承による敵の拡張性

共通処理を基底クラスにまとめ、各敵がそれを継承することで、決まったパターンに沿って独自の攻撃を実装できるようにしました。これにより、新しい敵を追加する際の実装コストを下げています。

### 3. ObjectPoolとUniTaskによる負荷対策

弾幕や敵が大量に生成・破棄されるゲームシステムのため、そのままでは `Instantiate` / `Destroy` の負荷とガベージコレクションによってカクつきが発生していました。

- **ObjectPool**：弾やエフェクトを使い回す方式に変更し、生成・破棄の負荷を抑えました。
- **UniTask**：Coroutineの代わりに `UniTask` を採用し、非同期処理に伴うメモリ割り当てを抑えました。

### 4. ScriptableObjectとインターフェースによる疎結合

- 体力や攻撃力などのパラメータを `ScriptableObject` でデータ化し、コードを変更せずに調整できるようにしました。
- ダメージを受けるオブジェクトを [`IDamageable`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/IDamageable.cs) インターフェースで定義し、プレイヤーと敵のどちらにも同じ方法でダメージを与えられるようにしました。

### 5. UniTaskとDOTweenによるUI演出

『BIOHAZARD RE:4』のようなスタイリッシュで単調にならないUIを目指し、UniTaskとDOTweenを組み合わせてUIアニメーションを実装しました。

- [`StageIntroController.cs`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/UI/Battle/StageIntroController.cs) / [`ResultController.cs`](https://github.com/Shuto0577/Scripts/blob/main/SquareDeviant/UI/Battle/ResultController.cs)：テキストやボタンの段階的な表示や入力待ちを、`Sequence` と `await` を使い、コールバックをネストさせずに一本の流れとして記述しています。

## 残っている課題

リファクタリング後も、次の課題が残っていると認識しています。

- **責務分離が不十分な箇所がある**
  - プレイヤーの入力を受け取る処理と、入力をもとに行動する処理が同じクラスにある
  - 2つのプレイヤーコントローラーで、入力の受け取り方が微妙に異なる
  - 命名があいまいで、名前に見合わない処理を持つクラスがある
- **Audio周りの設計**：音が重なって大音量になるのを防ぐ機能は実装したものの、AudioClipの管理が散らばっており、実質1つのオブジェクトからしか音を鳴らしていません。

これらの反省は、次作『CaringFailures』の設計に反映しました。責務分離の徹底とAudio設計の刷新については、CaringFailuresのリポジトリをご覧ください。

[CaringFailures](https://github.com/Shuto0577/CaringFailures)

## スクリプト

スクリプトは別のリポジトリにまとめています。読む順番もそちらに書いています。

[Scripts/SquareDeviant](https://github.com/Shuto0577/Scripts/tree/main/SquareDeviant)

## 生成AIの利用

| ツール | 用途 |
| --- | --- |
| Claude / Gemini | コーディング支援、デバッグ |
| Gemini / ChatGPT | 一部の画像生成 |

生成されたコードは必ず読み、意図とずれた箇所は自分で修正しています。
