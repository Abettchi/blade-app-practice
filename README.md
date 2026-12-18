# blade-app-practice

## 概要
COACHTECH 教材 Tutorial 9-2「Bladeテンプレート ハンズオン演習」で作成した成果物です。
提供された Blade ファイルを読み解き、コントローラーから適切なデータを渡して**商品一覧ページ（`/products`）**を表示させました。

## 使用技術
- PHP 8.5.13
- Laravel 10.50.5
- Blade テンプレート- Docker / Laravel Sail（`compose.yaml`）
- WSL（Ubuntu）

## 学んだこと
-**Blade のレイアウト継承（`@extends` / `@yield` / `@section`）の仕組み**  
  共通の枠組み（レイアウト）を継承し、ページごとに異なる中身を差し込む構造を理解した。
- **条件分岐（`@if`）と反復（`@foreach`）でのデータ表示**  
  配列データをテーブルの各行に展開し、在庫状況に応じて表示色（緑／赤）を切り替える処理を実装した。
- **提供された Blade から「必要な変数」を読み解き、コントローラーで準備する流れ**  
  ビュー側で参照されている変数名・データ構造を先に確認し、それに合う形でコントローラーからデータを渡す手順を掴んだ。

## 動作確認
1. プロジェクト直下（`~/laravel-practice/laravel-project`）で Docker コンテナを起動する
   ```bash
   ./vendor/bin/sail up -d
   起動状態を確認する（laravel.test が Up / running になっていること）
   ./vendor/bin/sail ps
   ブラウザで http://localhost/products にアクセスし、以下を確認する

商品一覧ページが表示されること

名前・カテゴリ・価格・在庫状況がテーブル形式で表示されること

在庫ありが緑色、在庫なしが赤色で表示されること


