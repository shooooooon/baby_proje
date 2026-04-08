# 開発ルール — The Baby Is Me / 赤僕

> 本書は商業リリースに向けて、本リポジトリで開発を行うすべてのエンジニア (人間 / AI エージェントを問わず) が遵守すべきルールを定める。`docs/REQUIREMENTS.md` の要件を品質を担保しながら実現するための運用ガイドラインである。

---

## 1. 基本原則

1. **ユーザー価値ファースト**: 機能追加・変更は必ずユーザー価値・KPI 改善のいずれかに紐づける。技術的興味だけのリファクタは禁止。
2. **小さく、頻繁に、可逆に**: PR は小さく、リリースは頻繁に、ロールバック可能な単位で。
3. **型と契約を信頼する**: 型 (TypeScript) と Zod スキーマで境界を定義する。`any` 禁止。
4. **テストでのみ完了とみなす**: 自動テストが緑にならないものは「未完了」。
5. **本番を恐れる**: 本番環境への破壊的操作 (DB 削除・force push 等) は禁止。実施時は必ずレビューと承認。

---

## 2. ブランチ戦略

| ブランチ | 目的 | マージ元 | マージ先 |
| --- | --- | --- | --- |
| `main` | 本番リリースに対応 | `develop` (リリースタイミング) | — |
| `develop` | 統合ブランチ (次回リリース内容) | feature/* | `main` |
| `feature/<scope>-<short-name>` | 通常の機能開発 | — | `develop` |
| `fix/<scope>-<short-name>` | バグ修正 | — | `develop` |
| `hotfix/<short-name>` | 本番緊急修正 | — | `main` + `develop` |
| `release/<vMAJOR.MINOR.PATCH>` | リリース準備 (任意) | `develop` | `main` |
| `claude/*` | AI エージェントの作業ブランチ | — | `develop` |

ルール:
- ブランチ名は kebab-case
- 1 ブランチ = 1 PR = 1 関心事
- 直接 `main` / `develop` への push は禁止 (Branch Protection で強制)
- マージ方式は `Squash and merge` を基本とする

---

## 3. コミット規約

[Conventional Commits](https://www.conventionalcommits.org/) を採用する。

形式:
```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

`type` の種類:

| type | 用途 |
| --- | --- |
| `feat` | 新機能 |
| `fix` | バグ修正 |
| `refactor` | 動作を変えないリファクタリング |
| `perf` | パフォーマンス改善 |
| `test` | テスト追加・修正 |
| `docs` | ドキュメントのみ |
| `chore` | ビルド・ツール変更等 |
| `ci` | CI 設定変更 |
| `build` | 依存・ビルド設定変更 |
| `revert` | リバート |

例:
```
feat(premium): add Apple IAP receipt verification

- Verify receipts via App Store /verifyReceipt
- Persist purchase records in `purchases` table
- Add Sentry breadcrumb for failure cases

Refs: REQUIREMENTS.md PAY-2
```

---

## 4. PR ルール

### 4.1 PR の作り方
- タイトル: Conventional Commits 形式と同じ
- 本文テンプレート:
  - `## Why` (なぜ必要か / 紐づく要件 ID)
  - `## What` (何を変えたか)
  - `## How to test` (動作確認手順)
  - `## Screenshots / Video` (UI 変更時必須)
  - `## Risks` (影響範囲・ロールバック方法)

### 4.2 マージ条件 (必須)
- [ ] CI が緑 (`pnpm check`, `pnpm lint`, `pnpm test`)
- [ ] 1 名以上のレビュー承認
- [ ] PR 本文に紐づく Issue / 要件 ID が記載されている
- [ ] 影響範囲のドキュメントが更新されている (必要時)

### 4.3 PR サイズ
- 1 PR の差分は **+/− 400 行以内** を目安
- 超える場合は分割する。分割困難な場合は事前にレビュアーへ相談

---

## 5. コーディング規約

### 5.1 言語・型
- TypeScript Strict Mode を維持 (`tsconfig.json` の `strict: true`)
- `any` の使用を禁止。やむを得ない場合は `// eslint-disable-next-line` と理由コメントを必須とする
- `unknown` を使い、型ガードでナローイングする
- API 入出力 (tRPC procedure) は **必ず Zod スキーマ** で input / output を宣言

### 5.2 命名
- ファイル名: kebab-case (`screen-container.tsx`)
- React コンポーネント: PascalCase
- 関数・変数: camelCase
- 定数: UPPER_SNAKE_CASE
- 型・インターフェース: PascalCase (Hungarian な `I` プレフィックス禁止)

### 5.3 ディレクトリ規約
- `app/` — Expo Router 画面 (1 ファイル 1 ルート)
- `components/` — 再利用可能 UI (画面非依存)
- `components/ui/` — 最下層のプリミティブ
- `hooks/` — 再利用可能な React フック
- `lib/` — フレームワーク非依存のユーティリティ
- `server/` — Express + tRPC ルーター
- `server/_core/` — 認証・LLM・DB 接続等の基盤
- `shared/` — クライアント・サーバー共通の型・定数
- `drizzle/` — DB スキーマとマイグレーション
- `tests/` — 自動テスト
- `docs/` — ドキュメント

### 5.4 React / React Native
- 関数コンポーネントのみ。クラスコンポーネント禁止
- 副作用は `useEffect` の依存配列を完全に書く
- グローバル状態は React Context を使う (現状方針を維持)。Redux 等の追加禁止
- スタイルは NativeWind (Tailwind ユーティリティ) を優先。インラインスタイルは動的値のみ
- すべてのインタラクティブ要素に `accessibilityLabel` / `accessibilityRole` を付与

### 5.5 サーバー / tRPC
- 全 procedure に `input(z.object({...}))` を必須化
- 副作用 (DB 書き込み, LLM 呼び出し) のあるものは `mutation`、純粋取得は `query`
- 認証必須エンドポイントは `protectedProcedure` を使用
- LLM 呼び出しは必ず `try/catch` + フォールバック応答 + Sentry 通知
- 例外メッセージにユーザー入力を含めない (情報漏えい防止)

### 5.6 DB / Drizzle
- スキーマ変更は必ず `drizzle-kit generate` でマイグレーションを生成し、PR に含める
- マイグレーションファイルは編集禁止 (新しい変更は新しいマイグレーションで)
- カラムの削除・リネームは 2 段階で行う (新規追加 → データ移行 → 旧削除)
- インデックスを必要とするクエリを書いたらインデックスも追加する

### 5.7 ロギング
- `console.log` 禁止。`server/_core/logger.ts` (要新設) のロガー経由
- ロギングフォーマットは構造化 JSON
- 個人情報 (メール、トークン、IP) のロギングを禁止。必要時はマスク

### 5.8 i18n
- 文字列はコード内にハードコードしない。`i18n/{en,ja}.json` に格納する
- 新しい文言を追加するときは EN/JA 両方を必須とする (CI でチェック)

### 5.9 アクセシビリティ
- `expo-image` 等の画像は `accessibilityLabel` 必須 (装飾画像は `accessibilityElementsHidden`)
- カラーコントラスト比 4.5:1 以上を維持
- フォーカス順序を破壊しない

---

## 6. テストルール

### 6.1 テスト種別
- **ユニット**: `tests/unit/**` — Vitest
- **統合 (tRPC)**: `tests/integration/**` — Vitest + supertest
- **E2E**: `tests/e2e/**` — Maestro 推奨

### 6.2 何をテストするか
- すべての新しい関数・コンポーネント・ tRPC procedure
- 修正したバグには **必ず再現テストを追加** する
- フォールバック応答・エラーパスもテスト対象

### 6.3 カバレッジ
- 新規追加・変更コードに対して 80% 以上 (ライン)
- 既存コードの一括カバレッジ向上は別 PR で行う

### 6.4 禁止事項
- スナップショット差分を「目視」だけで承認しない
- テスト内で外部 API を叩かない (mock または fake を使う)
- スリープ待機 (`setTimeout` で固定時間) ではなく、ポーリング待機を使う

---

## 7. セキュリティルール

1. **シークレットを git に commit しない**。`.env*` は `.gitignore` 対象 (要監査)
2. 機密値は環境変数 + シークレットマネージャから取得
3. 依存追加時は `pnpm audit` を実行し、HIGH 以上の脆弱性を残さない
4. ユーザー入力は必ずサーバー側で再検証 (クライアント検証は UX 用と考える)
5. 認証トークンはネイティブで `expo-secure-store`、Web で HTTP-only Cookie を使用
6. CORS は `Allowlist` 方式
7. SQL は Drizzle のクエリビルダ経由のみ。生 SQL は禁止
8. LLM へのユーザー入力前に長さ・改行・特殊トークンをサニタイズ

---

## 8. プライバシールール

1. **収集する個人データを最小化** する
2. データ収集前にプライバシーポリシーへの同意を取得
3. ユーザーが自分のデータを **削除できる** API を提供する (要件 LEGAL-6)
4. 13 歳未満のユーザーを受け入れない (要件 LEGAL-4)
5. アナリティクスイベントから PII を除外する
6. 第三者 SDK 追加は事前に法務レビューを必須とする

---

## 9. パフォーマンスルール

- 画像は `expo-image` を使用、明示的に `contentFit` と `cachePolicy` を指定
- 一覧表示は `FlatList` / `FlashList`。`map().forEach()` 系で大量描画しない
- `useMemo` / `useCallback` は再レンダ計測に基づき適用 (闇雲に貼らない)
- 重い計算はサーバーに寄せる
- バンドルサイズ警告: 単独依存 100KB 以上の追加は PR で正当化必須

---

## 10. CI / CD ルール

### 10.1 必須 CI ジョブ
1. `lint` — `pnpm lint`
2. `typecheck` — `pnpm check`
3. `test` — `pnpm test`
4. `build` — `pnpm build`
5. `audit` — `pnpm audit --audit-level=high`

すべて GitHub Actions で `pull_request` に対して実行する。

### 10.2 リリースパイプライン
- `main` への merge → タグ `vX.Y.Z` 作成 → EAS Build → EAS Submit
- 段階配信は EAS / Store の機能を使用
- 失敗時の自動ロールバック手順を `docs/runbooks/release-rollback.md` に記載

### 10.3 環境
| 環境 | URL | 用途 |
| --- | --- | --- |
| local | `http://localhost:8081` | 開発 |
| staging | `https://staging.example.com` (後日設定) | 動作確認 |
| production | `https://api.example.com` (後日設定) | 本番 |

---

## 11. インシデント対応

1. 障害検知 → Sentry / 監視 アラート発火
2. オンコールエンジニアが 15 分以内に一次対応
3. 影響度判定 (P0–P3)
4. ステータスページ・社内チャネルで状況共有
5. 復旧後 5 営業日以内にポストモーテム作成 (`docs/postmortems/YYYY-MM-DD.md`)
6. 根本原因に対する再発防止策を Issue 化し追跡

| Severity | 定義 | 対応 SLA |
| --- | --- | --- |
| P0 | 全ユーザー影響、機能停止 | 即時、24h以内に解消 |
| P1 | 大半のユーザー影響、主要機能劣化 | 4h以内に着手、48h以内に解消 |
| P2 | 一部影響、回避策あり | 翌営業日 |
| P3 | 軽微・計画修正可 | 次スプリント |

---

## 12. ドキュメントルール

- 仕様変更を伴う PR は `docs/` も同時更新する
- 公開 API・tRPC procedure には JSDoc コメントを付与
- 新規アーキテクチャ判断は ADR (`docs/adr/NNNN-title.md`) として記録

ADR テンプレート:
```
# NNNN. <タイトル>

- Status: Proposed / Accepted / Deprecated
- Date: YYYY-MM-DD
- Deciders: @user1 @user2

## Context
## Decision
## Consequences
```

---

## 13. AI / LLM 開発ルール

LLM を扱うコードは特に注意が必要。

1. **プロンプトテンプレート** は `server/_core/prompts/` に集約 (現状の `llm.ts` から分離)
2. プロンプト変更は必ずユニットテスト (出力スナップショットではなく、契約テスト) を追加
3. ユーザー入力をプロンプトに埋め込む際は必ずエスケープ・長さ制限
4. 応答にはモデレーション API を通すことを基本とする
5. LLM API のエラーは UX 層に伝播させず、フォールバックでつなぐ
6. LLM 利用量を `usage_logs` に必ず記録する

---

## 14. AI エージェント (Claude Code 等) への指示

本リポジトリでは AI エージェントが自律的に変更を行うことがある。エージェントは以下を遵守する。

1. **作業ブランチ**: 必ず `claude/<task>-<id>` で作業し、`main` / `develop` に直接 push しない
2. **小さな PR**: 1 PR で複数の関心事を混ぜない
3. **要件 ID の参照**: PR 本文に `REQUIREMENTS.md` の対応 ID を明示
4. **テスト追加**: 新規ロジックはテスト同梱で提出
5. **疑問はユーザーへ**: 仕様が不明確な場合は実装を進めず、確認する
6. **本書のルールを守る**: 例外時はその旨と理由を PR 本文に書く

---

## 15. 違反・例外

- 本書のルールに違反する PR はマージしない
- 例外を要する場合は PR 本文に「Rule Exception: <ID/節>」と理由を明記し、レビュアーが個別承認する
- 例外が頻発するルールは見直し対象とし、本書を更新する

---

## 16. 改訂履歴

| 日付 | バージョン | 変更内容 | 担当 |
| --- | --- | --- | --- |
| 2026-04-08 | 1.0.0 | 初版作成 (商業化要件に対応) | Claude |

---

## 関連ドキュメント

- 要件定義: `docs/REQUIREMENTS.md`
- アプリ設計: `design.md`
- TODO: `todo.md`
