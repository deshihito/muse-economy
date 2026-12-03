# Muse Bots

普通の Muse がサブエージェントを使わず直列に働いてしまう問題を解決するスキル。

コンセプトは **量で上回る** こと。トークン消費を抑えるのではなく、サブエージェントを大量に並列起動して **時間当たりの効率** を上げる。本体は Coordinator として分解・ブリーフ・統合だけを担い、実作業は Scout / Builder / Reviewer のフリートが並列に回す。

## 何が入っているか

- `SKILL.md` — 核。分類ゲート、規模別の起動数（中規模 3〜7、 大規模 8〜16、特大は Coordinator の階層化かスロット補充）、ブリーフ契約、単一ライター規則、統合と検証、並列化禁止リスト
- `skill.yaml` — Muse 用のスキル定義（`include_in_prompt: true` で常時提示）
- `references/` — 役割レジストリ、ブリーフ雛形、検証ルーブリック、ドメインパック規約、発火評価ケース

## 設計の要点

- 発火は description で決まるので、説明文はタスクの「形」（複数パート、大量の項目、複数ソース、母集団チェック）に対して pushy に書いてある。精度は本文冒頭の分類ゲートが担い、単純タスクでは「直列でやる」という結論で抜ける
- 読みは並列、書きは分離、共有成果物への書きは単一ライター。衝突の手戻りこそが時間当たり効率の敵
- ドメイン固有の知識は `references/pack-<domain>.md` にだけ足す。パックは上限と例外を弱められない

## 根拠

Anthropic の multi-agent research system（orchestrator-worker、並列 3〜5 体、単体比 +90.2%、トークン約15倍）、Cognition の "Don't Build Multi-Agents"（暗黙の判断の衝突）、Agent Skills 仕様（description 駆動の発火、段階的開示）を土台に合成した。

## インストール

このフォルダを `~/workspace/custom-skills/muse_bots/` に置く。
