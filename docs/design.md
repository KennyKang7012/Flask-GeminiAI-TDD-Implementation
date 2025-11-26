# コードレビュー自動化アプリ 設計書（MVP・ローカル専用・TDD）
 
## 1. ゴール
 
* 画面：トップ（モード選択）／コードレビュー／バグ診断（Bootstrapで最小UI）
* サーバ：Flask（Jinja2テンプレート）
* AI：Gemini（google-genai公式SDK、モデル`gemini-2.5-flash`）
* 必須機能：
 
  1. コードレビュー（レベル：初心者/中級/上級、観点トグル）
  2. バグ修正支援（問題点/修正手順/修正コード/予防策）
  3. 結果の見やすい表示
  4. APIキー管理（`GEMINI_API_KEY` 環境変数）
  5. 基本的なエラーハンドリング
  6. レート制限（1分10回）
 
---
 
## 2. 技術スタック / パッケージ
 
* Python 3.11 推奨（3.9+対応）
* Flask 3.x / Jinja2
* Bootstrap 5（CDN）
* google-genai（公式SDK）**※シンプル実装推奨：高度な設定機能は使用せず基本APIのみ使用**
* python-dotenv（ローカルで `.env` 読み込み）
* flask-limiter（レート制限）
* pytest / pytest-flask / coverage / flake8
 
### requirements.txt
 
```
Flask==3.0.3
python-dotenv==1.0.1
flask-limiter==3.8.0
google-genai==0.3.0
pytest==8.3.2
pytest-flask==1.3.0
coverage==7.6.1
flake8==7.1.1
```
 
### 🎯 シンプル化原則（実装教訓）
 
**MVP思想**: 複雑性よりも確実性を重視
- ✅ **動作する最小限**から始める
- ✅ **実在する機能**のみ使用（SDKの実体確認必須）
- ✅ **直感的なAPI設計**（技術的すぎる命名を避ける）
- ❌ 存在しない機能の想定（例：ThinkingConfig）
- ❌ 過度な設定パラメータの追加
- ❌ 理想的だが未検証の実装
 
**設計→実装の原則**:
1. SDKドキュメントの実体確認
2. 最小限のAPIコールで動作確認
3. 必要に応じて機能追加
4. 複雑性は最後に検討
 
---
 
## 3. ディレクトリ構成
 
```
project_root/
├─ app/
│  ├─ __init__.py            # create_app(), limiter, error handlers
│  ├─ routes_web.py          # 画面ルート（SSR）
│  ├─ routes_api.py          # APIルート（/api/*）
│  ├─ services/
│  │   ├─ gemini_client.py   # Gemini SDK呼び出し
│  │   └─ review_logic.py    # プロンプト生成/出力パース（純粋関数）
│  ├─ domain/
│  │   └─ models.py          # dataclass入出力モデル
│  ├─ templates/
│  │   ├─ base.html
│  │   ├─ index.html         # トップ
│  │   ├─ review.html        # コードレビュー画面
│  │   └─ bugfix.html        # バグ診断画面
│  └─ static/
│      ├─ css/style.css
│      └─ js/main.js
├─ tests/
│  ├─ conftest.py
│  ├─ test_routes_web.py
│  ├─ test_routes_api.py
│  ├─ test_review_logic.py
│  └─ test_gemini_client.py
├─ .env.example              # GEMINI_API_KEY=（空のままコミット）
├─ .gitignore
├─ run.py                    # ローカル起動
└─ README.md
```
 
---
 
## 4. 画面/UI方針（Bootstrap）
 
* 共通ヘッダ（ナビバー）・コンテナ・カードで構成します。
* カラースキームは要件の色を可能な範囲でBootstrapへ上書きします（style.css）。
 
  * プライマリ：#4A90E2、アクセント（成功）：#5CB85C、エラー：#D9534F
* トップ：中央のカードに2ボタン（レビュー／バグ診断）
* レビュー：コードエリア、ラジオ（レベル）、スイッチ（観点）→「レビュー実行」
* バグ診断：左（コード・エラーメッセージ）／右（結果カード）→「問題を分析」
* ローディング：オーバーレイ＋スピナー（Bootstrap spinner）
* アラート：`alert-danger` / `alert-success` を使用
 
---
 
## 5. API仕様（JSON）
 
### 共通
 
* Base path: `/api`
* ヘッダ：`Content-Type: application/json`
* レート制限：1分10回（429時は標準エラーを返却）
* エラー形式：
 
```json
{ "error": { "code": "ERROR_CODE", "message": "説明" } }
```
 
### 5.1 POST `/api/review`
 
**Request**
 
```json
{
  "code": "string",                                 // 必須
  "level": "basic" | "detailed" | "expert",        // 必須（beginner/intermediate/advanced から変更）
  "aspects": ["quality", "security", "performance", "maintainability", "readability", "testing"], // 必須（配列形式）
  "context": "string"                               // 任意（追加情報・コンテキスト）
}
```
 
**実装注意**: aspectsは配列で受け取り、ReviewRequestドメインオブジェクトでは辞書形式（aspect: True）に変換される。
 
**Response**
 
**🚨 重要: APIレスポンス構造（Junior Engineer必読）**
 
APIは全て統一されたレスポンス構造を返します：
 
**成功時のレスポンス構造:**
```json
{
  "success": true,
  "data": {
    "raw_response": "Gemini APIからの生レスポンス（そのまま表示）",
    "review_text": "互換性のためのエイリアス（raw_responseと同じ内容）"
  },
  "message": "コードレビューが完了しました。"
}
```
 
**エラー時のレスポンス構造:**
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "日本語エラーメッセージ"
  }
}
```
 
**⚠️ フロントエンド実装注意点:**
- 成功データへのアクセス: `result.data.raw_response` または `result.data.review_text`
- エラーメッセージへのアクセス: `result.error.message`
- **❌ 間違い**: `result.raw_response` （直接アクセス）
- **✅ 正解**: `result.data.raw_response` （ネストされた構造）
 
### 5.2 POST `/api/bugfix`
 
**Request**
 
```json
{
  "code": "string",            // 必須
  "symptoms": "string",        // 必須（発生している問題・症状）
  "error_message": "string",   // 任意（具体的なエラーメッセージ）
  "environment": "string",     // 任意（実行環境・言語）
  "context": "string"          // 任意（追加情報・背景）
}
```
 
**実装注意**: APIは複数フィールドを受け取り、BugfixRequestドメインオブジェクトのerror_messageに統合して渡す。
 
**Response**
 
**統一されたレスポンス構造（reviewと同じ）:**
```json
{
  "success": true,
  "data": {
    "raw_response": "Gemini APIからの生レスポンス（そのまま表示）",
    "bugfix_text": "互換性のためのエイリアス（raw_responseと同じ内容）"
  },
  "message": "バグ診断が完了しました。"
}
```
 
**⚠️ フロントエンド実装注意点:**
- 成功データへのアクセス: `result.data.raw_response` または `result.data.bugfix_text`
- **❌ 間違い**: `result.raw_response` （直接アクセス）
- **✅ 正解**: `result.data.raw_response` （ネストされた構造）
 
### 5.3 エラーハンドリング設計
 
**実装で発見された重要パターン**:
 
#### HTTPステータスコード体系
- **400 Bad Request**: バリデーションエラー（必須フィールド不足、形式不正など）
- **429 Too Many Requests**: レート制限超過（1分10回）
- **503 Service Unavailable**: AI_SERVICE_ERROR（Gemini API問題）
- **500 Internal Server Error**: システムエラー
 
#### 階層化エラーハンドリング
1. **JSONバリデーション**: Content-Type、JSON形式、必須フィールド
2. **ドメインバリデーション**: コード長制限、レベル選択、観点選択
3. **AI呼び出しエラー**: Gemini API接続問題、レスポンス解析エラー
4. **システムエラー**: 予期しない例外
 
#### エラーレスポンス形式
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR" | "RATE_LIMIT_EXCEEDED" | "AI_SERVICE_ERROR" | "INTERNAL_SERVER_ERROR",
    "message": "日本語エラーメッセージ"
  }
}
```
 
### 5.4 追加エンドポイント
 
**GET `/api/health`**: ヘルスチェック
**GET `/api/info`**: API情報
 
---
 
## 6. ドメインモデル（`app/domain/models.py`）
 
```python
from dataclasses import dataclass
from typing import List, Optional, Dict
 
@dataclass
class ReviewRequest:
    code: str
    level: str
    aspects: Dict[str, bool]
 
@dataclass
class Finding:
    aspect: str
    title: str
    detail: str
 
@dataclass
class Suggestion:
    title: str
    code: Optional[str] = None
 
@dataclass
class ReviewResult:
    summary: str
    findings: List[Finding]
    suggestions: List[Suggestion]
 
@dataclass
class BugfixRequest:
    code: str
    error_message: str
 
@dataclass
class Issue:
    location: str
    cause: str
    explain: str
 
@dataclass
class BugfixResult:
    issues: List[Issue]
    fix_steps: List[str]
    fixed_code: str
    prevention_tips: List[str]
```
 
---
 
## 7. ロジック層（`app/services/review_logic.py`）
 
* プロンプト生成と出力パースは**純粋関数**でテストしやすくします。
 
```python
from app.domain.models import (
    ReviewRequest, ReviewResult, Finding, Suggestion,
    BugfixRequest, BugfixResult
)
 
LEVEL_TEXT = {
    "beginner": "専門用語を避け、丁寧に説明してください。",
    "intermediate": "適度に専門用語を使い、要点を効率的に説明してください。",
    "advanced": "簡潔で的確な指摘のみを出力してください。"
}
 
def build_review_prompt(req: ReviewRequest) -> str:
    selected = [k for k, v in req.aspects.items() if v]
    aspects_str = ", ".join(selected) if selected else "best_practices"
    return f"""
あなたはシニアコードレビュワーです。
レビューレベル: {req.level}（{LEVEL_TEXT.get(req.level, '')}）
観点: {aspects_str}
対象コード:
```
 
{req.code}
 
```
出力フォーマット:
1) 全体所見（1〜2文）
2) 指摘事項（観点付きの箇条書き）
3) 改善提案（必要ならコード例）
"""
 
def parse_review_output(text: str) -> ReviewResult:
    s = text.strip()
    summary = s.splitlines()[0][:200] if s else "解析結果が空です。"
    findings = [
        Finding(aspect="general",
                title=line.strip("-• ").split("：")[0],
                detail=line.strip())
        for line in s.splitlines() if line.strip().startswith(("-", "•"))
    ]
    suggestions: list[Suggestion] = []
    return ReviewResult(summary=summary, findings=findings, suggestions=suggestions)
 
def build_bugfix_prompt(req: BugfixRequest) -> str:
    return f"""
あなたは熟練のデバッガです。次のコードとエラーを解析してください。
コード:
```
 
{req.code}
 
```
エラーメッセージ:
```
 
{req.error\_message}
 
```
出力フォーマット:
1) 問題点の特定（箇条書き：位置/原因/説明）
2) 修正手順（段階的）
3) 修正済みコード（コードブロック）
4) 予防策（箇条書き）
"""
 
def parse_bugfix_output(text: str) -> BugfixResult:
    # MVPでは簡易に全文をfixed_codeへ格納（将来強化）
    return BugfixResult(issues=[], fix_steps=[], fixed_code=text, prevention_tips=[])
```
 
---
 
## 8. Geminiクライアント（`app/services/gemini_client.py`）
 
* 公式SDK（`google-genai`）を使用し、APIキーは環境変数からSDKが自動取得します。
* 速度/コスト優先のため **thinking\_budget=0** を既定にします。
 
```python
import os
from google import genai
from google.genai import types
 
DEFAULT_MODEL = os.getenv("GEMINI_MODEL", "gemini-2.5-flash")
 
class GeminiClient:
    def __init__(self, model: str | None = None):
        # シンプル実装：不要なパラメータは削除
        self.model = model or DEFAULT_MODEL
        if not os.getenv("GEMINI_API_KEY"):
            raise RuntimeError("環境変数 GEMINI_API_KEY が設定されていません。")
        self._client = genai.Client()  # APIキーは環境変数から自動取得
 
    def generate(self, prompt: str) -> str:
        # シンプル実装：高度な設定は使用せず基本APIのみ使用
        resp = self._client.models.generate_content(
            model=self.model,
            contents=prompt,
        )
        return resp.text or ""
```
 
---
 
## 9. アプリ生成（`app/__init__.py`）
 
```python
from flask import Flask, jsonify
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address
 
def create_app():
    app = Flask(__name__)
 
    limiter = Limiter(get_remote_address, app=app, default_limits=["10 per minute"])
 
    @app.errorhandler(429)
    def ratelimit_handler(e):
        return jsonify(error={"code": "RATE_LIMIT", "message": "Too many requests"}), 429
 
    from .routes_web import web
    from .routes_api import api
    app.register_blueprint(web)
    app.register_blueprint(api, url_prefix="/api")
    return app
```
 
**実装注意**: Blueprint名はweb/apiとし、Limiterはapp.limiterとして保存する。
 
---
 
## 10. 画面ルート（`app/routes_web.py`）
 
```python
from flask import Blueprint, render_template
 
web_bp = Blueprint("web", __name__)
 
@web_bp.get("/")
def index():
    return render_template("index.html")
 
@web_bp.get("/review")
def review_page():
    return render_template("review.html")
 
@web_bp.get("/bugfix")
def bugfix_page():
    return render_template("bugfix.html")
```
 
---
 
## 11. APIルート（`app/routes_api.py`）
 
**🚨 重要実装注意事項（Junior Engineer必読）**
 
### インポート戦略
APIルートでは**絶対インポート**の使用が必須です。相対インポートは`run.py`経由での実行時に`attempted relative import beyond top-level package`エラーの原因となります。
 
### レスポンス構造の統一
**必須**: 全てのAPIエンドポイントは統一されたレスポンス構造を返すこと：
 
**成功時:**
```python
return jsonify({
    'success': True,
    'data': {
        'raw_response': raw_response,
        'review_text': raw_response  # または 'bugfix_text': raw_response
    },
    'message': '処理が完了しました。'
}), 200
```
 
**エラー時:**
```python
return jsonify({
    'success': False,
    'error': {
        'code': 'ERROR_CODE',
        'message': 'エラーメッセージ'
    }
}), status_code
```
 
### 動作確認必須手順
1. curlでのAPI単体テスト
2. **重要**: ブラウザでの実際のフォーム送信テスト
3. レスポンス構造の確認（開発者ツールのNetworkタブ）
 
### 実装例: 正しいレスポンス生成パターン
 
```python
@api.route('/review', methods=['POST'])
def review_code():
    try:
        # バリデーション・処理...
        raw_response = gemini_client.generate(prompt)
 
        # ✅ 正しい統一レスポンス構造
        result_data = {
            'raw_response': raw_response,
            'review_text': raw_response  # 互換性のため
        }
 
        return create_success_response(
            data=result_data,
            message='コードレビューが完了しました。'
        )
    except Exception as e:
        # ✅ 正しい統一エラーレスポンス
        return create_error_response(
            message='AI分析サービスで問題が発生しました。',
            code='AI_SERVICE_ERROR',
            status_code=503
        )
```
 
**重要**: `create_success_response()` と `create_error_response()` ヘルパーを使用して、全APIで統一された構造を保つこと。
 
```python
# ✅ 正しい：絶対インポート（必須）
from flask import Blueprint, request, jsonify
from app.domain.models import ReviewRequest, BugfixRequest
from app.services.gemini_client import GeminiClient
from app.services.review_logic import (
    build_review_prompt, parse_review_output,
    build_bugfix_prompt, parse_bugfix_output
)
 
# ❌ エラー：相対インポート（実行時エラーの原因）
# from ..domain.models import ReviewRequest, BugfixRequest
# from ..services.gemini_client import GeminiClient
 
api_bp = Blueprint("api", __name__)
 
def _json_error(code, message, status=400):
    return jsonify(error={"code": code, "message": message}), status
 
@api_bp.post("/review")
def review_api():
    data = request.get_json(silent=True) or {}
    code = (data.get("code") or "").strip()
    level = (data.get("level") or "beginner").strip()
    aspects = data.get("aspects") or {"best_practices": True}
 
    if not code:
        return _json_error("BAD_REQUEST", "code is required")
    if level not in ("beginner", "intermediate", "advanced"):
        return _json_error("BAD_REQUEST", "level is invalid")
 
    try:
        req = ReviewRequest(code=code, level=level, aspects=aspects)
        prompt = build_review_prompt(req)
        text = GeminiClient().generate(prompt)
        result = parse_review_output(text)
        return jsonify(
            summary=result.summary,
            findings=[f.__dict__ for f in result.findings],
            suggestions=[s.__dict__ for s in result.suggestions],
        )
    except RuntimeError as e:
        return _json_error("CONFIG_ERROR", str(e), 500)
    except Exception:
        return _json_error("BACKEND_ERROR", "AI backend error", 500)
 
@api_bp.post("/bugfix")
def bugfix_api():
    data = request.get_json(silent=True) or {}
    code = (data.get("code") or "").strip()
    msg = (data.get("error_message") or "").strip()
 
    if not code or not msg:
        return _json_error("BAD_REQUEST", "code and error_message are required")
 
    try:
        req = BugfixRequest(code=code, error_message=msg)
        prompt = build_bugfix_prompt(req)
        text = GeminiClient().generate(prompt)
        result = parse_bugfix_output(text)
        return jsonify(
            issues=[i.__dict__ for i in result.issues],
            fix_steps=result.fix_steps,
            fixed_code=result.fixed_code,
            prevention_tips=result.prevention_tips,
        )
    except RuntimeError as e:
        return _json_error("CONFIG_ERROR", str(e), 500)
    except Exception:
        return _json_error("BACKEND_ERROR", "AI backend error", 500)
```
 
---
 
## 12. テンプレート骨子
 
* `base.html`：Bootstrap5 CDN、共通ナビ、コンテナ、`main.js` 読み込み
* `index.html`：中央カード＋2ボタン（「コードレビュー」「バグ診断」）
* `review.html`：
 
  * `textarea[name="code"]`
  * レベル（ラジオ：beginner/intermediate/advanced）
  * 観点（スイッチ：security/performance/readability/maintainability/best\_practices）
  * 「レビュー実行」→ `/api/review` に `fetch`
  * 結果カード：summary / findings / suggestions
* `bugfix.html`：
 
  * 左：`textarea[name="code"]`、`textarea[name="symptoms"]` + オプション入力フィールド
  * 右：初期メッセージ→結果カード
  * 「診断を開始」→ `/api/bugfix` に `fetch`
 
**🚨 重要: テンプレート実装の統一パターン（Junior Engineer必読）**
 
全てのページで以下の統一パターンを使用すること：
 
1. **JavaScript統合**: `{% block scripts %}` 内で専用の処理を実装
2. **API呼び出し**: `postJSON('/api/endpoint', requestData)` パターン
3. **レスポンス処理**: `result.data?.raw_response` でネストされた構造へアクセス
4. **状態管理**: `hideAllStates()` → `showLoading()` → `showResult()` のフロー
5. **エラーハンドリング**: `showError()` でエラー表示
 
**❌ 間違ったパターン**: ダミーレスポンス、`simulateApiCall()`、段階的実装の放置
**✅ 正しいパターン**: 実際のAPI統合、統一されたレスポンス処理、完全な実装
 
---
 
## 13. フロントJS（`static/js/main.js`）要点
 
**🚨 重要: フロントエンド実装パターン（Junior Engineer必読）**
 
### 基本構造
* `postJSON(url, body)` ヘルパで `fetch` POST
* 送信時にローディング（オーバーレイ＋スピナー）を表示
* 成功時：結果カードを構築して差し替え
* 失敗時：`alert-danger` で `error.message` を表示
* innerHTMLではなく **innerText** を基本に用いてXSSを避けます（コードブロックは`textContent`）。
 
### ⚠️ APIレスポンス処理の正しいパターン
 
**❌ 間違った実装:**
```javascript
// API成功レスポンスの直接アクセス（これは動作しません）
const reviewText = result.raw_response || 'エラー';
 
// API失敗レスポンスの直接アクセス（これは動作しません）
const errorMessage = result.message || 'エラー';
```
 
**✅ 正しい実装:**
```javascript
// API成功レスポンス: ネストされたdata構造へアクセス
const reviewText = result.data?.raw_response || result.data?.review_text || '結果を取得できませんでした。';
 
// API失敗レスポンス: ネストされたerror構造へアクセス
const errorMessage = result.error?.message || result.message || 'エラーが発生しました。';
```
 
### 動作確認要件
* API統合後は必ずブラウザで実際の動作確認を実施
* curlでのAPI動作確認だけでは不十分（レスポンス構造の確認が必要）
* エラーケースとして: バリデーションエラー、AIサービスエラー、ネットワークエラーをテスト
 
### ⚠️ 段階的実装における重要な注意点
 
**問題事例**: バグ診断ページで「バグ診断結果を得られませんでした」エラーが発生
 
**原因**: 段階的実装中のダミーコードが残存し、実際のAPI統合が未完了
 
**対策パターン**:
1. **完全実装の徹底**: ダミーレスポンスや`simulateApiCall()`などの一時的なコードは必ず削除
2. **統一的なAPI統合**: 全てのページで同じレスポンス処理パターンを使用
3. **段階完了確認**: 各フェーズ完了時に全機能の動作確認を実施
4. **残存コードチェック**: コメントアウトされたAPI呼び出しがないか確認
 
**実装完了の判定基準**:
- ✅ 実際のAPI呼び出しが実装されている（`postJSON('/api/endpoint', data)`）
- ✅ レスポンス処理が統一されている（`result.data?.raw_response`）
- ✅ ダミーコードが完全に削除されている
- ✅ ブラウザでエンドツーエンドの動作確認が完了している
 
---
 
## 14. バリデーション/セキュリティ
 
* サーバ側必須チェック（空文字、レベル値）
* 入力長の上限（例：コードとエラーメッセージ各 20,000 文字程度）
* 表示時はエスケープ（Jinjaは既定エスケープ、JSはtextContent使用）
* APIキーはサーバ側のみ使用（クライアントへ露出しない）
 
---
 
## 15. レート制限
 
* `/api/*` 全体に 1分10回
* 429時は `{ "error": { "code": "RATE_LIMIT", "message": "Too many requests" } }`
 
---
 
## 16. テスト（TDD手順とサンプル）
 
### 進め方
 
1. 画面ルートの存在テスト（GET 200）
2. APIの400系（バリデーション）テスト
3. ロジックの単体テスト（プロンプト生成/パース）
4. GeminiClientの前提テスト（APIキー未設定→例外）
5. APIの統合テスト（GeminiClient.generate をモック）
 
### tests/conftest.py
 
```python
import pytest
from app import create_app
 
@pytest.fixture
def app():
    app = create_app()
    app.config.update(TESTING=True)
    return app
 
@pytest.fixture
def client(app):
    return app.test_client()
```
 
### tests/test\_routes\_web.py
 
```python
def test_pages_exist(client):
    for path in ("/", "/review", "/bugfix"):
        res = client.get(path)
        assert res.status_code == 200
```
 
### tests/test\_routes\_api.py
 
```python
def test_review_bad_request(client):
    res = client.post("/api/review", json={})
    assert res.status_code == 400
    assert res.get_json()["error"]["code"] == "BAD_REQUEST"
 
def test_review_ok_with_mock(client, monkeypatch, monkeypatch as mp):
    from app.services.gemini_client import GeminiClient
    mp.setenv("GEMINI_API_KEY", "x")  # キーが必要
    def fake_generate(self, prompt):
        return "所見\n- 指摘A\n- 指摘B\n"
    mp.setattr(GeminiClient, "generate", fake_generate)
 
    payload = {"code": "print('hi')", "level": "beginner", "aspects": {"best_practices": True}}
    res = client.post("/api/review", json=payload)
    data = res.get_json()
    assert res.status_code == 200
    assert data["summary"].startswith("所見")
    assert len(data["findings"]) >= 2
```
 
### tests/test\_review\_logic.py
 
```python
from app.domain.models import ReviewRequest, BugfixRequest
from app.services.review_logic import (
    build_review_prompt, parse_review_output,
    build_bugfix_prompt, parse_bugfix_output
)
 
def test_build_review_prompt_contains_level_aspects():
    req = ReviewRequest(code="x=1", level="beginner", aspects={"best_practices": True})
    p = build_review_prompt(req)
    assert "beginner" in p and "best_practices" in p and "x=1" in p
 
def test_parse_review_output_bullets():
    text = "所見\n- Aについて\n- Bについて\n"
    r = parse_review_output(text)
    assert r.summary.startswith("所見")
    assert len(r.findings) == 2
 
def test_build_bugfix_prompt_contains_error():
    b = BugfixRequest(code="x", error_message="TypeError")
    p = build_bugfix_prompt(b)
    assert "TypeError" in p
 
def test_parse_bugfix_output_simple():
    t = "fixed code"
    r = parse_bugfix_output(t)
    assert "fixed" in r.fixed_code
```
 
### tests/test\_gemini\_client.py
 
```python
import pytest
from app.services.gemini_client import GeminiClient
 
def test_gemini_client_requires_key(monkeypatch):
    monkeypatch.delenv("GEMINI_API_KEY", raising=False)
    with pytest.raises(RuntimeError):
        GeminiClient()
```
 
---
 
## 17. セットアップ/起動
 
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
 
pip install -r requirements.txt
cp .env.example .env
# .env を開いて GEMINI_API_KEY= <取得したキー> を設定
 
pytest -q
python run.py
```
 
`run.py`
 
```python
from app import create_app
app = create_app()
if __name__ == "__main__":
    app.run(debug=True)
```
 
---
 
## 18. コーディング規約（要点）
 
* 関数は単一責務（HTTP・プロンプト生成・パース・外部呼び出しを分離）
* 変数/関数はスネークケース、クラスはパスカルケース
* コメントは「なぜ」を中心に（「何を」はコードで明確に）