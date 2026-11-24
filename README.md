# NEXUS AI LAB

## 1. サイト概要

架空のAI研究機関を紹介するミニサイトです。
HTMLとCSSを使用して制作しました。

## 2. 使用技術

- HTML
- CSS
- Git

## 3. ページ構成

| ファイル | 内容 |
|---|---|
| index.html | ホームページ |
| research.html | 研究分野の紹介 |
| projects.html | 研究プロジェクトの紹介 |
| about.html | 研究機関の紹介・理念 |
| style.css | 共通デザイン |

## 4. 使用したGitコマンド

| コマンド | 用途 |
|---|---|
| git init | Git管理の開始 |
| git add | 変更のステージング |
| git commit | 変更の記録 |
| git switch -c | ブランチの作成と移動 |
| git switch | ブランチの切り替え |
| git merge | ブランチの統合 |
| git status | 作業状態の確認 |
| git log | コミット履歴の確認 |
| git branch | ブランチの確認 |
| git diff | 変更内容の確認 |
| git tag | 完成版の目印を付ける |

## 5. 作成したブランチ

- feature/header：ヘッダーの追加
- feature/reseach：研究セクションの追加
- feature/design：背景色の変更
- feature/research-page：研究分野ページの作成
- feature/projects-page：研究プロジェクトページの作成
- feature/about-page：研究機関紹介ページの作成

## 6. コンフリクトの解消

背景色を異なるブランチで変更し、マージ時に発生したコンフリクトを解消しました。
また、追加ページや研究セクションを統合する際にもコンフリクトが発生したため、必要な変更を両方残し、HTMLとCSSの構造を修正しました。

## 7. 学んだこと

ブランチを使用することで、mainに影響を与えずに機能を追加できることを学びました。
また、コンフリクトの解消方法やコミットによる変更履歴の管理方法を学びました。
複数のブランチを統合する際には、マージの実行だけでなく、統合後のコードや動作を確認することも重要だと分かりました。