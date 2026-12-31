---
title: 研究 · Hiro Taiyo Hamada
description: 濱田太陽の研究内容。セロトニンによる全脳活動の制御、LLMによる構成概念の再構成、構成概念ネットワークによるAIアライメント。
label: Research
heading: 研究内容
lead: 脳を調べてきた道具で、AIの内側を読みます。セロトニンが全脳活動を変える仕組みの研究から、大規模言語モデルの中で心理概念がどう表現されるか、それをアラインメントにどう生かせるかまで、神経科学の手法でつないでいます。
---
## セロトニンによる全脳活動の制御 [Hamada et al., Nat Commun, 2024]

マウスの背側縫線核（DRN）にあるセロトニン神経を光で刺激すると、脳のどこが応答するのでしょうか。11.7 Tの機能的MRIで調べると、覚醒時には報酬系を含む広い範囲でBOLD信号が上昇し、イソフルラン麻酔下では低下しました。

[プロジェクトページで動画と作成方法を見る](https://taiyou.github.io/OptofMRI_5HT/)　[[SfN 2023 スライド・ポスター](https://taiyou.github.io/OptofMRI_5HT/#sfn)] [[解析コード](https://github.com/Taiyou/OptofMRI_5HT)] [[MRIデータ](https://openneuro.org/datasets/ds005077)]

### 刺激前後のBOLD信号を動画で比較する

@movie https://taiyou.github.io/OptofMRI_5HT/videos/BOLD_mouse_3D FKQU_9r5qaU 3Dマウス脳｜覚醒時と麻酔時
@movie https://taiyou.github.io/OptofMRI_5HT/videos/BOLD_awake_vs_anesthesia bL9BfIBf93c 冠状断｜覚醒時と麻酔時
@movie https://taiyou.github.io/OptofMRI_5HT/videos/BOLD_first_vs_later VI2wY7ZLvik 冠状断｜覚醒時の初回刺激と2〜5回目

各動画は4倍速で、再生5秒後に刺激が始まり、10秒後に終了します。3D動画では、同じ8匹のマウスの覚醒時（左）と麻酔時（右）を比較できます。白い輪が刺激部位のDRNです。色は領域ごとの平均信号変化を示し、統計的な有意差による閾値は設けていません。

### 論文の主な結果

- 覚醒時の正のBOLD応答は別のセッションでも再現されました。
- 領域ごとの応答の大きさは、DRNからのセロトニン神経の投射密度と相関しました。
- 投射密度と受容体のmRNA発現分布から応答を推定したモデルでは、5-HT1系の受容体に負の重み、5-HT2系に正の重みがつきました。覚醒時と麻酔時で、これらの重みが変わる可能性も示されました。

Hamada H.T.*, Abe Y., Takata N., Taira M., Tanaka K.F. and Doya K*. (2024) Optogenetic activation of dorsal raphe serotonin neurons induces brain-wide activation. Nat Commun 15, 4152. [https://doi.org/10.1038/s41467-024-48489-6](https://doi.org/10.1038/s41467-024-48489-6) [[Preprint](https://doi.org/10.1101/2022.08.07.503074)] [[Tweets](https://twitter.com/HiroTHamadaJP/status/1556945435855446018)] [[Dataset](https://openneuro.org/datasets/ds005077)] [[Codes](https://github.com/Taiyou/OptofMRI_5HT)]

### 関連研究
- Hata, J., ...., Hamada, H.T. et al., (2023) Multi-modal brain magnetic resonance imaging database covering marmosets with a wide age range. Scientific Data 10, 221. [https://doi.org/10.1101/2022.09.21.508952](https://doi.org/10.1101/2022.09.21.508952)
- Youssef, M., Hamada, H.T. et al., (2022) Tob1 is a key effector in hippocampal-mediated acute stress response. Translational Psychiatry 12, 302. [https://doi.org/10.1038/s41398-022-02078-7](https://doi.org/10.1038/s41398-022-02078-7)
- Abe, Y.*, Takata, N., Sakai, Y., Hamada, H.T., Hiraoka Y., Aida, T., Tanaka, K., Le Bihan, D., Doya, K., and Tanaka, K.F. (2020) Diffusion functional MRI reveals global brain network functional abnormalities driven by targeted local activity in a neuropsychiatric disease mouse model. NeuroImage. 223. [https://doi.org/10.1016/j.neuroimage.2020.117318](https://doi.org/10.1016/j.neuroimage.2020.117318)

## LLMによる構成概念の再構成とマッピング

![LLMによる構成概念の再構成の概念図](llm-constructs.png)

### 関連研究
- Supke, M., Schäfer, S., Yamada, M., Hamada, H. T., Wessa, M., & Lieb, K. (2025). Positive Mental States and Their Relation to Psychosocial Resources: Protocol of a Systematic Review Focusing on Cultural Moderators. BMJ Open [[Preprint](https://doi.org/10.17605/OSF.IO/2XKHS)]
- 濱田太陽. 2025. 『なぜ神経科学者は脳ではなく言語モデルで研究を行うのか?』 基礎心理学研究. Vol. 43, No. 2, 1-7. [[DOI](https://doi.org/10.14947/psychono.43.23)]
- Hamada, H.T. & Harada, Y. Alignment with Psychological Concept Network. ICONIP 2025.

## 構成概念ネットワークによるAIアライメント [Hamada et al., ICONIP, 2025]

![構成概念ネットワークによるAIアライメントの概念図](alignment-network.png)

### 関連研究
- Hamada, H.T. & Harada, Y. (2025). Alignment with Psychological Concept Network. The International Conference on Neural Information Processing (ICONIP) 2025. [[DOI](https://doi.org/10.1007/978-981-95-4384-7_36)]
- Harada, Y., Hamada, H.T. (2026) Psychological Concept Neurons: Can Neural Control Bias Probing and Shift Generation in LLMs? [[arXiv](https://arxiv.org/abs/2604.11802)]
- 原田宥都, 濱田太陽 (2026) 『大規模言語モデルにおける性格概念の表現位置と操作可能性』言語処理学会2026. [[PDF](https://www.anlp.jp/proceedings/annual_meeting/2026/pdf_dir/B5-16.pdf)]
- 濱田太陽 (2026) 『Neuro-aligned AIによる機械神経科学』人工知能 41巻2号 p. 109-116. [[論文](https://doi.org/10.11517/jjsai.41.2_109)]
- Supke, M., Schäfer, S., Yamada, M., Hamada, H. T., Wessa, M., & Lieb, K. (2024, December 21). Positive Mental States and Their Relation to Psychosocial Resources: Protocol of a Systematic Review Focusing on Cultural Moderators. [[Preprint](https://doi.org/10.17605/OSF.IO/2XKHS)]
- 濱田太陽. 2025. 『なぜ神経科学者は脳ではなく言語モデルで研究を行うのか?』 基礎心理学研究. Vol. 43, No. 2, 1-7. [[DOI](https://doi.org/10.14947/psychono.43.23)]

この研究は、濱田が率いる [Persona Lab](/persona/#sec-2) で、LLMの内部表現を脳科学の手法で解析する研究として進めています。
