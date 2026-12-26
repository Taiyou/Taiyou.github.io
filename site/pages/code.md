---
title: コード&チュートリアル · Hiro Taiyo Hamada
description: 濱田太陽が公開している解析コード、Python ツール、シミュレーション、チュートリアルと研究室まとめ。
label: Code & Tutorial
heading: コード&チュートリアル
lead: 論文に対応するコードとデータ、解析ツール、シミュレーション、研究のためのまとめを公開しています。
toc: true
---
## セロトニンの全脳制御 (2024)

[[Hamada et al., Nat Commun, 2024](https://doi.org/10.1038/s41467-024-48489-6)] [[Preprint](https://doi.org/10.1101/2022.08.07.503074)] [[Tweets](https://twitter.com/HiroTHamadaJP/status/1556945435855446018)] [[Dataset](https://openneuro.org/datasets/ds005077)] [[Codes](https://github.com/Taiyou/OptofMRI_5HT)]

![セロトニンの全脳制御](code-serotonin.png)

## 擬似両眼視野闘争 [Niikawa et al., Neurosci. Conscious., 2020]

宮原克典 (Ph.D), 新川拓哉 (Ph.D), 西田智史 (Ph.D) らと作成 [[Niikawa et al., 2020](https://academic.oup.com/nc/article/2020/1/niaa018/5917596)] [[Original codes](https://github.com/Taiyou/FalseBinocularRivalryProject)]

![擬似両眼視野闘争のデモ](code-binocular.gif)

## 時系列・歩行データの解析ツール (2026)

脳活動や歩行のように、時間とともに変わるデータを調べるための Python ツールです。

<div class="services">
<div class="service"><h3>dmdkit</h3><p>多変量の時系列を、増減と振動の成分に分ける動的モード分解（DMD）のツール。予測は単純な基準と比べ、統計量は偶然と区別できるかを検定します。</p><p><a href="https://github.com/Taiyou/dmdkit" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>delay-embedding</h3><p>時系列から元の力学系の形を復元する、遅延埋め込みのツール。多次元データに対応し、遅れ幅と次元を自動で推定します。</p><p><a href="https://github.com/Taiyou/delay-embedding" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>gait-dynamics-features</h3><p>歩行の時系列から、再帰定量化解析（RQA）や歩幅のばらつき、左右の対称性などの特徴量を取り出します。RQA は PyRQA と照合しています。</p><p><a href="https://github.com/Taiyou/gait-dynamics-features" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>gait-skeleton-visualization</h3><p>歩行計測のマーカーデータから、骨格の動きを2次元・3次元の動画にします。</p><p><a href="https://github.com/Taiyou/gait-skeleton-visualization" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>gait_latent_dynamics</h3><p>歩き方の特徴と、不安やストレスなどの心の状態との関連を、次元削減で調べます。</p><p><a href="https://github.com/Taiyou/gait_latent_dynamics" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>energy-landscape-analysis-demo</h3><p>心理的苦痛の尺度（K6）を模したデータで、症状の安定した組み合わせを探すエネルギーランドスケープ解析のデモです。</p><p><a href="https://github.com/Taiyou/energy-landscape-analysis-demo" target="_blank" rel="noopener">コード</a></p></div>
</div>

![dmdkit の出力例。左から、固有値、各モードの時間変化、状態の割合の推移](code-dmdkit.png)

図は dmdkit の出力例です。左から、固有値、各モードの時間変化、状態の割合の推移を示しています。

## 言語モデルと情報量のツール (2026)

<div class="services">
<div class="service"><h3>Personality LLM Toolbox</h3><p>自由記述の文章から、大規模言語モデルでビッグファイブ性格特性を推定するツール。信頼性の分析もできます。</p><p><a href="https://github.com/Taiyou/personality-llm-toolbox" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>Epiplexity</h3><p>計算能力に限りのある観測者がデータから学べる構造の量「Epiplexity」を推定するライブラリ。Finzi らの論文の概念を実装しています。</p><p><a href="https://arxiv.org/abs/2601.03220" target="_blank" rel="noopener">論文</a> ・ <a href="https://github.com/Taiyou/Epiplexity" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>Mechanistic Interpretability Toolkit（開発中）</h3><p>言語モデルの内部を調べるツール。活性の取り出し、注意機構の分析、線形プローブ、因果的な介入、スパースオートエンコーダーを扱います。</p><p><a href="https://github.com/Taiyou/mecha-interp-toolbox-ongoing-" target="_blank" rel="noopener">コード</a></p></div>
</div>

## 科学と社会のシミュレーション (2026)

<div class="services">
<div class="service"><h3>SciOps-sim</h3><p>研究の進め方を6段階の工程としてモデル化し、AIによる最適化で研究の速さがどう変わるかを試すシミュレーションです。実証研究の値で前提を見直した報告書もあります。</p><p><a href="https://github.com/Taiyou/sciops-calibration-report" target="_blank" rel="noopener">校正の報告書</a> ・ <a href="https://github.com/Taiyou/sciops-sim" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>ElectionSim</h3><p>2026年の衆議院選挙を題材に、15種類の有権者ペルソナの投票と、複数のAIによる分析で全465議席を予測する試みです。</p><p><a href="https://github.com/Taiyou/ElectionSim" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>衆院選 YouTube データ分析</h3><p>同じ選挙について、YouTube、ニュース記事、世論調査のデータを集め、複数のモデルの議席予測を見比べるダッシュボードです。</p><p><a href="https://github.com/Taiyou/youtube-election-analysis-2026" target="_blank" rel="noopener">コード</a></p></div>
</div>

## 公開しているサイトと運用ツール

<div class="services">
<div class="service"><h3>AI safety ポータル</h3><p>AI safety を学び、研究に参加するための日本語の入り口。論文、用語集、入門資料、フェローシップ、助成金、イベントをまとめ、定期的に自動で更新しています。</p><p><a href="https://taiyou.github.io/aisafety-portal/" target="_blank" rel="noopener">サイト</a> ・ <a href="https://github.com/Taiyou/aisafety-portal" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>symbol-emergence hub</h3><p>記号創発と集合的予測符号化（CPC）の論文、研究室、イベント、動画を集めた日英のサイトです。</p><p><a href="https://symbol-emergence.net/" target="_blank" rel="noopener">サイト</a> ・ <a href="https://github.com/Taiyou/symbol-emergence-hub" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>龍郷町の冬鳥と奄美の鳥の地図</h3><p>奄美大島の龍郷町で冬に見られる鳥が、夏に東アジアのどこで記録されているかを、公開データで示した地図です。</p><p><a href="https://github.com/Taiyou/tatsugo-birds" target="_blank" rel="noopener">コード</a></p></div>
<div class="service"><h3>INTMAX Node Monitoring</h3><p>INTMAX の Block Builder ノードを、Prometheus と Grafana でまとめて見守る監視環境です。</p><p><a href="https://github.com/Taiyou/intmax-node-monitoring-en" target="_blank" rel="noopener">英語版</a> ・ <a href="https://github.com/Taiyou/intmax-node-monitoring" target="_blank" rel="noopener">コード</a></p></div>
</div>

## 透明性のあるMRI研究をするためのツールのまとめ (2020)

サンプルサイズの推定方法の[サンプルコード](https://github.com/Taiyou/SampleSizeEstimation)。[[Tools for MRI Research](https://osf.io/w2y7q/)]

## 神経科学が学べる場所 (2020)

のちに日本神経科学学会様によって[研究室一覧](https://www.jnss.org/laboratory_map.php)としてまとめていただきました。

[神経科学が学べる場所（学部/学科/大学院/受け入れ可能研究機関）スプレッドシート](https://docs.google.com/spreadsheets/d/1tEHwlFVHHr52WvArlmw99gFYwqSgPK3iPmT4srWwbkE/edit?usp=sharing)

## 研究の研究についてまとめ (2020-)

[研究の研究シリーズ｜濱田太陽｜note](https://note.com/hirotaiyohamada/m/m41bf73ab295f)
