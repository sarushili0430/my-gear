# my-gear

普段使いの技術スタック。

## 設計思想

状況に応じて次のアーキテクチャを使い分ける。

- Clean Architecture × DDD
- MVC + Service + Repository
- Hexagonal Architecture（Port-Adapter パターン）

その他、フロントエンドでは [Feature-Sliced Design](https://feature-sliced.design/) を使ったこともある。

## コーディングスタイル

原則 Functional Programming。

- 参考: [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/)

## TypeScript

| 用途 | ツール |
| --- | --- |
| パッケージ管理 | pnpm |
| UI | React |
| FE フレームワーク | TanStack Start / Next.js |
| Router | React Router |
| API クライアント（データフェッチ） | TanStack Query / SWR |
| API クライアント生成 | Orval |
| UI コンポーネント | shadcn/ui |
| コンポーネントカタログ | Storybook |
| Web API | Hono |
| Validation | Valibot |
| Lint / Format | Oxlint / Oxfmt |
| デッドコード・コード品質解析 | fallow |
| テスト / Property-based テスト | Vitest / fast-check |

### Optional

| 用途 | ツール |
| --- | --- |
| Result 型によるエラーハンドリング | neverthrow / @praha/byethrow |
| がっつり FP するなら | Effect（effect-ts） |

## Python

| 用途 | ツール |
| --- | --- |
| パッケージ・環境管理 | uv |
| Web API | FastAPI |
| Lint / Format | Ruff |
| 型チェック | ty（mypy） |
| デッドコード検出 | vulture |
| import 依存ルールの強制 | import-linter |
| テスト / Property-based テスト | pytest / Hypothesis |

### Optional

| 用途 | ツール |
| --- | --- |
| Result 型によるエラーハンドリング | [dry-python/returns](https://github.com/dry-python/returns) |

## Skills

| Skill | 内容 |
| --- | --- |
| pstack |  |
| [Vercel React Best Practices](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices) | React / Next.js のパフォーマンス（57 ルール・8 カテゴリ） |
| [Vercel Composition Patterns](https://github.com/vercel-labs/agent-skills/tree/main/skills/composition-patterns) |  |
