# Changelog

## [3.0.2](https://github.com/yohi/sibyl/compare/v3.0.1...v3.0.2) (2026-12-16)


### Bug Fixes

* **release:** npm公開エラーを解消し共通リリース基盤へ移行する ([e3dd8bd](https://github.com/yohi/sibyl/commit/e3dd8bd6227b70ce463595b812ba534a9b65cdba))
* **release:** npm公開エラーを解消し共通リリース基盤へ移行する ([329c3e2](https://github.com/yohi/sibyl/commit/329c3e22f27fa58540c27addfd5fabc9f2617544))
* **release:** 互換性契約テストとビルド順序を修正する ([7406222](https://github.com/yohi/sibyl/commit/74062226cd258f5b9fced176b5b360464945ddc7))
* **release:** 共通リリースの呼出権限を適合させる ([43a2bea](https://github.com/yohi/sibyl/commit/43a2beae88cf81e5bf019a828fa036e31e2fb000))

## [3.0.1](https://github.com/yohi/sibyl/compare/v3.0.0...v3.0.1) (2026-10-30)


### Bug Fixes

* PR失敗checkの原因を修正 ([5e35978](https://github.com/yohi/sibyl/commit/5e35978f6ddcd919e59db70c042eb24d8fe65a52))
* SonarCloudの信頼性指摘を解消 ([2c5130a](https://github.com/yohi/sibyl/commit/2c5130ac1e10d4fe3f2abc80e889160d9c96eac5))
* SonarCloudの複雑度指摘を解消 ([b9f815d](https://github.com/yohi/sibyl/commit/b9f815dd2fd111139dfbf5880a83bbc1e8f84c81))
* V2イベント更新と子セッション取得を安定化 ([9e79d91](https://github.com/yohi/sibyl/commit/9e79d916c69ad49486ebeb0f30f8c841c7fff2cf))

## [2.0.0](https://github.com/yohi/sibyl/compare/v1.1.0...v2.0.0) (2026-08-23)


### ⚠ BREAKING CHANGES

* Observer-only TUI runtimeへ移行

### Features

* Observer-only TUI runtimeへ移行 ([3ac038a](https://github.com/yohi/sibyl/commit/3ac038a76ecb2a36787e5f43f506500669bae640))
* ペイン重量をレイアウトへ反映 ([a70a753](https://github.com/yohi/sibyl/commit/a70a75321bdff788758d4f3ef4b4cf1875a3321b))


### Bug Fixes

* CodecovとSonarのLCOVレポート上書きを防止 ([8a298ea](https://github.com/yohi/sibyl/commit/8a298ea03275df9331b6d32ef4fa4304ddf26fe8))
* CodecovとSonarのカバレッジテストを統一 ([5bcffb7](https://github.com/yohi/sibyl/commit/5bcffb7fc2522dcb0df11b8dcdea4eebd5f51eba))
* Observerのイベント処理とペイン比率を修正 ([bf8da2d](https://github.com/yohi/sibyl/commit/bf8da2d5e4e4edf7780fe5e6f71fa03b63f88bca))
* スナップショットIDの並び順を安定化 ([b988fe5](https://github.com/yohi/sibyl/commit/b988fe5113446bf0e4204476f0719fd69d94f0af))
* 公開API変更に合わせてメジャーバージョンを更新 ([2a77433](https://github.com/yohi/sibyl/commit/2a774337e995668c614b2577dbb41bf4ac7552c9))
## [3.0.0](https://github.com/yohi/sibyl/compare/v2.0.0...v3.0.0) (2026-10-30)

### Breaking Changes

* Replaced the OpenCode V1 TUI entry and host adapters with the V2 `Plugin.define` API, `sidebar.content` slot, V2 session/message schemas, and V2 event listener. This release supports OpenCode `>=2.1.4 <3`; `master` retains the V1 implementation.
* Moved observer settings from V1 host config to the TUI plugin's `options.observer`; V1 configuration and event adapters are not shipped.

### Security

* Preserve bounded safe projections and redaction-before-truncation across the V2 data boundary; exclude raw payloads, credentials, environment values, and raw reasoning from retained/displayed state.

## [1.1.0](https://github.com/yohi/sibyl/compare/v1.0.0...v1.1.0) (2026-08-10)


### Features

* TUIとサーバーへサブエージェント統合を配線 ([26ef7cf](https://github.com/yohi/sibyl/commit/26ef7cf84a8610b1cf455e6c29ef2fee1df10701))
* TUIとサーバーへサブエージェント統合を配線 ([bc1f41a](https://github.com/yohi/sibyl/commit/bc1f41a05529caf711d55429ec7bb990c5ecd920))
* サブエージェントイベント源とSSE再接続を追加 ([cddf019](https://github.com/yohi/sibyl/commit/cddf01919919f1a98cb283c0ecda098c2868a726))
* サブエージェントイベント源とSSE再接続を追加 ([c714105](https://github.com/yohi/sibyl/commit/c714105d2ed0f19813dcc5e782a7e8e5a460d702))
* サブエージェントのライフサイクル管理を追加 ([1900fc1](https://github.com/yohi/sibyl/commit/1900fc1bc51dc8fb090703e49f5aa83e18393482))
* サブエージェントのライフサイクル管理を追加 ([d46f074](https://github.com/yohi/sibyl/commit/d46f074b761a230f13248c849d487bf836fbc882))
* サブエージェント接続ペインとPTY引き渡しを追加 ([9de0aca](https://github.com/yohi/sibyl/commit/9de0acaa8a5e2116bcf8c07192144da840b6aca5))
* サブエージェント接続ペインとPTY引き渡しを追加 ([5ef6f72](https://github.com/yohi/sibyl/commit/5ef6f72b2bc23ab2f6246e9ab3e26464ee2eb2a5))
* サブエージェント設定の検証とログサニタイズを追加 ([e032df9](https://github.com/yohi/sibyl/commit/e032df991fb3a4569161e7d0af50a00ef69b745d))
* サブエージェント設定の検証とログサニタイズを追加 ([d61af72](https://github.com/yohi/sibyl/commit/d61af721f25f463cf190b48481b14f40627b14ad))
* サブエージェント設定の項目単位解決を追加 ([21e2981](https://github.com/yohi/sibyl/commit/21e2981dce96defc453b5af09caff5a690949bb7))
* サブエージェント設定の項目単位解決を追加 ([f3f1ccd](https://github.com/yohi/sibyl/commit/f3f1ccd21b55f66343a00e24084a2e836b739288))
* サブエージェント連携の設計書を追加しossをignore ([04b0396](https://github.com/yohi/sibyl/commit/04b0396c9189aa6a0ec8f1ddcd2dfb39a9700a4b))
* サブエージェント連携の設計書を追加しossをignore ([06adce0](https://github.com/yohi/sibyl/commit/06adce0e7e4faee9b8de71e1c2e10668ef09886d))


### Bug Fixes

* resync時の孤立ペイン処理を修正 ([84786c0](https://github.com/yohi/sibyl/commit/84786c06555bb501999e761c3d7c09b4546c30f8))
* sibyl.open コマンドとキーバインドが動作しない問題を修正 ([8542a74](https://github.com/yohi/sibyl/commit/8542a746036c8e973a3dba6c60b044a0147f1c80))
* sibyl.open の実行とキーバインドが動作しない問題を修正 ([c680aff](https://github.com/yohi/sibyl/commit/c680aff46f9dba46c0c13205a77da15a8d8a7eed))
* SonarとCodecovのカバレッジ不足を解消 ([b43efa3](https://github.com/yohi/sibyl/commit/b43efa3bb79a3b65b2e06b87d416414f8af0e300))
* TUIプラグインのnamed export id追加とkeymap設定を修正 ([7bc7d92](https://github.com/yohi/sibyl/commit/7bc7d92f499d5fd8fc249e46b5ba9cf417fd884c))
* サブエージェントイベント源の安全性を修正 ([22d4369](https://github.com/yohi/sibyl/commit/22d4369ca63afe47c65f63db8652400ea8649d3d))
* サブエージェントペインの競合とPTYクリーンアップを修正 ([3214ac1](https://github.com/yohi/sibyl/commit/3214ac18b3e36d65b35c5d06f3447db7d65887d2))
* サブエージェント設定確認とAbort処理を修正 ([bca8cca](https://github.com/yohi/sibyl/commit/bca8ccaf7bc7193bb1dd7e8b2ecd68719d3db87e))
* セッションID秘匿化テストの期待値を修正 ([a1c0612](https://github.com/yohi/sibyl/commit/a1c061217553104e502b43e6f670cbbed2e5ea6e))
* 公開APIのテスト期待値を更新 ([b1caa86](https://github.com/yohi/sibyl/commit/b1caa861d460a649f6ae5088e0f47c1ebe0a14a4))
* 短いセッションIDとBearerトークンのログ漏えいを防止 ([33120d8](https://github.com/yohi/sibyl/commit/33120d85d2bfe72c5fea607229b14ca540d3492b))
* 空の最大ペイン数設定を拒否 ([9f6a72d](https://github.com/yohi/sibyl/commit/9f6a72d066fd4f0296ba15f0e570525aac25f2c8))

## 1.0.0 (2026-08-06)


### Features

* Bun環境では内蔵Bun.Terminal PTYアダプターを自動使用 ([5b61708](https://github.com/yohi/sibyl/commit/5b61708102e8154aed97567c5a7482646b80c9dd))
* GitHub Actionsによる品質・セキュリティツールチェーンを追加 ([de0cbd9](https://github.com/yohi/sibyl/commit/de0cbd97b3bd4d29517f58982c3a2066ce9857e6))
* **layout-manager:** 最後のペインを閉じた際にデフォルトシェルペインを自動生成 ([cc1d8fa](https://github.com/yohi/sibyl/commit/cc1d8fa6156a2e069fa8d962dc956c27cec90ce2))
* **layout-manager:** 最後のペインを閉じた際にデフォルトシェルペインを自動生成 ([90c5d5c](https://github.com/yohi/sibyl/commit/90c5d5c82b91175ddedc2e52d542abcfe946383e))
* **layout-manager:** 最後のペインを閉じた際のデフォルトシェル自動生成と負の乖離是正 ([e4e78ed](https://github.com/yohi/sibyl/commit/e4e78ed62b0cfbbfb95fd654f41fba6e87d047cb))
* LayoutManagerとPaneコンポーネントを追加 ([12210f5](https://github.com/yohi/sibyl/commit/12210f596ca7236592253e5b4071f727b8eeefb1))
* OpenTUI + PTY マルチペイン統合コンソールプラグイン ([26daa88](https://github.com/yohi/sibyl/commit/26daa88a7710497d6a9e1bea1c2147d98a0118d3))
* PaneBackend抽象とOpenTUI実装を追加 ([7d00025](https://github.com/yohi/sibyl/commit/7d000253f17f937ce863bf1e743438e3dfd72bd0))
* Paneが再マウント時に初期PTYハンドルを再利用可能にする ([e1d416f](https://github.com/yohi/sibyl/commit/e1d416fcb5b36eb695b06177110cf875185c81d5))
* **pty-output-buffer:** maxPendingLineLength に正の値のバリデーションを追加 ([4a893f1](https://github.com/yohi/sibyl/commit/4a893f18e84e9dc50f7dda9ad04bd885e0177dfe))
* PtyManagerを追加 ([4a92e5f](https://github.com/yohi/sibyl/commit/4a92e5f7dce57affb73fc7172374c8fdc26ffc58))
* Server pluginエントリを追加 ([7407d68](https://github.com/yohi/sibyl/commit/7407d684a9868c7b2aa204f7362a4e9e8e518c11))
* TUI pluginエントリを追加 ([f6956b8](https://github.com/yohi/sibyl/commit/f6956b8da2dc9d854b535ba3bba12323216def6b))
* ペインリサイズをPTYサイズと同期 ([599884d](https://github.com/yohi/sibyl/commit/599884d3aa2ee44a24a349991495e628c5a94aac))
* ペイン分割・フォーカス・クローズのキーマップを追加 ([9a10193](https://github.com/yohi/sibyl/commit/9a1019362aab6a0657f3e806824d9e94fc3bf2b2))
* 公開APIをエントリーポイントから再公開 ([8398d02](https://github.com/yohi/sibyl/commit/8398d02337ddcb803ad75d924a1bfbe4f01ce325))
* 共通型とANSI stripを追加 ([b57d1c3](https://github.com/yohi/sibyl/commit/b57d1c3ef8dbf2076f8605e5d2270951a4d6e015))
* 再マウント時もPTYセッションを維持し最終破棄時に確実に終了するよう修正 ([14888d3](https://github.com/yohi/sibyl/commit/14888d3c65d22d38d8090edc8ed2bfdb25aabeea))
* 再帰的な横縦分割レイアウトを追加 ([220458f](https://github.com/yohi/sibyl/commit/220458f633f598d52b6815e535faa0ed08c9acac))


### Bug Fixes

* **ansi-strip:** 8-bit CSI対応と超長エスケープシーケンス破棄時のバッファ処理を修正 ([1deb6cd](https://github.com/yohi/sibyl/commit/1deb6cda31747d8aef24017cfd738d01ce8ff1df))
* ANSI/C1文字列制御の終端検出を共通化 ([cf21310](https://github.com/yohi/sibyl/commit/cf213104ed78f09a04765ec0d17cb9cbad97c910))
* BunでのPTYアダプター未指定クラッシュを防止 ([165aa3a](https://github.com/yohi/sibyl/commit/165aa3ab3066328ec60f3a0e2aa0387254cf8bd3))
* **ci:** update lockfile, biome 2.x config, and babel core for biome 2.5.6 update ([39f22da](https://github.com/yohi/sibyl/commit/39f22dada8d66b56a515b78e44a896d5a8700fc7))
* CIのBunをテキストロックファイル対応版へ更新 ([b66c486](https://github.com/yohi/sibyl/commit/b66c486cbad5c56a190c8e7eec6508aaea81dc1b))
* CI環境でのテスト実行を安定化しテストヘルパーにrejectを追加 ([98c4c7c](https://github.com/yohi/sibyl/commit/98c4c7cf11331d45b3a0f8d8fef28503ae2a5cf2))
* CodecovとTrivyのCI設定を修正 ([c81b797](https://github.com/yohi/sibyl/commit/c81b797372a26e56475b1fcd1472e8592a1bd7ba))
* **docs/plans:** 計画書の構文欠落・PTYイベント欠落・テスト未定義を修正 ([4e664e9](https://github.com/yohi/sibyl/commit/4e664e9f23352bb758555990d8f541faf6a7d505))
* **layout-manager:** PTYクリーンアップ時の終了例外のハンドリングを改善 ([2bc7ed1](https://github.com/yohi/sibyl/commit/2bc7ed14dfa71c188180d300cd2f20876b53145c))
* **layout-manager:** ペイン削除時に未解決の spawn 処理をキャンセル・クリアするよう修正 ([2ad5e74](https://github.com/yohi/sibyl/commit/2ad5e7437e31ea0842bfd22f615a822b78002560))
* OpenTUI PTY生存セッションの再生成を防止 ([4291697](https://github.com/yohi/sibyl/commit/4291697f6d267993be39850684d31a2d956a52b0))
* OpenTUI PTY設計乖離の是正とCIのマルチOS対応 ([24649d0](https://github.com/yohi/sibyl/commit/24649d0621e3126eac5734b2666904acc872553e))
* OpenTUI PTY設計乖離を是正 ([1968a89](https://github.com/yohi/sibyl/commit/1968a898a7daebefeb0a6cd8761a8c3390311e91))
* OpenTUI PTY設計乖離を是正 ([1555c70](https://github.com/yohi/sibyl/commit/1555c70db0c1d286f8c2f2b795d1442e71e8816a))
* OpenTUI PTY設計乖離を是正 ([4b0bd2c](https://github.com/yohi/sibyl/commit/4b0bd2c094fa73416092c02aa472ba73f5e09be8))
* Paneアンマウント時にPTYを終了 ([9f7d0f6](https://github.com/yohi/sibyl/commit/9f7d0f658547c0574adb82c0a1d04f99e2ef47e5))
* PRチェック失敗の原因を修正 ([bcfc998](https://github.com/yohi/sibyl/commit/bcfc9984cdfcccb0aa882915f1d6c25caa552287))
* **pty-manager:** PTY終了クリーンアップタイマーの遅延間隔計算を修正 ([ac2476d](https://github.com/yohi/sibyl/commit/ac2476de61b638b58ff4d5d8d2ff7a22522783e6))
* **pty-terminator:** SIGKILL送信後の待機時間に固定タイムアウトを適用 ([b8bd744](https://github.com/yohi/sibyl/commit/b8bd744ca997eb0b2051b1098c3c6945ffe270a3))
* PTY制御・バッファ処理・プロセス管理のバグ修正と安全性の向上 ([eea467d](https://github.com/yohi/sibyl/commit/eea467d8333aa281109cae67854c02f9720a771a))
* PTY子孫プロセス追跡を同期化し終了処理の競合を解消 ([ebab399](https://github.com/yohi/sibyl/commit/ebab3992003afaeb21d6902e3dc9d45c0dd8669c))
* PTY子孫終了とC1制御文字処理を是正 ([0c0f6ce](https://github.com/yohi/sibyl/commit/0c0f6ceef14680602f4d8c6f9b196be1f779ddfb))
* PTY準備後のペインサイズ同期を修正 ([35b7691](https://github.com/yohi/sibyl/commit/35b76916bfbeb761f844c6c06abc26e0d2d86a34))
* PTY競合リスクをPane側で解消しBun adapterのUTF-8デコードを修正 ([1f09d75](https://github.com/yohi/sibyl/commit/1f09d751df94d0bf459e70a5f091ba4208d7031c))
* PTY終了処理のタイムアウトとハング防止を改善 ([712e736](https://github.com/yohi/sibyl/commit/712e7369671186140c454922613005011e9b4f32))
* PTY終了時の強制終了とCI実行環境を整理 ([d58751c](https://github.com/yohi/sibyl/commit/d58751c3e7122fbb51d7eadb857c6b3ce3707589))
* PTY重複終了を防止しCIのBunを1.3.14に統一 ([7c9eea0](https://github.com/yohi/sibyl/commit/7c9eea0358ad457baabf5c25f30e2c15df2b1dc9))
* resolve biome lint and formatting errors ([44630c0](https://github.com/yohi/sibyl/commit/44630c06ca6f9441c639498352d15aca96025237))
* Server登録を計画どおりに修正 ([588bea2](https://github.com/yohi/sibyl/commit/588bea24de95269a35c0b1e426f934b4adc6b7d9))
* SIGKILLタイムアウト時にもPTYリソースを確実に破棄するよう修正 ([407fb88](https://github.com/yohi/sibyl/commit/407fb88ea53e30c04d63b9af74da290a74f22884))
* SonarCloud品質ゲートの失敗を解消 ([b0b8c98](https://github.com/yohi/sibyl/commit/b0b8c9891224ccfb35eb0db05160d906fd0f7328))
* **tui:** PTYの起動データ再送信と自然終了後の後処理を修正する ([d941b63](https://github.com/yohi/sibyl/commit/d941b633f80010d810e974fd8ddf9eb65dde2a7f))
* **tui:** PTYライフサイクル・バッファの負の乖離6件を是正する ([ffb015f](https://github.com/yohi/sibyl/commit/ffb015f6c9e6b1529be896d9ddcc6e3c8a23a267))
* **tui:** PTYライフサイクルの競合とペイン破棄時の後始末を修正する ([30e8310](https://github.com/yohi/sibyl/commit/30e8310bd664856ceb9904bb5381914eaedb6871))
* **tui:** アプリ破棄時に全PTYの終了をawaitする ([343dcdf](https://github.com/yohi/sibyl/commit/343dcdf14dde95d6ff01fbe45fe6f38005ed4e47))
* **tui:** 未終端出力行のバッファ肥大を制限する ([eb9c43f](https://github.com/yohi/sibyl/commit/eb9c43f0ef4e3ef1af8175d8cae299f0fb42b00e))
* TUI登録を計画どおりに修正 ([d7b3313](https://github.com/yohi/sibyl/commit/d7b33132dc1e192bd86fa25db4019565175a934a))
* Windows PTYテストとTrivy設定を修正 ([61b4ed4](https://github.com/yohi/sibyl/commit/61b4ed4431a1428896584c2ab82967f2265db561))
* withReplayで後続購読者に起動イベントを配信できるよう修正 ([54e4cb3](https://github.com/yohi/sibyl/commit/54e4cb3c37809998899f88328d59baa7bf1825e6))
* サーバー安全な公開APIに限定 ([cceb465](https://github.com/yohi/sibyl/commit/cceb465a62decabae71ae3be14de56c235fe4968))
* ネスト分割でのPTY再生成を防止 ([a5f0512](https://github.com/yohi/sibyl/commit/a5f0512a3604fc8a1e64b1d4500665836249038a))
* ビルド済みサーバー安全エントリーポイントを回帰テスト ([ae2cbde](https://github.com/yohi/sibyl/commit/ae2cbde98ca5eacab8898212d9d01fdf8ca6c0e2))
* ペイン削除時の単一子フラット化とレンダリング堅牢化を改善 ([6553a2c](https://github.com/yohi/sibyl/commit/6553a2cad966e19c87e94b4dd90a06d326f9fbce))
* レイアウトツリーのペイン閉鎖をリアクティブにする ([7233dac](https://github.com/yohi/sibyl/commit/7233dac91b43d7e16d21ce60349a65f83cc105ab))
* レイアウトマネージャーテストの依存モックを追加 ([e2a694c](https://github.com/yohi/sibyl/commit/e2a694cd3a0402f270bce322876af1f3436b5b82))
* 最終レビュー指摘のlayout引数転送とBun terminal closeを修正 ([80dc44c](https://github.com/yohi/sibyl/commit/80dc44c0c7495d2dfab3f99cc1ab7a138cf86936))
* 最終レビュー指摘のPTYライフサイクルとイベントリプレイを修正 ([e64ff96](https://github.com/yohi/sibyl/commit/e64ff96c3f45b18b351746c9700b4ef68e3d1b28))
* 分割時のPTYリークとクローズ競合を修正 ([ca44795](https://github.com/yohi/sibyl/commit/ca447956cb013299b2ad177e1fbafe34ae2935e7))
* 単一子分割でのPTY再生成を防止 ([0bcf409](https://github.com/yohi/sibyl/commit/0bcf409ea207d8bb13c2ed974116f46e43d529d6))
* 未変更レイアウト分岐のPTY再生成を防止 ([2cef033](https://github.com/yohi/sibyl/commit/2cef0336af70c7ddf19bed934d1cced1bbc2c633))
* 生存ペインのPTY終了を防止 ([93cebc9](https://github.com/yohi/sibyl/commit/93cebc9ac3ca47b516925443f84de346c9aa90dc))
* 購読者なしで終了したPTYのプロセス追跡が残留しないよう修正 ([c223e1b](https://github.com/yohi/sibyl/commit/c223e1b84274d14b4a88d0d6d709ef8b3b8a9b41))
* 起動中に閉じたペインのPTYを終了 ([55133bf](https://github.com/yohi/sibyl/commit/55133bf6a234d673e9887bd6388c86ca1dfc35e3))
* 遅延spawnのレース条件をdisposedガードで防止 ([5880255](https://github.com/yohi/sibyl/commit/5880255b20fe6f5b223d5377cdb4d23e7db3c7ae))
* 遅延spawnの孤児PTY終了とterminate完了保証を強化 ([dc72fbe](https://github.com/yohi/sibyl/commit/dc72fbe2a1d6ca660b04a85bc5fdd2c6d92c79c5))


### Performance Improvements

* **pty-manager:** PTY終了時の子孫プロセス確認ポーリングに指数バックオフを導入 ([f5313cf](https://github.com/yohi/sibyl/commit/f5313cfb62ef4d662b2f7b258d834346789c0e6b))
