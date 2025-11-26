# 実装計画書
 
## 概要
 
設計書（design.md）に基づき、段階的にブラウザで動作確認可能なスモールステップでの実装計画。
 
## 前提条件
 
- Python 3.11推奨（3.9+対応）
- Gemini API キー取得済み
- 設計書の構成・API仕様に準拠
 
---
 
## Phase 1: 基盤セットアップ（動作確認：空アプリ起動）
 
### Step 1.1: プロジェクト構造とパッケージ
- [ ] requirements.txt作成
- [ ] .env.example作成
- [ ] .gitignore作成
- [ ] ディレクトリ構造作成（app/, tests/, static/, templates/）
 
### Step 1.2: Flaskアプリケーション最小構成
- [ ] app/__init__.py（create_app関数）
- [ ] run.py（開発サーバー起動）
- [ ] 基本エラーハンドリング
 
**動作確認**: `python run.py` でFlask起動、ブラウザで127.0.0.1:5000アクセス
 
---
 
## Phase 2: ドメインモデル（動作確認：データ構造）
 
### Step 2.1: ドメインモデル実装
- [ ] app/domain/models.py（全dataclass定義）
- [ ] テスト用のモデル作成・確認スクリプト
 
**動作確認**: Pythonコンソールでモデルインスタンス化、JSON変換テスト
 
---
 
## Phase 3: ロジック層（動作確認：プロンプト生成）
 
### Step 3.1: レビューロジック基本実装
- [ ] app/services/review_logic.py（プロンプト生成関数）
- [ ] build_review_prompt, build_bugfix_prompt実装
- [ ] 簡易パース関数（parse_review_output, parse_bugfix_output）
 
### Step 3.2: ロジック層テスト
- [ ] tests/test_review_logic.py
- [ ] プロンプト生成のテスト
- [ ] パース機能のテスト
 
**動作確認**: `pytest tests/test_review_logic.py -v` で全テスト通過
 
---
 
## Phase 4: Geminiクライアント（動作確認：AI応答）
 
### Step 4.1: GeminiClient実装
- [ ] app/services/gemini_client.py
- [ ] 環境変数チェック
- [ ] generate メソッド実装
 
### Step 4.2: Geminiクライアントテスト
- [ ] tests/test_gemini_client.py
- [ ] APIキー未設定時の例外テスト
- [ ] モック環境でのテスト
 
**動作確認**: 環境変数設定後、Pythonコンソールで実際のGemini API呼び出し
 
---
 
## Phase 5: 画面ルート（動作確認：静的画面表示）
 
### Step 5.1: ベーステンプレート
- [ ] app/templates/base.html（Bootstrap5 CDN、ナビゲーション）
- [ ] app/static/css/style.css（カスタムスタイル）
 
### Step 5.2: 静的画面実装
- [ ] app/templates/index.html（トップページ）
- [ ] app/templates/review.html（レビュー画面）
- [ ] app/templates/bugfix.html（バグ診断画面）
 
### Step 5.3: 画面ルート実装
- [ ] app/routes_web.py（/, /review, /bugfix）
- [ ] create_app でルート登録
 
### Step 5.4: 画面ルートテスト
- [ ] tests/test_routes_web.py
- [ ] 各ページの存在確認（GET 200）
 
**動作確認**: ブラウザで各ページアクセス、UI表示確認
 
---
 
## Phase 6: フロントエンドJS（動作確認：フォーム送信）
 
### Step 6.1: JavaScript基本機能
- [ ] app/static/js/main.js
- [ ] postJSON ヘルパー関数
- [ ] ローディング・エラー表示機能
 
### Step 6.2: フォーム統合
- [ ] レビューフォームのJavaScript統合
- [ ] バグ診断フォームのJavaScript統合
 
**動作確認**: フォーム送信時のローディング表示、エラーハンドリング確認
 
---
 
## Phase 7: APIルート（動作確認：API応答）
 
### Step 7.1: API基盤実装
- [ ] app/routes_api.py（基本構造、エラーハンドリング）
- [ ] flask-limiter統合（レート制限）
- [ ] create_app でAPI ルート登録
 
### Step 7.2: レビューAPI実装
- [ ] POST /api/review
- [ ] バリデーション実装
- [ ] Geminiクライアント統合
 
### Step 7.3: バグ修正API実装
- [ ] POST /api/bugfix
- [ ] バリデーション実装
- [ ] Geminiクライアント統合
 
**動作確認**: curlまたはPostmanでAPI呼び出し、JSON応答確認
 
---
 
## Phase 8: API統合テスト（動作確認：完全な機能）
 
### Step 8.1: APIテスト実装
- [ ] tests/test_routes_api.py
- [ ] バリデーションエラーテスト（400系）
- [ ] モック環境での正常系テスト
- [ ] レート制限テスト
 
### Step 8.2: 統合テスト
- [ ] tests/conftest.py（テスト設定）
- [ ] エンドツーエンドテスト
 
**動作確認**: `pytest -q` で全テスト通過
 
---
 
## Phase 9: 品質・セキュリティ（動作確認：本番準備）
 
### Step 9.1: セキュリティ強化
- [ ] 入力値検証強化
- [ ] XSS対策確認
- [ ] エラー情報の適切な隠蔽
 
### Step 9.2: コード品質
- [ ] flake8設定・実行
- [ ] テストカバレッジ測定
- [ ] リファクタリング
 
**動作確認**: `flake8 app/ tests/` でエラーなし、カバレッジ80%以上
 
---
 
## Phase 10: 最終確認・ドキュメント
 
### Step 10.1: 最終統合テスト
- [ ] 実際のGemini APIでのE2Eテスト
- [ ] 各機能の手動テスト
 
### Step 10.2: セットアップドキュメント
- [ ] README.md更新（実行手順）
- [ ] 環境変数設定ガイド
 
**動作確認**: 新規環境でのセットアップ・動作確認
 
---
 
## 各Phase完了の判定基準
 
- **動作確認成功**: 記載された確認方法で正常動作
- **テスト通過**: 該当するテストが全て通過
- **品質基準**: flake8エラーなし、設計書準拠
- **ドキュメント**: 変更内容を適切に記録
 
## 推奨開発フロー
 
1. 各Stepを順次実装
2. Step完了時に必ず動作確認
3. 問題発見時は即座に修正
4. 次Phaseに進む前に全テスト実行
5. Git コミット単位：Step単位またはPhase単位
 
## 注意事項
 
- 各段階でブラウザ動作確認を重視
- テストファーストを意識（可能な範囲で）
- 設計書の仕様から逸脱しない
- API仕様の一貫性を保つ