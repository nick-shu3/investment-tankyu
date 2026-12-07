---
layout: default
title: "Anthropic（ANT）長期監視｜投資仮説・決算・重要ニュース"
description: "Claudeの成長と収益性、計算資源への投資、希薄化を継続確認するAnthropicの研究ページ。"
permalink: /companies/anthropic.html
---

<main id="main" class="wrap article article-body" markdown="1">

[← 研究対象企業一覧]({{ '/companies.html' | relative_url }}#company-anthropic)

# Anthropic（ANT）の長期監視

**確認基準日：2026年12月7日（日本時間）／監視状況：最終目論見書で12月15日の一部解除を確認。長期投資仮説は維持、株価評価は未実施。**

Claudeの企業・開発者向け需要が、継続的な利益と現金創出につながるかを追う。株価評価は未実施。11月19日のNASDAQ取引開始はReutersの当日報道で確認した。初値111.50ドル、通常取引終値97.17ドルは報道に基づく市場データで、会社の財務開示とは区別する。価格変動だけでは事業仮説を変更せず、株価影響の要因別寄与は保留する。

[IPO当選と長期投資分析を読む]({{ '/columns/anthropic-ipo-long-term-20261119.html' | relative_url }})

[上場初日の検証を読む]({{ "/columns/anthropic-ipo-first-day-20261120.html" | relative_url }}) · [調査・更新ルール](https://github.com/nick-shu3/investment-tankyu/blob/main/docs/anthropic-research-rules.md)

## 最新の監視記録：ロックアップの一部解除

⑦株式需給。2026年12月15日と2027年1月5日の米東部時間午前6時（日本時間同日20時）から、一部既存株主の譲渡制限が段階的に緩和される。[SEC最終目論見書（424B4）](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm)の表では各回のClass A・N合計上限は3億300万株。実際の売却株数と価格への影響は未確認。株主区分・出典・条件は[IPO後の需給記事]({{ '/columns/anthropic-ipo-stabilization-20261122.html' | relative_url }})に記録した。

## 11月25日の監視記録：公開価格割れ

米国11月24日の通常取引終値81.91ドルは、公開価格83ドルを約1.3%下回った。前営業日終値比は約6.5%安。⑧株価変動を更新し、⑦株式需給の安定化関連ポジション解消は既報として扱う。下落要因の寄与度は不明。Nasdaqの一次データとの直接照合は未了。

[IPO後の需給・公開価格割れの検証]({{ '/columns/anthropic-ipo-stabilization-20261122.html' | relative_url }})に出典・計算式・反証条件を記載した。価格変動のみで4つの事業仮説は変更しない。今回は市場価格の部分更新であり、製品・財務の全件再調査ではない。

## 投資仮説と反証条件

| 仮説 | 保有方針の再検討につながる変化 |
|:--|:--|
| 企業向けAI市場の拡大 | 本番利用や契約更新が伸びず、導入後の縮小が広がる |
| Claudeの企業・開発者市場での競争力 | 大口利用の縮小、他社移行、価格競争下での需要低下 |
| エージェント普及による需要拡大 | 成功率・安全性・費用対効果が改善せず、利用が収益につながらない |
| 成長から利益・CFへの転換 | 利益率・投資後資金収支が改善せず、調達依存や希薄化が続く |

これは分析上の仮説であり、将来の業績・株価の保証ではない。根拠と詳細はIPO分析記事を参照する。判定を変更した際は、日付・理由・対象資料とともに記録する。

## 四半期ごとの確認項目

| 指標 | 確認する資料と判断への使い方 |
|:--|:--|
| 売上・前年比成長率 | SEC・公式決算。四半期と累計、GAAPと年率換算を区別 |
| 大口顧客・大型契約 | 定義付き顧客指標・公式契約発表。定着と集中を確認 |
| API・Claude Code | 製品別開示・公式利用指標。利用量と収益化を分ける |
| 利益率・費用 | GAAP損益と注記。粗利益非開示時は営業利益率等を使う |
| 営業CF・FCF | CFと投資・リース注記。会社定義と計算範囲を照合 |
| 計算資源 | 契約・稼働・費用・支払いを分けて需要との釣り合いを確認 |
| 株数・希薄化 | 株式報酬・新株・転換証券の注記。1株当たり価値を確認 |
| 競争優位 | 公式仕様と条件を揃えた実務評価。品質・成功率・速度・総費用を比較 |

## 決算分析の履歴

{% assign earnings = site.articles | where: 'company_id', 'anthropic' | sort: 'announcement' | reverse %}
<ul>{% for item in earnings %}<li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a>（資料発表 {{ item.announcement | escape }}）</li>{% endfor %}</ul>

新しい期は別記事として記録し、前回の注目点と実績を照合する。

## IPO分析・重要ニュース

{% assign news = site.columns | where: 'company_id', 'anthropic' | sort: 'published' | reverse %}
<ul>{% for item in news %}<li><a href="{{ item.url | relative_url }}">{{ item.title | escape }}</a>（公開 {{ item.published | escape }}・更新 {{ item.updated | escape }}）</li>{% endfor %}</ul>

今後の重要ニュースは、発表日・確認日・事実・分析・仮説への影響・次の確認点を記録する。単発の性能順位や株価変動だけで判定を変更しない。

## 未確認事項・次回日程

最終条件での基本・完全希薄化後株数、時価総額・PSR、会社定義FCF、製品別収益性、ロックアップ解除後の売却実績・流通株数を継続確認する。**次回決算発表日時は未確認。** [決算カレンダー]({{ '/#calendar' | relative_url }})でも確認状況を表示する。

このページは公開資料の確認結果を手動で反映する。ページ表示自体には自動巡回・通知の機能はなく、別の監視運用の調査ログや個人の取引情報は掲載しない。

## 出典・更新履歴

[会社価格決定発表（米国11月18日）](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)、[Nasdaq Trader](https://nasdaqtrader.com/TraderNews.aspx?id=DTN2026-28)、[SEC S-1/A第3次修正（11月17日）](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm)。11月19日確認。製品・財務・投資仮説の出典は各記事に記載。

2026年12月7日：最終目論見書の売却可能株式表と引受条件から、監視⑦を部分更新。売却実績と株価影響は保留。

2026年11月25日：11月24日終値の公開価格割れをMarketWatch・Yahoo!ファイナンス、公開価格を会社発表で照合。詳細出典は需給コラムのA1〜A3。監視⑧を更新し、長期仮説は維持、株価評価・下落要因の寄与は保留。

2026年11月20日：[Reutersの上場初日報道](https://www.reuters.com/business/finance/anthropics-historic-debut-put-ais-promise-peril-wall-st-test-2026-11-19/)（米国11月19日、確認11月20日）に基づき、取引開始・初値の未確認表示を更新。監視8指標のうち⑧株価変動に対応し、長期仮説は維持、株価評価は未実施。新たな個人取引は記載していない。

2026年11月19日：本人承認に基づき長期監視ページを新設。IPO記事と初回財務記事、今後の重要ニュースを集約する構成で公開。

個人の投資記録と公開資料に基づく研究であり、投資助言・売買推奨ではありません。

</main>

