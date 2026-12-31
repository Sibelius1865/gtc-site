# 一般概念論（General Theory of Concepts; GTC）

### ——単価高次トポスによる概念・被規定性・批判の圏論的定式化——

# 全体目次
- [概要](#toc-heading-1)
- [第0章：序論——哲学的基礎原理・基礎公理と演繹体系](#toc-heading-2)
  - [0.1 概念論の3原理と表現論の5要件](#toc-heading-3)
  - [0.2 基礎公理と基本トポス構造の導出](#toc-heading-4)
  - [0.3 体系の基礎をなす3つの演繹原理と全体構成](#toc-heading-5)
  - [0.4 基本構造の数学的規律（カテゴリー錯誤とサイズ問題の事前排除）](#toc-heading-6)
  - [0.5 算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$ と本体系の演繹的到達点・不完全性境界](#toc-heading-7)
  - [0.6 全13章の論理的依存関係と全体構成](#toc-heading-8)
- [第1章：概念の圏 $\mathbf{Con}$ の公理的基礎とトポス構造](#toc-heading-9)
  - [1.1 外延的・幾何学的層トポス $\mathbf{Con}$ の基礎構造データ](#toc-heading-10)
  - [1.2 規定射の単一定義とスライス／余スライスによる双対的分離](#toc-heading-11)
  - [1.3 個物概念の平坦化（帰属関係と包摂関係の統合）](#toc-heading-12)
  - [1.4 初等トポス・Grothendieckトポスの公理系とGiraudの定理](#toc-heading-13)
  - [1.5 Lawvere–Tierney位相と部分トポスの3者同値](#toc-heading-14)
  - [1.6 層化関手による大域切断と局所整合族の対応](#toc-heading-15)
  - [1.7 特殊随伴関手定理（SAFT）と射・関手の3つの分類軸](#toc-heading-16)
- [第2章：文脈・ファイブレーションと内包・外延の双対性](#toc-heading-17)
  - [2.1 基本ファイブレーションと局所デカルト閉性（基本随伴トリプル）](#toc-heading-18)
  - [2.2 稠密小サイト $\mathcal{C}$ 上のコエンド・エンド密度公式（外延と内包の積分表示）](#toc-heading-19)
  - [2.3 内部圏としての理論 $\mathbb{T}$・局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ と翻訳随伴トリプル](#toc-heading-20)
  - [2.4 多項式関手の始代数 $\mu F$ と終余代数 $\nu F$ の存在および非同型性](#toc-heading-21)
  - [2.5 無規定な世界 $W = \mathbf{1}_{\mathrm{Cat}}$ と理念的真理 $\mathrm{Verity}$ の媒介構造および非随伴性](#toc-heading-22)
- [第3章：類種的定義・述語化・本質の圏論化とCantor制約](#toc-heading-23)
  - [3.1 類種的定義の圏論的定式化とホモトピー押し出しによる創発条件](#toc-heading-24)
  - [3.2 米田・余米田の補題と述語関手 $\mathrm{is}_B / \mathrm{has}_A$](#toc-heading-25)
  - [3.3 述語の内部化・カリー化階層と固有インデックス $\ulcorner \Phi_B \urcorner$ による評価復元](#toc-heading-26)
  - [3.4 Cantor 制約による同一階層内部化の不可能性と累積的宇宙階層による階層的内部化](#toc-heading-27)
  - [3.5 概念構成の範疇体系——4軸生成演算・構造階層と完全性・独立性・一意性定理](#toc-heading-28)
- [第4章：質と量の双対性——Nerve–Realisation 随伴と Isbell 双対](#toc-heading-29)
  - [4.1 豊穣化基底変換 $\mathbf{2} \rightleftarrows \bar{\mathbb{R}}_+$ と随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$](#toc-heading-30)
  - [4.2 ミクロ領域：Nerve–Realisation随伴とメゾ・マクロ領域：$\bar{\mathbb{R}}_+$-豊穣Isbell双対](#toc-heading-31)
  - [4.3 距離プロファイル・ゼロ距離核と本質表現の関手的対応](#toc-heading-32)
  - [4.4 単体的Nerve $N(\bar{\mathbb{R}}_+)$ の可縮性アポリアと実数計量の局所ゲージ化・更新コスト $c_X(\mathbb{T})$](#toc-heading-33)
- [第5章：内部論理・Kripke–Joyal意味論と排中律成立部分対象](#toc-heading-34)
  - [5.1 位相・様相・部分トポスの対応とKripke–Joyal局所強制意味論](#toc-heading-35)
  - [5.2 排中律成立部分対象 $\mathrm{Dec}(\varphi)$ と局所ブール化](#toc-heading-36)
  - [5.3 スライス終対象落差定理と2種類の様相構造（閉包モナド $j_U$ とS4開核コモナド $\Box_R$）の峻別](#toc-heading-37)
  - [5.4 排中律成立部分対象 $\mathrm{Dec}(\varphi)$ の非零性・二重否定稠密性と非ブール性判定](#toc-heading-38)
  - [5.5 文脈的開近傍基 $O_{(X, M_X, U)}$・局所特殊化前順序 $\le_{(X, M_X)}$ と位相フィルトレーション（時間の幾何学）](#toc-heading-39)
- [第6章：批判関手・状態遷移余代数と意味の随伴構造](#toc-heading-40)
  - [6.1 文脈化関手 $F_X$ と脱文脈化随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$](#toc-heading-41)
  - [6.2 終対象非保存性による前提の相対化と無限判断の関手論的定式化](#toc-heading-42)
  - [6.3 直積コモナド $T_X$・指数モナド $\Box_X$・弁証法Writerモナド](#toc-heading-43)
  - [6.4 状態遷移系（決定性オートマトン）としての余代数と無限ストリーム展開](#toc-heading-44)
  - [6.5 直積コモナド余代数とスライス圏の圏同値、および指数モナドの非同値性](#toc-heading-45)
  - [6.6 形式的閉包対象における不動点同値性と理論更新軌道の非周期性](#toc-heading-46)
- [第7章：概念概念・批判概念 $k$・自己規定性と境界未達性の峻別](#toc-heading-47)
  - [7.1 個別概念・「概念」という概念 $\mathbf{C}_i$・「概念性」という概念 $\mathbf{EssCon}_i$](#toc-heading-48)
  - [7.2 文脈付き概念空間 $\mathbf{Ctx}_i$・批判概念 $k_i$・階層整合的自己批判](#toc-heading-49)
  - [7.3 形式的閉包条件・規定射程の4類型と「概念」概念への相互規定](#toc-heading-50)
  - [7.4 自己規定的対象族の極限 $k_{\mathrm{lim}}$ と批判概念 $k_i$ の3者関係](#toc-heading-51)
  - [7.5 宇宙内部の自己規定・批判構造と Pro-境界対象 $\mathrm{Verity}$ の峻別](#toc-heading-52)
- [第8章：分類トポス・理論空間の位相幾何学と非アーベルコホモロジー障害](#toc-heading-53)
  - [8.1 幾何論理・構文サイトと分類トポス $\mathcal{E}[\mathbb{T}]$](#toc-heading-54)
  - [8.2 Diaconescuの定理と局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ の引き戻し復元](#toc-heading-55)
  - [8.3 理論空間上の文脈的解釈位相 $\tau_{\mathbf{Th}}$ と大域的非 $T_1$ 性](#toc-heading-56)
  - [8.4 大域的貼り合わせの非アーベルコホモロジー障害：$\check{H}^2$（Gerbe）と $\check{H}^1$（トルソル）の2段階分離](#toc-heading-57)
  - [8.5 意味領域の完備化境界対象（限界概念）とジェネリック拡大の区別](#toc-heading-58)
- [第9章：単価高次トポス・哲学関手 $\mathrm{Philo}$ と終余代数 $\mathrm{Verity}$](#toc-heading-59)
  - [9.1 単価高次トポス $\mathbf{Con}_\infty$ と $0$-切断部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$・ホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$ の峻別](#toc-heading-60)
  - [9.2 単体的HoTTのRezk型による有向ホム型 $\mathrm{hom}_A(x, y)$ の構成](#toc-heading-61)
  - [9.3 算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$・1段階哲学関手 $\mathrm{Philo}_0$ とPro-延長 $\mathrm{Philo}$ の極限保存性](#toc-heading-62)
  - [9.4 終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ の構成・余代数射の非存在（未達性）と1段階空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0)$](#toc-heading-63)
- [第10章：論理的パラドックスの4類型分離・標準モデルと有効降下理論](#toc-heading-64)
  - [10.1 命題自己言及（Liar 型）の 2 段階分離と直観主義的非決定性・部分射の切り分け](#toc-heading-65)
  - [10.2 基礎公理のもとでの自己言及・普遍性パラドックスの 4 類型分離](#toc-heading-66)
  - [10.3 標準モデルの存在と統合モデルの検証範囲](#toc-heading-67)
  - [10.4 基本随伴トリプルによる文脈間調整機構と有効降下定理（モナド・コモナドの正準化）](#toc-heading-68)
- [第11章：一般概念論の応用——圏論的意味論および形式認識論の圏論的再定式化と外部ゲージ接続](#toc-heading-69)
  - [11.1 標準的圏論的意味論・Montague内包論理・推論主義の圏論的モデル化](#toc-heading-70)
  - [11.2 マクロ領域の局所特殊化前順序とメゾ領域ゲージ（Maslov脱量子化とSpohnランキング）](#toc-heading-71)
  - [11.3 意味論的Galois接続・AGM信念改訂・DEL公開告知・共通知識とFitchパラドックスの回避](#toc-heading-72)
  - [11.4 $\bar{\mathbb{R}}_+$-豊穣Isbell有限値成分とKantorovich–Rubinstein双対、およびGiryモナドとKL情報射影によるベイズ・Jeffrey更新](#toc-heading-73)
  - [11.5 発話行為論・語用論の随伴双対性と文脈更新力学](#toc-heading-74)
  - [11.6 診断的表現論としての学際的適用範囲——形式的必然（概念現象）と領域固有剰余の峻別](#toc-heading-75)
- [第12章：結論——一般概念論の公理的総括・不完全性境界と今後の課題](#toc-heading-76)
  - [12.1 3原理・5要件・基礎公理と全11章の演繹的総括](#toc-heading-77)
  - [12.2 基礎公理から演繹される概念探求の3領域構造定理](#toc-heading-78)
  - [12.3 5つのメタ数学的不完全性・限界境界](#toc-heading-79)
  - [12.4 全13章および付録の演繹的依存関係グラフと今後の統合研究課題（Open Problems）](#toc-heading-80)
- [付録：一般概念論（GTC）公理的用語辞書](#toc-heading-81)
- [参考文献・総合文献表（References & Bibliography）](#toc-heading-82)
  - [1. トポス理論・圏論・高次圏論・ホモトピー型理論（Category & Topos Theory, Higher Toposes & HoTT）](#toc-heading-83)
  - [2. 数理論理学・不完全性・構成的算術（Mathematical Logic, Incompleteness & Constructive Arithmetic）](#toc-heading-84)
  - [3. 形式認識論・動的認識論理・確率・最適輸送・情報理論（Formal Epistemology, Belief Revision, Probability & Optimal Transport）](#toc-heading-85)
  - [4. 言語哲学・論理哲学・形而上学・思想史（Philosophy of Language, Logic, Metaphysics & History of Ideas）](#toc-heading-86)
  - [5. 章別・主要依拠文献クイックリファレンス表](#toc-heading-87)
- [あとがき——執筆経緯・謝辞およびAIとの共同作業に関する注記](#toc-heading-88)
  - [本論との関係および執筆経緯](#toc-heading-89)
  - [謝辞・著者貢献およびAIとの共同作業に関する注記](#toc-heading-90)

---

<a id="toc-heading-1"></a>
# 概要

本論文は、概念（Concept）および概念間の被規定関係（Grounding / Determination Relation）ならびに理論批判の運動を、トポス理論、豊穣圏論、単価高次トポス理論（単体的ホモトピー型理論）、および形式認識論の数理構造に基づいて公理化する**一般概念論（General Theory of Concepts; GTC）**の公理的・圏論的定式化を提示するものである。

本体系は、概念論の3原理——$P_1$（単純性）、$P_2$（被規定性）、$P_3$（批判可能性）——から表現論が満たすべき5つの独立要件（$C_1\text{–}C_5$）を導出し、外部の計算論的モデルや領域理論を仮定することなく、それらを**基礎公理（公理 0.1）**として定式化する。すなわち、概念宇宙 $\mathbf{Con}_\infty$ を、外部 Grothendieck 宇宙階層 $\mathbb{V}_{\kappa_{\mathrm{site}}} \in \mathbb{V}_{\kappa_0^{\mathrm{univ}}} \in \cdots \in \mathbb{V}_\lambda$ のもとで累積的単価宇宙階層 $\mathcal{U}_0 \xrightarrow{j_0} \mathcal{U}_1 \xrightarrow{j_1} \cdots$（$\mathcal{U}_i : \mathcal{U}_{i+1}$）を備え、$\mathbb{V}_{\kappa_{\mathrm{site}}}$-小 1-サイト $(\mathcal{C}, J)$ によって生成され、$(-1)$-切断射（モノ射）の分類子 $\Omega : \mathcal{U}_0$（大域切断は $\Gamma(\Omega) \simeq \mathrm{Sub}_{\mathbf{Con}_\infty}(\mathbf{1})$）を持つ非退化（$\mathbf{0} \not\simeq \mathbf{1}$）な $\mathbb{V}_\lambda$-$(\infty, 1)$-トポスとして措定する。この基礎公理群から、(1) 局所デカルト閉性と基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$、(2) $0$-切断反射随伴 $\tau_{\le 0} \dashv i_0 : \mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ による外延的 1-トポス階層 $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$、(3) 各宇宙階層における概念概念 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$・概念性 $\mathbf{EssCon}_i$・批判概念 $k_i$・形式的閉包対象の宇宙内での非退化な存在を演繹し（定理 0.2）、特殊随伴関手定理（SAFT）と交差 Kan 拡張 $\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$、対称モノイダル圏系列 $\mathfrak{V}$ に沿う豊穣化基底変換、および Lawvere–Tierney 位相 $j$ と層化関手 $\mathbf{a}_j \dashv i_j$ の3つの演繹原理によって全13章の体系を展開する。

$0$-切断対象からなる外延的層トポス $\mathbf{Con}_{\mathrm{geom}}$ においては、規定射 $f: A \to B$ の単一定義のもとでスライス圏 $\mathbf{Con}/X$ と余スライス圏 $X/\mathbf{Con}$ による外延・内包双対、基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$、コエンド・エンド双対結節点方程式、および多項式自己関手の始代数・終余代数間の正準比較射の非同型性（$\kappa_{F_A} \notin \mathrm{Iso}$；濃度条件のもとで $\mu F_A \not\cong \nu F_A$）を確立し、Cantor制約による同一階層での単純内部化不可能性と累積的宇宙階層 $\mathcal{U}_i \to \mathcal{U}_{i+1}$ による階層的内部化、ならびに概念構成の範疇体系（4軸生成マトリクス・4段階構造階層・完全性・独立性・一意性・完備化）を導出する（第1〜3章）。局所計量ゲージ $\bar{\mathbb{R}}_+$ 上の豊穣化基底変換 $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$、Nerve–Realisation 随伴 $\lvert - \rvert \dashv N$、および Isbell 共役 $\mathcal{O} \dashv \mathrm{Spec}$ により連続的プロトタイプ勾配と2値的本質核を架橋し、本質表現の関手的対応と1ステップ反省更新コストゲージ $c_X(\mathbb{T}) > 0$ を定式化する（第4章）。内部論理においては、開 Lawvere–Tierney 閉包モナド $j_U$ と前順序 S4 開核コモナド $\Box_R$ を峻別し、Kripke–Joyal 強制意味論、排中律成立部分対象 $\mathrm{Dec}(\varphi) := [\![\varphi \lor \neg\varphi]\!]$ の非零性・二重否定稠密性 $\neg\neg\mathrm{Dec}(\varphi)=1_X$、および自己否定不動点の非存在 $[\![p \leftrightarrow \neg p]\!] = 0_X$ を証明する（第5章）。さらに文脈化・脱文脈化随伴トリプル $\mathcal{K}_X^\exists \dashv F_X \dashv \mathcal{K}_X^\forall$ における外延的批判関手 $\mathcal{K}_X^\exists := \Sigma_{!_X}$ の終対象非保存性 $\mathcal{K}_X^\exists(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ によって局所的前提の絶対性を相対化し、文脈内対立の押し出し（Aufhebung）と前提露出の同型定理、直積コモナド余代数同値 $\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$（および指数モナド代数圏の非同値性）、ならびに更新軌道の非周期性を確立する（第6章）。

累積的単価宇宙階層 $\{\mathcal{U}_i\}$ の内部においては、Lawvere の対偶 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ を保持したまま、概念概念 $\mathbf{C}_i := \mathcal{U}_i$・概念性 $\mathbf{EssCon}_i$ の非退化な実在と個別概念の外延的本質 $\Omega^{\Omega^X}$ の水平閉包性、批判概念 $k_i : \mathcal{U}_{i+1}$ と階層整合的自己批判、形式的閉包条件（述語的自己充足性・関手的不動点同値性）と規定射程・正当性の4類型および批判手続き、極限核 $k_{\mathrm{lim}} : \mathcal{U}_i$ と $k_i$ の3者関係、および宇宙内部の自己規定・批判構造の実在性と Pro-境界対象 $\mathrm{Verity}$ の未達性の峻別を構成的に証明する（第7章）。また、分類トポス $\mathcal{E}[\mathbb{T}]$ が誘導する非 $T_1$ 的解釈位相空間において、普遍モデル復元、局所特殊化前順序、アーベル群層バンド $L$ 上の Gerbe の2次コホモロジー大域存在障害 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ と1次非アーベル・コホモロジー同型還元障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$ の2段階分離、および Pro/Ind 完備化境界対象（限界概念）を確立する（第8章）。高次・メタ理論領域では、単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 上の Rezk 内部有向ホム型 $\mathrm{hom}_A(x,y)$ を定式化し、有限拡張提示算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ の Pro-完備化 $\mathbf{Th}_\infty := \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ 上で反射的批判拡張関手（哲学関手）$\mathrm{Philo} = \mathbf{Pro}(\mathrm{Philo}_0)$（$\mathrm{Philo}_0(\mathbb{T}) = \mathbb{T} + \mathrm{Con}(\mathbb{T})$）が終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ を持つ一方、Gödel の第2不完全性定理の適用仮定のもとで任意の有限理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対し余代数構造射の非存在 $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$、無限遠境界への未達性 $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$（$\mathrm{Verity} \in \partial\mathbf{Th}$）、および1段階モデル持ち上げ空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$ を証明する（第9章）。さらに、Liar・Russell–Girard・Tarski・直観主義的非決定性の4類型分離による相対的無矛盾性、$\mathsf{ZFC} + \mathsf{LC}_{\mathrm{GTC}}$ 上の空間値層トポス $\mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ による標準モデルの存在、および有効降下同値（$\mathrm{Alg}(f^*\Sigma_f) \simeq \mathbf{Con}/Y \simeq \mathrm{CoAlg}(f^*\Pi_f)$）を示す（第10章）。最後に、明示された局所認識論ゲージ・外部構造（Boolean 化・Grove 球体系 $\mathcal{S}_K$・Polish 空間・標準ボレル空間圏 $\mathbf{Meas}$ 等）のもとで、Lambek–Scott・Montague・MTT 意味論、証拠制限コモナドによる AGM 信念改訂公準 K\*1〜K\*8、DEL 公開告知開部分トポス層化、共通知識の終余代数表示と $[\mathbf{3}, \mathbf{Set}]$ による直観主義的 Fitch 反例モデル、1-Lipschitz 空間を介した Kantorovich–Rubinstein 最適輸送双対との関係（$W_1$ 下界）、Giry モナド $\mathcal{G}$ と KL 情報射影によるベイズ・Jeffrey 更新、および発話内力の随伴極性を包摂・定式化して形式的必然と領域固有剰余を分離する（第11章）。同時に、概念探求の3領域構造と静性・動性の多重双対性を総括し、本体系が内蔵する5つのメタ数学的不完全性境界および哲学の不可能性定理（系12.5：無批判基底・有限的極限完結・無媒介架橋の非存在）を画定するとともに、局所ゲージを含む単一高次トポス内統合モデル等の5つの数理研究課題を今後の課題として明示する（第12章）。

---

<a id="toc-heading-2"></a>
# 第0章：序論——哲学的基礎原理・基礎公理と演繹体系

---

<a id="toc-heading-3"></a>
## 0.1 概念論の3原理と表現論の5要件

**一般概念論（General Theory of Concepts; GTC）**は、概念および概念によって構成される理論（概念的構造）の生成・規定・批判の構造を、トポス理論・豊穣圏論・高次圏論（$(\infty, 1)$-トポスおよび単体的ホモトピー型理論）を基盤として定式化する数学的表現論である。方法論的な位置づけとして、本体系は哲学論的諸範疇の体系（$\mathbf{Phl}$）を数理的形式体系の圏（$\mathbf{Frm}$）へ写像する表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ に対応する補論（カノン）であり、後述の高次トポス $\mathbf{Con}_\infty$ はその忠実表現を与える標的空間として選択される（哲学的解釈の詳細は備考 0.2-B・備考 12.4-D を参照）。

本体系の数理的本文（公理・定義・補題・命題・定理・証明）は標準的な圏論・トポス理論の語彙のみによって自己完結的に記述され、哲学的・認識論的解釈および数理的限界の注記はすべて独立した2系統の備考（**備考A：数理的注意・モデル条件**、**備考B：哲学的・概念論的解釈**）に分離される。同時に、承認された数学的公理から演繹された定理（Cantor制約、終対象非保存性、構造的不完全性など）は、逆に概念論の主張に対する理論的制約を与える。

### 1. 哲学的出発点：概念論の3原理（$P_1\text{–}P_3$）
本枠組みが表現の対象とする哲学的出発点は、以下の3原理にまとめられる：

* **$P_1$（単純性 / Simplicity）**：
  $$\text{概念は単純である}$$
  個々の概念それ自体は、内部に部分構造や構成要素を持たない不可分の単一体である。
* **$P_2$（被規定性 / Determinality）**：
  $$\text{概念は概念によって規定される}$$
  単純である個々の概念は孤立しては定まらず、他の概念（または自己適用における自己自身）によって規定される有向関係においてのみ、その意味的規定を得る。
* **$P_3$（批判可能性 / Criticisability）**：
  $$\text{あらゆる理論（概念による構造）は批判可能である}$$
  概念間の被規定関係によって形成されたいかなる複合的構造（理論・文脈・前提体系）も絶対的ではなく、批判と脱文脈化・再編成の対象となる。

---

### 2. 表現論が満たすべき5つの独立要件（$C_1\text{–}C_5$）
3原理 $P_1\text{–}P_3$ から、数学的表現論が満たすべき構造的要件として、以下の互いに独立な5つの条件が導かれる：

1. **$C_1$：有向被規定性と内包・外延双対（$P_1, P_2$ より）**
   内部構造を持たない単純な対象の間に有向な被規定関係 $f: A \to B$（結合律と恒等射）が成立し、その双方向的な視点として外延的包摂（部分対象 $\mathrm{Sub}(X)$・米田埋め込み）と内包的規定（特性射 $X \to \Omega$・余米田埋め込み）が双対的に対応すること。
2. **$C_2$：文脈依存性と脱文脈化の随伴性（$P_2, P_3$ より）**
   あらゆる概念規定は特定の前提文脈 $X$ に依存して局所的に成立し（スライス構造）、かつ批判によってその前提文脈自体が相対化・脱文脈化され、局所的規定と大域的構造が双方向に変換・貼り合わせ可能であること（随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ および層化）。
3. **$C_3$：自己対象化と反省的閉包（$P_2, P_3$ より）**
   「概念が概念によって規定される」という関係そのもの、および「理論を批判する作用素」そのものが再び単一の概念対象として内部化・自己適用可能であり、かつその自己言及がCantor的論理爆発（$0 \cong 1$）を引き起こさずに無矛盾に収容されること。
4. **$C_4$：同一性の保持と高次差異の共存（$P_1, P_3$ より）**
   概念の単純性（$P_1$）による同一性の核を保持しつつ、批判と再編成（$P_3$）によって生じる異なる規定経路や変容の履歴が、単なる1-圏の等号へと縮約されることなく、非自明な高次同一性パス（ホモトピー空間）として保持されること。
5. **$C_5$：理論構造の非完結性と開放性（$P_3$ より）**
   いかなる有限の概念的構造（理論）も批判可能性を閉じた完全体系には到達せず、自己言及的反省の反復に対して常に構造的未達性（非可縮な間隙）と更新可能性を残すこと。

> **備考 0.1-B（哲学的 3 原理の無定義原始語化と 5 要件への架橋）**
> 哲学的出発点となる 3 原理 $P_1\text{–}P_3$ において「概念」「規定」「批判」を他の概念によって定義せず無定義原始語として措定する構成は、概念の定義に際して循環や無限後退を避ける公理的方法の適用である。とりわけ $P_2$ を受動形（「概念は概念によって規定される」）として定式化することで、孤立した実体や属性の容器としての概念観を排し、有向な被規定関係 $f : A \to B$ として概念を捉える圏論的表現への直接的な架橋が得られる。続く 5 要件 $C_1\text{–}C_5$ は、この哲学的要請が標的空間側にどのような数学的構造を最小限の必要条件として要求するかを透明に示す境界条件である。

---

<a id="toc-heading-4"></a>
## 0.2 基礎公理と基本トポス構造の導出

要件 $C_1\text{–}C_5$ を単一の圏論的枠組みで無矛盾に定式化するため、外部の計算論的モデルや領域理論を仮定することなく、以下の単一の**基礎公理**を措定する。

### 公理 0.1（基礎公理：単一高次概念トポス $\mathbf{Con}_\infty$）
外部の Grothendieck 宇宙階層 $\mathbb{V}_{\kappa_{\mathrm{site}}} \in \mathbb{V}_{\kappa_0^{\mathrm{univ}}} \in \mathbb{V}_{\kappa_1^{\mathrm{univ}}} \in \cdots \in \mathbb{V}_\lambda$（$\sup_{i < \omega} \kappa_i^{\mathrm{univ}} < \lambda$）のもとで、概念宇宙 $\mathbf{Con}_\infty$ は、累積的単価宇宙階層
$$\mathcal{U}_0 \;\xrightarrow{\;j_0\;}\; \mathcal{U}_1 \;\xrightarrow{\;j_1\;}\; \mathcal{U}_2 \;\xrightarrow{\;j_2\;}\; \cdots \qquad (\mathcal{U}_i : \mathcal{U}_{i+1})$$
（各 $\mathcal{U}_i$ が分類する $\mathcal{U}_i$-小族のクラスは終対象・始対象・有限極限・有限ホモトピー余極限・$\Sigma$-型・$\Pi$-型で閉じており、各 $j_i$ は普遍族の引き戻し整合条件 $\widetilde{\mathcal{U}}_i \simeq \mathcal{U}_i \times_{\mathcal{U}_{i+1}} \widetilde{\mathcal{U}}_{i+1}$ を満たす $(-1)$-切断射［モノ射］）を備えた非退化（$\mathbf{0} \not\simeq \mathbf{1}$）な $\mathbb{V}_\lambda$-$(\infty, 1)$-トポスであり、$\mathbb{V}_{\kappa_{\mathrm{site}}}$-小な 1-サイト $(\mathcal{C}, J)$ によって生成される（特に $0$-切断層トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ は $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小生成元族を持ち、$\mathbb{V}_\lambda$-局所小・$\mathbb{V}_\lambda$-小完備・$\mathbb{V}_\lambda$-小余完備である）。また、任意の対象 $X$ に対し $\mathrm{Map}_{\mathbf{Con}_\infty}(X, \Omega) \simeq \mathrm{Sub}_{\mathbf{Con}_\infty}(X)$（特に大域切断は $\Gamma(\Omega) \simeq \mathrm{Sub}_{\mathbf{Con}_\infty}(\mathbf{1})$）を表現する $(-1)$-切断射（モノ射）の分類子 $\Omega$（内部的には $\Omega \simeq \Sigma_{A:\mathcal{U}_0}\mathrm{isProp}(A)$）が $\mathcal{U}_0$-小（すなわち命題サイズ縮小のもとで $\Omega : \mathcal{U}_0$）である。

### 定理 0.2（基礎公理からの基本トポス構造・外延的層トポス・内在的批判構造の導出）
公理 0.1（基礎公理）のみから、追加の外部公理を仮定することなく以下の構造が演繹される：

1. **局所デカルト閉性と基本随伴トリプル**：$(\infty, 1)$-トポスの公理より、$\mathbf{Con}_\infty$ は局所デカルト閉であり、任意の射 $f : X \to Y$ に沿う基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ が存在する。
2. **$0$-切断反射随伴と外延的 1-トポス階層 $\mathbf{Con}_{\mathrm{geom}}$**：$\mathbf{Con}_\infty$ からその $0$-切断対象の充満部分圏 $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty$ への $0$-切断関手は、包含関手 $i_0 : \mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ に対する有限積保存左随伴をなす：
   $$\tau_{\le 0} \dashv i_0 : \mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$$
   この $\mathbf{Con}_{\mathrm{geom}}$ は非退化な 1-トポスであり、部分対象分類子 $\Omega : \mathcal{U}_0$ を備える。（第1章〜第6章、第8章、および第11章において単に概念圏 $\mathbf{Con}$ と記す場合、この外延的 1-トポス階層 $\mathbf{Con}_{\mathrm{geom}}$ を指す。）
3. **概念概念・批判概念・形式的閉包対象の宇宙内での存在**：各宇宙階層 $i \in \mathbb{N}$ において、概念概念 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$、概念性 $\mathbf{EssCon}_i : \mathcal{U}_{i+1}$、批判概念 $k_i : \mathcal{U}_{i+1}$、および非自明な形式的閉包条件（述語的自己充足性・関手的不動点同値性）を満たす対象がいずれも非退化な内部対象として存在し、階層整合的批判作用族 $\mathbf{K}$ による自己批判が成立する（第7章命題 7.2・定理 7.5・定理 7.7・命題 7.10 において証明する）。

**証明**：(1) は $(\infty, 1)$-トポスの定義（Lurie, *Higher Topos Theory*, §6.1）より、(2) は局所提示可能な $(\infty, 1)$-トポスにおける切断関手の一般定理（Lurie 2009, Prop. 5.5.6.18, §6.4）より従う。(3) は第7章第7.1節〜第7.3節において累積的単価宇宙階層 $\{\mathcal{U}_i\}$ の内部構造のみから構成的に証明される。$\square$

> **備考 0.2-A（メタ理論・標準モデル・典型多相性）**
> 累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ はすべての対象を単一サイズに収容するものではなく、型整合性と無矛盾性を保証する表現基盤である。数理的証明においては常に階層添字 $i \in \mathbb{N}$ を明示するが、哲学的叙述においては典型多相性（Typical Ambiguity）のもとで添字を省略し得る。メタ理論における標準モデルの存在は、強到達不能基数の可算増加列を伴う $\mathsf{ZFC} + \mathsf{LC}_{\mathrm{GTC}}$ 上の空間値層トポス $\mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ によって第10章命題 10.6 で保証される（空間値層 $(\infty,1)$-トポスでは $(-1)$-切断対象の分類子 $\Omega$ は本質的に小であり $\mathcal{U}_0$ に属する）。なお、非退化性（$\mathbf{0} \not\simeq \mathbf{1}$）と単価性のもとではループ空間 $\mathrm{Loop}(\mathcal{U}_0, \mathbf{1} + \mathbf{1}) \simeq \underline{\mathrm{Aut}}(\mathbf{1} + \mathbf{1}) \simeq \Delta_0(\mathbb{Z}/2\mathbb{Z}) \not\simeq \mathbf{1}$ ゆえ $\mathcal{U}_0$ は $0$-型に収まらず、一般に累積的単価宇宙階層において $\mathcal{U}_n$ は $n$-型に収まらない（第7章命題 7.12・備考 7.12-A）。したがって、公理 0.1 の累積的単価宇宙階層は 1-トポスや任意の有限 $n$-トポス（$n < \infty$）では実現できず、$(\infty, 1)$-トポスが最小の枠組みとなる（一方、任意の議論は $0$-切断反射 $\tau_{\le 0}$ により外延的 1-トポス階層 $\mathbf{Con}_{\mathrm{geom}}$ へ射影して展開できる）。

> **備考 0.2-B（表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ と単一宇宙への内在化・階層的表現）**
> 本論（哲学論的諸範疇の体系 $\mathbf{Phl}$）を数理的形式体系の圏 $\mathbf{Frm}$ へ写像する表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ として一般概念論を位置づけるとき、累積的単価宇宙階層を備えた $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ は、自己対象化・文脈相対性・非完結性を損なわずに忠実に表現するための標的空間として選択される。一方で、$\mathbf{Con}_\infty$ には基底サイトの選択や高次ホモトピー構造等に由来する数学的剰余対象・射が含まれるため、表現関手 $\mathrm{GTC}$ は忠実であっても充満ではなく本質的全射でもない（したがって標的空間側の技術的構成物や巨大基数・宇宙階層の存在それ自体に独立した実体論的解釈を付与せず、公理核からサイト非依存に導かれる形式的不変量のみを対応づける）。基礎公理が概念宇宙を単一の $\mathbf{Con}_\infty$ として措定することは、概念の規定・文脈化・批判を外部の実体や超越的基盤に依存せず概念同士の関係のみによって定式化する立場（原理 $P_2$）に対応する。同時に、備考 0.2-A に示した累積的宇宙階層 $\{\mathcal{U}_i\}$ は、(1) 総体の対象化（$\mathbf{C}_i, \mathbf{EssCon}_i, k_i : \mathcal{U}_{i+1}$）に伴う視座の上昇、(2) 累積埋め込み $j_i$ を介した自己規定的対象と総体 $\mathbf{C}_i$ の相互規定の舞台、(3) 累積的外部性による非完結性（要件 $C_5$）という 3 つの構造的役割を担う。典型多相性による添字の省略は、どの階層においても同一の概念論的構造が反復して成立することに対応している。

---

<a id="toc-heading-5"></a>
## 0.3 体系の基礎をなす3つの演繹原理と全体構成

基礎公理（公理 0.1）のもとで、本体系の全13章（第0章〜第12章）および付録において展開される定義と定理は、以下の3つの数学的原理から体系的に演繹される。

### 原理1：特殊随伴関手定理（SAFT）とKan拡張（$\mathrm{Lan} \dashv \mathrm{Ran}$）による双対性の統一的記述

#### 事実 0.3（SAFTによる随伴とKan拡張の存在）
$\mathbf{Con}_{\mathrm{geom}}$ は局所小・小完備・小余完備であり、小生成元族 $\mathcal{G}$ および小余生成元族 $\{\Omega^G \mid G \in \mathcal{G}\}$ を持ち、かつ余整礎的（well-powered）・双対余整礎的（co-well-powered）なGrothendieckトポスである（第1章補題 1.18・命題 1.19）。したがって、Freydの特殊随伴関手定理（SAFT）およびその双対により、$\mathbf{Con}_{\mathrm{geom}}$（またはそのスライス圏）上のすべての小極限を保存する関手は左随伴を持ち、すべての小余極限を保存する関手は右随伴を持つ。特に、**$\mathcal{A}$ が小圏、$\mathcal{B}$ が局所小圏**である任意の関手 $K: \mathcal{A} \to \mathcal{B}$ と小完備・小余完備な圏 $\mathcal{E}$ に対し、引き戻し関手 $K^*: [\mathcal{B}, \mathcal{E}] \to [\mathcal{A}, \mathcal{E}]$ の左随伴である**左Kan拡張 $\mathrm{Lan}_K$** と右随伴である**右Kan拡張 $\mathrm{Ran}_K$** が存在し、以下の点ごとの公式で与えられる：
$$\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$$
$$(\mathrm{Lan}_K F)(b) \cong \int^{a \in \mathcal{A}} \mathcal{B}(Ka, b) \odot F(a), \qquad (\mathrm{Ran}_K F)(b) \cong \int_{a \in \mathcal{A}} F(a)^{\mathcal{B}(b, Ka)}$$

#### 表 0.1：Kan拡張（$\mathrm{Lan} \dashv \mathrm{Ran}$）と随伴による各章の双対構造一覧

| 章 | 概念論的・認識論的双対 | 基底関手・埋め込み $K$ | 左随伴 / 左Kan拡張（$\mathrm{Lan}$・余極限・外延的構成） | 右随伴 / 右Kan拡張（$\mathrm{Ran}$・極限・内包的規定） |
| :--- | :--- | :--- | :--- | :--- |
| **第1章** | 概念の局所的定立と大域的結晶化 | 層包含 $i: \mathrm{Sh}(\mathcal{C}, J) \hookrightarrow \widehat{\mathcal{C}}$ | 層化関手 $\mathbf{a} := L \circ L$（局所データの貼り合わせ） | 包含関手 $i$（前層としての忘却・保留） |
| **第2章** | 外延的包摂と内包的規定（双対結節点） | 小稠密包含 $i_{\mathcal{C}}: \mathcal{C} \hookrightarrow \mathbf{Con}$<br>小包含 $j_{\mathcal{D}}: \mathcal{D} \hookrightarrow \mathbf{Con}$ | 左Kan拡張 $\mathrm{Ext}_{\mathcal{C}}(X) \cong \int^{C \in \mathcal{C}} \mathbf{Con}(i_{\mathcal{C}}C,X) \odot i_{\mathcal{C}}C \xrightarrow{\sim} X$ | 右Kan拡張 $X \xrightarrow{\eta_X^{\mathcal{D}}} \mathrm{Int}_{\mathcal{D}}(X) = \int_{D \in \mathcal{D}} j_{\mathcal{D}}D^{\mathbf{Con}(X, j_{\mathcal{D}}D)}$（余稠密時同型） |
| **第2章** | 存在量化（事例化）と全称量化（必然化） | 文脈射 $f: X \to Y$ の引き戻し $f^*$ | 依存和関手 $\Sigma_f \dashv f^*$（射の合成・外延的投射） | 依存積関手 $f^* \dashv \Pi_f$（大域切断・内包的制約） |
| **第2・9章** | 構文的帰納生成と意味論的余帰納観測 | 自己関手 $F: \mathcal{E} \to \mathcal{E}$ | 始代数 $\mu F$（有限構文的構成・帰納法） | 終余代数 $\nu F$（無限意味論的展開・余帰納法） |
| **第3章** | 概念の直積限定と述語的指数化（カリー化） | 対象 $X$ との積 $(- \times X)$ | 直積関手 $(- \times X)$（文脈的結合） | 指数関手 $(-)^X$（関数空間化・述語の名前化 $\ulcorner - \urcorner$） |
| **第4章** | 幾何学的実現（質）と神経関手（量） | 基本形状埋め込み $i_{\mathcal{C}}: \mathcal{C} \hookrightarrow \mathbf{Con}$ | 幾何学的実現 $\lvert - \rvert := \mathrm{Lan}_y i_{\mathcal{C}}$（質的空間への総合） | 神経関手 $N(X) := \mathbf{Con}(i_{\mathcal{C}}(-), X)$（量的プロファイル抽出） |
| **第4章** | Isbell双対（外延的開集合と内包的スペクトル） | 米田 $y$ と余米田 $z$ の交差拡張 | Isbell共役 $\mathcal{O}(F) := \mathrm{Lan}_y z(F)$ | Isbell双対共役 $\mathrm{Spec}(G) := \mathrm{Ran}_z y(G)$ |
| **第6章** | 外延的批判（脱文脈化）と内包的必然化 | 終対象への射 $!_X: X \to 1$ に沿う限定 $F_X := !_X^*$ | **外延的批判関手** $\mathcal{K}_X^{\exists} := \Sigma_{!_X} \dashv F_X$ | **内包的必然化関手** $F_X \dashv \mathcal{K}_X^{\forall} := \Pi_{!_X}$ |
| **第8章** | 理論の構文的変換とモデルの幾何学的引き戻し | 幾何学的射 $f: \mathcal{E} \to \mathcal{E}[\mathbb{T}]$ | 逆像関手 $f^*$（普遍モデル $U_{\mathbb{T}}$ の局所化 $f^* U_{\mathbb{T}} \cong \bar{\mathbb{W}}_X$） | 直像関手 $f_*$（局所構造の大域的集約） |
| **第9章** | 高次ホモトピー空間と1-圏への切り詰め | 包含 $i_0: \tau_{\le 0}\mathbf{Con}_\infty \hookrightarrow \mathbf{Con}_\infty$ | $0$-切断関手 $\tau_{\leq 0}$（高次パスの0-切り詰め） | 離散包含関手 $i_0$（0-切り詰め対象としての埋め込み） |
| **第11章** | 証拠による信念改訂・更新と条件付き信念 | 事象モノ射 $i_E: E \hookrightarrow X$ の限定 $F_E := i_E^*$ | 外延的証拠制限 $\mathcal{C}_E := \Sigma_{i_E} i_E^*$（AGM拡大；外部 Grove 球体系 $\mathcal{S}_K$ 上の改訂の基盤） | 内包的条件化 $\mathcal{M}_E := \Pi_{i_E} i_E^*$（静的DEL公開告知・開位相閉包） |

---

### 原理2：豊穣化基底変換（Change of Enriching Base）による観測解像度の階層化

#### 命題 0.4（豊穣化基底変換の2-関手性と Doctrinal Adjunction、および観測解像度階層の誘導）
$\mathcal{V} = (\mathcal{V}_0, \otimes_{\mathcal{V}}, I_{\mathcal{V}})$ および $\mathcal{W} = (\mathcal{W}_0, \otimes_{\mathcal{W}}, I_{\mathcal{W}})$ を対称モノイダル圏とする。標準的な豊穣圏論（Eilenberg & Kelly 1966; Kelly 1974; Cruttwell 2008）により以下が成立する：

* **(A) 基底変換の擬 2-関手性**：任意の lax モノイダル関手 $F = (F, \phi, \phi_0): \mathcal{V} \to \mathcal{W}$ は、各 $\mathcal{V}$-豊穣圏 $\mathcal{A}$ の対象集合を保ちホム対象を $(F_*\mathcal{A})(x, y) := F(\mathcal{A}(x, y))$ と変換する基底変換擬 2-関手（厳密モノイダル環境では厳密 2-関手）$F_*: \mathcal{V}\text{-}\mathbf{Cat} \to \mathcal{W}\text{-}\mathbf{Cat}$ を誘導する。
* **(B) 基底変換 2-随伴の成立条件（Doctrinal Adjunction）**：随伴対 $L \dashv R: \mathcal{V} \leftrightarrows \mathcal{W}$ において、**左随伴 $L$ が強対称モノイダル関手であるとき**、右随伴 $R$ に lax 対称モノイダル構造が一意に誘導され、単位・余単位はモノイダル自然変換となり（Kelly 1974, §1.5）、誘導される基底変換関手の間に 2-圏的随伴（一般には擬 2-随伴）$L_* \dashv R_*: \mathcal{V}\text{-}\mathbf{Cat} \leftrightarrows \mathcal{W}\text{-}\mathbf{Cat}$ が成立する（Cruttwell 2008, Theorem 2.2.2）。特に第4章で用いる $\mathbf{2}$ や $\bar{\mathbb{R}}_+$ のような半順序モノイダル圏では厳密な 2-随伴となる。

基礎公理（公理 0.1）の内部構造および外部の局所計量ゲージ $\bar{\mathbb{R}}_+$ に応じた観測解像度の比較階層は、厳密に1-圏的豊穣化基底変換（上記(A)(B)）が適用される外部対称モノイダル基底 $\{\mathbf{2}, \mathbf{Set}, \bar{\mathbb{R}}_+\}$ と、内部位相・高次ホモトピー構造（$\Omega_j\text{-}\mathbf{Mod}$、$\infty\text{-}\mathbf{Grpd}$、$\mathrm{s}\infty\text{-}\mathbf{Grpd}$；高次豊穣化には Gepner–Haugseng 2015 等の別枠組みを要し、本体系では公理 0.1 の $(\infty, 1)$-構造および原理3の層化として扱う）を区別した上で、以下の5段階に組織化される：

1. **第1段階：$\mathcal{V} = \mathbf{2}$（前順序・部分対象束階層 — 第1章・第3章）**
   $(-1)$-切断（命題的切り詰め）により、ホム対象 $\mathcal{A}(x, y) \in \{0, 1\}$ は順序関係 $x \leq y$（外延的包摂・論理的含意）を表し、部分対象束 $\mathrm{Sub}(X)$ のHeyting代数構造を定める。
2. **第2段階：$\mathcal{V} = \mathbf{Set}$（離散1-圏・米田双対階層 — 第1章〜第3章）**
   $0$-切断により、$x$ から $y$ への規定の仕方（関数項・証明項の集合）$\mathbf{Con}(x, y)$ が区別され、米田埋め込み $y, z$ およびスライス圏 $\mathbf{Con}/X$ と余スライス圏 $X/\mathbf{Con}$ の双対性が定まる。
3. **第3段階：$\mathcal{V} = \bar{\mathbb{R}}_+$（Lawvere計量空間・連続勾配ゲージ — 第4章・第11章）**
   拡張非負実数半環 $\bar{\mathbb{R}}_+ = ([0, \infty], \geq, +, 0)$ 上の豊穣化により、概念間の関係は疑似距離（到達コスト・乖離度）$d(x, y) \in [0, \infty]$ として測定される。$\mathbf{2}$ との間の随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$（命題4.2）、Isbell共役、および1ステップ更新コストゲージ $c_X$ が導出される。
4. **第4段階：$\mathcal{V} = \Omega_j\text{-}\mathbf{Mod}$（局所真理値・様相トポス階層 — 第5章〜第8章）**
   部分対象分類子 $\Omega$ 上のLawvere–Tierney位相 $j: \Omega \to \Omega$ により、文脈依存の局所強制関係 $U \Vdash \varphi$（Kripke–Joyal意味論）、決定領域 $\mathrm{Dec}(\varphi)$、および幾何理論 $\mathbb{T}$ の分類トポス $\mathcal{E}[\mathbb{T}]$ が展開される。
5. **第5段階：$\mathcal{V} = \infty\text{-}\mathbf{Grpd}$ および $\mathrm{s}\infty\text{-}\mathbf{Grpd}$（高次ホモトピー・有向パス階層 — 第9章〜第10章）**
   基礎公理の高次ホム空間 $\mathrm{Map}_{\mathbf{Con}_\infty}(A, B)$ および単体的有向ホム型 $\mathrm{hom}_A(x, y)$（第9章定義 9.6）により、射の間の高次同値パス（証明の変形軌跡）と非対称な有向規定性が統合される。

---

### 原理3：Lawvere–Tierney位相 $j$ と層化関手 $\mathbf{a}_j$ による「概念結晶化と情報更新」の統一

> **備考 0.4-B（3 大統一原理による二元論の統合視座と観測解像度の相対性）**
> 原理 1（SAFT・Kan 拡張 $\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$）、原理 2（豊穣化基底変換）、および原理 3（Lawvere–Tierney 位相 $j$ と層化随伴 $\mathbf{a}_j \dashv i_j$）は、哲学史上でしばしば対立する二元論として扱われてきた諸対比（外延と内包、質と量、文脈限定と批判、局所整合性と大域的固定化）を、単一の概念宇宙における随伴・基底変換・局所化の相違として統一的に記述する視座を与える。特に原理 2 の豊穣化基底変換は、離散的・質的な区別（$\mathbf{2}$）と連続的・量的な差異勾配（$\bar{\mathbb{R}}_+$）や高次経路構造（$\infty\text{-}\mathbf{Grpd}$）の相違を、実体の種類の違いではなく観測解像度（ゲージ）の選択として整理する示唆を持つ。

#### 事実 0.5（様相位相と層化による部分トポス構成の統一）
トポス $\mathcal{E}$ 上の任意のLawvere–Tierney位相 $j: \Omega \to \Omega$ に対し、$j$-層の充満部分圏 $\mathrm{Sh}_j(\mathcal{E}) \hookrightarrow \mathcal{E}$ は再びトポスとなり、左完全な層化反射関手 $\mathbf{a}_j: \mathcal{E} \to \mathrm{Sh}_j(\mathcal{E})$（$\mathbf{a}_j \dashv i_j$）が存在する。
本体系における (1) **前層から大域切断（Kripkeの固定指示子）への結晶化（第1章）**、(2) **二重否定位相 $j_{\neg\neg}$ による局所的古典論理領域の抽出（第5章）**、(3) **新規証拠 $E \hookrightarrow X$ に伴う静的論理式の公開告知（開位相 $j_E$ による層化；第11章定理 11.4(1)）** は、すべてこの幾何学的射 $(\mathbf{a}_j \dashv i_j)$ の特殊化として統一される（なお、非単調な AGM 信念改訂は二重否定層上の外部 Grove 球体系 $\mathcal{S}_K$ を、ベイズ・Jeffrey 更新は外部可測空間圏 $\mathbf{Meas}$ 上の Giry モナド $\mathcal{G}$ をそれぞれ局所ゲージとしてこの制限構造に接続する：第11章定理 11.4(2)・定理 11.7、第12章定理 12.1(2)）。

---

<a id="toc-heading-6"></a>
## 0.4 基本構造の数学的規律（カテゴリー錯誤とサイズ問題の事前排除）

本体系の論理的無矛盾性を保つため、以下の3つの数学的規律を各章の証明における共通制約とする。

### 規律 0.6（規定射の単一定義とスライス／余スライスによる双対的分離）

1. 概念圏 $\mathbf{Con}$ における射 $f: A \to B$ は、一貫して**「対象（型）$A$ から対象（型）$B$ への規定射（Determination Morphism）」**（概念間においては被規定概念 $A$ から規定概念 $B$ への被規定射・外延的包摂・属性への射影、命題・型間においては前提 $A$ から結論 $B$ への正当化射・関数項）として単一に定義される。
2. 「外延的包摂（$A$ は $B$ の事例・十分条件である）」と「内包的規定（$B$ は $A$ の属性・必要条件である）」の双対性は、射 $f$ の定義を分裂させることによってではなく、対象 $X$ 上の**スライス圏 $\mathbf{Con}/X$（$X$ への射 $A \to X$ の圏＝外延的領域）**と**余スライス圏 $X/\mathbf{Con}$（$X$ からの射 $X \to B$ の圏＝内包的領域）**の双対性（米田埋め込み $y$ と余米田埋め込み $z$ による共変・反変自然変換の対）によって定式化される（第1章〜第3章）。

### 規律 0.7（スライス圏における基本随伴トリプルの向きと終対象非保存性）
対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、終対象への一意射 $!_X: X \to 1$ に沿った引き戻し関手を**文脈化関手（限定関手）** $F_X := !_X^* : \mathbf{Con} \to \mathbf{Con}/X, \, A \mapsto (A \times X \xrightarrow{\pi_2} X)$ と定義する。トポスの局所デカルト閉性により、$F_X$ は以下の**基本随伴トリプル**を形成する（第2章・第6章・第11章）：
$$\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall} \qquad \left( \Sigma_{!_X} \dashv !_X^* \dashv \Pi_{!_X} \right)$$

* 左随伴 $\mathcal{K}_X^{\exists} := \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}, \, (p: A \to X) \mapsto A$ を**外延的批判関手（外延的脱文脈化関手）**と呼ぶ。$\mathcal{K}_X^{\exists}$ はスライス圏の局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ を大域終対象 $1_{\mathbf{Con}}$ へ写さず、$\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ となる（**終対象非保存性＝局所的前提の相対化**）。
* 右随伴 $\mathcal{K}_X^{\forall} := \Pi_{!_X}: \mathbf{Con}/X \to \mathbf{Con}, \, (p: A \to X) \mapsto \Gamma_X(p)$ を**内包的必然化関手（内包的脱文脈化関手）**と呼ぶ。
* 合成 $T_X := \mathcal{K}_X^{\exists} \circ F_X = (- \times X)$（直積コモナド）と $\Box_X := \mathcal{K}_X^{\forall} \circ F_X = (-)^X$（指数モナド）は随伴対 $T_X \dashv \Box_X$ をなし、$T_X$-余代数 $(A, \alpha: A \to A \times X)$ の圏はスライス圏 $\mathbf{Con}/X$ と圏同値となる（第6章命題6.11）。

### 規律 0.8（累積的宇宙階層による階層的内部化とカテゴリー錯誤の排除）

1. **総体対象化における階層分離（第3章・第7章）**：圏全体あるいは宇宙 $\mathcal{U}_i$ 自体に対して同一階層で全べき対象や自己指数同型 $\mathbf{C}_i \simeq [\mathbf{C}_i, \mathbf{C}_i]$ を要求することによるサイズ背理（Russell–Cantor–Girard 型パラドックス）を回避するため、宇宙総体の対象化（$\mathbf{C}_i := \mathcal{U}_i$ および $\mathbf{EssCon}_i$）は累積的単価宇宙階層 $\mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ の一段上位の対象として定式化される。個別概念 $X : \mathcal{U}_i$ の外延的本質 $\Omega^{\Omega^X}$ は同一階層 $\mathcal{U}_i$ 内に水平に閉じる（第7章命題 7.2(3)・補題 7.17）。
2. **批判概念 $k_i$ と極限対象 $k_{\mathrm{lim}}$ の型構成の区別（第7章）**：批判作用の空間である批判概念 $k_i := \Sigma_{F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]} \mathrm{IsCrit}_i(F) : \mathcal{U}_{i+1}$ と、自己規定的対象族のホモトピー極限 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha : \mathcal{U}_i$ とを直接同一視するカテゴリー錯誤を排し、両者の関係は評価作用 $\mathrm{act}_i : k_i \times \mathbf{Ctx}_i \to \mathbf{Ctx}_i$ および非退化図式の正準射影が誘導する批判作用素によって接続される（第7章定理 7.20）。

---

<a id="toc-heading-7"></a>
## 0.5 算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$ と本体系の演繹的到達点・不完全性境界

### 定義 0.9（算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$ とPro-完備化境界 $\partial\mathbf{Th}$）

1. **算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$**：初等算術（自然数対象 $N$）を備えた $\Sigma^0_1$-健全（1-無矛盾）な有限提示理論（具体的には第9章定義 9.8 において、標準モデル $\mathbb{N}$ で真なる有限追加公理集合 $A_{\mathbb{T}}$ による $\mathrm{HA}$ の拡張提示 $(\mathrm{HA}, A_{\mathbb{T}})$ として正準化される）を対象とし、同一言語上の導出関係 $\mathbb{T} \vdash A_{\mathbb{S}}$（すなわち証明コードの原始再帰的翻訳を伴う逆向き構文解釈関手 $f^*: \mathcal{C}_{\mathbb{S}} \to \mathcal{C}_{\mathbb{T}}$ の存在を同値商化した一意な射 $f: \mathbb{T} \to \mathbb{S}$）を射とする小前順序圏（薄圏）を $\mathbf{Th}_{\mathrm{arith}}$ と定義する。基底理論であるHeyting算術 $\mathrm{HA} = (\mathrm{HA}, \varnothing)$ は $\mathbf{Th}_{\mathrm{arith}}$ の厳密な終対象 $1_{\mathrm{Th}}$ をなす。
2. **Pro-完備化と無限遠境界 $\partial\mathbf{Th}$**：$\mathbf{Th}_{\mathrm{arith}}$ からそのPro-圏（フィルター付き逆系極限の圏）への**定数Pro対象としての正準充満忠実埋め込み**を $i_{\mathrm{Th}}: \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ とおく。このとき、有限提示理論の本質的像の補領域を理論空間の**無限遠境界**として定義する：
   $$\partial\mathbf{Th} \;:=\; \mathrm{Ob}\big(\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})\big) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$$
   また、1段階自己反省拡張関手（哲学関手）$\mathrm{Philo}_0(\mathbb{T}) := \mathbb{T} + \mathrm{Con}(\mathbb{T})$ のPro-延長 $\mathrm{Philo} := \mathbf{Pro}(\mathrm{Philo}_0)$ が持つ終余代数（極限理念的理論）を $\mathrm{Verity} := \mathbb{T}_\infty$ と定義する（$\mathrm{Verity} \in \partial\mathbf{Th}$ となることは第9章定理9.12において証明される）。

---

### 命題 0.10（本体系の4つの演繹的帰結）
公理 0.1（基礎公理）から、以下の4つの構造的帰結が演繹される（第10章・第12章において総括証明を与える）：

1. **双対性の統合**：内包と外延、質と量、構文論と意味論、および限定（文脈化）と批判（脱文脈化）の双対性は、事実0.3（SAFTとKan拡張）および命題0.4（豊穣化基底変換）の特殊化として単一の普遍性図式から導出される。
2. **自己言及・普遍性パラドックスの4類型分離（相対的無矛盾性）**：
   * **Liar 型（命題の自己否定）**：非退化トポスの直観主義内部論理において、否定射 $\neg : \Omega \to \Omega$ は非空文脈上で不動点を持たず（$[\![p \leftrightarrow \neg p]\!] = 0_U$）、全射的コード化 $A \twoheadrightarrow \Omega^A$ の非存在自体が定理となる。高次宇宙 $\mathcal{U}_0$ 上では点ではなく非自明な $1$-ループ $\gamma_{\mathrm{liar}} \in \pi_1(\mathcal{U}_0, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$ として幾何学的に分離される（第5章・第10章）。
   * **Russell–Girard 型（無制限内包・宇宙の自己所属）**：累積的単価宇宙階層 $\mathcal{U}_i : \mathcal{U}_{i+1}$ による $\mathcal{U}_i \notin \mathcal{U}_i$ の保証、および個別概念 $X : \mathcal{U}_i$ と述語・作用空間 $[\mathcal{U}_i, \Omega], [\mathcal{U}_i, \mathcal{U}_i] : \mathcal{U}_{i+1}$ の型分離により、自己包括・自己所属による論理爆発が回避される（第3章・第7章・第10章）。
   * **Tarski 型（全域的真理述語）**：宇宙内部の批判概念 $k_i$・自己規定構造と、Pro-理論圏 $\mathbf{Th}_\infty$ の境界に配置される終余代数 $\mathrm{Verity} := \mathbb{T}_\infty \in \partial\mathbf{Th}$ を分離し、有限提示理論からの未達性（$\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$）を保持する（第7章・第9章・第10章）。
   * **直観主義的非決定性と部分射の切り分け**：$\mathbf{Con}_{\mathrm{geom}}$ では排中律が一般には成立しない（$\mathrm{Dec}(p) := [\![p \lor \neg p]\!] \neq 1_U$）が、$\neg\neg\mathrm{Dec}(p) = 1_U$ かつ非空文脈上で $\mathrm{Dec}(p) \neq 0_U$ である。「決定可能でないこと」と「決定可能領域が空であること」は区別され、部分射分類子 $\widetilde{\Omega}$ は矛盾命題の収容装置とは切り離される（第5章・第10章）。
3. **既存形式意味論・形式認識論の圏論的再定式化と外部ゲージ接続**：局所ゲージおよび外部構造（Grove 球体系 $\mathcal{S}_K$、Polish 空間、外部圏 $\mathbf{Meas}$ 上の Giry モナド $\mathcal{G}$ 等）を適切に付与するとき、Lambek–Scottの圏論的意味論、Montague意味論、AGM信念改訂、動的認識論理（DEL）、ベイズ確率更新、およびKantorovich–Rubinstein双対に基づく価値・効用理論は、基本随伴トリプル $\mathcal{K}_E^{\exists} \dashv F_E \dashv \mathcal{K}_E^{\forall}$ を中心とした枠組みに接続・定式化される（第11章）。
4. **理論更新自己関手（哲学関手）の終余代数への収束**：Pro-理論圏 $\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ 上の反射的批判拡張関手（哲学関手）$\mathrm{Philo} := \mathbf{Pro}(\mathrm{Philo}_0)$ は、終対象 $1_{\mathrm{Th}} = \mathrm{HA}$ からのAdámek逆極限鎖により一意な**終余代数** $(\mathbb{T}_\infty, \omega: \mathbb{T}_\infty \xrightarrow{\sim} \mathrm{Philo}(\mathbb{T}_\infty))$ を持つ（第9章定理9.11）。

### 命題 0.11（本体系の5つのメタ数学的境界・不完全性限界）
同時に、基礎公理（公理 0.1）は以下の5つの構造的限界（決定不可能境界）を定理として含む（第12章定理 12.4 と1対1に対応する）：

1. **基底サイト $(\mathcal{C}, J)$ および局所ゲージの選択に関するモデル相対性**：公理 0.1 は空間値層高次トポス $\mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ の一般構造を定めるが、特定の経験領域や初期文脈に対応する唯一のサイトや局所ゲージ（距離 $d$、球体系 $\mathcal{S}_K$、事前確率 $P$）を公理自身から演繹することはできない（また任意の非自明文脈 $X$ において $\mathcal{K}_X^\exists(1_{\mathbf{Con}/X}) = X \not\cong 1$ により絶対的無前提視点は否定される：第4章・第6章・第11章・第12章）。
2. **直観主義内部論理の非ブール性と決定領域の中間性**：非ブール文脈 $X \not\cong 0$ においては排中律成立部分対象 $\mathrm{Dec}(\varphi) = [\![\varphi \lor \neg\varphi]\!]$ が真の中間部分対象 $0_X < \mathrm{Dec}(\varphi) < 1_X$ をとり（かつ常に稠密 $\neg\neg\mathrm{Dec}(\varphi) = 1_X$）、自己否定不動点は $[\![p \leftrightarrow \neg p]\!] = 0_X$ として排除される（第5章定理 5.10・第10章定理 10.1）。
3. **大域的貼り合わせのコホモロジー障害**：局所的に無矛盾なモデル族が与えられても、アーベル群層バンド $L$ 上の Gerbe に対する 2 次障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ が消滅しない限り大域統合モデルは存在せず、基準大域モデル $M_0$ が存在する場合でも 1 次非アーベル Čech コホモロジー $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$ が非自明である限り大域モデルは同型を除いて一意に定まらない（第8章命題 8.10）。
4. **始代数と終余代数の正準比較射の非同型性（$\kappa_{F_A} \notin \mathrm{Iso}$；濃度条件のもとで $\mu F_A \not\cong \nu F_A$）**：多項式自己関手 $F_A(X) = 1 \amalg (A \times X)$（$A$ は大域要素を持つ）において、有限リストの始代数 $\mu F_A$ から無限ストリームを含む終余代数 $\nu F_A$ への正準比較射 $\kappa_{F_A}: \mu F_A \rightarrowtail \nu F_A$ は単射であるが同型とならない（第2章命題 2.15）。
5. **Gödel 不完全性による余代数射非存在とメタ宇宙の累積的外部性**：任意の有限提示算術理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は $\mathrm{Philo}_0$-余代数構造射を持たず終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ と同型になり得ず（かつ $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$：第9章定理 9.12・命題 9.14）、さらに Girard パラドックスにより任意の $i \in \mathbb{N}$ で $\mathcal{U}_i : \mathcal{U}_i$ は禁じられ、累積階層全体の余極限 $\varinjlim_{i < \omega} \mathcal{U}_i$ や任意の上位強到達不能基数 $\varepsilon > \sup_{i<\omega}\kappa_i^{\mathrm{univ}}$ に対応する上位単価宇宙 $\mathcal{U}_\varepsilon$ を対象化するには常にさらなる上位の強到達不能基数と外部宇宙を要請せざるを得ない（第9章・第10章・第12章）。

> **備考 0.5-B（「問い」の反復構造としての一般概念論）**
> 文脈化関手 $F_X$ による局所終対象 $1_{\mathbf{Con}/X}$ の措定は「特定の問い（問題設定・意味論的前提文脈 $X$）の設定」に対応し、外延的批判関手 $\mathcal{K}_X^\exists$ による脱文脈化は「問いそのものの前提を対象化・相対化する批判」に対応する。命題0.10(4)および命題0.11が示す 5 つのメタ数学的境界（基底相対性・非ブール性・コホモロジー障害・$\mu F \not\cong \nu F$・終余代数 $\mathbb{T}_\infty \in \partial\mathbf{Th}$ の未達性および宇宙外部性）は、一般概念論（GTC）が固定された完結体系ではなく、前提を批判的に脱文脈化し続ける反復構造の圏論的表現であることを示している（詳細は第12章定理12.4・備考12.4-B〜Dおよび系12.5・備考12.5-Bを参照）。

---

<a id="toc-heading-8"></a>
## 0.6 全13章の論理的依存関係と全体構成

本体系の全13章（第0章〜第12章）および付録（公理的用語辞書）が依拠する基礎公理、豊穣化基底 $\mathcal{V}$、中心となる随伴・Kan拡張、および示される主な定理・構造を以下の表0.2および図0.1に示す。

### 表 0.2：全13章および付録の公理・随伴・主定理一覧

| 章 | 章題 | 依拠構造と豊穣化基底 $\mathcal{V}$ | 対象トポス・圏階層 | 中心となる随伴・構成 | 主な定理・構造 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **第0章** | 序論：哲学的基礎原理・基礎公理と演繹体系 | 3原理 $P_1\text{–}P_3 \to$ 5要件 $C_1\text{–}C_5 \to$ 基礎公理（公理 0.1） | $\mathbf{Con}_\infty$ および $\tau_{\le 0}\mathbf{Con}_\infty \simeq \mathbf{Con}_{\mathrm{geom}}$ | SAFT / $\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$ / $\tau_{\le 0} \dashv i_0$ | 基礎公理からの基本トポス構造導出（定理 0.2）、規律 0.6–0.8、4つの演繹的帰結（命題 0.10） |
| **第1章** | 概念の圏 $\mathbf{Con}$ の公理的基礎とトポス構造 | $0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$<br>$\mathbf{2} \to \mathbf{Set}$ | $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$ | 層化随伴 $\mathbf{a} \dashv i$ | Giraud公理（G1–G8）、規定射の単一定義とスライス／余スライス双対、個物概念の層化と固定指示子 |
| **第2章** | 文脈・ファイブレーションと内包・外延の双対性 | $\mathbf{Con}_{\mathrm{geom}}$<br>$\mathbf{Set}$ | $\mathbf{Con}_{\mathrm{geom}} / X$ | $\Sigma_f \dashv f^* \dashv \Pi_f$<br>$\mathrm{Lan}_y \dashv y^*$, $z^* \dashv \mathrm{Ran}_z$ | 基本ファイブレーション、コエンド・エンド双対結節点方程式（密度公式）、始代数 $\mu F$ と終余代数 $\nu F$ の非同型性 |
| **第3章** | 類種的定義・述語化・本質の圏論化とCantor制約 | $\mathbf{Con}_{\mathrm{geom}}$ および宇宙階層 $\{\mathcal{U}_i\}$<br>$\mathbf{Set}$ | $\mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ | カリー化随伴 $(- \times X) \dashv (-)^X$ | 類種引き戻しと押し出し、$\mathrm{is}_B/\mathrm{has}_A$ 双対、Cantor制約と宇宙階層 $\mathcal{U}_i \to \mathcal{U}_{i+1}$ による階層的内部化、概念構成の範疇体系（4軸生成・階層独立性・完全性・一意性・完備化） |
| **第4章** | 質と量の双対性——Nerve–Realisation随伴とIsbell双対 | $\mathbf{Con}_{\mathrm{geom}}$ ＋ 局所計量ゲージ $\bar{\mathbb{R}}_+$ | $\bar{\mathbb{R}}_+$-$\mathbf{Prof}$ / $\mathbf{Con}_{\mathrm{geom}}$ | $\lvert - \rvert \dashv N$<br>$\tau_{<\infty} \dashv i_{12} \dashv \tau_0$<br>Isbell共役 $\mathcal{O} \dashv \mathrm{Spec}$ | 豊穣化基底変換 $\mathbf{2} \leftrightarrows \bar{\mathbb{R}}_+$、Nerveの可縮性アポリアと非退化距離、本質表現の関手的対応（命題4.8）、1ステップ更新コストゲージ $c_X$ |
| **第5章** | 内部論理・Kripke–Joyal意味論と排中律成立部分対象 | $\mathbf{Con}_{\mathrm{geom}}$<br>$\Omega_j\text{-}\mathbf{Mod}$ | $\mathrm{Sh}_j(\mathbf{Con}_{\mathrm{geom}})$ | 部分トポス反射 $\mathbf{a}_j \dashv i_j$ | Lawvere–Tierney位相 $j$、Kripke–Joyal強制意味論、排中律成立部分対象 $\mathrm{Dec}(\varphi)$ の非零性・二重否定稠密性、否定不動点の非存在 |
| **第6章** | 批判関手・状態遷移余代数と意味の随伴構造 | $\mathbf{Con}_{\mathrm{geom}}$<br>$\mathbf{Set}$ / 内部圏 | $\mathbf{Con}_{\mathrm{geom}} / X \leftrightarrows \mathbf{Con}_{\mathrm{geom}}$ | $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$<br>（$\Sigma_{!_X} \dashv !_X^* \dashv \Pi_{!_X}$） | 外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性による前提相対化（定理6.4）、積コモナド余代数同値と指数モナド非同値（命題6.11）、更新軌道非周期性（定理6.15） |
| **第7章** | 概念概念・批判概念 $k$・自己規定性と境界未達性の峻別 | 基礎公理（$\mathbf{Con}_\infty$ と $\{\mathcal{U}_i\}$）<br>$\infty\text{-}\mathbf{Grpd}$ | 単価宇宙階層 $\mathcal{U}_0 \hookrightarrow \mathcal{U}_1 \hookrightarrow \cdots$ | 依存和・ホモトピー極限・Lawvereの対偶 | $\mathbf{C}_i, \mathbf{EssCon}_i$ の非退化な存在と水平閉包性（命題7.2）、批判概念 $k_i$ と階層整合的自己批判（定理7.5, 7.7）、形式的閉包条件と正当性4類型・批判手続き（定義7.9–命題7.16）、極限核 $k_{\mathrm{lim}}$ と $k_i$ の3者関係（定理7.19, 7.20）、宇宙内実在性と境界未達性の峻別（命題7.22） |
| **第8章** | 分類トポス・理論空間の位相幾何学と非アーベルコホモロジー障害 | $\mathbf{Con}_{\mathrm{geom}}, \mathbf{Con}_\infty$<br>幾何論理・スタック | 分類トポス $\mathcal{E}[\mathbb{T}]$ | 幾何学的射 $f_X^* \dashv f_{X*}$ | 分類トポス定理、普遍モデル $U_{\mathbb{T}}$ の引き戻しによる局所世界表現の復元、理論空間の非 $T_1$ 位相とコホモロジー障害（アーベルバンド $H^2$ と非アーベル $\check{H}^1$） |
| **第9章** | 単価高次トポス・哲学関手 $\mathrm{Philo}$ と終余代数 $\mathrm{Verity}$ | 基礎公理（$\mathbf{Con}_\infty$）と $\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$<br>$\infty\text{-}\mathbf{Grpd} \to \mathrm{s}\infty\text{-}\mathbf{Grpd}$ | $(\infty, 1)$-トポス $\mathbf{Con}_\infty$<br>$\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ | $\tau_{\leq 0} \dashv i_0$<br>終余代数 $\omega: \mathbb{T}_\infty \xrightarrow{\sim} \mathrm{Philo}(\mathbb{T}_\infty)$ | Rezk有向ホム型、Pro-延長哲学関手 $\mathrm{Philo}$ の逆鎖極限保存と終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$、未達性と1段階空ファイバー $\mathrm{Gap}_1$ |
| **第10章** | 論理的パラドックスの4類型分離・標準モデルと有効降下理論 | 基礎公理（$\mathbf{Con}_\infty$ と $\{\mathcal{U}_i\}$） | $\mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ および $\mathbf{Th}_\infty$ | $\Sigma_f \dashv f^* \dashv \Pi_f$（Beck条件） | Liar・Russell–Girard・Tarski・直観主義的非決定性の4類型分離定理（定理10.4）、$\mathbf{Con}_\infty, \mathbf{Con}_{\mathrm{geom}}, \mathbf{Th}_\infty$ の標準モデル（命題10.6）、有効降下定理（定理10.8） |
| **第11章** | 一般概念論の応用——圏論的意味論および形式認識論の圏論的再定式化と外部ゲージ接続 | $\mathbf{Con}_{\mathrm{geom}}$ ＋ 局所ゲージ（$\mathcal{S}_K, P, c$） | $\mathbf{Con}_{\mathrm{geom}}$ ＋ Giryモナド $\mathcal{G}$ | $\mathcal{K}_E^{\exists} \dashv F_E \dashv \mathcal{K}_E^{\forall}$ | 圏論的意味論、AGM信念改訂（Grove球体系）、DEL公開告知とFitch限界、Kantorovich双対との接続、Giryモナド上のベイズ更新、発話行為の随伴極性 |
| **第12章** | 結論——一般概念論の公理的総括・不完全性境界と今後の課題 | 基礎公理のメタ数学的総括 | 全トポス・Pro圏階層 | 全随伴系の可換図式 | 基礎公理からの演繹総括（定理12.1）、概念探求の3領域構造（定理12.2）、5つのメタ数学的不完全性・限界境界（定理12.4）、哲学の不可能性定理（系12.5） |
| **付録** | 一般概念論（GTC）公理的用語辞書 | — | — | — | 主要概念・記号・関手の数学的定義と哲学的対応（備考B参照先）の索引 |

---

### 図 0.1：3原理・5要件・基礎公理から全13章・付録への演繹的依存関係グラフ

```mermaid
graph TD
    P["哲学的3原理 (P1-P3)<br/>P1: 単純性 / P2: 被規定性 / P3: 批判可能性"]
    C["表現論の5独立要件 (C1-C5)<br/>C1: 有向被規定と双対 / C2: 文脈と脱文脈化随伴 / C3: 自己対象化 / C4: 高次差異 / C5: 非完結性"]
    A["第0章：基礎公理（公理 0.1）<br/>累積的単価宇宙階層 {U_i} を備えた非退化 (∞, 1)-トポス Con_∞<br/>（導出：0-切断層トポス Con_geom ≃ τ_≤0 Con_∞、基本随伴トリプル）"]

    Ch1["第1章：外延的層トポス Con_geom<br/>(Giraud公理 / 規定射 / 層化 a ⊣ i / 固定指示子)"]
    Ch2["第2章：ファイブレーションと内包・外延双対<br/>(Σ_f ⊣ f* ⊣ Π_f / 双対結節点方程式 / κ_{F_A} ∉ Iso)"]
    Ch3["第3章：類種的定義・述語化・本質とCantor制約<br/>(カリー化 / is-has双対 / 宇宙階層による内部化 / 概念生成4軸)"]
    
    Ch4["第4章：質と量の双対性 (+ 局所ゲージ R_+)<br/>(|-| ⊣ N / τ_<∞ ⊣ i_12 ⊣ τ_0 / Isbell双対 / 更新コストゲージ c_X)"]
    Ch5["第5章：内部論理・Kripke-Joyal意味論と排中律成立部分対象<br/>(Lawvere-Tierney位相 j / 決定領域 Dec(φ) と非ブール性)"]
    Ch6["第6章：批判関手とスライス圏の代数<br/>(K_X^∃ ⊣ F_X ⊣ K_X^∀ / 終対象非保存 / T_X-余代数同値)"]
    
    Ch7["第7章：概念概念・批判概念 k・自己規定性<br/>(C_i, EssCon_i / 批判概念 k_i と階層整合的自己批判 / 形式的閉包・正当性4類型 / 極限核 k_lim / 宇宙内実在性と境界未達性の峻別)"]
    Ch8["第8章：分類トポス E[T] と幾何論理<br/>(普遍モデル U_T / 局所世界表現 / 非アーベル障害 H^2, H^1)"]
    
    Ch9["第9章：単価高次トポス Con_∞ と哲学関手 Philo<br/>(0-切断 τ_≤0 / Rezk有向ホム型 / 終余代数 Verity = T_∞ ∈ ∂Th)"]
    Ch10["第10章：パラドックスの4類型分離と有効降下<br/>(Liar / Russell-Girard / Tarski / 直観主義的非決定性 / 標準モデル)"]
    Ch11["第11章：圏論的意味論と形式認識論の圏論的再定式化 (+ 局所ゲージ)<br/>(AGM・DEL・Kantorovich価値双対・Giryモナドベイズ更新)"]
    
    Ch12["第12章：公理的総括と5つの不完全性境界の画定"]
    Ch13["付録：一般概念論（GTC）公理的用語辞書"]
    Th["独立枝：算術的理論圏 Th_arith と Philo_0<br/>(第0章定義 0.9 / 第9章定義 9.8–定理 9.12)"]

    P --> C
    C --> A
    A --> Ch1
    A --> Ch7
    A --> Ch9
    A --> Th
    Ch1 --> Ch2
    Ch1 --> Ch3
    Ch2 --> Ch3
    Ch2 --> Ch4
    Ch3 --> Ch4
    Th --> Ch4
    Ch2 --> Ch5
    Ch2 --> Ch6
    Th --> Ch6
    Ch3 --> Ch7
    Ch5 --> Ch7
    Ch6 --> Ch7
    Ch2 --> Ch8
    Ch5 --> Ch8
    Th --> Ch8
    Ch4 --> Ch9
    Ch6 --> Ch9
    Ch7 --> Ch9
    Ch8 --> Ch9
    Th --> Ch9
    Ch5 --> Ch10
    Ch7 --> Ch10
    Ch9 --> Ch10
    Ch4 --> Ch11
    Ch5 --> Ch11
    Ch6 --> Ch11
    Ch7 --> Ch11
    Ch8 --> Ch11
    Ch9 --> Ch12
    Ch10 --> Ch12
    Ch11 --> Ch12
    Ch12 --> Ch13
```

---

<a id="toc-heading-9"></a>
# 第1章：概念の圏 $\mathbf{Con}$ の公理的基礎とトポス構造

本章では、第0章の基礎公理（公理 0.1）のもとで、高次トポス $\mathbf{Con}_\infty$ の $0$-切断部分圏（定理 0.2(2)）として導出される外延的・幾何学的層トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty \simeq \mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ の内部構造を定式化する。なお、本章に掲げる公理 1.1・公理 1.9（G1〜G4）・公理 1.11（G5〜G8）はいずれも公理 0.1 から定理 0.2(2) 経由で演繹される性質であり、ここでは $0$-切断 1-トポス水準（第1〜6章・第8章・第11章）を独立して読解・検証できるようにするための等価な公理的特徴づけとして明示的に整理するものである。以下、第1章から第6章および第8章・第11章において、特に断りのない限り単に**概念の圏** $\mathbf{Con}$ と記すときは $\mathbf{Con} := \mathbf{Con}_{\mathrm{geom}}$ を指すものとする。

---

<a id="toc-heading-10"></a>
## 1.1 外延的・幾何学的層トポス $\mathbf{Con}$ の基礎構造データ

### 公理 1.1（概念の圏 $\mathbf{Con}$ の基礎構造データ）

外延的・幾何学的概念の圏 $\mathbf{Con} := \mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty$ は、外部 Grothendieck 宇宙階層 $\mathbb{V}_{\kappa_{\mathrm{site}}} \in \mathbb{V}_{\kappa_0^{\mathrm{univ}}} \in \cdots \in \mathbb{V}_\lambda$ のもとで以下の構造データ組を備える $\mathbb{V}_\lambda$-局所小な圏（Locally Small Category；以下本章では特記なき限り「小」とは $\mathbb{V}_\lambda$-小を、サイトのサイズには $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小を指す）である：

$$
\mathfrak{D}_{\mathbf{Con}}^{(1)} \;:=\; \left( \mathbf{Con}, \, (\mathcal{C}, J), \, i_{\mathcal{C}}, \, \mathcal{G}, \, \Omega, \, \top, \, N \right)
$$

1. **対象と射の形式的ラベル**：
   $\mathbf{Con}$ の対象 $A, B, X \in \mathrm{Ob}(\mathbf{Con})$ を**概念（Concept）**（または**型 / Type**）と呼び、射 $f \in \mathrm{Hom}_{\mathbf{Con}}(A, B)$（$f: A \to B$ と記す）を $A$ から $B$ への**規定射（Determination Morphism）**と呼ぶ。

2. **基本サイトと層の圏**：
   $\mathcal{C}$ は基本文脈（プローブ）がなす $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小 1-圏であり、$J$ は $\mathcal{C}$ 上のGrothendieck位相である。$\mathbf{Con}$ はサイト $(\mathcal{C}, J)$ 上の $\mathbb{V}_\lambda$-値層の圏 $\mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ と圏同値（$\mathbf{Con} \simeq \mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$）であり、米田埋め込み $y_{\mathcal{C}}: \mathcal{C} \hookrightarrow \widehat{\mathcal{C}} := [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}_{\mathbb{V}_\lambda}]$ と層化関手 $\mathbf{a}: \widehat{\mathcal{C}} \to \mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ の合成による稠密関手 $i_{\mathcal{C}} := \mathbf{a} \circ y_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$ を備える。

3. **小生成元集合（Separating Family）**：
   対象の小さな部分集合 $\mathcal{G} = \{i_{\mathcal{C}}(U) \mid U \in \mathrm{Ob}(\mathcal{C})\} \subset \mathrm{Ob}(\mathbf{Con})$ が存在し、任意の異なる平行射 $f, g: A \rightrightarrows B$（$f \neq g$）に対して、ある $G \in \mathcal{G}$ および射 $x: G \to A$ が存在して $f \circ x \neq g \circ x$ を満たす。

4. **部分対象分類子と非退化性**：
   部分対象分類子 $\Omega \in \mathrm{Ob}(\mathbf{Con})$ および真理射 $\top: 1 \rightarrowtail \Omega$ が存在し、始対象 $0$ と終対象 $1$ は同型ではない（$0 \not\cong 1$：非退化性）。

5. **自然数対象（Natural Numbers Object; NNO）**：
   対象 $N \in \mathrm{Ob}(\mathbf{Con})$ と射の対 $1 \xrightarrow{0} N \xrightarrow{s} N$ が存在し、任意の図式 $1 \xrightarrow{q} X \xrightarrow{f} X$ に対して $u \circ 0 = q$ かつ $u \circ s = f \circ u$ を満たす射 $u: N \to X$ が一意に存在する（Lawvereの自然数対象公理；なお Grothendieck トポスにおいては G5–G6 より $N \cong \coprod_{n \in \mathbb{N}} 1$ として導出される）。

> **備考 1.1-B（対象的単一性と関係的構造の等価性・非退化性）**
> 1. **対象的単一性と関係的構造の等価表現**：伝統的な形而上学では、孤立して自存する「実体（対象）」とそれに付随する「関係」とが切り離されたり、いずれか一方のみが根源的と見なされたりすることがある。これに対し公理1.1(2)(3)は、概念を単一の対象 $A$ として捉える視点（$P_1$）と、探求文脈（プローブ $\mathcal{C}$）および小生成元集合 $\mathcal{G}$ に対する規定射の整合的な族（層）として捉える視点（$P_2$）とが、層トポス同値 $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ と米田の補題を通じて同一構造の異なる表現として等価に対応することを定式化している。
> 2. **自明主義（Trivialism）の排除と反復可能性**：公理1.1(4)の非退化性（$0 \not\cong 1$）は、矛盾（$0$）と恒真（$1$）が一致してあらゆる言明が同時に真かつ偽となる状態（自明主義）を退け、有意味な推論が成立するための最小限の論理的条件を定めている。また公理1.1(5)の自然数対象 $N$ は、同じ規則を次の段階へ反復適用する再帰的構成を概念空間の基底において保証する。

---

<a id="toc-heading-11"></a>
## 1.2 規定射の単一定義とスライス／余スライスによる双対的分離

### 定義 1.2（規定射の単一定義）

圏 $\mathbf{Con}$ における射 $f: A \to B$ は、一貫して**対象（型）$A$ から対象（型）$B$ への規定射**（Curry–Howard–Lambek対応における型 $A$ から型 $B$ への関数項、あるいはファイバー構造における $A$ から基底 $B$ への射影射）として単一に定義される。

### 定義 1.3（外延的文脈圏と内包的規定圏）

任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、以下の2つの圏および埋め込み関手を定義する：

1. **外延的文脈圏（スライス圏 / Slice Category）$\mathbf{Con}/X$**：
   対象を $X$ を終域とする射 $p: A \to X$、射 $h: (A, p) \to (A', p')$ を $p' \circ h = p$ を満たす $\mathbf{Con}$ の射 $h: A \to A'$ とする圏である。反変ホム関手による**米田埋め込み（Yoneda Embedding）**
   $$
   y \;:\; \mathbf{Con} \;\hookrightarrow\; [\mathbf{Con}^{\mathrm{op}}, \mathbf{Set}], \qquad X \longmapsto \mathrm{Hom}_{\mathbf{Con}}(-, X)
   $$
   は、対象 $X$ にその上へのスライス射の族を対応させる。

2. **内包的規定圏（余スライス圏 / Coslice Category）$X/\mathbf{Con}$**：
   対象を $X$ を始域とする射 $q: X \to B$、射 $k: (B, q) \to (B', q')$ を $k \circ q = q'$ を満たす $\mathbf{Con}$ の射 $k: B \to B'$ とする圏である。共変ホム関手による**余米田埋め込み（Co-Yoneda Embedding）**
   $$
   z \;:\; \mathbf{Con} \;\hookrightarrow\; [\mathbf{Con}, \mathbf{Set}]^{\mathrm{op}}, \qquad X \longmapsto \mathrm{Hom}_{\mathbf{Con}}(X, -)
   $$
   は、対象 $X$ にそこからの余スライス射の族を対応させる。

### 命題 1.4（外延的包摂方向と内包的規定方向の反変双対性）

単一の規定射 $f: A \to B$ は、スライス圏と余スライス圏において以下の互いに双対な関手および自然変換を同時に誘導する：

1. **外延的（共変）方向**：
   $f \in \mathrm{Ob}(\mathbf{Con}/B)$ は、後合成（依存和）によって共変関手
   $$
   \Sigma_f \;:\; \mathbf{Con}/A \longrightarrow \mathbf{Con}/B, \qquad (u: C \to A) \longmapsto (f \circ u: C \to B)
   $$
   および米田自然変換 $y(f): \mathrm{Hom}_{\mathbf{Con}}(-, A) \Rightarrow \mathrm{Hom}_{\mathbf{Con}}(-, B)$ を誘導する。

2. **内包的（反変）方向**：
   $f \in \mathrm{Ob}(A/\mathbf{Con})$ は、前合成によって余スライス間の制限関手
   $$
   f^*_{\mathrm{coslice}} \;:\; B/\mathbf{Con} \longrightarrow A/\mathbf{Con}, \qquad (v: B \to D) \longmapsto (v \circ f: A \to D)
   $$
   および余米田自然変換 $z(f): \mathrm{Hom}_{\mathbf{Con}}(B, -) \Rightarrow \mathrm{Hom}_{\mathbf{Con}}(A, -)$ を誘導する。

**証明**：米田の補題により、任意の $A, B \in \mathrm{Ob}(\mathbf{Con})$ に対して以下の自然全単射が成立する：
$$
\mathrm{Nat}\left(\mathrm{Hom}_{\mathbf{Con}}(-, A), \, \mathrm{Hom}_{\mathbf{Con}}(-, B)\right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A, B) \;\cong\; \mathrm{Nat}\left(\mathrm{Hom}_{\mathbf{Con}}(B, -), \, \mathrm{Hom}_{\mathbf{Con}}(A, -)\right)
$$
左辺の自然変換 $y(f)$ は任意の対象 $C$ に対して $\mathrm{Hom}(C, A) \to \mathrm{Hom}(C, B)$（共変方向）を定め、右辺の自然変換 $z(f)$ は任意の対象 $D$ に対して $\mathrm{Hom}(B, D) \to \mathrm{Hom}(A, D)$（反変方向）を定める。$\square$

### 系 1.5（大域要素による無前提正当化の包摂と射空間の非薄圏性）
外延的・幾何学的層トポス $\mathbf{Con}$ における規定射の体系は、以下の2つの構造的性質を満たす：

1. **相対的規定による大域的成立（真理性）の包摂**：
   任意の対象 $A \in \mathrm{Ob}(\mathbf{Con})$ に対し、終対象 $1_{\mathbf{Con}}$ を始域とする射（大域要素 / 大域切断）
   $$s \in \mathrm{Hom}_{\mathbf{Con}}(1_{\mathbf{Con}}, \, A) \;=\; \Gamma(A)$$
   が存在することは、一般の対象間規定射 $f \in \mathrm{Hom}_{\mathbf{Con}}(X, A)$ において前提文脈を極小の無内容対象 $X = 1_{\mathbf{Con}}$ に特殊化した極限ケースとして一意に表現される。特に命題（部分終対象 $P \rightarrowtail 1_{\mathbf{Con}}$）において大域要素 $1_{\mathbf{Con}} \to P$ が存在することは、$P \cong 1_{\mathbf{Con}}$（大域的恒真）と同値である。
2. **射空間の多重性（Proof-Relevance / 非薄圏性）**：
   概念トポス $\mathbf{Con}$ は、部分終対象間の包含を除き一般には薄圏（thin category / 前順序圏）ではない。すなわち、同一の始域 $A$ と終域 $B$ の間に相異なる複数の規定射
   $$f, \, g \;\in\; \mathrm{Hom}_{\mathbf{Con}}(A, B) \qquad (f \neq g)$$
   が存在し得る。各射はスライス圏 $\mathbf{Con}/B$ において相異なるファイバー構造（根拠・導出経路）を定義する。

**証明**：(1) 終対象 $1_{\mathbf{Con}}$ の普遍性により、任意の $X$ から $A$ への規定射 $f: X \to A$ のうち大域要素 $s: 1_{\mathbf{Con}} \to A$ を経由して $f = s \circ !_X$ と分解されるものが、文脈 $X$ の特殊性に依存しない無前提の規定（大域的成立）を与える。(2) 公理G3・G4および公理1.1(5)の自然数対象 $N$ の存在により、例えば $\mathrm{Hom}_{\mathbf{Con}}(1, \Omega)$ や $\mathrm{Hom}_{\mathbf{Con}}(N, N)$ は複数の相異なる射を含み、Hom集合は単元集合に縮退しない。$\square$

> **備考 1.4-B（正当化のネットワークによる「真偽」の包摂と非・薄圏性）**
> 1. **「真であること」の「正当化」への包摂**：伝統的論理学（ポル・ロワイヤル論理学）における「外延と内包の反比例則」——例えば規定射 $f: \mathrm{Human} \to \mathrm{Animal}$ において、外延としては人間が動物に包摂される（$y(f): \mathrm{Hom}(-, \mathrm{Human}) \Rightarrow \mathrm{Hom}(-, \mathrm{Animal})$）一方、内包としては動物が持つすべての規定（例：$\mathrm{Animal} \to \mathrm{Mortal}$）が人間に引き継がれ人間の内包の方が豊かになる（$z(f): \mathrm{Hom}(\mathrm{Animal}, -) \Rightarrow \mathrm{Hom}(\mathrm{Human}, -)$）という双対性——は、単一の射 $f$ に対する $y$ と $z$ の反変双対性として定式化される。さらに系1.5(1)が示す通り、「言明 $A$ が無条件に真である」という事態は、一般の概念間の正当化関係 $X \to A$ の始域を終対象 $1_{\mathbf{Con}}$ にとった極限ケース $s: 1_{\mathbf{Con}} \to A$ として、正当化のネットワークの内部に包摂される。
> 2. **非・薄圏性（証明関連性）と多様な正当化ルート**：古典的な命題論理の順序構造（薄圏）では、$A$ から $B$ への推論は「導出可能か否か（射が高々1つか0か）」しか問わず、いかなる根拠・文脈によって導かれたかというプロセス（Proof-Relevance）が捨象される。これに対し非・薄圏である $\mathbf{Con}$ の Hom 集合 $\mathrm{Hom}_{\mathbf{Con}}(A, B)$ は、同一の始域 $A$ と終域 $B$ の間に複数の相異なる正当化経路（根拠・導出過程）を同時に保持し、さらにそれらが文脈（サイト $\mathcal{C}$ の被覆と制限射）に応じてどのように変化するかを層（Sheaf）として記述する。
> 3. **概念間の「被規定射」と命題間の「正当化射」の読み分けと「規定」という単一術語の規約**：単一の正準ラベル「規定射（Determination Morphism）」$f: A \to B$ は、対象の種別と観測の向きに応じて2つの機能的側面を示す。概念間では $A$ が上位・基底枠組み $B$ によって輪郭づけられる**被規定射**（順読み：「$A$ は $B$ に規定される」、逆読み：「$B$ が $A$ を規定する」；例：$\mathrm{Human} \to \mathrm{Animal}$）として読まれ、命題・言明間では前提（根拠）$A$ が結論 $B$ を根拠づける**正当化射（導出射）**（$A \vdash B$）として読まれる。現代分析形而上学の基礎づけ（*Grounding*）、言語学の前提（*Presupposition*）、型理論の依存性（*Dependency*）はそれぞれ特定側面に特化した術語であるが、ドイツ古典哲学の「規定（*Bestimmung*）」に由来する単一術語を規約的に固定することで、意味論的「規定されること」と認識論的「正当化すること」が圏論的には同一のホム集合 $\mathrm{is}_B(A) = \mathrm{Hom}_{\mathbf{Con}}(A, B) = \mathrm{has}_A(B)$（第3章命題3.6）に対する2つの関手的側面——終域 $B$ 側への外延的包摂・共変自然変換 $y(f)$ と、始域 $A$ 側への内包的伝播・反変自然変換 $z(f)$（命題1.4）——として統一的に表現される。

### 命題 1.6（多項関係のファイブレーション定式化・対称転置および薄圏切断）
概念対象 $A_1, \dots, A_n \in \mathrm{Ob}(\mathbf{Con})$ の直積 $P := A_1 \times \cdots \times A_n$ 上の $n$ 項関係は、対象間の直接の往復射ではなく、スライス圏 $\mathbf{Con}/P$ の対象（構造射／ファイブレーション）$p_R: E \to P$ として定式化される。このとき以下が成立する：

1. **像分解（$(-1)$-切断）による薄圏層への縮約とファイバーの証明関連性**：
   トポスにおけるエピ–モノ分解 $p_R = m_R \circ e_R$（$E \xrightarrow{e_R} R \xrightarrow{m_R} P$）により、$p_R$ は部分対象束 $\mathrm{Sub}(P)$ の元 $m_R: R \rightarrowtail P$ を一意に定め、公理G4により特性射 $\chi_R: P \to \Omega$ と一対一に対応する。モノ射に制限された部分対象圏 $\mathrm{Sub}(P)$ は前順序圏（薄圏：命題1.10）をなす一方、縮約前の一般のスライス圏 $\mathbf{Con}/P$ は一般に薄圏ではなく、各一般化要素 $u: U \to P$ に沿う引き戻しファイバー $u^*E = U \times_P E \to U$ が関係の成立根拠・導出データの多重性（Proof-Relevance）を保持する。
2. **対称同型による転置と対称交差**：
   2項関係 $p_R: E \to A \times B$ に対し、直積の成分を入れ替える対称同型射 $\sigma := \langle \pi_2, \pi_1 \rangle: B \times A \xrightarrow{\sim} A \times B$ に沿う引き戻し $\sigma^*(p_R) \in \mathrm{Ob}(\mathbf{Con}/(B \times A))$ が逆関係（転置）を与え、像部分対象の水準では特性射の合成 $\chi_{\sigma^* R} = \chi_R \circ \sigma: B \times A \to \Omega$ に対応する。特に $A = B$ のとき、ファイバー積 $E_{\mathrm{sym}} := E \times_{A \times A} \sigma^*(E) \to A \times A$（像水準では $R \cap \sigma^*(R) \rightarrowtail A \times A$、不変条件 $\chi_R \circ \sigma = \chi_R$）が対称的（相互的）関係を与える（第3章命題3.13(2)）。
3. **往復射の非同型性と薄圏限定での反対称性**：
   非薄圏 $\mathbf{Con}$ においては、2対象 $A, B$ 間に往復の規定射 $f: A \to B$ と $g: B \to A$ が同時に存在しても、$g \circ f = \mathrm{id}_A$ かつ $f \circ g = \mathrm{id}_B$ を満たさない限り $A \cong B$ とはならない。反対称律（相互包含からの同型）が成立するのは、共通基底 $D$ の部分対象束 $\mathrm{Sub}(D)$（薄圏）におけるモノ射の包含関係に制限された場合に限られる。

**証明**：(1) トポスは正規圏であるため、任意の射 $p_R: E \to P$ は核対のコイコライザを介して同型を除き一意にエピ射 $e_R: E \twoheadrightarrow R$ とモノ射 $m_R: R \rightarrowtail P$ へ分解される。公理G4より $\mathrm{Sub}(P) \cong \mathrm{Hom}_{\mathbf{Con}}(P, \Omega)$ であり、$\mathrm{Sub}(P)$ は命題1.10により半順序（薄圏）をなす。一方、自然数対象 $N$ に対する自明束 $\pi_2: N \times P \to P$ は（$P \not\cong 0$ のとき）複数の相異なる自己射（例えば $\mathrm{id}_N \times \mathrm{id}_P$ と $s \times \mathrm{id}_P$）を持つため、$\mathbf{Con}/P$ は一般に薄圏ではない。(2) 引き戻しの普遍性と公理G4の特性射の一意性より、$\sigma^*(m_R)$ は $\chi_R \circ \sigma$ の引き戻しとして特徴づけられる。$A = B$ のとき $E_{\mathrm{sym}} = E \times_{A \times A} \sigma^*(E)$ は $p_R$ がモノ射 $m_R$ であれば $\mathrm{Sub}(A \times A)$ における交わり $R \land \sigma^*(R)$ に一致する。(3) 非退化性 $0 \not\cong 1$ のもとで $N$ と $1 \amalg 1$ の間には定数射による往復射が存在するが同型ではない。他方、$\mathrm{Sub}(D)$ においてモノ射 $m_A: A \rightarrowtail D, \, m_B: B \rightarrowtail D$ が $m_A = m_B \circ h$ および $m_B = m_A \circ k$ を満たすならば、$m_A \circ (k \circ h) = m_A \circ \mathrm{id}_A$ および $m_B \circ (h \circ k) = m_B \circ \mathrm{id}_B$ より、モノ射の左消約律によって $k \circ h = \mathrm{id}_A$ かつ $h \circ k = \mathrm{id}_B$、すなわち $A \cong B$ が従う。$\square$

> **備考 1.6-B（多項関係における往復射の回避と証明関連的ファイバー）**
> 「$A$ が $B$ を食べる」「$A$ と $B$ が見つめ合う」といった多変数述語を、単項の規定射の延長として $A \rightleftarrows B$ の往復射で表現しようとすると、全域的な単項依存と部分的な多対多関係が混同され、とくに部分対象束（薄圏）レベルでは相互包含が同型 $A \cong B$ へと潰れる。命題1.6は、多項関係を直積対象 $A \times B$ 上のスライス対象（ファイブレーション）$p_R: E \to A \times B$ へと持ち上げることで、能動・受動の反転を対称同型 $\sigma$ による引き戻しとして、相互関係を対称交差として無矛盾に表現できることを示している。さらに、単なるモノ射 $m_R: R \rightarrowtail A \times B$（特性射 $\chi_R: A \times B \to \Omega$）への像分解は真偽のみを残す薄圏 $\mathrm{Sub}(A \times B)$ を与えるのに対し、一般のスライス対象 $p_R: E \to A \times B$ を保持することで、各組 $(a, b)$ 上のファイバーに関係の成立根拠・証拠空間という厚み（Proof-Relevance）が維持される。

---

<a id="toc-heading-12"></a>
## 1.3 個物概念の平坦化（帰属関係と包摂関係の統合）

### 定義 1.7（大域要素と個物概念）

対象 $A \in \mathrm{Ob}(\mathbf{Con})$ に対し、終対象 $1$ からの射 $a: 1 \to A$ を $A$ の**大域要素（Global Element / 大域切断）**と呼ぶ。大域要素 $a: 1 \to A$ の像分解（Image Factorization）によって得られる部分対象を $X_a := \mathrm{Im}(a) \rightarrowtail A$ と記し、これを大域要素 $a$ に対応する**個物概念（Individual Concept）**と定義する。

### 命題 1.8（帰属関係と包摂関係の圏論的平坦化）

終対象 $1$ からの任意の射 $a: 1 \to A$ は分裂モノ射（Split Monomorphism）であり、したがってモノ射 $a: 1 \rightarrowtail A$ である。このとき、個物概念 $X_a$ は終対象 $1$ と正準に同型（$X_a \cong 1$）であり、大域要素 $a \in \mathrm{Hom}_{\mathbf{Con}}(1, A)$ は、部分対象束 $\mathrm{Sub}(A)$ における「終対象 $1$ に同型な部分対象（点部分対象）」の同型類
$$
m_a \;:\; X_a \;\rightarrowtail\; A \qquad (X_a \cong 1)
$$
と一対一に対応する。さらに、規定射 $f: A \to B$ による大域要素の像は、射の合成 $f \circ m_a: X_a \to B$ に一致する。

**証明**：終対象 $1$ の普遍性により、一意射 $!_A: A \to 1$ に対して $!_A \circ a = \mathrm{id}_1$ が成立する。左逆射を持つ射はモノ射であるため、$a: 1 \rightarrowtail A$ はモノ射である。トポスにおけるモノ射の像分解はそれ自身と同型であるから、$X_a = \mathrm{Im}(a) \cong 1$ となり、モノ射 $m_a: X_a \rightarrowtail A$ を定める。$\square$

> **備考 1.8-B（「個物」と「普遍」の統一的扱い）**
> アリストテレスの『範疇論』における「第1実体（ソクラテスのような個物：主語にしかならず述語にならないもの）」と「第2実体（人間・動物のような種・類）」の区別、およびフレーゲ＝ラッセル以降の現代論理学における「要素帰属（$a \in A$）とクラス包摂（$A \subseteq B$）の型区別」では、個物と概念が別の階層に置かれる。これに対し命題1.8は、個物の指示（$a: 1 \to A$）もまた終対象（$1$）から対象 $A$ を規定する極小の部分概念（$m_a: X_a \rightarrowtail A$）として表され、「ソクラテスが人間である（帰属）」と「人間が動物である（包摂）」がともに規定射の合成 $f \circ m_a$ という単一の圏論的構造上で統一的に扱われ得ることを示している。
> この構造は、すべての真なる述語が主語概念に含まれる（述語内在説）とするライプニッツの「完全個体概念（*notio completa*）」と類比的に対応する（対象 $X_a \cong 1$ 単体ではなく、埋め込み $m_a$ とそこからの合成族 $\{f \circ m_a\}$ の総体が個体の規定を担う）。ただし、一般のトポス $\mathbf{Con}$ では非空対象であっても大域要素 $1 \to A$ が存在するとは限らず、また内部論理が直観主義論理であるため、ライプニッツ的な意味での排中律による全述語の完全決定性や、他者との関係から孤立した実体的モナド性は仮定されない。

---

<a id="toc-heading-13"></a>
## 1.4 初等トポス・Grothendieckトポスの公理系とGiraudの定理

### 公理 1.9（初等トポス公理系：G1〜G4）

圏 $\mathbf{Con}$ は自然数対象 $N$ を持つ初等トポス（Elementary Topos）であり、以下の4条件 G1〜G4 を満たす：

* **（G1：有限完備性 / Finite Completeness）**：
  $\mathbf{Con}$ はすべての有限極限（終対象 $1$、2項直積 $X \times Y$、任意の射の対 $f: X \to Z, \, g: Y \to Z$ に沿った引き戻し $X \times_Z Y$、および平行射のイコライザー $\mathrm{Eq}(f, g) \rightarrowtail X$）を持つ。

* **（G2：有限余完備性 / Finite Cocompleteness）**：
  $\mathbf{Con}$ はすべての有限余極限（始対象 $0$、2項余積 $X \amalg Y$、押し出し $X \amalg_Z Y$、およびコイコライザー $\mathrm{Coeq}(f, g)$）を持つ（初等トポスにおいては G1, G3, G4 から定理として導出される：Mikkelsen 1976）。

* **（G3：デカルト閉性 / Cartesian Closedness）**：
  任意の対象 $X, Y \in \mathrm{Ob}(\mathbf{Con})$ に対し、**指数対象（Exponential Object）** $Y^X \in \mathrm{Ob}(\mathbf{Con})$ と**評価射（Evaluation Morphism）** $\mathrm{ev}_{X,Y}: Y^X \times X \to Y$ が存在し、任意の対象 $Z$ に対して以下の全単射が $Z, Y$ について自然に成立する（$(- \times X) \dashv (-)^X$）：
  $$
  \mathrm{Hom}_{\mathbf{Con}}(Z \times X, Y) \;\xrightarrow{\;\sim\;}\; \mathrm{Hom}_{\mathbf{Con}}(Z, Y^X), \qquad g \longmapsto \ulcorner g \urcorner
  $$

* **（G4：部分対象分類子 / Subobject Classifier）**：
  部分対象分類子 $\Omega \in \mathrm{Ob}(\mathbf{Con})$ と真理射 $\top: 1 \rightarrowtail \Omega$ が存在し、任意のモノ射 $m: A \rightarrowtail X$ に対して、以下の図式を引き戻し（Pullback）とする**特性射（Characteristic Morphism）** $\chi_A: X \to \Omega$ が一意に存在する：
  $$
  \begin{array}{ccc}
  A & \xrightarrow{\;!_A\;} & 1 \\
  m \downarrow \phantom{m} & \lrcorner & \phantom{\top} \downarrow \top \\
  X & \xrightarrow[\;\chi_A\;]{} & \Omega
  \end{array}
  $$
  これにより、対象 $X$ の部分対象の同型類集合 $\mathrm{Sub}(X)$ とホム集合の間に自然全単射が成立する：
  $$
  \mathrm{Sub}(X) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(X, \Omega)
  $$

### 命題 1.10（豊穣化基底の第1段階 $\mathcal{V} = \mathbf{2}$ と部分対象束の完備Heyting代数構造）

任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、その部分対象集合 $\mathrm{Sub}(X) \cong \mathrm{Hom}_{\mathbf{Con}}(X, \Omega)$ は、包含関係によって前順序圏（真理値モノイダル圏 $\mathbf{2} = \{\bot \le \top\}$ 上の豊穣圏）をなし、完備Heyting代数（Complete Heyting Algebra / Frame）の構造を持つ。特に、論理結合子 $\top, \bot, \land, \lor, \Rightarrow, \neg$ は $\Omega$ 上の内部代数射として一意に定義される。

**証明**：$\mathrm{Sub}(X)$ における最大元 $1_X$ は恒等射 $\mathrm{id}_X: X \to X$、最小元 $0_X$ は始対象からの一意モノ射 $0 \rightarrowtail X$、交わり $A \land B$ は引き戻し $A \times_X B \rightarrowtail X$、結び $A \lor B$ は余積からの射の像分解 $\mathrm{Im}(A \amalg B \to X) \rightarrowtail X$ によって与えられる。また、トポスの局所デカルト閉性（第2章事実2.3）により、包含 $m_A: A \rightarrowtail X$ に沿った引き戻し $m_A^*: \mathrm{Sub}(X) \to \mathrm{Sub}(A)$ は右随伴 $\Pi_{m_A}$ を持ち、Heyting含意 $(A \Rightarrow B) := \Pi_{m_A}(m_A^*(B))$ および擬補元（直観主義否定）$\neg A := (A \Rightarrow 0_X)$ が一意に定まる（さらに公理1.11のG5・G6より任意の小族 $\{A_i\}$ の結び $\bigvee_i A_i = \mathrm{Im}(\coprod_i A_i \to X)$ および無限分配律が成立し、完備Heyting代数となる）。$\square$

### 公理 1.11（Grothendieckトポス公理系：Giraudの公理 G5〜G8）

外延的・幾何学的概念の圏 $\mathbf{Con} = \mathbf{Con}_{\mathrm{geom}}$ は、初等トポス公理 G1〜G4 に加え、以下のGiraudの4条件 G5〜G8 を満たすGrothendieckトポスである：

* **（G5：小完備性および小余完備性）**：
  $\mathbf{Con}$ はすべての $\mathbb{V}_\lambda$-小極限およびすべての $\mathbb{V}_\lambda$-小余極限を持つ。

* **（G6：余積の互いに素性と引き戻し普遍性）**：
  任意の $\mathbb{V}_\lambda$-小族 $\{A_i\}_{i \in I}$ に対し、余積 $\coprod_{i \in I} A_i$ の入射 $\iota_i: A_i \to \coprod A_k$ はすべてモノ射であり、$i \neq j$ のとき引き戻し $A_i \times_{\coprod A_k} A_j \cong 0$（互いに素 / disjoint）となる。また、任意の射 $f: X \to Y$ に沿った引き戻し関手 $f^*$ はすべての $\mathbb{V}_\lambda$-小余極限を保存する（余極限の引き戻し普遍性）。

* **（G7：同値関係の有効性とエピ射の正則性 / Exactness）**：
  $\mathbf{Con}$ におけるすべての内部同値関係 $R \rightarrowtail X \times X$ は有効（Effective）であり（そのコイコライザー $q: X \twoheadrightarrow X/R$ の核対 $X \times_{X/R} X$ に同型）、かつすべてのエピ射 $e: X \twoheadrightarrow Y$ は正則エピ射（その核対 $\mathrm{Ker}(e) = X \times_Y X \rightrightarrows X$ のコイコライザー）である。

* **（G8：小生成元集合の存在）**：
  公理1.1(3)で定めた $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小生成元集合 $\mathcal{G} \subset \mathrm{Ob}(\mathbf{Con})$ が存在する。

### 事実 1.12（Giraudの定理と層化随伴 $\mathbf{a} \dashv i$：Mac Lane–Moerdijk 1992）

$\mathbb{V}_\lambda$-局所小な圏 $\mathbf{Con}$ が公理1.11（G5〜G8、これより初等トポス公理G1〜G4も従う）を満たすための必要十分条件は、ある $\mathbb{V}_\lambda$-小（特に本体系では $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小）1-サイト $(\mathcal{C}, J)$ が存在し、$\mathbf{Con}$ が $(\mathcal{C}, J)$ 上の層の圏 $\mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ と圏同値になることである：

$$
\mathbf{Con} \;\simeq\; \mathrm{Sh}(\mathcal{C}, J) \;\hookrightarrow\; \widehat{\mathcal{C}} \;:=\; [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}]
$$

さらに、包含関手 $i: \mathrm{Sh}(\mathcal{C}, J) \hookrightarrow \widehat{\mathcal{C}}$ はすべての小極限を保存し、有限極限およびすべての小余極限を保存する左随伴、すなわち**層化関手（Sheafification Functor）** $\mathbf{a}: \widehat{\mathcal{C}} \to \mathrm{Sh}(\mathcal{C}, J)$ を持つ：

$$
\mathbf{a} \;\dashv\; i \;:\; \mathrm{Sh}(\mathcal{C}, J) \;\stackrel{\longrightarrow}{\longleftarrow}\; \widehat{\mathcal{C}}
$$

> **備考 1.12-B（構成的認識における直観主義論理と整合的対象の総合）**
> 1. **思考の基礎論理としての直観主義**：公理1.9および命題1.10が示す通り、概念の「共通部分の抽出（引き戻し）」「統合（押し出し）」「関係の対象化（指数）」「述語化（部分対象分類子）」という基本的な操作のみから導かれる内部論理は、排中律を前提とする古典論理ではなく、構成的な直観主義論理（完備Heyting代数）である。未検証の領域にあらかじめ真偽の2値を割り振る古典的2値論理は、追加の仮定（二重否定の消去）を伴う特殊な場合として位置づけられる。
> 2. **局所的断片から整合的対象への総合（層条件と層化随伴）**：Giraudの公理（公理1.11）および事実1.12の層化随伴 $\mathbf{a} \dashv i$ は、サイト $(\mathcal{C}, J)$ によって「何が正当な文脈被覆であるか（位相 $J$）」を定めた上で、各局所文脈 $U \in \mathcal{C}$ における断片データ（前層 $\widehat{\mathcal{C}}$）のうち、被覆 $\{U_\alpha \to U\} \in J(U)$ の重複領域上で互いに一致する局所切断族を一意の大域切断へと貼り合わせる（分離・貼り合わせの反射 $\mathbf{a}$ によって層 $\mathrm{Sh}(\mathcal{C}, J)$ へ結晶化させる）機構を与える。ここで構成される統一的対象は、あくまで選択された位相（整合性基準）$J$ に相対的な構造である。

---

<a id="toc-heading-14"></a>
## 1.5 Lawvere–Tierney位相と部分トポスの3者同値

### 定義 1.13（Lawvere–Tierney位相 / 局所様相閉包作用素）

トポス $\mathbf{Con}$ におけるLawvere–Tierney位相（Lawvere–Tierney Topology）とは、部分対象分類子上の自己射 $j: \Omega \to \Omega$ であって、以下の3条件を満たすものである：

1. **真理の保存（単位律）**：$j \circ \top = \top$
2. **べき等律**：$j \circ j = j$
3. **連言（積）の保存**：$j \circ \land = \land \circ (j \times j)$

任意の対象 $X$ の部分対象 $m: A \rightarrowtail X$（特性射 $\chi_A: X \to \Omega$）に対し、合成 $j \circ \chi_A: X \to \Omega$ が分類する部分対象 $\overline{A}^j \rightarrowtail X$ を $A$ の **$j$-閉包（$j$-Closure）** と呼ぶ。特に $\overline{A}^j = 1_X$（すなわち $j \circ \chi_A = \top \circ !_X$）を満たすモノ射 $m: A \rightarrowtail X$ を **$j$-稠密（$j$-Dense）** と呼ぶ。

### 定義 1.14（$j$-層と部分トポス）

対象 $F \in \mathrm{Ob}(\mathbf{Con})$ が **$j$-層（$j$-Sheaf）** であるとは、任意の $j$-稠密なモノ射 $m: A \rightarrowtail X$ に対して、前合成による制限写像
$$
m^* \;=\; (- \circ m) \;:\; \mathrm{Hom}_{\mathbf{Con}}(X, F) \;\xrightarrow{\;\sim\;}\; \mathrm{Hom}_{\mathbf{Con}}(A, F)
$$
が全単射となる（任意の局所射 $f: A \to F$ が一意な大域射 $\tilde{f}: X \to F$ へと拡張される）ことをいう。$\mathbf{Con}$ 内の $j$-層全体がなす充満部分圏を $\mathrm{Sh}_j(\mathbf{Con})$ と記す。

### 事実 1.15（位相・普遍閉包作用素・部分トポスの3者同値定理：Johnstone 2002, A4.4）

任意の初等トポス（またはGrothendieckトポス）$\mathbf{Con}$ において、以下の3つの構造の間には一対一対応が存在し、(1)と(2)の間は順序を保ち（$j_1 \le j_2 \iff c_1 \le c_2$）、これらと(3)の包含順序の間は順序を反転する（$j_1 \le j_2 \iff \mathrm{Sh}_{j_2}(\mathbf{Con}) \subseteq \mathrm{Sh}_{j_1}(\mathbf{Con})$）：

1. $\Omega$ 上のLawvere–Tierney位相 $j: \Omega \to \Omega$。
2. 各対象 $X$ の部分対象束 $\mathrm{Sub}(X)$ 上の引き戻し安定な普遍閉包作用素族 $c_X: \mathrm{Sub}(X) \to \mathrm{Sub}(X)$（$A \le c_X(A)$, $c_X(c_X(A)) = c_X(A)$, $c_X(A \land B) = c_X(A) \land c_X(B)$）。
3. $\mathbf{Con}$ の**部分トポス（Subtopos）**、すなわち包含関手 $i_j: \mathcal{E}' \hookrightarrow \mathbf{Con}$ が有限極限を保存する左随伴（層化関手 $\mathbf{a}_j: \mathbf{Con} \to \mathcal{E}'$）を持つような左完全反射的充満部分圏 $\mathcal{E}' = \mathrm{Sh}_j(\mathbf{Con})$。

> **備考 1.15-B（パラダイムにおける「真理基準」と「実在の範囲」の同時決定）**
> 事実1.15の3者同値定理は、認識論的基準（位相 $j$）と存在論的範囲（$j$-層）の相関を定式化している。ある言説文脈が、どのような手続き・証拠をもって「実質的に真とみなすか（$j$-稠密）」という閉包基準（Lawvere–Tierney位相 $j: \Omega \to \Omega$）をひとつ採用すると、それに対応して「その基準のもとで同一性を保つ対象（$j$-層）」のみからなる部分トポス $\mathrm{Sh}_j(\mathbf{Con})$ が一意に決定される。すなわち、採用される位相 $j$ に応じて、そこで対象として認められる概念の範囲は相対的に定まる。この「真理基準と対象領域の同時決定」という構造は、クワインの「存在論的相対性」やパトナムの「内在的実在論」が提起した問題圏に対し、位相的基準に対する存在論の相対性という観点から一つの構造的示唆を与える。

---

<a id="toc-heading-15"></a>
## 1.6 層化関手による大域切断と局所整合族の対応

### 定義 1.16（前層的整合性・層条件・大域切断の3段階）

サイト $(\mathcal{C}, J)$ 上の前層圏 $\widehat{\mathcal{C}} = [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}]$ と層トポス $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ において、対象および切断の構造は以下の3段階に区分される：

1. **前層的整合性（Presheaf Functoriality）**：
   反変関手 $P: \mathcal{C}^{\mathrm{op}} \to \mathbf{Set}$ として、各基本文脈 $U \in \mathrm{Ob}(\mathcal{C})$ 上の集合 $P(U)$ と、射 $f: V \to U$ に沿った制限写像 $P(f): P(U) \to P(V), \, s \mapsto s|_f$ が関手条件（$s|_{\mathrm{id}_U} = s, \, (s|_f)|_g = s|_{f \circ g}$）を満たす状態。

2. **大域的層条件（Sheaf Gluing Condition）**：
   前層 $P \in \mathrm{Ob}(\widehat{\mathcal{C}})$ が、位相 $J$ の任意の被覆篩 $S = \{f_k: U_k \to U\}_{k \in K} \in J(U)$ と、交差上で整合する任意の局所切断族 $\{s_k \in P(U_k)\}_{k \in K}$（任意の共通精緻化 $W \xrightarrow{g} U_k, \, W \xrightarrow{h} U_l$ に対して $s_k|_g = s_l|_h$）に対し、$s|_{f_k} = s_k$（$\forall k \in K$）を満たす貼り合わせ切断 $s \in P(U)$ を**一意に**持つ状態。

3. **不変大域切断（Global Section）**：
   層 $D \in \mathrm{Ob}(\mathbf{Con})$ に対し、大域終対象 $1_{\mathbf{Con}}$ からの大域要素 $a: 1_{\mathbf{Con}} \rightarrowtail D$（その像である個物概念 $X_a = \mathrm{Im}(a) \cong 1_{\mathbf{Con}}$）が定まり、任意の文脈 $U \in \mathrm{Ob}(\mathcal{C})$ と移行射 $f: V \to U$ に対して $D(f)(a_U) = a_V$ を満たす単一要素族 $(a_U)_{U \in \mathrm{Ob}(\mathcal{C})}$ を与える状態。

### 命題 1.17（層化関手 $\mathbf{a} \dashv i$ の普遍性と大域切断の特性射表示）

サイト $(\mathcal{C}, J)$ 上の層トポス $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ において、以下が成立する：

1. **層化の普遍性**：
   任意の前層 $P \in \mathrm{Ob}(\widehat{\mathcal{C}})$ に対し、層化関手 $\mathbf{a}: \widehat{\mathcal{C}} \to \mathbf{Con}$ の単位射 $\eta_P: P \to i(\mathbf{a}(P))$ は、$P$ から任意の層 $F \in \mathrm{Ob}(\mathbf{Con})$ への射 $g: P \to i(F)$ を一意な層射 $\tilde{g}: \mathbf{a}(P) \to F$（$i(\tilde{g}) \circ \eta_P = g$）へと分解する普遍射である。

2. **大域切断と特性述語射の引き戻し同値**：
   層 $D \in \mathrm{Ob}(\mathbf{Con})$ において、大域切断 $a: 1_{\mathbf{Con}} \rightarrowtail D$（すなわち $\varprojlim_{U \in \mathcal{C}^{\mathrm{op}}} D(U)$ の元）を与えることは、以下の引き戻し図式を満たす特性述語射 $\chi_a: D \to \Omega$（その引き戻し部分対象 $X_a := D \times_\Omega 1_{\mathbf{Con}}$ が終対象 $1_{\mathbf{Con}}$ と同型となるもの）を与えることと一対一に対応する：
   $$
   \begin{array}{ccc}
   X_a \cong 1_{\mathbf{Con}} & \xrightarrow{\;\mathrm{id}_1\;} & 1_{\mathbf{Con}} \\
   a \downarrow \phantom{a} & \lrcorner & \phantom{\top} \downarrow \top \\
   D & \xrightarrow[\;\chi_a\;]{} & \Omega
   \end{array}
   $$

**証明**：
(1) は事実1.12の随伴関係 $\mathrm{Hom}_{\mathbf{Con}}(\mathbf{a}(P), F) \cong \mathrm{Hom}_{\widehat{\mathcal{C}}}(P, i(F))$ の普遍性そのものである。
(2) 層トポス $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ において、終対象 $1_{\mathbf{Con}}$ はすべての $U \in \mathrm{Ob}(\mathcal{C})$ に対して $1_{\mathbf{Con}}(U) = \{*\}$ を割り当てる定数層である。したがって大域切断 $a \in \mathrm{Hom}_{\mathbf{Con}}(1_{\mathbf{Con}}, D) \cong \varprojlim_{U \in \mathcal{C}^{\mathrm{op}}} D(U)$ は、すべての移行射 $f: V \to U$ に対して $D(f)(a_U) = a_V$ を満たす整合的切断族 $(a_U)_{U \in \mathcal{C}}$ と一致する。命題1.8により $a: 1_{\mathbf{Con}} \rightarrowtail D$ はモノ射であり、公理1.9（G4）によってその像 $X_a = \mathrm{Im}(a) \cong 1_{\mathbf{Con}}$ は特性射 $\chi_a: D \to \Omega$ の引き戻しとして一意に特徴づけられる。$\square$

> **備考 1.17-A（層化に伴う局所情報の縮約）**
> 命題1.17(1)の層化関手 $\mathbf{a}: \widehat{\mathcal{C}} \to \mathrm{Sh}(\mathcal{C}, J)$ において、単位射 $\eta_P: P \to i\mathbf{a}(P)$ は前層 $P$ が分離前層（separated presheaf）でない限りモノ射ではない。すなわち、前層 $P(U)$ において互いに異なっていた2つの局所要素 $s, t \in P(U)$（$s \neq t$）であっても、ある被覆 $\{f_k: U_k \to U\} \in J(U)$ 上ですべて $s|_{f_k} = t|_{f_k}$ となるならば、層化後の対象 $\mathbf{a}(P)(U)$ においては $\eta_P(s) = \eta_P(t)$ として同一視（縮約）される。また、大域切断 $a: 1_{\mathbf{Con}} \to D$ は一般の層 $D$ に対して常に存在するとは限らない（大域切断の存在障害については第8章命題8.10の非アーベルコホモロジーで扱う）。
>

> **備考 1.17-B（概念定立の2段階と大域切断の特性射表示）**
> 1. **仮説的定立から整合的統一への移行**：個別の文脈 $U$ ごとに暫定的にデータを構成する段階が「前層 $P \in \widehat{\mathcal{C}}$」に対応し、異なる視点・文脈間の交差（被覆篩 $J(U)$）において整合する切断を貼り合わせるプロセスが「層化関手 $\mathbf{a}: \widehat{\mathcal{C}} \to \mathrm{Sh}(\mathcal{C}, J)$」に対応する。
> 2. **大域的個体指示と特性述語射の同値**：命題1.17(2)の引き戻し図式は、すべての移行射のもとで不変に保たれる大域切断 $a: 1_{\mathbf{Con}} \rightarrowtail D$（$\varprojlim_{U \in \mathcal{C}^{\mathrm{op}}} D(U)$ の元）を与えることと、引き戻しが大域終対象 $1_{\mathbf{Con}}$ と同型になる特性述語射 $\chi_a: D \to \Omega$ を与えることとの数学的同値性を示している。偶有的な性質を表す一般の述語 $\psi: D \to \Omega$（その引き戻し $[\![\psi]\!]$ は文脈ごとに変動し $1_{\mathbf{Con}}$ と同型にならない）とは異なり、$\chi_a$ はあらゆる文脈 $U$ にわたって不変な要素を特徴づける表現形式である。この同値性は、単称名辞を述語へと書き換えるクワイン的な外延的述語化と、文脈（可能世界）を横断して同一対象を指示するクリプキ的な固定指示子（Rigid Designator）との対比に対する圏論的示唆を与える。

---

<a id="toc-heading-16"></a>
## 1.7 特殊随伴関手定理（SAFT）と射・関手の3つの分類軸

### 補題 1.18（Grothendieckトポスの余整礎性・双対余整礎性および小余生成元集合）

Grothendieckトポス $\mathbf{Con}$ は $\mathbb{V}_\lambda$-余整礎的（well-powered）かつ $\mathbb{V}_\lambda$-双対余整礎的（co-well-powered）であり、さらに $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余生成元集合 $\mathcal{G}_{\mathrm{cogen}} := \{\Omega^G \mid G \in \mathcal{G}\}$ を持つ。すなわち、任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、その部分対象の同型類集合 $\mathrm{Sub}(X)$ および商対象（エピ射の同型類）の集合 $\mathrm{Quot}(X)$ はともに $\mathbb{V}_\lambda$-小集合であり、任意の異なる平行射 $f \neq g: A \rightrightarrows B$ に対しある $C \in \mathcal{G}_{\mathrm{cogen}}$ と射 $h: B \to C$ が存在して $h \circ f \neq h \circ g$ を満たす。

**証明**：$\mathbf{Con}$ は $\mathbb{V}_\lambda$-局所小であるため、ホム集合 $\mathrm{Hom}_{\mathbf{Con}}(X, \Omega)$ は $\mathbb{V}_\lambda$-小集合である。公理1.9（G4）より $\mathrm{Sub}(X) \cong \mathrm{Hom}_{\mathbf{Con}}(X, \Omega)$ であるから $\mathrm{Sub}(X)$ は $\mathbb{V}_\lambda$-小集合である。また、公理1.11（G7）の正則エピ性（あるいは初等トポス公理 G1–G4 の正則性）により、任意のエピ射 $e: X \twoheadrightarrow Y$ はその核対 $\mathrm{Ker}(e) = X \times_Y X \rightarrowtail X \times X$ のコイコライザーとして同型を除き一意に復元される。したがって $\mathrm{Quot}(X)$ は $\mathrm{Sub}(X \times X)$ の部分集合と単射的に対応し、$\mathbb{V}_\lambda$-小集合となる。
次に小余生成元集合を示す。任意の $f \neq g: A \rightrightarrows B$ に対し、$\mathbb{V}_{\kappa_{\mathrm{site}}}$-小生成元集合 $\mathcal{G}$（公理1.1(3) / G8）よりある $G \in \mathcal{G}$ と $x: G \to A$ が存在して $f \circ x \neq g \circ x$ となる。グラフ射 $\Gamma_{f \circ x} := \langle \mathrm{id}_G, f \circ x \rangle: G \to G \times B$ は $\pi_1 \circ \Gamma_{f \circ x} = \mathrm{id}_G$ より分裂モノ射であり、公理 G4 により一意な特性射 $\chi: G \times B \to \Omega$ に対応する。その指数転置を $h := \ulcorner \chi \urcorner: B \to \Omega^G$（公理 G3）とおく。もし $h \circ f = h \circ g$ ならば $h \circ f \circ x = h \circ g \circ x$ であり、転置に戻して対角射 $\Delta_G: G \to G \times G$ を前合成すれば $\chi \circ \langle \mathrm{id}_G, f \circ x \rangle = \chi \circ \langle \mathrm{id}_G, g \circ x \rangle$ を得る。左辺は $\top: 1 \to \Omega$ を経由するため、引き戻しの普遍性より $\langle \mathrm{id}_G, g \circ x \rangle$ は $\Gamma_{f \circ x}$ を経由して分解され、第1射影と第2射影の比較から $g \circ x = f \circ x$ となり矛盾する。よって $h \circ f \neq h \circ g$ であり、$\mathcal{G}_{\mathrm{cogen}} = \{\Omega^G \mid G \in \mathcal{G}\}$ は $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余生成元集合をなす。$\square$

### 命題 1.19（GrothendieckトポスにおけるSAFTの成立）

$\mathcal{E}_1, \mathcal{E}_2$ をGrothendieckトポス（例えば $\mathbf{Con}$ またはその任意のスライス圏 $\mathbf{Con}/X$）とする。このとき、第0章事実0.3（Freydの特殊随伴関手定理）の前提条件はすべて満たされ、以下が成立する：

1. 関手 $R: \mathcal{E}_1 \to \mathcal{E}_2$ がすべての小極限を保存するならば、$R$ は左随伴関手 $L: \mathcal{E}_2 \to \mathcal{E}_1$（$L \dashv R$）を持つ。
2. 関手 $L: \mathcal{E}_2 \to \mathcal{E}_1$ がすべての小余極限を保存するならば、$L$ は右随伴関手 $R: \mathcal{E}_1 \to \mathcal{E}_2$（$L \dashv R$）を持つ。

**証明**：公理1.11および補題1.18により、Grothendieckトポス $\mathcal{E}_1, \mathcal{E}_2$ は小完備・小余完備・局所小であり、小生成元集合 $\mathcal{G}$ と小余生成元集合 $\mathcal{G}_{\mathrm{cogen}} = \{\Omega^G \mid G \in \mathcal{G}\}$ を持ち、かつ余整礎的・双対余整礎的である。したがってFreydのSAFTおよびその双対（第0章事実0.3）が直接適用される。$\square$

### 表 1.1：概念圏 $\mathbf{Con}$ における射・関手の基本分類体系

本章の公理系（G1〜G8）および命題1.19から導かれる射および関手の基本分類を以下の表に総括する。

| 分類軸 | 数学的構造 | 記号・図式 | 依拠する公理・命題 | 概念論的・論理学的対応（備考B参照） | 
| :--- | :--- | :--- | :--- | :--- | 
| **I. 射の圏論的性質**  *(Properties of Morphisms)* | **モノ射** (Monomorphism) | $m: A \rightarrowtail B$ | 任意の圏の定義 | **外延的包摂・部分概念化**（差異を保った埋め込み） | 
|  | **エピ射** (Epimorphism) | $e: A \twoheadrightarrow B$ | 任意の圏の定義 / G7 | **商化・抽象化**（同値関係による局所的差異の縮約） | 
|  | **同型射** (Isomorphism) | $f: A \xrightarrow{\sim} B$ | トポスの均衡性 (Balanced) | **外延・内包の一致**（構造的同一性） | 
| **II. 普遍的構成による射**  *(Universal Constructions)* | **引き戻し射** (Pullback) | $\pi_1: X \times_Z Y \to X$ | 公理 G1（有限完備性） | **類種的限定・文脈化・問いの解空間抽出** | 
|  | **押し出し射** (Pushout) | $\iota_1: X \to X \amalg_Z Y$ | 公理 G2（有限余完備性） | **概念的拡張・総合・共通核による貼り合わせ** | 
|  | **指数カリー化射** (Exponential) | $\ulcorner f \urcorner: 1 \to Y^X$ | 公理 G3（デカルト閉性） | **規定関係・述語の対象化（概念化）** | 
|  | **特性射** (Characteristic) | $\chi_A: X \to \Omega$ | 公理 G4（部分対象分類子） | **述語化・内包的判定規則** | 
|  | **Lawvere–Tierney位相** | $j: \Omega \to \Omega$ | 事実 1.15（内部位相） | **様相閉包作用素・被覆基準** | 
| **III. 関手の構造保存性**  *(Functorial Preservation)* | **小極限保存関手** (Right Adjoint) | $R(\varprojlim D_i) \cong \varprojlim R(D_i)$ | 公理 G5, G8 + 命題 1.19 | **内包的制約保存・必然化・右Kan拡張** $\mathrm{Ran}$ | 
|  | **小余極限保存関手** (Left Adjoint) | $L(\varinjlim D_i) \cong \varinjlim L(D_i)$ | 公理 G5, G6 + 命題 1.19 | **外延的自由生成・批判（脱文脈化）・左Kan拡張** $\mathrm{Lan}$ | 
|  | **左完全反射関手** (Lex Reflector) | $\mathbf{a}_j: \mathbf{Con} \to \mathrm{Sh}_j(\mathbf{Con})$ | 事実 1.12, 事実 1.15 | **層化による概念結晶化・大域的整合化** |

### 表 1.2：一般概念論における概念間・命題間の射および高次変換の5区分体系

| 階層 | 射・変換の類型 | 圏論的・トポス論的定式化 | 概念論的・意味論的機能（備考B対応） | 対応章節 |
| :--- | :--- | :--- | :--- | :--- |
| **第1種** | **構成的・依存的導出射**<br>（Proof-Relevant Terms） | 規定射 $f: A \to B$、モノ射 $A \rightarrowtail B$、エピ射 $A \twoheadrightarrow B$、依存射 $s: \Sigma_A B \to C$ | 具体的な推論手続き・証明項（Witness）、特殊化・包含、抽象化・商化 | 第1.2節・第2.1節 |
| **第2種** | **随伴・領域横断翻訳射**<br>（Adjunction Morphisms） | 基本随伴 $\Sigma_f \dashv f^* \dashv \Pi_f$ の単位射 $\eta$・余単位射 $\varepsilon$、評価射 $\mathrm{ev}$ | 文脈化（引き戻し）と脱文脈化（外延的批判・内包的必然化）、構文とモデルの翻訳 | 第2.1節・第6.1節 |
| **第3種** | **計量的・コスト付き変形射**<br>（Enriched / Metric Arrows） | $\bar{\mathbb{R}}_+$-豊穣ホム値 $d_X(A, B) \in [0, \infty]$、1-Lipschitz 短縮射 | 概念間の類似度・典型性勾配、文脈移行に伴う認知コスト・情報損失量 | 第4.1節・第11.4節 |
| **第4種** | **層的・局所化制限射**<br>（Sheaf Restriction & Gluing） | 前層の制限射 $\mathrm{res}_{V, U}: P(U) \to P(V)$、層化関手 $\mathbf{a}_J$ による大域貼り合わせ | 文脈の絞り込みに伴う概念の意味変調と、局所的言説の大域的合意・統合 | 第1.4節・第5.1節 |
| **第5種** | **高次メタ射・ホモトピー変形**<br>（2-Cells & Higher Paths） | 自然変換 $\alpha: F \Rightarrow G$、$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の同一性パス $\mathrm{Id}_A(x, y)$ | 推論ルート $f$ から別の推論ルート $g$ への変形、言い換え、歴史的パラダイムシフト | 第8.3節・第9.1節 | 

> **備考 1.19-B（概念の差異化の統御と推論の双対性）**
> 補題1.18（余整礎性・双対余整礎性）は、いかなる概念 $X$ に対しても、それを下位へ特殊化・限定する仕方の全体（$\mathrm{Sub}(X)$）と、差異を同値関係で割って上位へ抽象化・商化する仕方の全体（$\mathrm{Quot}(X)$）が、真のクラスへ発散することなく小集合の範囲に収まることを保証している。そして命題1.19（SAFT）は、このように特殊化と商化が小集合として統御された概念空間においては、「事例を統合して拡張する操作（余極限を保つ関手 $L$）」があれば必ず「内包的な条件を課して限定する逆向きの操作（極限を保つ右随伴 $R$）」が対として存在し、逆に内包的限定があれば必ず外延的生成が伴うという、推論における「拡張と限定の随伴双対性」を基礎づけている。

---

<a id="toc-heading-17"></a>
# 第2章：文脈・ファイブレーションと内包・外延の双対性

本章では、外延的・幾何学的概念トポス $\mathbf{Con} := \mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$ におけるスライス圏（局所文脈圏）のファイブレーション構造、基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$、稠密小サイト $\mathcal{C}$ 上に制限されたコエンド・エンドによる外延・内包の密度公式、内部圏としての理論 $\mathbb{T}$ と局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$、理論間翻訳の随伴トリプル $F_! \dashv F^* \dashv F_*$、多項式自己関手における始代数 $\mu F$ と終余代数 $\nu F$ の非同型性、ならびに終対象としての世界 $W = \mathbf{1}$ と極限理論 $\mathrm{Verity}$ の非随伴性を定式化する。

---

<a id="toc-heading-18"></a>
## 2.1 基本ファイブレーションと局所デカルト閉性（基本随伴トリプル）

### 定義 2.1（アロー圏と終域ファイブレーション）
圏 $\mathbf{Con}$ の射全体を対象とし、可換四角形を射とするアロー圏（Arrow Category）を $\mathbf{Con}^{\mathbf{2}}$ と記す。各射 $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}^{\mathbf{2}})$ にその終域 $X$ を対応させる関手
$$\mathrm{cod} \;:\; \mathbf{Con}^{\mathbf{2}} \longrightarrow \mathbf{Con}, \qquad (p: A \to X) \longmapsto X$$
を $\mathbf{Con}$ の**基本ファイブレーション（Fundamental Fibration / Codomain Fibration）**と呼ぶ。任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上のファイバー圏 $\mathrm{cod}^{-1}(X)$ は、第1章定義1.3で定めたスライス圏 $\mathbf{Con}/X$（文脈 $X$ における局所概念圏）に一致する。公理G1（引き戻しの存在）により、$\mathrm{cod}$ はGrothendieckファイブレーションをなす。

### 定義 2.2（規定射に沿った基底変換・依存和・依存積）
任意の規定射 $f: X \to Y$ に対し、スライス圏 $\mathbf{Con}/X$ と $\mathbf{Con}/Y$ の間の以下の3つの関手を定義する：

1. **基底変換関手（引き戻し関手 / Pullback Functor）$f^*$**：
   任意の $(q: B \to Y) \in \mathrm{Ob}(\mathbf{Con}/Y)$ に対し、公理G1（有限完備性）により定まる $f$ に沿った引き戻し $(f^*q: X \times_Y B \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ を対応させる関手：
   $$f^* \;:\; \mathbf{Con}/Y \longrightarrow \mathbf{Con}/X$$
2. **依存和関手（共変合成関手 / Dependent Sum Functor）$\Sigma_f$**：
   任意の $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ に対し、射の合成 $(f \circ p: A \to Y) \in \mathrm{Ob}(\mathbf{Con}/Y)$ を対応させる関手：
   $$\Sigma_f \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/Y$$
3. **依存積関手（右随伴大域化関手 / Dependent Product Functor）$\Pi_f$**：
   引き戻し関手 $f^*$ の右随伴として定まる関手：
   $$\Pi_f \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/Y$$

### 事実 2.3（トポスの局所デカルト閉性と基本随伴トリプル：Mac Lane–Moerdijk 1992, Theorem IV.7.2）
Grothendieckトポス（および任意の初等トポス）$\mathbf{Con}$ は**局所デカルト閉（Locally Cartesian Closed）**である。すなわち、任意の射 $f: X \to Y$ に対してスライス圏 $\mathbf{Con}/X, \mathbf{Con}/Y$ もまたトポスをなし、定義2.2の関手は常に以下の**基本随伴トリプル（Fundamental Adjoint Triple）**を形成する：
$$\Sigma_f \;\dashv\; f^* \;\dashv\; \Pi_f \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}/Y$$
特に、引き戻し関手 $f^*$ は左随伴 $\Sigma_f$ と右随伴 $\Pi_f$ の双方を持つため、**すべての小極限およびすべての小余極限を保存する**。また、各スライス対象の部分対象束（完備Heyting代数）の間には、存在量化・逆像・全称量化の随伴トリプルが誘導される：
$$\exists_f \;\dashv\; f^* \;\dashv\; \forall_f \;:\; \mathrm{Sub}(X) \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathrm{Sub}(Y)$$

### 系 2.4（大域終対象への一意射 $!_X: X \to 1$ に沿う文脈化・脱文脈化随伴トリプル）
事実2.3において $Y = 1$（大域終対象、$\mathbf{Con}/1 \simeq \mathbf{Con}$）、$f = {!_X}: X \to 1$ と置くとき、**文脈化関手（限定関手）**
$$F_X \;:=\; {!_X}^* \;:\; \mathbf{Con} \longrightarrow \mathbf{Con}/X, \qquad B \longmapsto (B \times X \xrightarrow{\pi_2} X)$$
は、左随伴である**外延的批判関手（外延的脱文脈化関手）** $\mathcal{K}_X^{\exists} := \Sigma_{!_X}$ と、右随伴である**内包的必然化関手（内包的脱文脈化関手）** $\mathcal{K}_X^{\forall} := \Pi_{!_X}$ を持ち、以下の随伴トリプルをなす：
$$\mathcal{K}_X^{\exists} \;\dashv\; F_X \;\dashv\; \mathcal{K}_X^{\forall} \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}$$
ここで、任意の対象 $B \in \mathrm{Ob}(\mathbf{Con})$ に対して
$$\mathcal{K}_X^{\exists}(F_X(B)) \;=\; B \times X, \qquad \mathcal{K}_X^{\forall}(F_X(B)) \;\cong\; B^X$$
が成立する。

**証明**：$\mathbf{Con}/1 \simeq \mathbf{Con}$ において、$!_X: X \to 1$ に沿った $B \to 1$ の引き戻しは第2射影 $\pi_2: B \times X \to X$ である。左随伴 $\Sigma_{!_X}$ は射の終域を $1$ へ合成するため $\Sigma_{!_X}(B \times X \xrightarrow{\pi_2} X) = B \times X$ となる。また任意の $A \in \mathrm{Ob}(\mathbf{Con})$ に対し、デカルト閉性（公理G3）より
$$\mathrm{Hom}_{\mathbf{Con}}(A, \, \mathcal{K}_X^{\forall}(F_X(B))) \;\cong\; \mathrm{Hom}_{\mathbf{Con}/X}(F_X(A), \, F_X(B)) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A \times X, \, B) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A, \, B^X)$$
が $A$ について自然に成立し、米田の補題により $\mathcal{K}_X^{\forall}(F_X(B)) \cong B^X$ が従う。$\square$

### 事実 2.5（Beck–Chevalley条件とFrobenius相互律：Johnstone 2002, A1.5）
トポス $\mathbf{Con}$ における任意の引き戻し四角形
$$\begin{array}{ccc}
P & \xrightarrow{\;q\;} & X \\
p \downarrow \phantom{p} & \lrcorner & \phantom{f} \downarrow f \\
Y & \xrightarrow[\;g\;]{} & Z
\end{array}$$
に対し、以下の2つの基本恒等式が成立する：
1. **Beck–Chevalley条件（随伴と引き戻しの可換性）**：
   $$\Sigma_p \circ q^* \;\cong\; g^* \circ \Sigma_f, \qquad \Pi_p \circ q^* \;\cong\; g^* \circ \Pi_f$$
   （特に部分対象束において $\exists_p(q^*(A)) = g^*(\exists_f(A))$ および $\forall_p(q^*(A)) = g^*(\forall_f(A))$ が成立する。）
2. **Frobenius相互律（直観主義的分配律）**：
   任意の射 $f: X \to Y$、対象 $A \in \mathrm{Ob}(\mathbf{Con}/X), \, B \in \mathrm{Ob}(\mathbf{Con}/Y)$ に対し、スライス圏の直積 $\times_Y$ に関して以下の自然同型が成立する：
   $$\Sigma_f\left( A \times_X f^*B \right) \;\xrightarrow{\;\sim\;}\; \left(\Sigma_f A\right) \times_Y B$$
   （部分対象束において $\exists_f(P \land f^*Q) = \exists_f(P) \land Q$ が成立する。）

> **備考 2.5-B（文脈の相対性と基底変換における整合性）**
> 1. **無前提視点の否定と文脈のファイブレーション**：近代認識論がしばしば前提とした「いかなる文脈にも依存しない絶対的な観察点」に対し、基本ファイブレーション $\mathrm{cod}: \mathbf{Con}^{\mathbf{2}} \to \mathbf{Con}$ は、すべての概念規定や判断が常に特定の前提文脈（基底対象 $X$）の上のファイバー $\mathbf{Con}/X$ としてのみ成立するという文脈依存性（解釈学的条件）を表現している。
> 2. **基底変換の整合性とFrobenius相互律**：文脈相対性は無制約な相対主義を意味しない。事実2.5のBeck–Chevalley条件は、異なる文脈 $X, Y$ が共通の引き戻し $P$ を介して接続されるとき、「文脈を移してから量化・一般化する操作」と「量化・一般化してから文脈を移す操作」が自然同型によって一致するという、文脈間変換の不変条件を定めている。またFrobenius相互律は、上位文脈 $Y$ で成立している前提 $B$ を下位文脈 $X$ へ引き戻して連言（$A \times_X f^*B$）をとった後に再び $\Sigma_f$ で上位へ戻しても、元の前提 $B$ との連言構造がそのまま保存されることを保証している。

### 定義 2.6（文脈依存的規定射／正当化射 $\to_X$・文脈内真理および様相的正当化射）
固定された文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ におけるスライス圏 $\mathbf{Con}/X$ の構造を用いて、文脈依存的な規定および正当化を以下のように定式化する：
1. **文脈依存的規定射／正当化射 $\to_X$**：
   スライス圏 $\mathbf{Con}/X$ の 2 対象 $(p_A: A \to X), \, (p_B: B \to X)$ の間の射 $h: (A, p_A) \to (B, p_B)$（すなわち文脈保存則 $p_B \circ h = p_A$ を満たす $\mathbf{Con}$ の射 $h: A \to B$）を**文脈 $X$ における文脈依存的規定射（命題間では文脈依存的正当化射）**と呼び、$h: p_A \to_X p_B$（文脈上の対象を略記して $A \to_X B$）と記す。任意の文脈移行射 $\sigma: Y \to X$ に対し、引き戻し関手 $\sigma^*: \mathbf{Con}/X \to \mathbf{Con}/Y$ は $h: p_A \to_X p_B$ を下位文脈での射 $\sigma^*(h): \sigma^* p_A \to_Y \sigma^* p_B$ へ移す。
2. **大域対象の文脈化とカリー化同型**：
   大域対象 $A, B \in \mathrm{Ob}(\mathbf{Con})$ を文脈化関手 $F_X = {!_X}^*$（系 2.4）により文脈 $X$ 上へ持ち込んだ自明束 $F_X(A) = (A \times X \xrightarrow{\pi_2} X)$ と $F_X(B) = (B \times X \xrightarrow{\pi_2} X)$ の間の文脈依存射 $\tilde{h}: F_X(A) \to_X F_X(B)$（すなわち $\pi_2 \circ \tilde{h} = \pi_2$ を満たす $\tilde{h}: A \times X \to B \times X$）は、系 2.4 の随伴同型により以下の 3 者同型を満たす：
   $$\mathrm{Hom}_{\mathbf{Con}/X}\!\left(F_X(A), \, F_X(B)\right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A \times X, \, B) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A, \, B^X)$$
3. **文脈内真理（切断）の包摂**：
   文脈 $X$ の局所終対象 $1_{\mathbf{Con}/X} := (\mathrm{id}_X: X \to X)$ からの射 $s: 1_{\mathbf{Con}/X} \to_X p_A$（すなわち $p_A \circ s = \mathrm{id}_X$ を満たす切断 $s: X \to A$）は、文脈 $X$ 内で追加仮定なしに成立する**文脈内真理**を与える。特に大域終対象（空文脈）$X = 1_{\mathbf{Con}}$ のとき、これは第1章系 1.5(1) の無前提の大域的成立 $1_{\mathbf{Con}} \to A$ に一致する。
4. **追加位相 $j$ による様相的正当化射**：
   $\mathbf{Con}/X$ 上の Lawvere–Tierney 位相 $j: \Omega_X \to \Omega_X$（第1章事実 1.15・第5章）と対応する層化反射関手 $\mathbf{a}_j: \mathbf{Con}/X \to \mathrm{Sh}_j(\mathbf{Con}/X)$ に対し、射 $p_A \to_X p_B$ が直接存在しない場合であっても終域を $j$-層化した射
   $$\tilde{h} \;:\; p_A \longrightarrow_X \mathbf{a}_j(p_B)$$
   が存在するとき、これを**位相 $j$ の下での様相的正当化射**と呼ぶ。

> **備考 2.6-A（数理的注意：基底位相 $J$ における自動的層性と、追加位相 $j$・高次降下障害の峻別）**
> $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ はすでにサイト $(\mathcal{C}, J)$ 上の $J$-層の圏であるため、同じ基底位相 $J$ に関しては任意の $p_A, p_B \in \mathrm{Ob}(\mathbf{Con}/X)$ に対するホム前層 $U \mapsto \mathrm{Hom}_{\mathbf{Con}/U}(u^* p_A, u^* p_B)$ も自動的に $J$-層となり、$J$-被覆上で整合する局所射族は常に大域射 $p_A \to_X p_B$ へ一意に貼り合わされる。したがって「局所的には正当化射が存在するが、文脈 $X$ 全体の大域射としては貼れない」という非自明な現象が生じるのは、(1) 基底位相 $J$ とは異なる**追加の Lawvere–Tierney 位相 $j$**（例えば第5章の二重否定位相 $j_{\neg\neg}$ や開位相 $j_U$）を導入し、対象 $p_B$ が $j$-層でない場合（このとき $\mathbf{a}_j(p_B)$ への様相的正当化射が非自明な拡張となる）、または (2) $0$-切断前の高次トポス $\mathbf{Con}_\infty$ において、ホモトピー降下データのコサイクル障害（第8章命題 8.10 の非アーベル・コホモロジー障害 $H^2, \check{H}^1$ や第9章備考 9.3-A(2) の非ハイパー完備性）が生じる場合に限られる。なお、スライス圏 $\mathbf{Con}/X$ の引き戻しの非一意性（コヒーレンス問題）を解消し依存型理論の厳密代入と 1 対 1 に対応づける CwF（Category with Families）およびモデル圏表示については第9章備考 9.2-A で定式化する。

> **備考 2.6-B（文脈依存的正当化 $\to_X$ の3つの等価視点、構成的規定と推論的規定の二層構造）**
> 1. **文脈依存的正当化 $\to_X$ の3つの等価視点と様相的正当化**：定義2.6(2) の 3 者同型 $\mathrm{Hom}_{\mathbf{Con}/X}(F_X A, F_X B) \cong \mathrm{Hom}_{\mathbf{Con}}(A \times X, B) \cong \mathrm{Hom}_{\mathbf{Con}}(A, B^X)$ は、特定分野・背景知識 $X$ の下での推論をめぐる 3 つの日常的・論理学的見方が同一の数学的実体であることを示している。すなわち、(i) 文脈 $X$ を保存しながら $A \times X$ から $B \times X$ へ移す領域内推論（$A \to_X B$）、(ii) 前提 $A$ に背景条件 $X$ を明示的に付加して $B$ を導くシークエント（$X, A \vdash B$）、(iii) 「$X$ という条件下ならば $B$ である」という条件付き規則 $B^X$ を無条件に導く推論（$A \vdash X \Rightarrow B$）は、デカルト閉性とスライス構造を通じて完全に相互変換可能である。さらに定義2.6(4) の様相的正当化射 $p_A \to_X \mathbf{a}_j(p_B)$ は、文脈 $X$ 全体で直接の大域的証明が与えられない場合でも、特定の被覆・合意基準（位相 $j$）の下で局所的・漸近的に正当化される推論を圏の射として厳密に回収する枠組みを与える。
> 2. **構成的規定（前提枠組みの措定）と推論的規定（正当化）の二層構造**：本体系における「規定」は、言明・判断のレベルでは2つの機能層に分かれる。第1は、スライス圏 $\mathbf{Con}/X$ の構造射 $p_A: A \to X$ として表現される**構成的規定（文脈的・前提的規定）**であり、対象や言明が有意味に成立するための前提枠組み（局所終対象 $1_{\mathbf{Con}/X}$）を枠づける働きである。第2は、固定された文脈 $X$ の内部で対象間を結ぶ射 $h: p_A \to_X p_B$ として表現される**推論的規定（正当化）**であり、非薄圏性（第1章系1.5(2)）により結論に至る多様な根拠・導出経路を区別して保持する。哲学史との構造的対比では、前者はカントの超越論的構成条件（経験の可能条件）を普遍固定の単一理性から複数かつ批判・書き換え可能な「局所的アプリオリ（基底 $X$）」へ動力学化した位置にあり、後者はブランダムの推論主義（理由の空間における推論的関節と明示化）と共鳴しつつも、推論経路（$h$）とそれが依拠する前提枠組み（$X$）を階層的に分離して扱う点に特徴がある（ブランダムとの対応の詳細は第11章備考11.1-Bも参照）。

---

<a id="toc-heading-19"></a>
## 2.2 稠密小サイト $\mathcal{C}$ 上のコエンド・エンド密度公式（外延と内包の積分表示）

大きな圏 $\mathbf{Con}$ 全体にわたるコエンドやエンドは一般にはサイズの問題により存在しないが、公理1.1により固定された基本文脈の**稠密小サイト $\mathcal{C}$**（埋め込み $i_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$）に添字圏を制限することで、任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ を外延的余極限および内包的極限として表す積分表示が成立する。

### 定義 2.7（余冪と冪、および小サイト $\mathcal{C}$ に制限された外延・内包関手）
小集合 $S \in \mathrm{Ob}(\mathbf{Set})$ と対象 $A \in \mathrm{Ob}(\mathbf{Con})$ に対し、$S$ 個の $A$ の余積を**余冪（コパワー / テンソル）** $S \odot A := \coprod_{s \in S} A$、積を**冪（パワー / コテンソル）** $A^S := \prod_{s \in S} A$ と定義する。これらは任意の $A, B \in \mathrm{Ob}(\mathbf{Con})$ に対して以下の随伴同型を満たす：
$$\mathrm{Hom}_{\mathbf{Con}}(S \odot A, \, B) \;\cong\; \mathrm{Hom}_{\mathbf{Set}}(S, \, \mathrm{Hom}_{\mathbf{Con}}(A, B)) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A, \, B^S)$$
基本小サイト $\mathcal{C}$ の稠密関手 $i_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$ に対し、対象 $X \in \mathrm{Ob}(\mathbf{Con})$ の**制限米田プロファイル（外延プロファイル）**を
$$y_{\mathcal{C}}(X) \;:=\; \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(-), X) \;:\; \mathcal{C}^{\mathrm{op}} \longrightarrow \mathbf{Set}$$
と定め、小部分圏 $\mathcal{D} \subset \mathbf{Con}$（包含 $j_{\mathcal{D}}: \mathcal{D} \hookrightarrow \mathbf{Con}$）に対する**制限余米田プロファイル（内包プロファイル）**を
$$z_{\mathcal{D}}(X) \;:=\; \mathrm{Hom}_{\mathbf{Con}}(X, j_{\mathcal{D}}(-)) \;:\; \mathcal{D} \longrightarrow \mathbf{Set}$$
と記す。

### 命題 2.8（双対結節点方程式——外延的小コエンド同型と条件付き内包的小エンド同型）
$\mathbf{Con}$ をGrothendieckトポスとする。任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、以下が成立する：
1. **外延的小コエンド同型（Density Formula）**：
   $i_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$ が小稠密関手（制限米田関手 $N_{\mathcal{C}} = y_{\mathcal{C}}: \mathbf{Con} \to [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}_{\mathbb{V}_\lambda}]$ が充満忠実；位相 $J$ が部分正準でなくとも $i_{\mathcal{C}} = \mathbf{a} \circ y_{\mathcal{C}}$ は常に稠密である）であるとき、正準余単位射
   $$\varepsilon_X^{\mathcal{C}} \;:\; \mathrm{Ext}_{\mathcal{C}}(X) \;:=\; \int^{C \in \mathcal{C}} \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), X) \odot i_{\mathcal{C}}(C) \;\xrightarrow{\;\sim\;}\; X$$
   は同型射となる。
2. **内包的小エンド比較射と余稠密性条件（Codensity Formula）**：
   任意の小関手 $j_{\mathcal{D}}: \mathcal{D} \to \mathbf{Con}$ に対し、小エンド
   $$T_{\mathcal{D}}(X) \;:=\; \mathrm{Int}_{\mathcal{D}}(X) \;:=\; \int_{D \in \mathcal{D}} j_{\mathcal{D}}(D)^{\mathrm{Hom}_{\mathbf{Con}}(X, j_{\mathcal{D}}(D))}$$
   と正準比較射 $\eta_X^{\mathcal{D}}: X \to T_{\mathcal{D}}(X)$ が存在する。$\eta_X^{\mathcal{D}}$ がすべての $X \in \mathrm{Ob}(\mathbf{Con})$ で同型となるための必要十分条件は、$j_{\mathcal{D}}$ が余稠密関手（制限余米田関手 $M_{\mathcal{D}} = z_{\mathcal{D}}: \mathbf{Con} \to [\mathcal{D}, \mathbf{Set}_{\mathbb{V}_\lambda}]^{\mathrm{op}}$ が充満忠実）であることである（Kelly 1982, Theorem 5.1）。

**証明**：
(1) $\mathcal{C}$ は小圏であり $\mathbf{Con}$ は小余完備（公理G5）であるため、左辺のコエンドは第0章事実0.3により $\mathbf{Con}$ の対象として存在する。任意の対象 $Y \in \mathrm{Ob}(\mathbf{Con})$ に対し、ホム関手の余極限保存性と定義2.7の随伴同型および $N_{\mathcal{C}}$ の充満忠実性により、
$$\begin{aligned}
\mathrm{Hom}_{\mathbf{Con}}\left( \int^{C \in \mathcal{C}} \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), X) \odot i_{\mathcal{C}}(C), \; Y \right)
&\cong \int_{C \in \mathcal{C}} \mathrm{Hom}_{\mathbf{Set}}\left( \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), X), \; \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), Y) \right) \\
&\cong \mathrm{Nat}\left( N_{\mathcal{C}}(X), \, N_{\mathcal{C}}(Y) \right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(X, Y)
\end{aligned}$$
が成立し、米田の補題により $\varepsilon_X^{\mathcal{C}}$ は同型射となる。
(2) $\mathcal{D}$ は小圏であり $\mathbf{Con}$ は小完備（公理G5）であるため、第0章事実0.3により小エンド $T_{\mathcal{D}}(X)$ と正準比較射 $\eta_X^{\mathcal{D}}: X \to T_{\mathcal{D}}(X)$ が常に存在する。任意の対象 $W \in \mathrm{Ob}(\mathbf{Con})$ に対して
$$\mathrm{Hom}_{\mathbf{Con}}\left(W, \, T_{\mathcal{D}}(X)\right) \;\cong\; \int_{D \in \mathcal{D}} \mathrm{Hom}_{\mathbf{Set}}\left(\mathrm{Hom}_{\mathbf{Con}}(X, j_{\mathcal{D}}(D)), \, \mathrm{Hom}_{\mathbf{Con}}(W, j_{\mathcal{D}}(D))\right) \;\cong\; \mathrm{Nat}\left(M_{\mathcal{D}}(X), \, M_{\mathcal{D}}(W)\right)$$
が成立し、$(\eta_X^{\mathcal{D}})_*$ は自然変換の誘導写像 $\mathrm{Hom}_{\mathbf{Con}}(W, X) \to \mathrm{Nat}(M_{\mathcal{D}}(X), M_{\mathcal{D}}(W))$ に一致する。よって米田の補題および Kelly (1982, Theorem 5.1) により、すべての $X$ で $\eta_X^{\mathcal{D}}$ が同型であることと、$M_{\mathcal{D}}: \mathbf{Con} \to [\mathcal{D}, \mathbf{Set}]^{\mathrm{op}}$ が充満忠実であること（$j_{\mathcal{D}}$ の余稠密性）は同値である。$\square$

> **備考 2.8-A（数理構造の性質と限界：小余稠密部分圏の一般的不存在と外延／内包の非対称性）**
> 命題2.8において、コエンドの積分変数 $C$ は稠密小サイト $\mathcal{C}$ の上を走り、エンドの積分変数 $D$ は小圏 $\mathcal{D}$ の上を走るため、大きな圏 $\mathbf{Con}$ 全体にわたる非小コエンド・非小エンドを取る際の集合論的サイズ問題が回避される。ただし、外延側（$i_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$ は任意の Grothendieck トポスで常に小稠密）と内包側の間には重要な非対称性が存在する：一般の Grothendieck トポス（$\mathbf{Set}$ ですら）は**小余稠密部分圏 $\mathcal{D}$ を持つとは限らない**（例えば $\mathbf{Set}$ における $\mathcal{D} = \mathbf{FinSet}$ の余密度モナド $T_{\mathcal{D}}(X)$ は超フィルターモナド $\beta X \not\cong X$ となり、可測基数の存在下では $\mathbf{Set}$ に小余稠密部分圏は一切存在しない）。したがって、内包的小エンドは一般には同型復元ではなく、比較射 $\eta_X^{\mathcal{D}} : X \to T_{\mathcal{D}}(X)$ が誘導する余密度モナドによる「上からの近接・閉包」として機能する。
>

> **備考 2.8-B（外延的構成と内包的規定の双対的結節点）**
> 命題2.8の2つの積分公式は、概念 $X$ が「下位の基本事例 $i_{\mathcal{C}}(C)$ の網羅的な貼り合わせ（外延的コエンド $\int^C$）」として下から構成されるとともに、$j_{\mathcal{D}}$ が余稠密である場合には「上位の規定群 $D \in \mathcal{D}$ による制約の交差（内包的エンド $\int_D$）」として上から切り出されるという、外延的構成と内包的規定の双対的結節点としての性格を数学的に表現している。なお、伝統的論理学や形式概念分析（FCA）における外延・内包の反変 Galois 接続は、命題 2.8 の $\mathbf{Set}$-値双対性を薄圏（$\mathbf{2}$・$\Omega$・可換クオンタール）へ縮約した特殊断面として第4章系 4.5 および第11章定義 11.3 で回収される。

### 系 2.9（規定の3層分離——直接的規定・外延的構成・反省的規定）
単一の規定射 $f: A \to B$（$A, B \in \mathrm{Ob}(\mathbf{Con})$）に関し、規定の向き・双対性・反省的対象化は以下の3層に厳密に分離される：

1. **直接的規定と内包的条件の継承（第1層）**：
   規定射 $f: A \to B$ 自体、およびこれに沿う引き戻し関手 $f^*: \mathbf{Con}/B \to \mathbf{Con}/A$（事実2.3）が、規定者 $B$ 上の構造・条件を被規定者 $A$ へ継承させる操作を与える。
2. **外延的構成（随伴およびコエンドによる双対方向）**：
   被規定者側の下位事例を規定者 $B$ 上へ集積して外延を構成する操作は、逆向きの規定射 $B \to A$ ではなく、左随伴 $\Sigma_f: \mathbf{Con}/A \to \mathbf{Con}/B$（基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$）および稠密小サイト $\mathcal{C}$ 上の外延的小コエンド同型（命題2.8(1)）
   $$\mathrm{Ext}_{\mathcal{C}}(B) \;=\; \int^{C \in \mathcal{C}} \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), B) \odot i_{\mathcal{C}}(C) \;\xrightarrow{\;\sim\;}\; B$$
   によって与えられる（特に、下位部分対象族 $\{m_i: S_i \rightarrowtail B\}_{i \in I}$ が互いに素かつ被覆的である特殊場合に限り、公理G6により余積同型 $\coprod_{i \in I} S_i \xrightarrow{\sim} B$ に帰着する）。
3. **反省的規定（スライス切断および指数対象による第2層への階型上昇）**：
   被規定者 $A$ を基底文脈に据えたスライス圏 $\mathbf{Con}/A$ において、系2.4の随伴 $\mathcal{K}_A^{\exists} \dashv F_A$ および定義2.6(2)のカリー化同型により、以下の自然全単射が成立する：
   $$\mathrm{Hom}_{\mathbf{Con}}(A, B) \;=\; \mathrm{Hom}_{\mathbf{Con}}\!\left(\mathcal{K}_A^{\exists}(1_{\mathbf{Con}/A}), \, B\right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}/A}\!\left(1_{\mathbf{Con}/A}, \, F_A(B)\right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}\!\left(1_{\mathbf{Con}}, \, B^A\right)$$
   これにより、第1層の規定射 $f: A \to B$ は、文脈化された自明束 $F_A(B) = (B \times A \xrightarrow{\pi_2} A) \in \mathrm{Ob}(\mathbf{Con}/A)$ の切断（グラフ射）
   $$\gamma_f \;:=\; \langle f, \mathrm{id}_A \rangle \;:\; 1_{\mathbf{Con}/A} \longrightarrow_A F_A(B)$$
   （および大域要素 $\ulcorner f \urcorner: 1_{\mathbf{Con}} \to B^A$、あるいは余スライス対象 $(B, f) \in \mathrm{Ob}(A/\mathbf{Con})$）と一対一に対応する。したがって、同一階型に逆射 $B \to A$ を導入することなく、「$A$ を規定するものとしての $B$」が $A$ に依存するスライス上の構造・切断として無矛盾に表現される。

**証明**：(1)は事実2.3、(2)は事実2.3・命題2.8(1)および公理G6より従う。(3)系2.4より $\mathcal{K}_A^{\exists}(1_{\mathbf{Con}/A}) = A$ であるから、随伴 $\mathcal{K}_A^{\exists} \dashv F_A$ により $\mathrm{Hom}_{\mathbf{Con}}(A, B) \cong \mathrm{Hom}_{\mathbf{Con}/A}(1_{\mathbf{Con}/A}, F_A(B))$ が成立し、各射 $f: A \to B$ には $\pi_2 \circ \langle f, \mathrm{id}_A \rangle = \mathrm{id}_A$ を満たす切断 $\gamma_f = \langle f, \mathrm{id}_A \rangle$ が一意に対応する。また $1_{\mathbf{Con}/A} = F_A(1_{\mathbf{Con}})$ に定義2.6(2)を適用すれば $\mathrm{Hom}_{\mathbf{Con}/A}(F_A(1_{\mathbf{Con}}), F_A(B)) \cong \mathrm{Hom}_{\mathbf{Con}}(1_{\mathbf{Con}} \times A, B) \cong \mathrm{Hom}_{\mathbf{Con}}(1_{\mathbf{Con}}, B^A)$ を得る。$\square$

> **備考 2.9-B（相互規定・反省規定の循環回避と階層的回収）**
> 「動物が人間を規定する（$f: \mathrm{Human} \to \mathrm{Animal}$）」という基本の向きに対し、自然言語や弁証法的思考ではしばしば(i)「人間という具体例が動物概念の外延を規定（充実）する」、(ii)「動物もまた『人間を規定する基盤』という仕方で人間に規定されている」という逆向きの直感が生じる。系2.9は、これらを同一階型の逆射 $\mathrm{Animal} \to \mathrm{Human}$ として混同するのではなく、それぞれ(i) 左随伴 $\Sigma_f$ および外延的小コエンド同型 $\mathrm{Ext}_{\mathcal{C}}(\mathrm{Animal}) \xrightarrow{\sim} \mathrm{Animal}$ による**外延的構成**（第2層）、(ii) 被規定者 $\mathrm{Human}$ を基底に据え直したスライス圏 $\mathbf{Con}/\mathrm{Human}$ 上の自明束 $F_{\mathrm{Human}}(\mathrm{Animal})$ に対する切断 $\gamma_f = \langle f, \mathrm{id}_{\mathrm{Human}} \rangle$（およびカリー化 $\ulcorner f \urcorner: 1 \to \mathrm{Animal}^{\mathrm{Human}}$）による**反省的規定**（第3層）として階型分離することで、論理的循環に陥ることなく「相互規定」の構造を回収できることを示している。

---

<a id="toc-heading-20"></a>
## 2.3 内部圏としての理論 $\mathbb{T}$・局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ と翻訳随伴トリプル

後続の第8章（分類トポス）および第9章（理論空間の動態）の基礎として、トポス内部における「理論（内部圏）」と「局所世界表現（内部図式・モデル圏）」、および理論間翻訳関手が誘導する随伴トリプルを定式化する。

### 定義 2.10（内部圏としての理論 $\mathbb{T}$ と内部関手圏）
有限完備な圏 $\mathbf{Con}$（または局所スライス圏 $\mathbf{Con}/X$）における**内部圏（Internal Category）** $\mathbb{T} = (T_0, T_1, d_0, d_1, e, m)$ とは、以下のデータからなる6つ組である：

1. **対象の対象** $T_0 \in \mathrm{Ob}(\mathbf{Con})$ および **射の対象** $T_1 \in \mathrm{Ob}(\mathbf{Con})$。
2. **始域射・終域射** $d_0, d_1: T_1 \rightrightarrows T_0$、**恒等射** $e: T_0 \to T_1$、および引き戻し $T_1 \times_{T_0} T_1 := \{(g, f) \mid d_0(g) = d_1(f)\}$ 上で定義された **合成射** $m: T_1 \times_{T_0} T_1 \to T_1$。
3. これらが圏の結合律および単位律を表す可換図式を満たすこと。

本枠組みにおいて、有限提示された構文圏（または内部圏）$\mathbb{T}$ を**理論（Theory）**と呼び、内部圏と内部関手がなす圏（または2-圏）を $\mathrm{IntCat}(\mathbf{Con})$ と記す。

### 定義 2.11（文脈 $X$ における局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$［内部前層・モデル圏］）
理論 $\mathbb{T}$ と文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、スライス・トポス $\mathbf{Con}/X$ における $\mathbb{T}$ 上の**内部図式（Internal Diagram / 内部共変関手）** $M: \mathbb{T} \to \mathbf{Con}/X$ とは、対象 $(p_M: M_0 \to F_X(T_0)) \in \mathrm{Ob}((\mathbf{Con}/X)/F_X(T_0))$ と作用射 $\alpha_M: F_X(T_1) \times_{F_X(T_0)} M_0 \to M_0$ の対であって単位律と結合律を満たすものである。
これらがなすスライス・トポス（内部関手圏）を
$$\bar{\mathbb{W}}_X(\mathbb{T}) \;:=\; [\mathbb{T}, \, \mathbf{Con}/X]_{\mathrm{int}}$$
と記し、文脈 $X$ における理論 $\mathbb{T}$ の**局所世界表現の圏（Category of Local World Representations）**と呼ぶ。また $\mathbb{T}$ に追加の幾何学的公理系（シークエント集合）が課されているとき、それを満たすモデルがなす充満部分圏を $\mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X) \hookrightarrow \bar{\mathbb{W}}_X(\mathbb{T})$ と記す。

### 定義 2.12（構文・意味領域・解釈の3者分離と解釈付き理論 $\mathcal{T} := (\mathbb{T}, \mathcal{S}, M)$）
関手意味論（Lawvere 1963）の規律に従い、理論とモデルの議論におけるカテゴリー混同を排除するため、以下の3者を分離して用いる：

1. **狭義の理論（構文的体系）$\mathbb{T}$**：特定の意味領域に依存しない内部圏 $\mathbb{T} \in \mathrm{Ob}(\mathrm{IntCat}(\mathbf{Con}))$（または第8章の幾何学的構文圏 $\mathcal{C}_{\mathbb{T}}$）。概念 $c \in \mathrm{Ob}(\mathbb{T})$ の理論内部における**構文的内包**は米田埋め込み $y_{\mathbb{T}}(c) = \mathrm{Hom}_{\mathbb{T}}(-, c)$ によって規定される。
2. **意味領域（標的圏）$\mathcal{S}$**：解釈の受け皿となる構造を備えた圏（外延的トポス $\mathbf{Con}_{\mathrm{geom}}$、文脈スライス・トポス $\mathbf{Con}/X$、または小部分圏 $\mathcal{S}_0$ の Pro/Ind 完備化 $\widehat{\mathcal{S}}_0$ など）。
3. **解釈（モデル関手）$M : \mathbb{T} \to \mathcal{S}$** および **解釈付き理論 $\mathcal{T} := (\mathbb{T}, \mathcal{S}, M)$**：$\mathbb{T}$ の構文的構造を保存して $\mathcal{S}$ へ写す構造保存関手 $M \in \mathrm{Ob}(\mathrm{Mod}(\mathbb{T}, \mathcal{S}))$ を**解釈（モデル）**と呼び、その像 $M(c) \in \mathrm{Ob}(\mathcal{S})$（または完備化への拡張像 $\widehat{M}(c) \in \mathrm{Ob}(\widehat{\mathcal{S}}_0)$）を $c$ の $\mathcal{S}$ における**外延的実現**と呼ぶ。特定の意味領域への解釈を組み込んだ枠組みを指すときは、3つ組 $\mathcal{T} := (\mathbb{T}, \mathcal{S}, M)$ を**解釈付き理論（Interpreted Theory）**として狭義の理論 $\mathbb{T}$ と明示的に区別する。

> **備考 2.12-A（数理的注意：概念構造の同質性・役割の相対性と関手圏 $\mathrm{Mod}(\mathbb{T}, \mathcal{S})$ における固定変数の明示）**
> 1. **概念構造としての同質性と機能的役割の相対性**：定義2.12 において、狭義の理論 $\mathbb{T}$ と意味領域 $\mathcal{S}$ は異質な実体的階層ではなく、ともに概念圏内部（あるいはそこから構成される圏）における同一型の**概念構造**（内部圏・局所トポス）である。両者の区別は、解釈関手 $M : \mathbb{T} \to \mathcal{S}$（および構文–意味随伴）において、どちらを規定する側（構文役）に置き、どちらを規定される側（表現空間役）に置くかという機能的・相対的な役割分担にすぎない。ある解釈で意味領域 $\mathcal{S}$ として機能する概念構造も、別の解釈においては理論 $\mathbb{T}'$ として別の意味領域 $\mathcal{S}'$ へと解釈され得る。
> 2. **固定変数の明示**：関手圏 $\mathrm{Mod}(\mathbb{T}, \mathcal{S})$ に関する議論では、(a) $\mathbb{T}$ を固定して解釈 $M$ を動かす比較（同一理論のモデル多義性・第8章命題8.10の捻じれ形式）、(b) $\mathcal{S}$ を固定して理論 $\mathbb{T}$ を動かす比較（命題2.13の理論間翻訳 $F: \mathbb{T}_1 \to \mathbb{T}_2$ や第8章定理8.8のパラダイム比較）、および (c) $\mathbb{T}$ を固定して意味領域 $\mathcal{S}$ を基底変換・完備化で動かす操作（文脈限定 $F_X$ や第8章定義8.12の Pro/Ind 完備化）を常に区別しなければならない。

### 命題 2.13（理論間翻訳 $F: \mathbb{T}_1 \to \mathbb{T}_2$ が誘導する世界表現の随伴トリプル）
理論間の内部関手（理論の翻訳射）$F: \mathbb{T}_1 \to \mathbb{T}_2$ に対し、任意の文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ における局所世界表現の圏 $\bar{\mathbb{W}}_X(\mathbb{T}_1)$ と $\bar{\mathbb{W}}_X(\mathbb{T}_2)$ の間には、前合成による**モデル制限関手（忘却・引き戻し関手）** $F^* := (- \circ F): \bar{\mathbb{W}}_X(\mathbb{T}_2) \to \bar{\mathbb{W}}_X(\mathbb{T}_1)$ が定義され、左Kan拡張 $F_! := \mathrm{Lan}_F$ と右Kan拡張 $F_* := \mathrm{Ran}_F$ によって以下の随伴トリプルが形成される：
$$F_! \;\dashv\; F^* \;\dashv\; F_* \;:\; \bar{\mathbb{W}}_X(\mathbb{T}_1) \;\stackrel{\longrightarrow}{\longleftarrow}\; \bar{\mathbb{W}}_X(\mathbb{T}_2)$$
さらに、$\mathbf{Con}/X$ 上の任意の一般化対象 $c : U \to F_X(T_{1,0})$ に対する表現可能内部図式 $y_1(c) \in \bar{\mathbb{W}}_X(\mathbb{T}_1)$ と、その像 $F_X(F_0) \circ c : U \to F_X(T_{2,0})$ に対する表現可能内部図式 $y_2(F_X(F_0) \circ c) \in \bar{\mathbb{W}}_X(\mathbb{T}_2)$ に関して、$c$ について自然な同型
$$F_!\left(y_1(c)\right) \;\cong\; y_2\left(F_X(F_0) \circ c\right)$$
が成立する（添字圏上の内部米田埋め込み $y_i$ に関して $F_! \circ y_1 \cong y_2 \circ F^{\mathrm{op}}$ が自然同型を除いて可換となる）。

**証明**：内部関手圏 $[\mathbb{T}_i, \mathbf{Con}/X]_{\mathrm{int}}$ はスライス・トポス $\mathbf{Con}/X$ 上の内部前層トポスであり、小完備かつ小余完備である（Johnstone 2002, B2.3）。第0章事実0.3（および内部Kan拡張の存在定理）により、内部関手 $F: \mathbb{T}_1 \to \mathbb{T}_2$ に沿った前合成関手 $F^*$ は左随伴 $F_! = \mathrm{Lan}_F$ および右随伴 $F_* = \mathrm{Ran}_F$ を持つ。また内部米田の補題（Johnstone 2002, B2.3）により、任意の $M = (p_M: M_0 \to F_X(T_{2,0}), \alpha_M) \in \bar{\mathbb{W}}_X(\mathbb{T}_2)$ と一般化対象 $c: U \to F_X(T_{1,0})$ に対し、随伴 $F_! \dashv F^*$ と引き戻しの普遍性より
$$\begin{aligned}
\mathrm{Hom}_{\bar{\mathbb{W}}_X(\mathbb{T}_2)}\left(F_!(y_1(c)), \, M\right)
&\cong \mathrm{Hom}_{\bar{\mathbb{W}}_X(\mathbb{T}_1)}\left(y_1(c), \, F^*(M)\right) \\
&\cong \mathrm{Hom}_{(\mathbf{Con}/X)/F_X(T_{1,0})}\left(c, \, (F_X(F_0))^* p_M\right) \\
&\cong \mathrm{Hom}_{(\mathbf{Con}/X)/F_X(T_{2,0})}\left(F_X(F_0) \circ c, \, p_M\right) \;\cong\; \mathrm{Hom}_{\bar{\mathbb{W}}_X(\mathbb{T}_2)}\left(y_2(F_X(F_0) \circ c), \, M\right)
\end{aligned}$$
が $M$ および $c$ について自然に成立するため、米田の補題より $F_!(y_1(c)) \cong y_2(F_X(F_0) \circ c)$ が従う。$\square$

> **備考 2.13-B（異理論間翻訳における自由拡張と保守的制限）**
> ある理論 $\mathbb{T}_1$ から別の理論 $\mathbb{T}_2$ へと概念体系を翻訳する（$F: \mathbb{T}_1 \to \mathbb{T}_2$）際、$\mathbb{T}_1$ の世界表現 $M \in \bar{\mathbb{W}}_X(\mathbb{T}_1)$ を $\mathbb{T}_2$ の側でどのように再構成するかという問題が生じる。命題2.13の随伴トリプル $F_! \dashv F^* \dashv F_*$ は、この問題に対して2つの正準な対応を与える。左随伴 $F_! = \mathrm{Lan}_F$ は旧理論のデータを新理論の語彙へ余極限によって自由かつ最小限に拡張する構成を与え、右随伴 $F_* = \mathrm{Ran}_F$ は極限によって旧理論の制約と整合する最大限の保守的構成を与える。この $F_!$ と $F_*$ の間の構造的な幅は、デイヴィドソンの「寛容の原理（Principle of Charity）」における積極的解釈と保守的解釈の対比や、クワイン的な「翻訳の不確定性」がもたらす再構成の自由度に対し、一つの形式的な示唆を与える。

---

<a id="toc-heading-21"></a>
## 2.4 多項式関手の始代数 $\mu F$ と終余代数 $\nu F$ の存在および非同型性

本節では、多項式自己関手 $F(X) = 1 \amalg (A \times X)$ について、(1) 一般のGrothendieckトポスにおける始代数・終余代数の存在、(2) 大域要素を持つ対象に対する両者の非同型性、(3) ブール・トポス（特に $\mathbf{Set}$）における有限リストと無限ストリームへの明示的直和分解、の3段階に分けて証明する。

### 定義 2.14（自己関手の代数・余代数と始代数 $\mu F$・終余代数 $\nu F$）
圏 $\mathbf{Con}$ 上の自己関手 $F: \mathbf{Con} \to \mathbf{Con}$ に対し：
1. **$F$-代数（$F$-Algebra）**とは対 $(X, \alpha: F(X) \to X)$ であり、その圏 $\mathrm{Alg}(F)$ の**始対象** $(\mu F, \mathrm{in}_F: F(\mu F) \xrightarrow{\sim} \mu F)$ を $F$ の**始代数（Initial Algebra）**と呼ぶ。任意の $F$-代数 $(X, \alpha)$ に対し、$\alpha \circ F(\mathrm{fold}(\alpha)) = \mathrm{fold}(\alpha) \circ \mathrm{in}_F$ を満たす一意な帰納射（Catamorphism）$\mathrm{fold}(\alpha): \mu F \to X$ が存在する。
2. **$F$-余代数（$F$-Coalgebra）**とは対 $(Y, \beta: Y \to F(Y))$ であり、その圏 $\mathrm{CoAlg}(F)$ の**終対象** $(\nu F, \mathrm{out}_F: \nu F \xrightarrow{\sim} F(\nu F))$ を $F$ の**終余代数（Terminal Coalgebra）**と呼ぶ（Lambekの補題により、構造射 $\mathrm{in}_F$ および $\mathrm{out}_F$ はともに同型射である）。任意の $F$-余代数 $(Y, \beta)$ に対し、$\mathrm{out}_F \circ \mathrm{unfold}(\beta) = F(\mathrm{unfold}(\beta)) \circ \beta$ を満たす一意な余帰納射（Anamorphism）$\mathrm{unfold}(\beta): Y \to \nu F$ が存在する。
3. 始代数 $\mu F$ 上に構造射 $\mathrm{in}_F^{-1}: \mu F \xrightarrow{\sim} F(\mu F)$ によって $F$-余代数構造を入れるとき、終余代数 $\nu F$ の普遍性から一意に定まる余代数準同型射
   $$\kappa_F \;:=\; \mathrm{unfold}(\mathrm{in}_F^{-1}) \;:\; \mu F \longrightarrow \nu F$$
   を、始代数から終余代数への**正準比較射（Canonical Comparison Morphism）**と呼ぶ。

### 命題 2.15（多項式自己関手 $F_A(X) = 1 \amalg (A \times X)$ における始代数と終余代数の存在・非同型性・直和分解）
非退化なGrothendieckトポス $\mathbf{Con}$（$0 \not\cong 1$）において、対象 $A \in \mathrm{Ob}(\mathbf{Con})$ に対する多項式自己関手
$$F_A(X) \;:=\; 1 \amalg (A \times X) \;:\; \mathbf{Con} \longrightarrow \mathbf{Con}$$
を考える。このとき、以下の3つの主張が成立する（注：$A \not\cong 0$ のとき $F_A(0) = 1 \not\cong 0$ かつ $F_A(1) = 1 \amalg A \not\cong 1$ であるため、$F_A$ 自身は左随伴関手でも右随伴関手でもない）：
1. **一般のGrothendieckトポスにおける始代数 $\mu F_A$ と終余代数 $\nu F_A$ の存在**：
   * 関手 $F_A$ は連結な $\omega$-鎖の余極限を保存し、Adámekの始代数構成により、始対象 $0$ からの反復余極限として有限リスト対象（自由モノイド対象）を与える始代数 $\mu F_A$ が存在する：
     $$\mu F_A \;\cong\; \varinjlim_{n < \omega} F_A^n(0) \;\cong\; \coprod_{n = 0}^{\infty} A^n \;=\; \mathrm{List}(A)$$
   * 関手 $F_A$ は終対象 $1$ からの連結な $\omega^{\mathrm{op}}$-逆鎖の極限を保存し、Adámekの双対構成により、終余代数 $\nu F_A$ が射影極限として存在する：
     $$\nu F_A \;\cong\; \varprojlim_{n < \omega} F_A^n(1)$$
2. **大域要素を持つ対象 $A$ に対する正準比較射の非同型性（$\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$）および $\mathrm{Eq}(s, \mathrm{id}_N) \cong 0$**：
   対象 $A$ が少なくとも1つの大域要素 $a: 1 \to A$ を持つとき（例えば $A = 1$ や $A = N$）、正準比較射 $\kappa_{F_A}: \mu F_A \rightarrowtail \nu F_A$ はモノ射であるが**同型射ではない**（$\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$）。また自然数対象 $1 \xrightarrow{z} N \xrightarrow{s} N$ において、後者射 $s$ と恒等射 $\mathrm{id}_N$ の等化子は始対象に同型である（$\mathrm{Eq}(s, \mathrm{id}_N) \cong 0$）。
3. **集合圏 $\mathbf{Set}$（およびブール・トポス）における明示的直和分解と濃度比較による対象非同型性**：
   基礎トポスが $\mathbf{Set}$（または排中律と可算従属選択公理を満たすブール・トポス）であるとき、終余代数 $\nu F_A$ は有限リスト対象 $\mu F_A = \coprod_{n=0}^{\infty} A^n$ と無限ストリーム対象 $A^{\mathbb{N}}$ の非交直和へと明示的に分解される：
   $$\nu F_A \;\cong\; \left( \coprod_{n = 0}^{\infty} A^n \right) \;\amalg\; A^{\mathbb{N}} \;=\; \mu F_A \amalg A^{\mathbb{N}}$$
   さらに $\mathbf{Set}$ において $2 \le |A| \le \aleph_0$ のとき $|\mu F_A| = \aleph_0 < 2^{\aleph_0} = |\nu F_A|$ であり、一般の無限基数 $\kappa = |A|$ で $\kappa^{\aleph_0} > \kappa$（例えば $\mathrm{cf}(\kappa) = \aleph_0$）を満たすときも $|\mu F_A| = \kappa < \kappa + \kappa^{\aleph_0} = \kappa^{\aleph_0} = |\nu F_A|$ となるため、正準比較射だけでなく**対象としても $\mu F_A \not\cong \nu F_A$** が成立する（注：$|A| = 1$ のときは $\kappa_{F_1} \notin \mathrm{Iso}(\mathbf{Set})$ であるが対象としては $|\mu F_1| = \aleph_0 = |\nu F_1|$ となるため、$\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$ と対象非同型 $\mu F_A \not\cong \nu F_A$ を明確に区別する）。

**証明**：
1. **（始代数の存在）**：デカルト閉性（公理G3）により直積関手 $(A \times -)$ は右随伴 $(-)^A$ を持つため、すべての小余極限を保存する。また有限余積 $1 \amalg (-)$ は非空な連結圏（特に順序数 $\omega = \{0 < 1 < 2 < \cdots\}$）からの余極限と可換である。したがって合成 $F_A(X) = 1 \amalg (A \times X)$ は $\omega$-鎖余極限を保存する。$F_A(0) = 1, \, F_A^2(0) = 1 \amalg A, \, F_A^n(0) \cong \coprod_{k=0}^{n-1} A^k$ と帰納的に計算されるため、Adámekの定理（Adámek 1974）により $\mu F_A \cong \varinjlim_{n<\omega} F_A^n(0) \cong \coprod_{n=0}^{\infty} A^n$ が始代数を与える。
   **（終余代数の存在）**：直積関手 $(A \times -)$ は極限の交換法則 $(A \times \varprojlim_n X_n) \cong \varprojlim_n (A \times X_n)$ を満たす。またGrothendieckトポス（公理G6）において2項余積 $1 \amalg (-)$ は互いに素（disjoint）かつ引き戻し普遍的（extensive）であるため、連結な $\omega^{\mathrm{op}}$-逆鎖 $1 \leftarrow F_A(1) \leftarrow F_A^2(1) \leftarrow \cdots$ に対する任意の錐 $f_n : Z \to 1 \amalg X_n$ の定義域の余積分解 $Z = Z_1 \amalg Z_2$ は $n$ に依らず一定となり、$F_A(\varprojlim_{n<\omega} F_A^n(1)) \cong 1 \amalg (A \times \varprojlim_{n<\omega} F_A^n(1)) \cong \varprojlim_{n<\omega} (1 \amalg (A \times F_A^n(1))) = \varprojlim_{n<\omega} F_A^{n+1}(1) \cong \varprojlim_{n<\omega} F_A^n(1)$ が成立する（Carboni–Lack–Walters 1993, Proposition 2.6; Barr 1993）。よって $\nu F_A := \varprojlim_{n<\omega} F_A^n(1)$ は $F_A$ の終余代数を与える。
2. **（補題：$\mathrm{Eq}(s, \mathrm{id}_N) \cong 0$ および $\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$）**：
   まず Peano–Lawvere の帰納法公理により $\mathrm{Eq}(s, \mathrm{id}_N) \cong 0$ を示す。部分対象 $P := \{n \in N \mid \neg(s(n) =_N n)\} \rightarrowtail N$ をとる。$z$ と $s$ は余積分解 $1 \amalg N \xrightarrow{\sim} N$ の互いに素な入射であるから $s(0) \neq 0$（すなわち $0 \in P$）が成立する。また $n \in P$（$s(n) \neq n$）と仮定すると、$s$ がモノ射（単射）であることから $s(s(n)) \neq s(n)$ すなわち $s(n) \in P$ が従う。Peano–Lawvere の帰納法公理により $P = N$（$\forall n \in N.\, s(n) \neq n$）となるため、等化子 $\mathrm{Eq}(s, \mathrm{id}_N)$ は始対象 $0$ に同型である。
   次に、正準比較射 $\kappa_{F_A} : \mu F_A \to \nu F_A$ のモノ射性を示す。極限射影 $p_n : \nu F_A \to F_A^n(1) \cong \left(\coprod_{k=0}^{n-1} A^k\right) \amalg A^n$ との合成 $p_n \circ \kappa_{F_A} : \coprod_{k=0}^{\infty} A^k \to F_A^n(1)$ は、帰納的定義により $k < n$ に対して第 $k$ 成分 $A^k$ をそのまま $F_A^n(1)$ の第 $k$ 成分 $A^k$ へ恒等に写し、$k \ge n$ に対しては $A^k$ を右端成分 $A^n$ へ射影する。いま平行射 $u, v : Z \rightrightarrows \mu F_A$ が $\kappa_{F_A} \circ u = \kappa_{F_A} \circ v$ を満たすとする。公理 G6（余積の引き戻し普遍性）により $Z \cong \coprod_{k, l \ge 0} Z_{k,l}$（$Z_{k,l} := (u^{-1} A^k) \times_Z (v^{-1} A^l)$）と分解される。$k \neq l$（一般性を失わず $k < l$）のとき $n := k + 1$ とおけば、$p_n \circ \kappa_{F_A} \circ u|_{Z_{k,l}}$ は第 $k$ 成分 $A^k$ に落ちる一方、$p_n \circ \kappa_{F_A} \circ v|_{Z_{k,l}}$ は第 $l$ 成分（または右端成分 $A^n$）に落ちるため、G6 の互いに素性より $Z_{k,l} \cong 0$ となる。また $k = l$ のとき $n := k + 1$ に対する第 $k$ 成分入射 $A^k \rightarrowtail F_A^n(1)$ はモノ射であるため $u|_{Z_{k,k}} = v|_{Z_{k,k}}$ が従う。よって $u = v$ であり、$\kappa_{F_A}$ はモノ射である。
   さらに、$A$ が大域要素 $a: 1 \to A$ を持つとする。終対象 $1$ 上に射 $\mathrm{inr} \circ \langle a, \mathrm{id}_1 \rangle: 1 \to 1 \amalg (A \times 1) = F_A(1)$ によって $F_A$-余代数構造を定めると、終余代数 $\nu F_A$ の普遍性から、すべての展開段階で右成分 $A \times (-)$ を選び続ける無限定数ストリーム射 $s_a: 1 \to \nu F_A$（$\mathrm{out}_{F_A} \circ s_a = \mathrm{inr} \circ \langle a, s_a \rangle$）が一意に誘導される。任意の $k \ge 0$ に対し、射影 $p_{k+1} \circ s_a : 1 \to F_A^{k+1}(1)$ は右端成分 $A^{k+1}$ を経由する一方、$p_{k+1} \circ \kappa_{F_A}|_{A^k}$ は第 $k$ 成分 $A^k$ を経由するため、G6 の互いに素性により $1 \times_{\nu F_A} A^k \cong 0$ がすべての $k \ge 0$ で成立する。再び G6（余積の引き戻し普遍性）により $1 \times_{\nu F_A} \mu F_A \cong \coprod_{k=0}^{\infty} (1 \times_{\nu F_A} A^k) \cong 0$ を得る。非退化性 $0 \not\cong 1$ により $s_a$ は $\kappa_{F_A}$ を経由して分解され得ず、したがって $\kappa_{F_A}$ は全射（エピ）ではなく、$\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$ が成立する。
3. **（$\mathbf{Set}$ における直和分解と濃度比較）**：$\mathbf{Set}$ において射影極限 $\varprojlim_{n<\omega} F_A^n(1)$ の要素は、整合的な近似列 $(x_1, x_2, \dots) \in \prod_{n=1}^{\infty} (\coprod_{k=0}^{n-1} A^k \amalg A^n)$ である。排中律により、各列は「ある最小の $n < \omega$ で長さが $n$ に確定して停止する列（$\coprod_{n=0}^{\infty} A^n$ の元）」か「すべての $n < \omega$ で長さ $n$ 以上の接頭辞を持ち無限に続く列（$\varprojlim_n A^n \cong A^{\mathbb{N}}$ の元）」のいずれか一方に排他的に分類される。よって $\nu F_A \cong (\coprod_{n=0}^{\infty} A^n) \amalg A^{\mathbb{N}}$ が成立する。濃度の評価について、$2 \le |A| \le \aleph_0$ のときは $|\mu F_A| = \sum_{n=0}^{\infty} |A|^n = \aleph_0 < 2^{\aleph_0} \le |A|^{\aleph_0} \le |\nu F_A|$（実際 $|A|^{\aleph_0} = 2^{\aleph_0}$）となり、一般の無限基数 $\kappa = |A|$ に対しては $|\mu F_A| = \sum_{n=0}^{\infty} \kappa^n = \aleph_0 \cdot \kappa = \kappa$、$|\nu F_A| = \kappa + \kappa^{\aleph_0} = \kappa^{\aleph_0}$ であるため、$\kappa^{\aleph_0} > \kappa$ のもとで $|\mu F_A| < |\nu F_A|$ すなわち $\mu F_A \not\cong \nu F_A$ が従う。$\square$

> **備考 2.15-B（有限的帰納構成と無限的余帰納展開の非同型性）**
> 命題2.15における始代数 $\mu F_A$ と終余代数 $\nu F_A$ の非同型性（$\kappa_{F_A} \notin \mathrm{Iso}$）は、有限的構成と無限的展開の構造的差異を定式化している。始代数 $\mu F_A = \mathrm{List}(A)$ は、始対象（$0$）から出発して有限回のステップで帰納的に構成された有限記号列・有限構造の領域（可能無限）を表す。これに対し終余代数 $\nu F_A$ は、終対象（$1$）から出発して反復的な観測・分解によって規定が段階的に展開される無限ストリームの領域を含む。両者が同型にならないことは、有限の記号列や帰納的定義（$\mu F_A$）によって余帰納的に展開される無限の応答列（$\nu F_A$ における $A^{\mathbb{N}}$ 成分）を尽くせないという構造的差異を示している。計算機科学の意味論との対比では、これは構文をボトムアップに畳み込む帰納的・表示的構成（始代数 $\mu F_A$）と、観測をトップダウンに展開する余帰納的・操作的振る舞い空間（終余代数 $\nu F_A$）の原理的ギャップに対応する（なお一般の非ブール・トポスでは対象非同型 $\mu F_A \not\cong \nu F_A$ ではなく、正準比較射の非同型 $\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$ として定式化される）。

---

<a id="toc-heading-22"></a>
## 2.5 無規定な世界 $W = \mathbf{1}_{\mathrm{Cat}}$ と理念的真理 $\mathrm{Verity}$ の媒介構造および非随伴性

『一般概念論における真理と世界の関係』で論じられた「無規定な世界そのもの $W = \mathbf{1}_{\mathrm{Cat}}$」「文脈化された世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$」「有限提示理論 $\mathbb{T}$」「理念的真理 $\mathrm{Verity} = \mathbb{T}_\infty$」の4項関係と、$W$ と $\mathrm{Verity}$ が直接の随伴対をなさない構造的理由を命題として定式化する。

### 定義 2.16（無規定な世界対象 $W := \mathbf{1}_{\mathrm{Cat}}$ と自明埋め込み）
いかなる特定の理論 $\mathbb{T}$ や概念的規定射も付与される以前の「無規定な世界（The Unspecified World）」を、1対象1恒等射のみからなる**内部終圏 $\mathbf{1}_{\mathrm{Cat}}$**（トポス $\mathbf{Con}$ の終対象 $1_{\mathbf{Con}}$ とは区別される圏対象）として
$$W \;:=\; \mathbf{1}_{\mathrm{Cat}}$$
と定義する。任意の理論 $\mathbb{T}$ と文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、一意な終関手 $!_{\mathbb{T}}: \mathbb{T} \to \mathbf{1}_{\mathrm{Cat}}$ に沿った引き戻し（定数図式関手）
$$\Delta_{\mathbb{T}} := {!_{\mathbb{T}}}^* \;:\; \bar{\mathbb{W}}_X(\mathbf{1}_{\mathrm{Cat}}) \simeq \mathbf{Con}/X \longrightarrow \bar{\mathbb{W}}_X(\mathbb{T}) = [\mathbb{T}, \mathbf{Con}/X]_{\mathrm{int}}$$
は、無規定な基底文脈の表現空間 $\bar{\mathbb{W}}_X(\mathbf{1}_{\mathrm{Cat}}) \simeq \mathbf{Con}/X$ を理論 $\mathbb{T}$ の世界表現空間 $\bar{\mathbb{W}}_X(\mathbb{T})$ へと埋め込む自明モデル関手を与える。

### 命題 2.17（世界 $W = \mathbf{1}_{\mathrm{Cat}}$ と理念的真理 $\mathrm{Verity} = \mathbb{T}_\infty$ の非随伴性と4段階媒介構造）
無規定な世界 $W = \mathbf{1}_{\mathrm{Cat}}$、局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$、有限提示算術的理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$、および第0章定義0.9・第9章定理9.11で定まる終余代数（理念的真理）$\mathrm{Verity} := \mathbb{T}_\infty \in \partial\mathbf{Th} \subset \mathrm{Ob}(\mathbf{Th}_\infty)$ の間には、以下の構造的性質が成立する：
1. **圏論的次元の相違による直接随伴の不成立**：
   $W = \mathbf{1}_{\mathrm{Cat}}$ は構文的規定を持たない内部終圏（トポス終対象 $1_{\mathbf{Con}}$ 上の自明圏）であるのに対し、$\mathrm{Verity} = \mathbb{T}_\infty = \varprojlim_{n<\omega} \mathrm{Philo}_0^n(1_{\mathrm{Th}})$ は理論のPro-圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ の境界クラス $\partial\mathbf{Th}$ に属する無限Pro-極限対象である。両者は同一の圏の間の互いに逆向きの関手ではないため、「$W \dashv \mathrm{Verity}$」のような直接の随伴対は定義上成り立たない。
2. **理論 $\mathbb{T}$ と世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ を介した媒介構造と非同型性**：
   世界 $W = \mathbf{1}_{\mathrm{Cat}}$ と理念的真理 $\mathrm{Verity}$ は、直接結合されるのではなく、有限の理論 $\mathbb{T}$ とその世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ を媒介として以下の3つの型整合的な関係鎖に分解される：
   * **起点と世界表現の定数図式随伴（内部圏 $\mathbb{T} \in \mathrm{Ob}(\mathrm{IntCat}(\mathbf{Con}))$）**：$\Delta_{\mathbb{T}} : \bar{\mathbb{W}}_X(\mathbf{1}_{\mathrm{Cat}}) \simeq \mathbf{Con}/X \to \bar{\mathbb{W}}_X(\mathbb{T})$ は左随伴 $\varinjlim_{\mathbb{T}}$（余極限）と右随伴 $\varprojlim_{\mathbb{T}}$（極限）を持つ。
   * **構文理論と意味論モデルの対応**：論理理論の束と部分対象・モデルの間には Galois 接続 $\mathrm{Th} \dashv \mathrm{Mod}$（第11章定義 11.3）および分類トポス同値 $\mathrm{Geom}(\mathbf{Con}/X, \mathcal{E}[\mathbb{T}]) \simeq \mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X)$（第8章定理 8.5）が成立する。
   * **有限算術理論と Pro-極限境界の断絶（$\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$）**：定数埋め込み $i_{\mathrm{Th}}: \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty$ の像 $i_{\mathrm{Th}}(\mathbb{T})$ は第9章定理9.12により余代数構造射を持たないため $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ と同型にならない（$i_{\mathrm{Th}}(\mathbb{T}) \not\simeq \mathrm{Verity}$）。

**証明**：(1) 随伴 $L \dashv R$ は2つの圏 $\mathcal{A}, \mathcal{B}$ の間の関手対 $L: \mathcal{A} \to \mathcal{B}, \, R: \mathcal{B} \to \mathcal{A}$ に対してのみ定義される概念であり、内部終圏 $W = \mathbf{1}_{\mathrm{Cat}}$ とPro-対象 $\mathbb{T}_\infty \in \mathrm{Ob}(\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}}))$ の間には定義されない。(2) 命題2.13において $F = {!_{\mathbb{T}}}: \mathbb{T} \to \mathbf{1}_{\mathrm{Cat}}$ と置けば $\varinjlim_{\mathbb{T}} \dashv \Delta_{\mathbb{T}} \dashv \varprojlim_{\mathbb{T}}$ が従い、中央の対応は第8章事実8.4・定理8.5（Diaconescuの定理）および第11章定義11.3（$\mathrm{Th} \dashv \mathrm{Mod}$）、右端の非同型性 $i_{\mathrm{Th}}(\mathbb{T}) \not\simeq \mathrm{Verity}$ および余代数射非存在は第9章定理9.12から従う。$\square$

> **備考 2.17-B（世界表現［意味］と真理表現［構文］の4項媒介）**
> 命題2.17は、概念以前の世界（無規定な $W = \mathbf{1}_{\mathrm{Cat}}$）と理念的真理（$\mathrm{Verity} = \mathbb{T}_\infty$）が無媒介には一致せず、有限の概念枠組み（理論 $\mathbb{T}$）と、それによって分節化された世界表現（$\bar{\mathbb{W}}_X(\mathbb{T})$）を媒介として接続される構造を圏論的に定式化している。ここで、$\bar{\mathbb{W}}_X(\mathbb{T})$ は特定文脈 $X$ と理論 $\mathbb{T}$ のもとでモデルとして与えられる世界表現（意味論的側面）であり、理論 $\mathbb{T}$ は到達不可能な極限 $\mathrm{Verity}$ を志向しつつ世界を切り取る公理的骨格としての真理表現（構文論的側面）である。特定理論の枠内でのモデル充足（意味の整合性）と、極限的真理（$\mathrm{Verity}$）とは区別される。

### 命題 2.18（起点 $W = \mathbf{1}_{\mathrm{Cat}}$ と極限 $\mathrm{Verity}$ の非対称性、および世界の無規定性から理論の複数性への一方向的帰結）
無規定な内部終圏 $W = \mathbf{1}_{\mathrm{Cat}} \in \mathrm{Ob}(\mathrm{IntCat}(\mathbf{Con}))$、局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$、有限提示理論 $\mathbb{T}$、および Pro-理論圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ の終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ に関し、以下の 3 点が成立する：

1. **起点と極限の射の向きの非対称性**：
   * 起点 $W = \mathbf{1}_{\mathrm{Cat}}$ は $\mathrm{IntCat}(\mathbf{Con})$ の終対象であり、任意の内部圏 $\mathbb{T}$ から一意な終関手 $!_{\mathbb{T}} : \mathbb{T} \to \mathbf{1}_{\mathrm{Cat}}$ が存在する一方、$\mathbf{1}_{\mathrm{Cat}}$ から各 $\mathbb{T}$ への一意な理論選択を強制する左随伴構造は存在しない（さらに $\Delta_{\mathbb{T}} = {!_{\mathbb{T}}}^*$ は各 $\mathbb{T}$ に依存して定まる）。
   * 極限 $\mathrm{Verity} = \mathbb{T}_\infty = \varprojlim_{n<\omega} i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ からは各有限反省段階への正準忘却射影 $\mathrm{pr}_n : \mathbb{T}_\infty \to i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ が存在するが、逆向きの余代数構造射 $\alpha : \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ は Gödel の第 2 不完全性定理により存在しない（$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$：第9章定理9.12）。また多項式自己関手における有限構成と無限観測の正準比較射も非同型である（$\kappa_{F_A} \notin \mathrm{Iso}$：命題2.15）。
2. **単一の無規定世界 $W = \mathbf{1}_{\mathrm{Cat}}$ のもとでの理論・世界表現の複数性**：
   単一の終圏 $W = \mathbf{1}_{\mathrm{Cat}}$ を共有しながら互いに非同値な複数の理論および世界表現が並立することは、以下の 3 つの独立した数理的機構から生じる：
   * **(a) 終圏の無規定性による自由度**：$\mathbf{1}_{\mathrm{Cat}}$ は固有の公理的制約を持たず、非退化トポス $\mathbf{Con}$ 内の任意の複数の非同値な内部圏 $\mathbb{T}_1, \mathbb{T}_2$（例えば空圏、離散 2 点圏、算術的構文圏等）に対して等しく終関手 $!_{\mathbb{T}_i}: \mathbb{T}_i \to \mathbf{1}_{\mathrm{Cat}}$ を許容する。
   * **(b) 文脈スライスの局所性と大域貼り合わせ障害**：文脈 $X$ 上の局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ において、被覆上の局所モデル族が与えられても 2 次コホモロジー障害 $H^2(X, L) \neq 0$ により大域モデルが存在しない場合があり、また大域モデルが存在する場合でも 1 次非アーベル障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0)) \neq 0$ により互いに非同型な複数の大域モデルが並立し得る（第8章命題8.10）。
   * **(c) 有限無矛盾算術理論における Gödel–Rosser 分岐**：任意の無矛盾かつ原始再帰的に公理化された算術的理論 $\mathbb{T} \supseteq \mathrm{HA}$ には、Rosser 文 $R_{\mathbb{T}}$ のような決定不能文（$\mathbb{T} \nvdash R_{\mathbb{T}}$ かつ $\mathbb{T} \nvdash \neg R_{\mathbb{T}}$）が存在し、演繹定理により $\mathbb{T} + R_{\mathbb{T}}$ と $\mathbb{T} + \neg R_{\mathbb{T}}$ はともに無矛盾かつ互いに非同値な 2 つの有限拡張理論へと分岐する（注：標準モデル $\mathbb{N}$ で真なる公理のみに制限した部分圏 $\mathbf{Th}_{\mathrm{arith}}$ では2値性により一方のみが残るが、無矛盾な有限拡張理論の全体においては真の分岐が反復的に生じる）。
3. **帰結の一方向性（非同値性）**：
   上記 (2) により「単一の無規定な終圏 $W = \mathbf{1}_{\mathrm{Cat}}$ の設定と有限性・局所文脈性 $\implies$ 互いに非同値な理論の複数性」という一方向の帰結は成立するが、その逆（「互いに非同値な複数の理論が存在する $\implies$ 唯一の終圏 $W$ が存在する」）は、終対象を持たない圏においても複数の非同値な対象が存在し得るため、論理的同値（$\iff$）としては成立しない。

**証明**：
(1) $\mathbf{1}_{\mathrm{Cat}}$ の終対象性は $\mathrm{IntCat}(\mathbf{Con})$ の定義から成り立つ。一方、もし $\mathbf{1}_{\mathrm{Cat}}$ が始対象でもあって任意の $\mathbb{T}$ へ一意射を持つならば、$\mathrm{IntCat}(\mathbf{Con})$ のすべての対象は少なくとも 1 つの大域対象を持つことになり、始対象 $0_{\mathbf{Con}}$ 上の空内部圏 $\mathbf{0}_{\mathrm{Cat}}$ の存在（非退化性 $0_{\mathbf{Con}} \not\cong 1_{\mathbf{Con}}$）に矛盾する。極限側の射の非対称性は第9章定理9.11・定理9.12および本節命題2.15による。
(2) (a) 非退化トポス $\mathbf{Con}$ において $0_{\mathbf{Con}} \not\cong 1_{\mathbf{Con}}$ より少なくとも空内部圏 $\mathbf{0}_{\mathrm{Cat}}$ と終圏 $\mathbf{1}_{\mathrm{Cat}}$（さらに離散圏 $\mathbf{1}_{\mathrm{Cat}} \amalg \mathbf{1}_{\mathrm{Cat}}$）は互いに非同値な内部圏であり、すべて一意に $\mathbf{1}_{\mathrm{Cat}}$ へ写る。(b) は第8章命題8.10、(c) は Heyting 算術 $\mathrm{HA}$ の無矛盾な原始再帰的拡張に対する直観主義的 Rosser 不完全性定理による（Rosser 文 $R_{\mathbb{T}}$ は $\Pi^0_1$ 文、すなわち $\Sigma^0_1$ 文の否定と $\mathrm{HA}$ 上同値であり、$\mathrm{HA} \vdash \neg\neg R_{\mathbb{T}} \leftrightarrow R_{\mathbb{T}}$ が成立するため、直観主義論理の演繹定理より $\mathbb{T} + R_{\mathbb{T}} \vdash \bot \iff \mathbb{T} \vdash \neg R_{\mathbb{T}}$ かつ $\mathbb{T} + \neg R_{\mathbb{T}} \vdash \bot \iff \mathbb{T} \vdash \neg\neg R_{\mathbb{T}} \iff \mathbb{T} \vdash R_{\mathbb{T}}$ となり、$\mathbb{T} \nvdash R_{\mathbb{T}}$ かつ $\mathbb{T} \nvdash \neg R_{\mathbb{T}}$ から双方の無矛盾性が従う）。
(3) 2 つの離散対象のみからなる圏（終対象を持たない圏）が反例を与えるため、逆向きの含意は成立しない。$\square$

### 表 2.1：起点限界 $W = \mathbf{1}_{\mathrm{Cat}}$ と極限限界 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ の非対称性対照表

| 比較軸 | 起点：無規定な世界 $W = \mathbf{1}_{\mathrm{Cat}}$ | 極限：理念的真理 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ |
| :--- | :--- | :--- |
| **所属圏と圏論的次元** | 内部圏の圏 $\mathrm{IntCat}(\mathbf{Con})$ の**終対象**（自明内部圏） | Pro-理論圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ の**境界対象**（$\notin \mathrm{EssIm}(i_{\mathrm{Th}})$） |
| **有限理論 $\mathbb{T}$ との射の向き** | 任意の $\mathbb{T}$ から一意な終関手 $!_{\mathbb{T}}: \mathbb{T} \to W$ が存在（$\Delta_{\mathbb{T}} = {!_{\mathbb{T}}}^*$ を誘導） | 反省鎖の各段階へ射影 $\mathrm{pr}_n : \mathbb{T}_\infty \to i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ が存在；逆向きの余代数射 $\mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ は非存在 |
| **無規定性／極限性の性格** | 公理的制約を課さない**出発点としての無規定性** | 有限段階での自己完結を許さない**到達不能な極限としての開放性** |

> **備考 2.18-A（数理的注意：圏論的次元と $\mathbf{Th}_{\mathrm{arith}}$ の範囲）**
> 1. $W = \mathbf{1}_{\mathrm{Cat}}$ は $\mathrm{IntCat}(\mathbf{Con})$ の内部終対象であって「有限非構成的な圏外対象」ではない。この点で、$\mathbf{Th}_{\mathrm{arith}}$ の外部境界に属する無限 Pro-極限 $\mathrm{Verity} \in \partial\mathbf{Th}$ とは数理的身分が異なり、両者を同一の「限界概念」の定義へ一括してはならない。
> 2. 命題2.18(2)(c) の分岐は、無矛盾な有限拡張理論の全体において成立する。第9章で定義される $\mathbf{Th}_{\mathrm{arith}}$ は標準モデル $\mathbb{N}$ における真理性（$\mathbb{N} \models A_{\mathbb{T}}$）を課して終余代数構成を正準化した部分圏であり、そこでは $\mathbb{N}$ 上の真偽により一方の枝が選択される点に注意されたい。
>

> **備考 2.18-B（「理論の複数性は世界の無規定性に由来する」）**
> 命題2.18は、単一の世界のもとで複数の理論が並立する理由を構造的に説明する。(1) $W = \mathbf{1}_{\mathrm{Cat}}$ の無規定性は「虚無」ではなく、特定の単一公理系に先立って複数の理論的切り出しを許容する未分節の所与に対応する。(2) 有限な理論構成は無規定な世界を直接把握するのではなく、特定の文脈 $X$ と有限理論 $\mathbb{T}$ を媒介とする。(3) 同時に、各理論は、文脈 $X$ における世界表現（モデル）との整合性という局所的制約と、自己の前提を問い直し $\mathrm{Verity}$ を志向する自己反省的制約（第9章）のもとにある。

### 命題 2.19（基本ファイブレーション各ファイバー上の相対的4項構造 $\mathfrak{D}(X)$ の基底変換保存性と脱文脈化による非対称破れ）
基本ファイブレーション $\mathrm{cod}: \mathbf{Con}^{\mathbf{2}} \to \mathbf{Con}$（定義2.1）の任意の基底対象（文脈）$X \in \mathrm{Ob}(\mathbf{Con})$ に対し、そのファイバー・スライストポス $\mathcal{E}_X := \mathbf{Con}/X$ 上で、局所終対象 $1_{\mathcal{E}_X} = (\mathrm{id}_X: X \to X)$ 上の自明内部終圏 $W_X := \mathbf{1}_{\mathrm{Cat}, \mathcal{E}_X}$、内部理論 $\mathbb{T}_X \in \mathrm{Ob}(\mathrm{IntCat}(\mathcal{E}_X))$、局所世界表現圏 $\bar{\mathbb{W}}_X(\mathbb{T}_X) = [\mathbb{T}_X, \mathcal{E}_X]_{\mathrm{int}}$（定数図式随伴 $\varinjlim_{\mathbb{T}_X} \dashv \Delta_{\mathbb{T}_X} \dashv \varprojlim_{\mathbb{T}_X}$ 付き）、および小意味領域 $\mathcal{S}_{X, 0}$ の Pro/Ind 完備化境界クラス $\partial\mathcal{S}_X$（第8章定義8.12）の4要素からなる**相対的4項構造** $\mathfrak{D}(X) := (W_X, \bar{\mathbb{W}}_X(\mathbb{T}_X), \mathbb{T}_X, \partial\mathcal{S}_X)$ を定義する（$X = 1_{\mathbf{Con}}$ のとき $\mathcal{E}_{1_{\mathbf{Con}}} \simeq \mathbf{Con}$ となり命題2.17の大域構造を回収する）。このとき、文脈遷移に関し以下の非対称性が成立する：

1. **限定方向（基底変換引き戻し $u^*: \mathcal{E}_X \to \mathcal{E}_Y$）による相対4項構造の関手的保存**：
   任意の文脈射 $u: Y \to X$ に対する引き戻し関手 $u^*: \mathcal{E}_X \to \mathcal{E}_Y$ は有限極限・有限余極限・指数対象・部分対象分類子を保存する論理関手であり、したがって内部圏の圏の間に関手 $u^*_{\mathrm{Cat}}: \mathrm{IntCat}(\mathcal{E}_X) \to \mathrm{IntCat}(\mathcal{E}_Y)$ を誘導する。特に局所終圏 $u^*_{\mathrm{Cat}}(W_X) \simeq W_Y$ および定数図式随伴トリプル $\varinjlim_{\mathbb{T}} \dashv \Delta_{\mathbb{T}} \dashv \varprojlim_{\mathbb{T}}$ が保存される。さらに文脈の鎖 $Z \xrightarrow{v} Y \xrightarrow{u} X \xrightarrow{!_X} 1_{\mathbf{Con}}$ に対し擬関手性 $(u \circ v)^* \cong v^* \circ u^*$ が成立するため、大域の媒介構造は任意の有限階層で自己相似的に展開される。
2. **脱文脈化方向（左随伴 $\mathcal{K}_X^\exists = \Sigma_{!_X}: \mathcal{E}_X \to \mathbf{Con}$）による階層差の露出**：
   非自明な文脈 $X \not\cong 1_{\mathbf{Con}}$ に対して外延的批判関手 $\mathcal{K}_X^\exists = \Sigma_{!_X}$ を作用させると、局所起点の台対象 $1_{\mathcal{E}_X} = (\mathrm{id}_X: X \to X)$ は大域終対象 $1_{\mathbf{Con}}$ へ保存されず $\mathcal{K}_X^\exists(1_{\mathcal{E}_X}) = X \not\cong 1_{\mathbf{Con}}$ へと相対化される（第6章定理6.4）。さらに相対射 $f: X \to Y$ に沿う依存和 $\Sigma_f$ のもとでも $\Sigma_f(1_{\mathcal{E}_X}) = (f: X \to Y) \not\cong 1_{\mathcal{E}_Y}$（$f$ が同型でない限り）となる。一方、大域起点 $W = \mathbf{1}_{\mathrm{Cat}}$ は基底終対象 $1_{\mathbf{Con}}$ 上のファイバー $\mathcal{E}_{1_{\mathbf{Con}}} \simeq \mathbf{Con}$ に属する内部終圏としてそれ以上の上位脱文脈化を持たず、また大域極限 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ は第9章定理9.12によりいかなる有限提示算術理論 $i_{\mathrm{Th}}(\mathbb{T})$ とも同型にならない外部境界対象として留まる。

**証明**：
(1) 初等トポスにおける任意の射 $u: Y \to X$ に沿った引き戻し $u^*: \mathbf{Con}/X \to \mathbf{Con}/Y$ が論理関手であること（Johnstone 2002, Theorem A2.3.1）により、$u^*$ は有限極限（特に終対象 $1_{\mathcal{E}_X}$ と引き戻し $T_1 \times_{T_0} T_1$）を保存するため内部圏・内部関手および内部図式の構造を保存し、$u^*_{\mathrm{Cat}}(W_X) \simeq W_Y$ が従う。擬関手性 $(u \circ v)^* \cong v^* \circ u^*$ は基本ファイブレーション（定義2.1・定義2.2・事実2.3）の直接の帰結である。
(2) $\mathcal{K}_X^\exists(1_{\mathcal{E}_X}) = \Sigma_{!_X}(\mathrm{id}_X) = X \not\cong 1_{\mathbf{Con}}$ および $\Sigma_f(\mathrm{id}_X) = (f: X \to Y)$ は依存和の定義（合成による後合成）と第6章定理6.4による。$\mathrm{Verity} \in \partial\mathbf{Th}$ の非到達性は第9章定理9.12による。$\square$

> **備考 2.19-A（数理的注意：大域両極 $W$ と $\mathrm{Verity}$ の身分の再確認）**
> 備考2.18-A で注意した通り、命題2.19(2)においても、大域起点 $W = \mathbf{1}_{\mathrm{Cat}}$ は $\mathrm{IntCat}(\mathbf{Con})$ の**内部終対象**であって圏外境界ではなく、任意の文脈 $X$ への引き戻し $F_X = {!_X}^*$ によって局所終圏 $W_X$ へと内部的に写される。これに対し $\mathrm{Verity} \in \partial\mathbf{Th}$ は Pro-理論圏の**外部境界対象**である。両者はそれぞれ「基本ファイブレーション最外部の内部終圏」と「Pro-完備化の外部極限境界」という異なる数学的身分として、相対4項構造の入れ子全体の両端を定めている。
>

> **備考 2.19-B（大域宇宙と個別文脈の自己相似的入れ子構造）**
> 命題2.19は、「無規定な所与（$W$）—世界表現（$\bar{\mathbb{W}}$）—理論（$\mathbb{T}$）—到達不能な理念的極限（$\partial\mathcal{S} / \mathrm{Verity}$）」という4項媒介構造が、宇宙全体の大域レベルだけでなく、任意の個別専門領域・歴史的文脈 $X$ の内部でも、その文脈の前提 $W_X$ を仮の起点として自己相似的に現れることを示している。同時に、限定方向（$u^*$）では入れ子状に保存されるこの相似性が、脱文脈化方向（$\mathcal{K}_X^\exists$）においては破れ、局所的起点 $W_X$ が相対的な一仮説 $X$ へと露出する非対称性が、個別文脈の相対化に対応する数理的構造を与えている。

---

<a id="toc-heading-23"></a>
# 第3章：類種的定義・述語化・本質の圏論化とCantor制約

本章では、伝統的論理学における類種的定義（類＋種差）をファイバー積（引き戻し）と余ファイバー和（押し出し）の双対として定式化し、高次トポス $\mathbf{Con}_\infty$ におけるホモトピー押し出しと創発の条件（命題3.3）、米田・余米田埋め込みによる述語関手 $\mathrm{is}_B / \mathrm{has}_A$（事実3.4・命題3.6）、デカルト閉カリー化による高階述語化と固有インデックス $\ulcorner \Phi_B \urcorner$ による評価復元（命題3.8）、一般トポスにおけるCantor対角線制約（命題3.10）と累積的単価宇宙階層による階層的内部化（定義3.11・定理3.12）、ならびに基底概念 $X$ からの概念構成の範疇体系——4軸生成マトリクス（命題3.13）、過不足性を除去した4段階構造階層 $\mathcal{L}_0 \subset \mathcal{L}_1 \subset \mathcal{L}_2 \subset \mathcal{L}_3$（定義3.14）、および有限構文完全性・公理的独立性・商構文木一意性・完備化構造（定理3.15–3.18）——を定式化する。

---

<a id="toc-heading-24"></a>
## 3.1 類種的定義の圏論的定式化とホモトピー押し出しによる創発条件

### 定義 3.1（外延的類種定義：引き戻し / Pullback）
概念 $A \in \mathrm{Ob}(\mathbf{Con})$ が上位類概念 $G$（Genus）と種差概念 $D$（Differentia）の共通規定対象 $S$（基底特徴空間）上の交差として定義されるとは、規定射 $p_G: G \to S$ および $p_D: D \to S$ に沿った**引き戻し（ファイバー積）**
$$A \;:=\; G \times_S D$$
および普遍射影射 $\pi_G: A \to G$（種から類への包摂射）、$\pi_D: A \to D$（種から種差への充足射）の組 $(A, \pi_G, \pi_D)$ として与えられることをいう：
$$\begin{array}{ccc}
A = G \times_S D & \xrightarrow{\;\pi_D\;} & D \\
\Big\downarrow \pi_G & \lrcorner & \Big\downarrow p_D \\
G & \xrightarrow[\;p_G\;]{} & S
\end{array}$$
特に $p_G, p_D$ が部分対象包含 $G \rightarrowtail S, \, D \rightarrowtail S$ であるとき、$A = G \land D \in \mathrm{Sub}(S)$ は部分対象束における共通部分（外延的限定）に一致する。

### 定義 3.2（内包的合成定義：押し出し / Pushout）
概念 $B \in \mathrm{Ob}(\mathbf{Con})$ が共通の基底概念 $C$ から分岐する2つの規定射 $i_1: C \to M_1, \, i_2: C \to M_2$ の統合として定義されるとは、これらに沿った**押し出し（余ファイバー和 / アマルガム結合）**
$$B \;:=\; M_1 \amalg_C M_2$$
および普遍包含射 $j_1: M_1 \to B$、$j_2: M_2 \to B$ の組 $(B, j_1, j_2)$ として与えられることをいう：
$$\begin{array}{ccc}
C & \xrightarrow{\;i_2\;} & M_2 \\
\Big\downarrow i_1 & \ulcorner & \Big\downarrow j_2 \\
M_1 & \xrightarrow[\;j_1\;]{} & B = M_1 \amalg_C M_2
\end{array}$$

> **備考 3.2-B（アリストテレス的類種定義と概念合成の双対性）**
> アリストテレスよりポール・ロワイヤル論理学にいたる伝統的論理学における概念規定の2つの基本形式は、定義3.1および定義3.2の普遍性によって双対化される：
> 1. **外延的限定（引き戻し）**：「人間とは理性的な（種差 $D$）動物（類 $G$）である」という類種的定義は、類が持つ属性空間 $S$ において種差条件を引き戻す操作（$A = G \times_S D$）であり、上位概念の外延を交差によって絞り込む分析的操作を表す。
> 2. **内包的融合（押し出し）**：これに対し、共通の基盤 $C$ を持つ2つの概念 $M_1, M_2$ から新たな概念 $B = M_1 \amalg_C M_2$ を構成する操作は、互いの内包的規定をアマルガム結合する総合的操作を表す。米田埋め込み $y$ が引き戻し（極限）を保存し、余米田埋め込み $z: \mathbf{Con} \hookrightarrow [\mathbf{Con}, \mathbf{Set}]^{\mathrm{op}}$ が押し出し（余極限）を関手圏の極限へ変換することは、外延の絞り込みと内包の統合が圏論的双対（極限と余極限の双対）の関係にあることを示している。
> 3. **静的辞書モデル（ポルフュリオスの樹）の限界と百科事典的ネットワーク（「規制された百科事典」）**：伝統的な類種定義を単一階層木（各非根対象の上位類への既約規定射が高々1本であるやせた圏）かつ有限個の孤立的意味素の積として閉じる「静的辞書モデル」は、非退化トポス $\mathbf{Con}_{\mathrm{geom}}$（および $\mathbf{Con}_\infty$）の大域構造としては維持不能である。すなわち、(i) 複数の異なる上位類 $G_1, G_2$ への規定射を併せ持つ交差分類（引き戻し $G_1 \times_S G_2$）が単一木構造を破り、(ii) 米田・余米田埋め込み（事実3.4・命題3.6）のもとで各概念・種差は孤立した原子ではなく圏全体の射網によって相互規定され、(iii) 異なる枝に属する概念の結合が単なる空交差 $0$ ではなく押し出し・ホモトピー押し出し（定義3.2・命題3.3）として新たな構造を生成する。ウンベルト・エーコ（Eco 1984, 1993）が論じた「辞書モデルからリゾーム状の百科事典モデルへの転換」は、本体系では大域的な非木的トポス構造を基底としつつ、「辞書」を特定主題文脈 $X$ へのスライス限定 $F_X$ および局所的古典化・不動点抽出（二重否定層化 $\mathbf{a}_{\neg\neg}$ や第4章系4.5の静的 FCA 断面）によって実用的目的のために一時的に切り出された局所構造（「規制された百科事典」）として位置づける見方と整合する（なお、百科事典的ネットワークにおける連想の近さや共起勾配の定量的記述には、純粋なトポス構造に加えて第4章の外部 $\bar{\mathbb{R}}_+$-計量ゲージを要する）。

### 命題 3.3（高次トポス $\mathbf{Con}_\infty$ におけるホモトピー押し出しと高次ホモトピー群の創発条件）
高次トポス $\mathbf{Con}_\infty$ において、幾何学的射の逆像関手 $\Delta_\infty: \mathbf{Spc} \to \mathbf{Con}_\infty$（その $0$-切断制限を $\Delta_0: \mathbf{Set} \to \mathbf{Con}_{\mathrm{geom}} = \tau_{\le 0}\mathbf{Con}_\infty$ と記す）によって集合のスパン図式 $M_1 \xleftarrow{i_1} C \xrightarrow{i_2} M_2$（$M_1, M_2, C \in \mathrm{Ob}(\mathbf{Set})$）から誘導される $0$-切断対象のスパン $\Delta_0(M_1) \xleftarrow{\Delta_0(i_1)} \Delta_0(C) \xrightarrow{\Delta_0(i_2)} \Delta_0(M_2)$ を考える。このスパンが定める二部グラフ $\Gamma$（頂点集合 $V(\Gamma) := M_1 \amalg M_2$、辺集合 $E(\Gamma) := C$、各辺 $c \in C$ の両端点を $i_1(c) \in M_1$ と $i_2(c) \in M_2$ とする）およびその幾何学的実現（1次元CW複体）$|\Gamma| \in \mathbf{Spc}$ に対し、以下が成立する：

1. **1-トポス押し出しとホモトピー押し出しの乖離**：
   $\mathbf{Con}_{\mathrm{geom}} = \tau_{\le 0}\mathbf{Con}_\infty$ における通常の押し出し $B_0 := \Delta_0(M_1) \amalg_{\Delta_0(C)} \Delta_0(M_2)$ は、$\mathbf{Con}_\infty$ における**ホモトピー押し出し（Homotopy Pushout）** $B_\infty := \Delta_0(M_1) \amalg_{\Delta_0(C)}^{\mathbb{L}} \Delta_0(M_2) \simeq \Delta_\infty(|\Gamma|)$ に $0$-切断反射関手 $\tau_{\le 0}$ を適用したものに一致する：
   $$B_0 \;\simeq\; \tau_{\le 0}\left( \Delta_0(M_1) \amalg_{\Delta_0(C)}^{\mathbb{L}} \Delta_0(M_2) \right)$$
2. **連結グラフの1次Betti数と内部基本群 $\pi_1^{\mathrm{int}}$ による高次ループ創発の必要十分条件**：
   基点 $b_0 \in V(\Gamma)$（対応する大域基点 $b: 1 \to B_\infty$）が属する $\Gamma$ の連結成分を $\Gamma_{b_0}$ とする。このとき、非退化な高次トポス $\mathbf{Con}_\infty$（$0 \not\cong 1$）における $B_\infty$ の内部基本群対象 $\pi_1^{\mathrm{int}}(B_\infty, b) := \tau_{\le 0}\left(\Omega(B_\infty, b)\right) \in \mathrm{Grp}(\mathbf{Con}_{\mathrm{geom}})$ は定数群対象 $\Delta_0(\pi_1(|\Gamma|, b_0))$ に同型であり、したがって**1次ループ構造（非自明な基本群）が創発するための必要十分条件は、連結グラフ $\Gamma_{b_0}$ の1次Betti数 $b_1(\Gamma_{b_0})$ が正であること（すなわち $\Gamma_{b_0}$ がサイクルを含むこと）**である：
   $$b_1(\Gamma_{b_0}) > 0 \;\Longleftrightarrow\; \pi_1^{\mathrm{int}}(B_\infty, b) \;\cong\; \Delta_0\left(\pi_1(|\Gamma|, b_0)\right) \;\not\cong\; 1$$
   （特に $M_1 = 1, \, M_2 = 1, \, C = \{c_1, c_2\}$ のとき $|\Gamma| \simeq S^1$ であり $b_1(\Gamma) = 1 > 0$ より $\pi_1^{\mathrm{int}}(B_\infty, b) \cong \Delta_0(\mathbb{Z}) \not\cong 1$ となる。逆に、$|\Gamma_{b_0}|$ が木であるとき $b_1(\Gamma_{b_0}) = 0$ となり $\pi_1^{\mathrm{int}}(B_\infty, b) \cong 1$ である。）

**証明**：

1. 左随伴 $\tau_{\le 0} \dashv i_0$ はすべてのホモトピー余極限を $\tau_{\le 0}\mathbf{Con}_\infty$ の余極限へ保存するため、$\tau_{\le 0}(\Delta_0(M_1) \amalg_{\Delta_0(C)}^{\mathbb{L}} \Delta_0(M_2)) \simeq \tau_{\le 0}\Delta_0(M_1) \amalg_{\tau_{\le 0}\Delta_0(C)} \tau_{\le 0}\Delta_0(M_2) = \Delta_0(M_1) \amalg_{\Delta_0(C)} \Delta_0(M_2)$ が成立する。
2. 空間の圏 $\mathbf{Spc}$ において、1次元CW複体 $|\Gamma|$ は離散集合のホモトピー押し出し $|\Gamma| \simeq M_1 \amalg_C^{\mathbb{L}} M_2$ として構成される。幾何学的射の逆像関手 $\Delta_\infty: \mathbf{Spc} \to \mathbf{Con}_\infty$ はすべての余極限と有限ホモトピー極限（特に引き戻しとループ空間 $\Omega$）を保存し、さらに各切断次数の切断関手 $\tau_{\le k}$ と可換である（$\tau_{\le k} \circ \Delta_\infty \simeq \Delta_\infty \circ \tau_{\le k}$：Lurie 2009, Proposition 5.5.6.28）。したがって、
   $$B_\infty \;\simeq\; \Delta_\infty\left(M_1 \amalg_C^{\mathbb{L}} M_2\right) \;\simeq\; \Delta_\infty(|\Gamma|)$$
   であり、基点 $b = \Delta_\infty(b_0)$ におけるループ空間の $0$-切断をとると、
   $$\pi_1^{\mathrm{int}}(B_\infty, b) \;=\; \tau_{\le 0}\left(\Omega\left(\Delta_\infty(|\Gamma|), \, \Delta_\infty(b_0)\right)\right) \;\cong\; \tau_{\le 0}\left(\Delta_\infty\left(\Omega(|\Gamma|, b_0)\right)\right) \;\cong\; \Delta_0\left(\pi_0\left(\Omega(|\Gamma|, b_0)\right)\right) \;=\; \Delta_0\left(\pi_1(|\Gamma|, b_0)\right)$$
   が得られる。連結1次元CW複体 $|\Gamma_{b_0}|$ は階数 $b_1(\Gamma_{b_0})$ の自由群を基本群に持つため、$b_1(\Gamma_{b_0}) > 0 \iff \pi_1(|\Gamma|, b_0) \neq \{1\}$（すなわち $|\pi_1(|\Gamma|, b_0)| \ge 2$）が成立する。ここで左随伴 $\Delta_0: \mathbf{Set} \to \mathbf{Con}_{\mathrm{geom}}$ は余積を保存し（$\Delta_0(G) \cong \coprod_{g \in G} 1$）、非退化なGrothendieckトポスにおけるGiraud公理G6（余積の互いに素性）により、任意の異なる2元 $g_1 \neq g_2 \in G$ に対する余積入射 $\iota_{g_1}, \iota_{g_2}: 1 \to \Delta_0(G)$ の引き戻しは始対象 $0 \not\cong 1$ となるため、$\Delta_0$ は非単元性を反映する（$|G| \ge 2 \implies \Delta_0(G) \not\cong 1$）。他方、$|G| = 1$ ならば $\Delta_0(\{1\}) \cong 1$ である。以上より、$b_1(\Gamma_{b_0}) > 0 \iff \pi_1^{\mathrm{int}}(B_\infty, b) \cong \Delta_0(\pi_1(|\Gamma|, b_0)) \not\cong 1$ が必要十分条件である。$\square$

> **備考 3.3-B（概念合成における高次構造の創発と非還元性）**
> 命題3.3は、「2つの既存の概念 $M_1, M_2$ を共通の基底 $C$ を介して結合（概念合成）したとき、なぜ1-圏レベルの平面的な押し出し（$B_0 = \tau_{\le 0}B_\infty$）には還元できない非自明な高次構造（$\pi_1(B_\infty) \neq 0$）が創発するのか」という問題を、共通基底 $C$ における複数の独立な規定経路の貼り合わせによる高次ホモトピー群の生成として数学的に定式化している。静的辞書モデルでは異なる類に属する概念の結合はカテゴリー違反（空交差 $0$）として排除されるのに対し、共通の解釈項核 $C$ を介したホモトピー押し出し $B_\infty = M_1 \amalg_C^{\mathbb{L}} M_2$ は、複数の独立な媒介経路が張る非自明なループ構造（$\pi_1^{\mathrm{int}}(B_\infty, b) \not\cong 1$；命題3.3(2)の離散スパン表現では $b_1(\Gamma_{b_0}) > 0$）としてメタファーや概念融合の創発的側面（Fauconnier–Turner 2002; Eco 1984）に対応する形式構造を与える。

---

<a id="toc-heading-25"></a>
## 3.2 米田・余米田の補題と述語関手 $\mathrm{is}_B / \mathrm{has}_A$

### 事実 3.4（米田の補題および余米田の補題：Yoneda Lemma）
局所小な圏 $\mathbf{Con}$ において、任意の反変関手 $F: \mathbf{Con}^{\mathrm{op}} \to \mathbf{Set}$、共変関手 $G: \mathbf{Con} \to \mathbf{Set}$、および対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、以下の自然全単射が成立する：
$$\mathrm{Nat}\left(\mathrm{Hom}_{\mathbf{Con}}(-, X), \, F\right) \;\xrightarrow{\;\sim\;}\; F(X), \qquad \alpha \longmapsto \alpha_X(\mathrm{id}_X)$$
$$\mathrm{Nat}\left(\mathrm{Hom}_{\mathbf{Con}}(X, -), \, G\right) \;\xrightarrow{\;\sim\;}\; G(X), \qquad \beta \longmapsto \beta_X(\mathrm{id}_X)$$
特に、米田埋め込み $y: \mathbf{Con} \hookrightarrow [\mathbf{Con}^{\mathrm{op}}, \mathbf{Set}]$ および余米田埋め込み $z: \mathbf{Con} \hookrightarrow [\mathbf{Con}, \mathbf{Set}]^{\mathrm{op}}$ はともに充満忠実（Fully Faithful）であり、対象 $A, B \in \mathrm{Ob}(\mathbf{Con})$ について以下が同値である：
$$y(A) \cong y(B) \;\Longleftrightarrow\; A \cong B \;\Longleftrightarrow\; z(A) \cong z(B)$$

### 定義 3.5（外延的被規定関手 $\mathrm{is}_B$ と内包的規定関手 $\mathrm{has}_A$）
任意の対象 $A, B \in \mathrm{Ob}(\mathbf{Con})$ に対し、米田埋め込みおよび余米田埋め込みの形式的エイリアスとして以下の2つの関手を定義する：

1. **外延的被規定関手（コピュラ述語関手）$\mathrm{is}_B$**：
   $$\mathrm{is}_B \;:=\; y(B) \;=\; \mathrm{Hom}_{\mathbf{Con}}(-, B) \;:\; \mathbf{Con}^{\mathrm{op}} \longrightarrow \mathbf{Set}, \qquad X \longmapsto \mathrm{is}_B(X) := \mathrm{Hom}_{\mathbf{Con}}(X, B)$$
2. **内包的規定関手（属性保持関手）$\mathrm{has}_A$**：
   $$\mathrm{has}_A \;:=\; z(A) \;=\; \mathrm{Hom}_{\mathbf{Con}}(A, -) \;:\; \mathbf{Con} \longrightarrow \mathbf{Set}, \qquad Y \longmapsto \mathrm{has}_A(Y) := \mathrm{Hom}_{\mathbf{Con}}(A, Y)$$

### 命題 3.6（$\mathrm{is}_B$ と $\mathrm{has}_A$ の双対随伴同値と規定性の表現）
任意の対象 $A, B \in \mathrm{Ob}(\mathbf{Con})$ に対し、規定射 $f: A \to B$ の集合に関して以下の恒等同値が成立する：
$$\mathrm{is}_B(A) \;=\; \mathrm{Hom}_{\mathbf{Con}}(A, B) \;=\; \mathrm{has}_A(B)$$
さらに事実3.4により、関手 $\mathrm{is}_B$（$B$-被規定性プロファイル）の自然同型類は対象 $B$（$B$ 性という代表対象）の同型類を一意に決定し、関手 $\mathrm{has}_A$（$A$-内包プロファイル）の自然同型類は対象 $A$ の同型類を一意に決定する。

> **備考 3.6-B（コピュラ『である $\mathrm{is}_B$』と所有『をもつ $\mathrm{has}_A$』の言語哲学的分析）**
> 1. **主語・述語と実体・属性の双対統合**：自然言語における2つの基本文型、すなわち「人間は理性的である（コピュラ判断：$A$ is $B$）」と「人間は理性をもつ（属性所有判断：$A$ has $B$）」は、伝統哲学において主語・述語の非対称性や実体・属性の二元論として論じられてきた。命題3.6が示す通り、圏論の視点においては、これらは単一の規定射 $f \in \mathrm{Hom}_{\mathbf{Con}}(A, B)$ に対する米田埋め込み $\mathrm{is}_B(A)$（終点 $B$ から見た反変的被規定性・包摂）と余米田埋め込み $\mathrm{has}_A(B)$（始点 $A$ から見た共変的規定性・属性発信）という、同一事態（ホム集合の元）に対する双対な視点である。主語による述語への外延的所属と、述語による主語の内包的規定は、単一の射の両面として整合的に表される。
> 2. **固定型文法（DisCoCat）と関手的品詞転換の対比**：プレグループ文法やコンパクト閉圏に基づく標準的な DisCoCat 意味論では、各語彙に固定された文法型（名詞 $n$、自動詞 $n^r \otimes s$ 等）が事前に割り当てられるため、文脈に応じた品詞転換（名詞の述語化や動詞の名詞化・コト化）をそのままでは表現しにくい。これに対し本枠組みでは、単一の概念対象 $B \in \mathrm{Ob}(\mathbf{Con})$（および部分対象 $B \rightarrowtail D$）を起点として、(i) 米田埋め込み $y(B) = \mathrm{is}_B$ および特性射 $\chi_B: D \to \Omega$ による形容詞・述語化、(ii) デカルト閉カリー化 $\ulcorner \chi_B \urcorner: 1 \to \Omega^D$（第3.3節）による抽象名詞化（「B性」「Bであること」）、(iii) スライス圏への引き戻し $F_I(B) = (B \times I \to I)$ による副詞的・文脈依存的修飾化が、いずれも普遍的な関手操作として可逆に構成される。

---

<a id="toc-heading-26"></a>
## 3.3 述語の内部化・カリー化階層と固有インデックス $\ulcorner \Phi_B \urcorner$ による評価復元

### 定義 3.7（部分対象としての述語とデカルト閉カリー化階層）
基底対象（議論領域）$D \in \mathrm{Ob}(\mathbf{Con})$ 上の部分対象 $m_P: P \rightarrowtail D$ に対し、公理G4により一意に対応する特性射 $\chi_P: D \to \Omega$ を $D$ 上の**1階内部述語（Internal Predicate）**と呼ぶ。さらに公理G3（デカルト閉性）の随伴 $(-\times D) \dashv (-)^D$ により、特性射 $\chi_P: 1 \times D \to \Omega$ の転置として定まる大域要素
$$\ulcorner \chi_P \urcorner \;:\; 1 \longrightarrow \Omega^D$$
を述語 $P$ の**内部化された名前（Name of the Predicate）**と呼ぶ。同様に、高階べき対象 $\mathcal{P}^{(n)}(D)$（$\mathcal{P}^{(0)}(D) := D, \, \mathcal{P}^{(n+1)}(D) := \Omega^{\mathcal{P}^{(n)}(D)}$）上の特性射 $\Phi^{(n)}: \mathcal{P}^{(n)}(D) \to \Omega$ は、カリー化により段階的に高階関数空間の大域要素 $\ulcorner \Phi^{(n)} \urcorner: 1 \to \mathcal{P}^{(n+1)}(D)$ へと内部化される。

### 命題 3.8（標的概念 $B$ に固有の内部化ルール $\ulcorner \Phi_B \urcorner$ と評価射による規定射の復元）
基準対象（プローブ領域）$V \in \mathrm{Ob}(\mathbf{Con})$ と任意の標的概念 $B \in \mathrm{Ob}(\mathbf{Con})$ に対し、内部ホム対象 $B^V$ を「$V$ 上に制限された $B$-被規定性の内部表現空間」とする。このとき：

1. **標的固有ルール $\ulcorner \Phi_B \urcorner$ の内部化**：
   基準対象 $V$ から $B$ への規定作用 $\Phi_B: 1 \times V \to B$ は、デカルト閉カリー化によって標的概念 $B$ の固有インデックスをもつ大域要素
   $$\ulcorner \Phi_B \urcorner \;:\; 1 \longrightarrow B^V$$
   と一対一に対応する。
2. **評価射 $\mathrm{ev}_{V,B}$ による個別規定射 $f: A \to B$ の復元**：
   任意の対象 $A$ が基準領域への位置づけ射 $a: A \to V$ を持つとき、標的 $B$ に固有のルール $\ulcorner \Phi_B \urcorner \circ !_A: A \to B^V$ と位置づけ射 $a: A \to V$ を結合し、評価射 $\mathrm{ev}_{V,B}: B^V \times V \to B$ を合成することで、規定射 $f_B = \Phi_B \circ \langle !_A, a \rangle: A \to B$ が以下の合成図式により一意に復元される：
   $$A \;\xrightarrow{\;\langle \ulcorner \Phi_B \urcorner \circ !_A, \; a \rangle\;}\; B^V \times V \;\xrightarrow{\;\mathrm{ev}_{V, B}\;}\; B$$

**証明**：随伴 $(-\times V) \dashv (-)^V$ の普遍性により $\mathrm{ev}_{V,B} \circ (\ulcorner \Phi_B \urcorner \times \mathrm{id}_V) = \Phi_B: 1 \times V \to B$ が成立する。この両辺に右から $\langle !_A, a \rangle: A \to 1 \times V$ を合成すれば、$(\ulcorner \Phi_B \urcorner \times \mathrm{id}_V) \circ \langle !_A, a \rangle = \langle \ulcorner \Phi_B \urcorner \circ !_A, \, a \rangle$ であるから、$\mathrm{ev}_{V,B} \circ \langle \ulcorner \Phi_B \urcorner \circ !_A, \, a \rangle = \Phi_B \circ \langle !_A, a \rangle$ が成立する。$\square$

### 命題 3.9（トポスにおける始対象 $0$ の厳密性と空概念の伝播）
任意の初等トポス $\mathbf{Con}$ において、始対象 $0$ は**厳密始対象（Strict Initial Object）**である。すなわち：

1. 任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、$X \times 0 \cong 0$ が成立する。
2. 任意の対象 $X$ に対し、もし始対象への射 $f: X \to 0$ が存在するならば、$X \cong 0$（かつ $f$ は同型射）である。
3. 任意の $X$ に対し、指数対象について $X^0 \cong 1$ であり、また $X$ が大域要素 $x: 1 \to X$ を持つならば $0^X \cong 0$ である。

**証明**：(1) $(-\times X) \dashv (-)^X$ より左随伴 $(-\times X)$ は始対象 $0$ を保存するため $0 \times X \cong 0$ である。(2) 射 $f: X \to 0$ が存在するとき、$\langle \mathrm{id}_X, f \rangle: X \to X \times 0 \cong 0$ と一意射 $!_X: 0 \to X$ は互いに逆射となり $X \cong 0$ が従う。(3) $\mathrm{Hom}(Z, X^0) \cong \mathrm{Hom}(Z \times 0, X) \cong \mathrm{Hom}(0, X) \cong \{*\}$ より $X^0 \cong 1$。また $x: 1 \to X$ が存在するとき、評価射と合成した $\mathrm{ev} \circ (\mathrm{id}_{0^X} \times x): 0^X \times 1 \to 0$ が存在するため、(2)より $0^X \cong 0$ となる。$\square$

> **備考 3.9-B（述語の「名詞化（対象化）」・空概念の爆発律および「存在は述語ではない」の型分離）**
> 1. **述語から抽象名詞への転換（Nominalization）**：自然言語や哲学において、「ソクラテスは善い（述語的適用 $\Phi_B$）」と述定する段階から、「『善性』とは何か（抽象対象 $\ulcorner \Phi_B \urcorner: 1 \to B^V$）」を主語に据えて問う段階への移行が存在する。フレーゲは『概念と対象について』（1892）において、不飽和な「概念」がそのまま「対象」の位置に立つことで生じるパラドックス（「馬という概念は概念ではない」）を論じたが、定義3.7および命題3.8のカリー化転置 $\ulcorner \Phi_B \urcorner$ と評価射 $\mathrm{ev}_{V,B}$ は、述語としての規定作用（射）と、それが名詞化されて対象となった抽象概念（指数対象 $B^V$ の大域要素）との間の型を区別した上での可逆な変換構造を定式化している。
> 2. **矛盾の伝播と空虚的真**：命題3.9は伝統的論理学における「空概念・矛盾 $0$」の振る舞いを特徴づけている。すなわち、いかなる概念 $X$ であれ、矛盾する前提 $0$ との直積をとれば始対象に同型となる（$X \times 0 \cong 0$：爆発律 Ex falso quodlibet）。また、矛盾した概念へと射を持つ概念はそれ自体が空であり（$X \to 0 \implies X \cong 0$）、逆に空概念 $0$ を始域とする指数対象が終対象と同型になる（$X^0 \cong 1$）ことは、反例となる個体が存在しない空概念を主語とする全称含意命題が空虚に真（Vacuously True）となることの圏論的表現である。
> 3. **「存在は述語ではない」（カントのテーゼ）の圏論的型分離**：固定された概念対象 $X \in \mathrm{Ob}(\mathbf{Con}_{\mathrm{geom}})$ 上の通常の**一階述語（性質）**とは、部分対象分類子への特性射 $\varphi : X \to \Omega$（対応する部分対象 $P \rightarrowtail X$）であり、$X$ の内部を制限・規定する操作であって $P$ の非空性を保証しない（$0 \rightarrowtail X$ も有効な部分対象である）。これに対し、対象 $X$ の**存在（有居性・非空支持）**は、(i) 関手レベルでは終射 $!_X : X \to 1_{\mathbf{Con}}$ に伴う左随伴 $\Sigma_{!_X} : \mathbf{Con}/X \to \mathbf{Con}$（部分対象束上では存在量化 $\exists_{!_X} : \mathrm{Sub}(X) \to \mathrm{Sub}(1_{\mathbf{Con}})$）、(ii) 命題・型階層レベルでは対象 $X$ の内部的支持（局所的非空性）$\|X\|_{-1} := \exists_{!_X}(\top_X) : 1_{\mathbf{Con}} \to \Omega$（累積的単価宇宙階層では型 $X : \mathcal{U}_i$ を引数にとる上位宇宙 $\mathcal{U}_{i+1}$ の高階述語 $\mathrm{Inhab}_i : \mathcal{U}_i \to \Omega$ であり、フレーゲによる「存在は二階概念である」という規定に対応する）、あるいは (iii) 大域切断の非空性 $\mathrm{Hom}_{\mathbf{Con}}(1_{\mathbf{Con}}, X) \neq \varnothing$ として表現される（なお非自明なトポスでは、局所的に非空 $\|X\|_{-1} = \top$ であっても大域切断が空であり得るため、(ii) と (iii) は厳密に区別される；第8章命題8.10参照）。したがって、「存在」を一階述語 $\varphi : X \to \Omega$ と同列に扱って対象の定義に組み込む操作は、**対象内部の射と、終対象への射影・高階述語・大域切断とを混同する型および宇宙階層の不一致（Type Error）**として整理される（問いの基底における非空支持条件については第5章備考5.10-Bも参照）。

---

<a id="toc-heading-27"></a>
## 3.4 Cantor 制約による同一階層内部化の不可能性と累積的宇宙階層による階層的内部化

### 命題 3.10（Lawvere–Cantor対角線制約と全べき対象への全射非存在）
非退化な任意のトポス $\mathcal{E}$（$0 \not\cong 1$）において、以下の制約（Cantor制約）が成立する：

1. **サイズ制約（全対象収容対象の非存在）**：圏 $\mathcal{E}$ のすべての対象 $A \in \mathrm{Ob}(\mathcal{E})$ を自身のレトラクト（あるいは部分対象）として収容する単一の内部対象 $U \in \mathrm{Ob}(\mathcal{E})$ は存在しない。
2. **Cantorの定理（全べき対象との非同型性）**：任意の対象 $A \in \mathrm{Ob}(\mathcal{E})$ に対し、$A$ からその全べき対象 $\Omega^A$ へのエピ射 $s: A \twoheadrightarrow \Omega^A$ は存在しない。特に、$A \cong \Omega^A$ または（$\mathbf{Set}$ において）$A \cong A^A$ を満たす2点以上の対象 $A$ は存在しない。

**証明**：(2) は第7章補題 7.17 および第10章定理 10.1 における Lawvere 対角線論法の対偶による（もしエピ射 $s: A \twoheadrightarrow \Omega^A$ が存在すれば、内部論理において $\vdash \exists p : \Omega.\; (p \leftrightarrow \neg p)$ が導かれ、非退化性 $0 \not\cong 1$ すなわち $\nvdash \bot$ に矛盾する）。(1) もしすべての対象をレトラクトとして収容する単一対象 $U \in \mathrm{Ob}(\mathcal{E})$ が存在すれば、特に $\Omega^U \in \mathrm{Ob}(\mathcal{E})$ に対して分裂エピ射 $r: U \twoheadrightarrow \Omega^U$ が存在することになり (2) に矛盾する（部分対象収容 $m: \Omega^U \rightarrowtail U$ の場合も、内部論理により $s: U \to \Omega^U$ を $s(x)(y) := \exists z:\Omega^U.\, (m(z) = x \land z(y))$ と定義すれば、$m$ のモノ射性より任意の $z:\Omega^U$ に対し $s(m(z)) = z$ すなわち $s \circ m = \mathrm{id}_{\Omega^U}$ となり、$s$ は分裂エピ射となって (2) に矛盾する）。$\square$

### 定義 3.11（累積的単価宇宙階層による階層的内部化）
命題 3.10 の Cantor 制約を回避しつつ概念の総体および述語・作用空間を内部化するため、第 0 章の基礎公理（公理 0.1）の累積的単価宇宙階層 $\mathcal{U}_i \xrightarrow{j_i} \mathcal{U}_{i+1}$ を用い、第 $i$ 宇宙 $\mathcal{U}_i$ 上の述語・規定構造を第 $i+1$ 宇宙の対象として次のように階層的に内部化する：

1. **概念概念と概念性構造の階層的内部化**：第 $i$ 宇宙の総体を $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$、その上の概念性構造を $\mathbf{EssCon}_i := \Sigma_{X : \mathcal{U}_i} \mathrm{Str}_{\mathrm{Con}}(X) : \mathcal{U}_{i+1}$ とする（第 7 章定義 7.1）。
2. **述語空間と評価射の階層的内部化**：任意の個別概念 $A : \mathcal{U}_i$ に対する述語空間は同一階層 $\Omega^A : \mathcal{U}_i$ に閉じる一方、宇宙全体 $\mathcal{U}_i$ 上の述語空間 $[\mathcal{U}_i, \Omega]$ および自己作用空間 $[\mathcal{U}_i, \mathcal{U}_i]$ は一段上位の宇宙 $\mathcal{U}_{i+1}$ の対象として内部化される。

### 定理 3.12（階層的内部化における評価復元と水平閉包性）
累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ において、以下が成立する：

1. **宇宙上述語・作用のコード化と評価復元**：任意のパラメータ型 $Z : \mathcal{U}_{i+1}$ に対する述語族 $\varphi : Z \times \mathbf{C}_i \to \Omega$（または作用族 $\psi : Z \times \mathbf{C}_i \to \mathbf{C}_i$）は、$\mathcal{U}_{i+1}$ 内のカリー化転置 $\tilde{\varphi} : Z \to [\mathbf{C}_i, \Omega]$（または $\tilde{\psi} : Z \to [\mathbf{C}_i, \mathbf{C}_i]$）によってコード化され、評価射 $\mathrm{ev}$ を介して
   $$\mathrm{ev} \circ (\tilde{\varphi} \times \mathrm{id}_{\mathbf{C}_i}) \;\simeq\; \varphi, \qquad \mathrm{ev} \circ (\tilde{\psi} \times \mathrm{id}_{\mathbf{C}_i}) \;\simeq\; \psi$$
   として復元される。
2. **個別概念の水平閉包性と非自己指数性の両立**：任意の個別概念 $X : \mathcal{U}_i$ の外延的本質 $\Omega^{\Omega^X}$ は同一階層 $\mathcal{U}_i$ 内に水平に閉じる一方、総体 $\mathbf{C}_i$ については $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ が成立し、対角線矛盾は回避される（第 7 章命題 7.2(3)・補題 7.17）。

**証明**：(1) は $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ のデカルト閉性（特に $\mathcal{U}_{i+1}$ の $\Pi$-型閉包性）における評価射の普遍性から従う。(2) は第 7 章命題 7.2(3) および補題 7.17 による。$\square$

> **備考 3.12-A（同一階層内部化と階層上昇の境界）**
> 個別概念 $X : \mathcal{U}_i$ に対する述語空間 $\Omega^X$ や外延的本質 $\Omega^{\Omega^X}$ は $\mathcal{U}_i$ の内部に水平に閉じるため、通常の概念操作において宇宙階層を上げる必要は生じない。階層上昇 $\mathcal{U}_i \to \mathcal{U}_{i+1}$ が要請されるのは、宇宙総体 $\mathcal{U}_i$ 自身を単一対象 $\mathbf{C}_i$ として対象化し、その上の全域的述語・作用空間を形成する場合に限られる。
>

> **備考 3.12-B（規則の内部化と総体対象化の階層分離）**
> デカルト閉カリー化（命題 3.8）により、概念 $B$ の規定ルール $\Phi_B$ は関数空間 $B^V$ の大域要素（名前・インデックス）として内部化され、評価射 $\mathrm{ev}$ を介して個々の規定判断へと復元される。全称的外延述語空間で総体そのものを同一階層内に自己適用しようとすると、Lawvere–Cantor 制約（命題 3.10）の対角線論法により $\exists p:\Omega.\,(p \leftrightarrow \neg p)$ という自己言及的矛盾が生じるが、累積的単価宇宙階層 $\{\mathcal{U}_i\}$（定理 3.12）のもとでは、個別概念の水平閉包性と総体対象化の階層分離を両立させることで矛盾を回避しつつ規則のメタ対象化が行える。個別対象・内部述語の適用（$\mathcal{U}_i$ 内の $\mathrm{ev}$）と、総体 $\mathbf{C}_i$ 上の全域的述語・作用空間の構成（$\mathcal{U}_i \to \mathcal{U}_{i+1}$）を型階層として切り分けるこの構成は、総体を含む定義による循環を禁じるラッセルの階型理論（悪循環原理および宇宙階層）と、対象言語の述語と総体に関するメタ言語的述語を分離するタルスキ（Tarski）の真理述語の階層分離に、型理論的・圏論的に厳密に対応する。

---

<a id="toc-heading-28"></a>
## 3.5 概念構成の範疇体系——4軸生成演算・構造階層と完全性・独立性・一意性定理

前節までに導入された部分対象分類子 $\Omega$、デカルト閉指数 $\Omega^D$、引き戻し・押し出し、および第2章・第4章・第5章・第6章・第7章・第8章で展開される随伴トリプル・様相作用素・計量豊穣化・高次単価宇宙構造を総合すると、公理 0.1 の単一概念宇宙 $\mathbf{Con}_\infty$（およびその $0$-切断層 $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty$）において、基準概念 $X$ から派生概念を構成する演算体系は、(1) 機能的な**4軸生成マトリクス**（命題 3.13・表 3.1）、(2) 公理的過不足性を除去した**4段階構造階層 $\mathcal{L}_0 \subset \mathcal{L}_1 \subset \mathcal{L}_2 \subset \mathcal{L}_3$**（定義 3.14）、および (3) **有限構文完全性・公理的独立性・商構文木一意性・完備化構造**の4定理（定理 3.15–3.18）として定式化される。

### 命題 3.13（概念構成演算の4軸生成マトリクス［機能的構成カタログ］）
全体領域（基底対象）$D \in \mathrm{Ob}(\mathbf{Con})$ 上の部分対象 $m_X: X \rightarrowtail D$、または対象 $A, B$ 間の2項関係スパン $R_X \rightarrowtail A \times B$（特性射 $\chi_X: A \times B \to \Omega$）に対し、トポス $\mathbf{Con}_{\mathrm{geom}}$（および公理 0.1 の $\mathbf{Con}_\infty$、追加の外部ゲージ・対合構造等）において以下の4つの機能的生成軸の圏論的構成が体系的に定義・合成される（構文完全性は定理 3.15、公理的独立性は定理 3.16 で与える；自然言語の接辞表現との対応は表 3.1 および備考 3.18-B に分離する）：

1. **【第1軸：本質射・述定・否定軸】（$\Omega$ とデカルト閉カリー化による内包・外延・メタ対象変換）**
   自然同型列 $\Phi_D: \mathrm{Sub}(D) \xrightarrow{\chi \;\cong} \mathrm{Hom}_{\mathbf{Con}}(D, \Omega) \xrightarrow{\ulcorner - \urcorner \;\cong} \mathrm{Hom}_{\mathbf{Con}}(1, \Omega^D)$ および $\Omega$ の内部Heyting代数構造により、以下の構成が定まる：
   * **特性射・距離プロファイル**：$\chi_X: D \to \Omega$（および第4章の外部計量ゲージにおける $L_X = d_D(-, X): D \to \bar{\mathbb{R}}_+$）。
   * **否定特性射**：内部否定射 $\neg: \Omega \to \Omega$ との合成射 $\neg \circ \chi_X: D \to \Omega$。
   * **外延的擬補元**：$\mathrm{Sub}(D)$ における直観主義的擬補元 $\neg X := [\![\neg \chi_X]\!] = \max\{W \rightarrowtail D \mid W \times_D X \cong 0\} \rightarrowtail D$。
   * **種化・引き戻し制限**：基底類 $G \rightarrowtail D$ に沿った引き戻し部分対象 $[\![\chi_X|_G]\!] \cong G \times_D X \rightarrowtail G$ および $[\![\neg\chi_X|_G]\!] \cong G \times_D \neg X \rightarrowtail G$。
   * **メタ対象化（カリー化名）**：指数対象 $\Omega^D$ の大域要素 $\ulcorner \chi_X \urcorner: 1 \to \Omega^D$ および $\ulcorner \neg \circ \chi_X \urcorner: 1 \to \Omega^D$。

2. **【第2軸：幾何学的配置・極限／余極限軸】（関係スパンの転置・対角引き戻し・結合と商化）**
   関係 $R_X \rightarrowtail A \times B$ の射影 $\pi_1: A \times B \to A, \, \pi_2: A \times B \to B$、対称同型 $\sigma: B \times A \xrightarrow{\sim} A \times B$、対角射 $\Delta_A: A \to A \times A$、および極限・余極限により、以下の構成が定まる：
   * **第1・第2射影存在量化**：$\exists_{\pi_1}(R_X) \rightarrowtail A$（カリー化 $\ulcorner \chi_X \urcorner: A \to \Omega^B$）と、転置の第2射影存在量化 $\exists_{\pi_2}(R_X) \cong \exists_{\pi_1}(\sigma^* R_X) \rightarrowtail B$（内部論理：$\chi_{\mathrm{pass}}(b) := \exists a:A.\, \chi_X(a, b)$）。
   * **余米田・対角・対称交差・スパン合成**：余米田関手 $z(X) = \mathrm{Hom}_{\mathbf{Con}}(X, -)$、自己関係 $R_X \rightarrowtail A \times A$ の対角引き戻し $\Delta_A^*(R_X) \rightarrowtail A$、転置との引き戻し $R_X \times_{A \times A} \sigma^*(R_X) \rightarrowtail A \times A$、および射 $c: C \to A$ とのスパン合成 $(C \times_A R_X) \rightarrowtail C \times B$。
   * **ファイバー積と押し出し**：共通文脈 $X$ 上のファイバー積 $A \times_X B$ と押し出し $A \amalg_X B$（および高次トポス $\mathbf{Con}_\infty$ におけるホモトピー押し出し $A \amalg_X^{\mathbb{L}} B$ の基本群 $\pi_1$）。
   * **部分対象・自由モノイド・商対象**：真部分対象 $Y \hookrightarrow X$（または $\varepsilon$-計量近傍切片 $U_\varepsilon(X)$）、（原子的な部分対象束を持つ特殊トポスにおける）原子部分対象、自由モノイド $X^* = \coprod_{n \ge 0} X^n$、および内部同値関係 $\sim_X$ のコイコライザ商射 $D \twoheadrightarrow D/{\sim_X}$。

3. **【第3軸：文脈随伴・様相・位相境界軸】（基本随伴 $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ と前順序様相・LT位相 $j$）**
   一意射 $!_X: X \to 1$ に伴う随伴トリプル、前順序関係 $R$ 上の S4 様相 $(\Diamond_R, \Box_R)$、および Lawvere–Tierney 位相 $j: \Omega \to \Omega$ により、以下の構成が定まる：
   * **局所終対象固定**：スライス圏 $\mathbf{Con}/X$ の局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$。
   * **前順序様相と量化の合成**：前順序関係 $R$ 上の Kripke 型様相 $(\Diamond_R, \Box_R)$ に対する $\Diamond_R \exists_{\pi_i}(R_X)$ およびその内部否定 $\neg \Diamond_R \exists_{\pi_i}(R_X) = \Box_R \forall_{\pi_i}(\neg R_X)$（一般の LT 位相 $j$ ではなく前順序様相に固有の等式）。
   * **全称量化・必然化と乖離領域**：右随伴 $\Pi_{!_X} = \mathcal{K}_X^{\forall}$、必然性コモナド $\Box_R(X)$、および乖離部分対象 $\Diamond_R(X) \land \neg \Box_R(X)$。
   * **スライス内在化と脱文脈化**：引き戻し $F_X$ によるスライス内表現と、左随伴 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}$ による脱文脈化および $\Omega^X$ への指数持ち上げ。
   * **基底外補領域と対合対立**：基底文脈 $G \rightarrowtail D$ の外部補領域 $\neg G \rightarrowtail D$、および（追加の対合射・群作用または計量対極構造を備えた対象における）対立像。
   * **開核抽出と非ブール決定境界**：S4 開核 $\mathrm{Int}(X) = \Box_R(X) \rightarrowtail X$ と、排中律成立部分対象 $\mathrm{Dec}(\chi_X) = X \lor \neg X \rightarrowtail D$（第5章定理 5.10）。

4. **【第4軸：動態遷移・高次創発・階層分離・完備化軸】（余代数・層化 $\mathbf{a}$・高次単価宇宙 $\mathbf{Con}_\infty$・完備化）**
   * **層化・余代数遷移・有向遷移**：層化反射子 $\mathbf{a}$（または $\mathbf{a}_j$）、文脈積コモナド余代数 $\alpha: A \to A \times X$、単体的 Rezk 型（第9章定義 9.6）上の有向ホム型 $\mathrm{hom}_A(x, y)$ による不可逆遷移、終余代数 $\nu F$ への収束構造、および更新コストゲージ $c_X(\mathbb{T}) > 0$（第4章命題 4.11）。
   * **非層前層の消去と高次反転ループ**：層化関手 $\mathbf{a}$ により $0$ へ潰れる非層的前層、および単価宇宙 $\mathcal{U}_0$ の反転 1-ループ $\gamma_{\mathrm{liar}} \in \pi_1(\mathcal{U}_0, \mathbf{2})$ と型階層分離（第10章命題 10.3・定理 10.4）。
   * **超限・豊穣・間主観的構成**：到達可能関手の始代数 $\mu F$ と終余代数 $\nu F$、小射影極限 $\varprojlim X_i$、Kan 拡張 $\mathrm{Lan}_K F, \mathrm{Ran}_K F$、$\bar{\mathbb{R}}_+$-計量近傍 $B_\varepsilon(X)$、および幾何学的射 $f^* \dashv f_*$。

**証明**：各軸の構成はすべて初等トポス公理（G1〜G4）、Grothendieck トポスの層化随伴 $\mathbf{a} \dashv i$、スライス随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$、$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の小極限・小余極限・累積的単価宇宙階層（公理 0.1）、および明示された追加構造（前順序 $R$・外部計量基底 $\bar{\mathbb{R}}_+$・単体的 Rezk 構造等）の普遍的構成から well-defined に定まり、互いに合成可能である。$\square$

### 表 3.1：概念構成の4軸生成マトリクスと圏論的演算一覧

| 生成軸 | 代表的な概念構成類型（接辞表現） | 圏論的・トポス論的実体 | 参照章節 |
| :--- | :--- | :--- | :--- |
| **第1軸：本質射・述定・否定** | X / X的 / 非X的 / 非X / X的者 / X性 | $X \rightarrowtail D$ / $\chi_X: D \to \Omega$ / $\neg \circ \chi_X$ / $\neg X$ / $G \times_D X$ / $\ulcorner \chi_X \urcorner: 1 \to \Omega^D$ | 第3.1〜3.3節 |
| **第2軸：幾何学的配置・極限** | 被X的 / 対X的 / 自X的 / 相互X的 / 使X的 / 共X的 / 間X的 / 亜・単・多X的 / 脱X的 | $\exists_{\pi_2}(R_X)$ / $z(X)$ / $\Delta^*(R_X)$ / $R_X \cap \sigma^*(R_X)$ / $C \times_A R_X$ / $A \times_X B$ / $A \amalg_X^{\mathbb{L}} B$ / $Y \hookrightarrow X, X^*$ / $D/{\sim_X}$ | 第1.4節・第3.1〜3.2節 |
| **第3軸：文脈随伴・様相・位相** | 該X的 / 可X的・可被X的（不可〜） / 全X的・必X的・偶X的 / 内X・外X・超X的 / 反X・無X的 / 純X・半X的 | $1_{\mathbf{Con}/X}$ / $\Diamond \exists_{\pi_i}(R_X)$ / $\Pi_{!_X}, \Box_R$ / $F_X$ vs $\mathcal{K}_X^\exists, \Omega^X$ / $X^{-1}$ vs $\neg G$ / $\mathrm{Int}(X)$ vs $\mathrm{Dec}(\chi_X) < 1_D$ | 第4.1節・第5.1〜5.4節・第6.1節 |
| **第4軸：動態・高次・完備化** | X化 / 未X的・既X的・要X的 / 擬X的 / 逆説的・自己言及的概念 / 極限・類推・制度概念 | $\mathbf{a}, \alpha: A \to A \times X$ / 有向パス始域・$\nu F$ / $\mathbf{a}(P) \cong 0$ / $\gamma_{\mathrm{liar}} \in \pi_1(\mathcal{U}_0, \mathbf{2})$ / $\mu F, \varprojlim X_i, \mathrm{Lan}_K, B_\varepsilon(X), f^* \dashv f_*$ | 第0.3節・第6.4節・第8〜10章 |

---

### 定義 3.14（過不足性を除去した概念構成の4段階構造階層 $\mathcal{L}_0 \subset \mathcal{L}_1 \subset \mathcal{L}_2 \subset \mathcal{L}_3$）
命題 3.13 の4軸生成マトリクスは機能的・構文論的な分類である一方、初等トポスの基本定理（Mikkelsen 1976; Paré の定理：Johnstone 2002, A2.2）により、「有限極限・指数対象・部分対象分類子 $\Omega$」のみから有限余極限・基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$・内部Heyting代数演算がすべて定理として導出されるため、第1軸〜第3軸は公理的には互いに従属である。そこで、範疇体系の**過不足性（完全性・独立性・一意性）**を評価するため、概念構成の公理的構造階層を以下の4段階の漸進的拡張列として再定義する：

1. **基底構造領域 $\mathcal{L}_0$（局所デカルト閉構造 / LCCC）**：
   有限極限（終対象 $1$、直積 $\times$、引き戻し $\times_B$、対角射 $\Delta_A$）および任意の射 $f: A \to B$ に沿う基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$。
2. **論理・述定構造領域 $\mathcal{L}_1$（初等トポス構造）**：
   $\mathcal{L}_0$ に部分対象分類子 $\top: 1 \to \Omega$ を付加したもの。これにより本質自然同型 $\Phi_D: \mathrm{Sub}(D) \xrightarrow{\cong} \mathrm{Hom}(D, \Omega) \xrightarrow{\cong} \mathrm{Hom}(1, \Omega^D)$、内部Heyting代数演算（$\land, \lor, \Rightarrow, \neg$）、および有限余極限（始対象 $0$、余積 $+$、押し出し $\amalg_B$、コイコライザ）が導出される。
3. **様相・動態構造領域 $\mathcal{L}_2$（非自明位相・状態遷移構造）**：
   $\mathcal{L}_1$ に非自明な Lawvere–Tierney 位相 $j: \Omega \to \Omega$（$\mathrm{id}_\Omega \neq j \neq \top \circ !_\Omega$）および内部データによって定義可能な状態遷移エンド関手 $T: \mathcal{E} \to \mathcal{E}$（例：文脈積コモナド $T_A(Y) = Y \times A$ や多項式関手）を付加したもの（注：前順序 S4 様相対 $(\Diamond_R, \Box_R)$ は任意の前順序対象 $(W, R)$ 上で $\mathcal{L}_1$ の内部論理のみから定義可能な追加構造である）。
4. **高次完備化層 $\mathcal{L}_3$（公理 0.1 の単一高次宇宙・豊穣化・2-圏構造）**：
   $\mathcal{L}_2$ に対し、(a) 局所提示可能（Locally Presentable）な Grothendieck $(\infty,1)$-トポス化（小極限 $\varprojlim$・小余極限 $\varinjlim$・到達可能関手の始代数 $\mu F$ と終余代数 $\nu F$・小圏を始域とする関手沿いの Kan 拡張 $\mathrm{Lan}_K, \mathrm{Ran}_K$・高次ホモトピー群 $\pi_n$）、(b) 対称モノイダル閉圏 $\mathcal{V}$（Lawvere 計量空間 $\bar{\mathbb{R}}_+$ 等）への豊穣化（第0章命題 0.4・第4章）および外部確率モナド構造（標準ボレル空間圏 $\mathbf{Meas}$ 上の Giry モナド $\mathcal{G}$：第11章）との接続、および (c) トポス 2-圏 $\mathbf{Topos}_\infty$ における幾何学的射 $f^* \dashv f_*$（第8章）を統合した拡張体系。

---

### 定理 3.15（有限構文完全性定理 — $\mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2$ における不足の不在）
基底概念対象 $X$ から有限回の初等トポス操作・位相操作・内部定義可能な状態遷移操作によって構成可能な任意の対象および射は、構造階層 $\mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2$ に対応する直観主義高階型理論 $\mathbb{T}_{\mathcal{L}_2}[X]$ において、基本型形成子 $\{X, 1, \times, \Omega, (-)^-\}$、内包（comprehension）$\{x : A \mid \varphi(x)\}$、位相射 $j : \Omega \to \Omega$、および $T$ の内部データから有限帰納的に構成される型・項（関数関係）として表現される。

**証明**：

1. 単一の基底型 $X$ から自由生成される初等トポスを $\mathcal{F}_{\mathcal{L}_1}[X]$ とおく。Lambek–Scott の圏同値定理（Lambek–Scott 1986, Part II）により、初等トポスと論理射の圏 $\mathbf{Top}_{\mathrm{log}}$ と直観主義高階型理論（$\mathrm{IHL}$）および解釈翻訳の圏 $\mathbf{Lang}$ は随伴同値 $L \dashv \mathcal{C}$ をなし、$\mathcal{F}_{\mathcal{L}_1}[X]$ は単一基底型 $X$ のみを持つ自由 $\mathrm{IHL}$ 理論 $\mathbb{T}_0[X]$ の構文圏 $\mathcal{C}(\mathbb{T}_0[X])$ と同値である。
2. 構文圏 $\mathcal{C}(\mathbb{T}_0[X])$ の対象は基本型形成子 $\{X, 1, \times, \Omega, (-)^-\}$ から有限帰納的に生成された型 $A$ 上の内包部分型 $\{x : A \mid \varphi(x)\}$（等化子・引き戻しおよび有限余極限・$\Sigma, \Pi, \neg$ を含む）であり、射は $\mathbb{T}_0[X]$ 内で証明可能な関数関係（functional relation）の同値類である。
3. さらに $\mathbb{T}_0[X]$ に、Lawvere–Tierney 位相の3つの等式公理（$j \circ \top = \top$, $j \circ j = j$, $j(\varphi \land \psi) = j(\varphi) \land j(\psi)$）を満たす論理定数射 $j: \Omega \to \Omega$、および $T$ を定める内部パラメータ対象・射（例：多項式関手 $T_p$ の係数射 $p : B \to A$、あるいは文脈積 $T_A(-) = (-) \times A$ の対象 $A$）を生成データとして付加した高階理論 $\mathbb{T}_{\mathcal{L}_2}[X]$ を考えると、その構文圏 $\mathcal{C}(\mathbb{T}_{\mathcal{L}_2}[X])$ が、基底型 $X$（および $j, T$ のパラメータ）から自由生成される LT 位相・状態遷移付き初等トポス $\mathcal{F}_{\mathcal{L}_2}[X]$ を与える（高階理論の構文圏構成の普遍性：Johnstone 2002, D4.3）。なお、$\mathbb{T}_{\mathcal{L}_2}[X]$ は $j = \mathrm{id}_\Omega$ および $j = \top \circ !_\Omega$ のいずれも証明しない（定理 3.16(3) の Sierpiński 有限前層モデル $\mathcal{E}_{\mathrm{fin}}$ における $j = \neg\neg$ が反例を与える）ため、この自由モデルの $j$ は結果として定義 3.14(3) の非自明性条件を自動的に満たす。
4. ゆえに、$\mathcal{F}_{\mathcal{L}_2}[X]$ 内の任意の対象および射は、上記の有限個の生成子と内包・関数関係の構成規則による有限構文表示の同値類として表現され、$\mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2$ の枠内における有限的構成の漏れ（不足）は存在しない。$\square$

---

### 定理 3.16（構造階層の公理的独立性定理 — 冗長性・過剰の不在）
定義 3.14 の4つの構造階層は公理的に真の包含列 $\mathcal{L}_0 \subsetneq \mathcal{L}_1 \subsetneq \mathcal{L}_2 \subsetneq \mathcal{L}_3$ をなし、上位の階層はいずれも下位の階層の公理のみからは導出不可能である。

**証明**：
各 $k \in \{1, 2, 3\}$ について、$\mathcal{L}_{k-1}$ の公理をすべて満たしつつ $\mathcal{L}_k$ の公理を満たさない反例モデルを具体的に構成する：

1. **$\mathcal{L}_1 \not\subseteq \mathcal{L}_0$（部分対象分類子 $\Omega$ の独立性）**：
   * 基数が $1$ 以下の集合の充満部分圏 $\mathbf{Set}_{\le 1} = \{\varnothing, 1\}$ をとる。$\mathbf{Set}_{\le 1}$ は有限極限で閉じ、スライス圏 $\mathbf{Set}_{\le 1}/1 \simeq \mathbf{Set}_{\le 1}$ および $\mathbf{Set}_{\le 1}/\varnothing \simeq \mathbf{1}$ はいずれもデカルト閉（$1^1 = 1^\varnothing = \varnothing^\varnothing = 1, \, \varnothing^1 = \varnothing$）であるため、非退化（$\varnothing \not\cong 1$）な LCCC（$\mathcal{L}_0$ モデル）である。しかし $\mathrm{Sub}(1) = \{\varnothing, 1\}$ の濃度が $2$ であるのに対し、任意の対象 $\Omega \in \{\varnothing, 1\}$ について $|\mathrm{Hom}(1, \Omega)| \le 1 < 2$ であるため、部分対象分類子 $\Omega$ は存在しない。
   * （有限余極限をも備える一般的反例としては、非自明なGrothendieck位相 $J$ を持つサイト上の分離前層の圏［擬トポス］$\mathbf{Sep}(\mathcal{C}, J)$［Johnstone 2002, A2.6］、あるいは外延的マルティン＝レーフ依存型理論の構文圏 $\mathcal{C}(\mathrm{MLTT}_{\mathrm{ext}})$ が LCCC でありつつすべてのモノ射を分類する $\Omega$ を欠く。）
2. **$\mathcal{L}_2 \not\subseteq \mathcal{L}_1$（非自明位相 $j$ の独立性）**：
   * 集合と写像の圏 $\mathbf{Set}$ をとる。$\mathbf{Set}$ は初等トポス（$\mathcal{L}_1$ モデル）であるが、$\Omega = \{0, 1\}$ 上の Lawvere–Tierney 位相 $j: \Omega \to \Omega$ は公理 $j(\top) = \top$ より $j(\bot) \in \{\bot, \top\}$ の2通り（恒等射 $\mathrm{id}_\Omega$ と定数真射 $\top \circ !_\Omega$）のみであり、非自明な位相（$\mathrm{id}_\Omega \neq j \neq \top \circ !_\Omega$）を持たない。
3. **$\mathcal{L}_3 \not\subseteq \mathcal{L}_2$（小完備・小余完備化の独立性）**：
   * 2点前順序圏 $\mathbf{2} = (0 \to 1)$ 上の有限集合値前層圏 $\mathcal{E}_{\mathrm{fin}} := \mathbf{FinSet}^{\mathbf{2}^{\mathrm{op}}}$（Sierpiński トポスの有限対象充満部分圏）をとる。$\mathcal{E}_{\mathrm{fin}}$ は初等トポスであり、その部分対象分類子 $\Omega$（大域要素集合は3点鎖 $\{0 < \tfrac{1}{2} < 1\}$）は二重否定射 $j = \neg\neg$（$\neg\neg 0 = 0, \, \neg\neg \tfrac{1}{2} = \neg\neg 1 = 1$）を非自明な LT 位相（$\mathrm{id}_\Omega \neq \neg\neg \neq \top \circ !_\Omega$）として備え、さらに自己関手 $T(X) = X \times A$ を持つため $\mathcal{L}_2$ モデルである。しかし $\mathcal{E}_{\mathrm{fin}}$ のすべての対象は各点で有限集合であるため、無限余積・自然数対象 $N$（始代数 $\mu(1 + -)$）・無限射影極限 $\varprojlim X_i$ を欠き、$\mathcal{L}_3$ を満たさない。

以上により、いずれの階層も下位階層から導出不可能な真の拡張である。$\square$

---

### 定理 3.17（構文商による同値類一意性定理と固定順序標準形の非成立）
自由 $\mathcal{L}_2$-トポス $\mathcal{F}_{\mathcal{L}_2}[X] \simeq \mathcal{C}(\mathbb{T}_{\mathcal{L}_2}[X])$ において、以下が成立する：

1. **対象同型類と射等式類の構文的一意性**：
   * **対象（内包部分型）**：$\mathbb{T}_{\mathcal{L}_2}[X]$ における 2 つの内包型表示 $S_1 = \{x : A_1 \mid \varphi_1(x)\}, \, S_2 = \{y : A_2 \mid \varphi_2(y)\} \in \mathrm{ObjTerm}(X)$ が $\mathcal{F}_{\mathcal{L}_2}[X]$ において同型な対象を定める（$S_1 \sim_{\mathrm{ob}} S_2$）ための必要十分条件は、$\mathbb{T}_{\mathcal{L}_2}[X]$ において互いに逆となる一対の関数関係 $r : S_1 \to S_2, \, s : S_2 \to S_1$ の存在が証明可能であることである（特に、随伴の三角恒等式、Beck–Chevalley 条件 $g^* \Sigma_f \cong \Sigma_{f'}(g')^*$・$g^* \Pi_f \cong \Pi_{f'}(g')^*$、Frobenius 相互律 $\Sigma_f(f^*(A) \times B) \cong A \times \Sigma_f(B)$、および位相 $j$ の冪等性・有限極限保存性から生じる正準同型はすべて $\sim_{\mathrm{ob}}$ に含まれる）。
   * **射（関数関係）**：同一の始域・終域 $S_1, S_2$ を持つ 2 つの関数関係表示 $r_1, r_2 \in \mathrm{MorTerm}(S_1, S_2)$ が $\mathcal{F}_{\mathcal{L}_2}[X]$ において同一の射を定める（$r_1 \sim_{\mathrm{mor}} r_2$）ための必要十分条件は、$\mathbb{T}_{\mathcal{L}_2}[X] \vdash \forall x \in S_1.\, \forall y \in S_2.\; r_1(x, y) \leftrightarrow r_2(x, y)$ が証明可能であることである。
   したがって、重複を排除した有限概念対象の分類空間は商集合 $\mathrm{ObjTerm}(X)/{\sim_{\mathrm{ob}}} \cong \mathrm{Ob}(\mathcal{F}_{\mathcal{L}_2}[X])/{\cong}$ として、また各ホム集合は商集合 $\mathrm{MorTerm}(S_1, S_2)/{\sim_{\mathrm{mor}}}$ として一意に定まる。
2. **固定順序分解の非成立（演算子の非可換性）**：任意の複合的概念構成を一律の固定順序 $F_{\text{軸1}} \circ F_{\text{軸2}} \circ F_{\text{軸3}} \circ F_{\text{軸4}}$ へ還元する標準形は一般には存在しない。

**証明**：
(1) は定理 3.15 の圏同値 $\mathcal{F}_{\mathcal{L}_2}[X] \simeq \mathcal{C}(\mathbb{T}_{\mathcal{L}_2}[X])$ および高階構文圏の定義（対象が内包型表示、射が証明可能同値による関数関係の商類であり、圏同値のもとで対象同型は互いに逆な射の存在に一致すること：Lambek–Scott 1986, Part II; Johnstone 2002, D4.3）から直接従う。(2) を示すため、2点集合 $W = \{w_0, w_1\}$ 上の全関係 $R = W \times W$（反射的・推移的な前順序）と部分集合 $P = \{w_0\} \subseteq W$ をとる。このとき $\Diamond_R(P) = W$ より $\neg\Diamond_R(P) = \varnothing$ である一方、$\neg P = \{w_1\}$ より $\Diamond_R(\neg P) = W \neq \varnothing$ であるから、$\neg \Diamond_R(\varphi) \not\cong \Diamond_R(\neg \varphi)$ が成立する（自然言語における「不可X的」と「可非X的」の非同値性）。同様に、量化子対についても $\exists x \forall y\,\psi(x, y) \not\cong \forall y \exists x\,\psi(x, y)$ であるため、軸間の交換法則は $\sim_{\mathrm{ob}}$ に属さず、固定順序への一意分解は成立しない。$\square$

---

### 定理 3.18（高次完備化層 $\mathcal{L}_3$ の3方向拡張構造）
初等トポス階層 $\mathcal{L}_2$ から公理 0.1 の単一概念宇宙（およびその豊穣化・2-圏構造）である $\mathcal{L}_3$ への拡張は、圏論的構造の以下の3方向の標準的拡張によって特徴づけられ、超限的・定量的・間主観的な概念構成が導出される：

1. **図式サイズの完備化（局所提示可能 $(\infty,1)$-トポス化および 1-トポス化）**：有限極限・有限余極限を任意の小図式の極限・余極限へ拡張し局所提示可能性を課すことにより、(i) トポス内部の任意の小射影極限 $\varprojlim X_i$（外部の形式 Pro-完備化 $\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ とは区別される内部極限）、(ii) 1-トポス $\mathbf{Con}_{\mathrm{geom}}$ における到達可能エンド関手 $F$ の始代数 $\mu F$ と終余代数 $\nu F$（Adámek–Rosický / Barr の定理；$(\infty,1)$-トポスでも到達可能エンド関手の高次始代数・終余代数が同様に構成される）、(iii) 小圏を始域とする任意の関手 $K : \mathcal{A} \to \mathcal{B}$（$\mathcal{A}$ 小、$\mathcal{B}$ 局所小）に沿う左・右 Kan 拡張 $\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$（第0章事実 0.3）、ならびに (iv) 高次ホモトピー群 $\pi_n$（命題 3.3）の存在が定理として導出される。
2. **ホム基底の豊穣化（$\mathbf{Set} \to \mathcal{V}$）と外部ゲージ接続**：対称モノイダル閉圏 $\mathcal{V}$（Lawvere 計量空間 $\bar{\mathbb{R}}_+$ 等）への基底変換（第0章命題 0.4・第4章）により、離散真理値 $\Omega$ を超えた重み付き極限・計量プロファイル $L_X = d(-, X)$・プロトタイプ近傍 $B_\varepsilon(X)$ が構成され、さらに標準ボレル空間圏 $\mathbf{Meas}$ 上の確率モナド（Giry モナド $\mathcal{G}$：第11章）等の外部ゲージとも接続される。
3. **トポス 2-圏への上昇（単一トポス $\mathcal{E} \to \mathbf{Topos}_\infty$）**：複数の概念トポス $\mathcal{E}_1, \mathcal{E}_2$ 間でトポス構造（有限極限と小余極限）を保存する構造射は、定義上、幾何学的射 $f^* \dashv f_*$（第8章）として一意に特徴づけられる。

**証明**：(1) 局所提示可能 $(\infty,1)$-トポス（Lurie 2009, §6.1）およびその $0$-切断である Grothendieck トポスは小完備・小余完備であり、到達可能エンド関手の始代数・終余代数の存在は Adámek (1974) および Adámek–Rosický (1994) の定理から、任意の小圏 $K$ からの Kan 拡張の存在は小完備・小余完備性に基づく点ごとのエンド・コエンド公式および特殊随伴関手定理（第0章事実 0.3; Kelly 1982; Mac Lane 1998）から従う。(2) は第0章命題 0.4（Doctrinal Adjunction）および第4章命題 4.2 による。(3) は Grothendieck $(\infty,1)$-トポス間の幾何学的射の定義（Lurie 2009, §6.3）そのものである。$\square$

---

> **備考 3.18-A（階層化の地位と観測解像度の連続性）**
> 1. **存在論的二元論の否定と単一宇宙の射影**：定義 3.14 の階層 $\mathcal{L}_0 \subset \mathcal{L}_1 \subset \mathcal{L}_2 \subset \mathcal{L}_3$ は、概念宇宙が「有限的・言語的な第1領域」と「無限的・理念的な第2領域」という二つの異質な実体に分裂していることを意味しない。相対トポス論においては、単一トポス $\mathcal{E}$ 自体が終トポス $\mathbf{Set}$ 上の幾何学的射 $\Gamma: \mathcal{E} \to \mathbf{Set}$ であり、スライス化 $\mathcal{E}/X \to \mathcal{E}$ もエタール幾何学的射の一種である。したがって全階層は、公理 0.1 の単一の概念宇宙 $\mathbf{Con}_\infty$（およびその豊穣化・2-圏構造）をどの観測解像度（$0$-切断 $\tau_{\le 0}$・有限性制限・離散化 $\mathcal{V} \to \mathbf{2}$）で切り出すかという射影の違いとして連続的に整理される。
> 2. **機能分類（命題 3.13）と公理独立性（定理 3.16）の区別**：命題 3.13 の4軸マトリクスは派生概念の生成機能を整理するための構文論的分類であり、公理的独立性を主張するものではない。公理的独立性は Mikkelsen–Paré の定理による従属性を除去した4段階構造階層（定義 3.14・定理 3.16）において、また複合演算の重複排除は固定順序分解ではなく構文商 $\mathrm{ObjTerm}(X)/{\sim_{\mathrm{ob}}}$ および $\mathrm{MorTerm}(S_1, S_2)/{\sim_{\mathrm{mor}}}$（定理 3.17）において成立する。

> **備考 3.18-B（自然言語の派生形態論・文法範疇への応用）**
> 1. **カントの範疇演繹との構造的対比と有限・無限の架橋**：カント『純粋理性批判』における範疇表が判断表からの導出に依存していたのに対し、定理 3.15–3.18 は「構文論的完全性」「モデル理論的独立性」「商構文木による一意性」「3方向完備化構造」によって概念構成の範疇体系を公理的に定式化する。日常言語の有限的・離散的構文（$\mathcal{L}_0\text{–}\mathcal{L}_2$ の有限切断射影）と、始代数・終余代数（$\mu F, \nu F$）、射影極限（理念概念 $\varprojlim X_i$）、Kan 拡張（類推・外挿）、計量豊穣化（プロトタイプ勾配 $L_X$）、および幾何学的射の均衡（貨幣・法・契約等の間主観的制度概念）という $\mathcal{L}_3$ の完備化構造は、同一枠組みの上で連続的に接続される。
> 2. **自然言語の接辞派生体系の分類**：日本語や諸言語において概念 $X$ に付加される多様な接頭辞・接尾辞（非・的・者・性・化・反・無・可・不可・被・全・該・内・外・対・自・相互・超・亜・準・単・多・純・脱・半・共・間・擬など）は、命題 3.13 および表 3.1 の4軸演算子が $0$-切断された有限構文空間へ射影された具体例として整理される。特に、日常言語で混同されやすい「非X（単純否定 $\neg X \rightarrowtail G$）」「反X（作用の逆転 $X^{-1}$・計量対極）」「無X（そもそも前提文脈 $G$ 自体の外部にある $\neg G \rightarrowtail D$：例『道徳的／反道徳的』に対する『無道徳的 amoral』）」の3者区別は、スライス圏 $\mathbf{Con}/G$ の内部否定と基底 $G$ 自体の外部というトポス論的階層差によって明確に分離される。
> 3. **諸言語の文法範疇（態・相・分詞・名詞クラス）への射影とモデル言語**：固定されたプレグループ型を語彙ごとに割り当てる DisCoCat とは対照的に、本体系では単一の語根概念（関係スパン $R_X \rightarrowtail A \times B$）に対する4軸の関手合成として自然言語の文法範疇を統一的に記述できる（以下、略号は広域共通語化の時代順に梵：サンスクリット、希：古代ギリシア語、羅：ラテン語、亜：アラビア語、土：トルコ語、独：ドイツ語、スワ：スワヒリ語）：
>    * **態（Voice — 第2軸）**：能動態（$\exists_{\pi_1}(R_X)$）、受動態（転置射影 $\exists_{\pi_2}(R_X)$：梵 *-ya-*・羅 *-tur*・亜第VII形 *infaʿala*・土 *-Il-*・スワ *-w-*）、中動態・再帰態（対角引き戻し $\Delta_A^*(R_X)$：梵 *ātmanepada*・希中動態・亜第V/VIII形・土 *-In-*・独 *sich X-en*・スワ状態態 *-ik-/-ek-*）、相互態（対称交差 $R_X \times_{A\times A} \sigma^*(R_X)$：亜第VI形 *tafāʿala*・土 *-(I)ş-*・スワ *-an-*）、使役態（上位主体 $c: C \to A$ によるスパン合成 $C \times_A R_X \rightarrowtail C \times B$：梵 *-aya-*・亜第II/IV形・土 *-DIr-/-t-*・独 *lassen*・スワ *-ish-/-esh-*）。
>    * **相（Aspect — 第3・4軸）**：未完了・継続相（遷移パス $\gamma: \neg X \to X$ の開核 $\mathrm{Int}_j$ 内の局所強制：希現在・羅 *-bā-*・亜未完了形 *yafʿalu*・土 *-Iyor*・スワ *-na-*）、完結相・アオリスト（$0$-切断と忘却 $\mathcal{K}_X^\exists$ による事象の点化：梵アオリスト・希アオリスト）、結果相・完了（終余代数 $\nu F$ への定着状態：梵完了・土 *-mIş*・独状態受動 *ist ge-X-t*・スワ *-me-*）、起動相（層化反射子 $\mathbf{a}$・余代数 $\alpha$ による「X化」の立ち上がり：羅 *-scō*・亜第IX形・独前綴 *er-/ver-*）。
>    * **分詞・動形容詞・動名詞の関手合成**：能動現在分詞（梵 *bhavant-*・羅 *amāns*・亜 *fāʿil*・独 *liebend*）は「第1軸($\chi/G\times$) $\circ$ 第2軸($\exists_{\pi_1}$) $\circ$ 第4軸(未完了)」、受動完了分詞（梵 *-ta-*・羅 *amātus*・亜 *mafʿūl*・独 *geliebt*）は「第1軸($\chi$) $\circ$ 第2軸($\exists_{\pi_2}$) $\circ$ 第4軸(結果・既X)」、能動未来分詞（梵 *bhaviṣyant-*・羅 *amātūrus*）は「第1軸($\chi$) $\circ$ 第2軸($\exists_{\pi_1}$) $\circ$ 第4軸(未X・志向勾配)」、動形容詞・受動未来分詞（梵 *kṛtya* / *kartavya-*・羅 *amandus*・独 *zu liebend / -bar*）は「第1軸($\chi$) $\circ$ 第2軸($\exists_{\pi_2}$) $\circ$ 第3・4軸($\Diamond / \Box_{\mathrm{norm}}$：可被X・要被X)」、動名詞・不定詞（羅 *amandum*・亜 *maṣdar*・独 *das Lieben*）は関係スパンのカリー化 $\ulcorner \chi_X \urcorner: 1 \to \Omega^D$ として導出される。また土の動詞活用連鎖（例：*yap-ıl-a-ma-dı*「作られ得なかった」＝語幹＋受動＋可能＋否定＋過去完了）は、複数軸の関手合成が固定スロット順の線形膠着として直接具現化する例を与える。
>    * **モデル言語としてのサンスクリット・アラビア語と補助モデルの相補性**：梵（パーニニ文法）の語根（*dhātu*）$\to$ 1次派生（*kṛt*）$\to$ 2次派生（*taddhita*：抽象名詞 *-tva/-tā* ＝「X性」等）は「生成された派生概念へさらに高次の関手を多段合成するパイプラインモデル」を、また亜の3子音語根と派生動詞語幹（第I〜X形・能動/受動分詞・*maṣdar*）は「品詞未分化の基底対象 $X$ に複数の自己関手を並列適用する放射状モデル」を具現化する。補助的に、希は相・中動態の明示性、羅は分詞・動形容詞・起動相の体系性、土は態・様相・否定・相が固定スロット順で直列合成される線形膠着構造、独は前綴 *be-, ent-, er-, ver-* による他動詞化・脱文脈化・状態遷移の明示性、スワは名詞クラス一致による基底類 $G$（スライス圏 $\mathbf{Con}/G$）の型分けと動詞拡張接尾辞による関係スパンの態・項拡張において、それぞれ相補的な言語学的モデルとなる。

---

<a id="toc-heading-29"></a>
# 第4章：質と量の双対性——Nerve–Realisation 随伴と Isbell 双対

本章では、第0章の基礎公理（公理 0.1）から導出される外延的概念トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty$ において、第0章命題0.4で導入した豊穣化基底変換（$\mathbf{2} \to \mathbf{Set} \to \bar{\mathbb{R}}_+$）を適用し、概念の「質的構造（圏論的・位相的包摂）」と「量的構造（疑似距離・類似度勾配）」の双対性を定式化する。ここで拡張非負実数半環 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge, +, 0)$ は、宇宙の大域的公理ではなく、外部 $\mathbf{Set}$ レベルにおいて特定の文脈における推論コストや到達距離を測定するために与えられる**局所的認識論ゲージ（豊穣化基底）**として導入される。

この設定のもとで、(1) 命題的真偽値束 $\mathbf{2}$ と Lawvere 計量基底 $\bar{\mathbb{R}}_+$ の間の随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$（命題4.2）、(2) 幾何学的実現と神経関手の随伴 $|\cdot| \dashv N$、Isbell 共役随伴 $\mathcal{O} \dashv \mathrm{Spec}$、および $\mathcal{V}$-プロ関手極性による形式概念分析（FCA）の再定式化（事実4.3・命題4.4・系4.5）、(3) 計量基底 $\bar{\mathbb{R}}_+$ 自体の単体的神経 $N(\bar{\mathbb{R}}_+)$ が持つ可縮性アポリア（命題4.9）とマクロ未達性・局所評価ゲージの役割分担、ならびに (4) 本質表現の関手的対応（命題4.8）とメゾ領域における1ステップ反省更新コストゲージ $c_X(\mathbb{T})$ の厳密正値性（命題4.11）を順次導出する。

---

<a id="toc-heading-30"></a>
## 4.1 豊穣化基底変換 $\mathbf{2} \rightleftarrows \bar{\mathbb{R}}_+$ と随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$

### 定義 4.1（Lawvereの拡張非負実数モノイダル閉圏 $\bar{\mathbb{R}}_+$：Lawvere 1973）
集合 $[0, \infty] = \mathbb{R}_{\ge 0} \cup \{\infty\}$ に通常の大小関係の**逆順序 $\ge$ によって射を定める薄圏**（すなわち $a \to b \iff a \ge b$。したがって $\infty$ が始対象、$0$ が終対象となる）を考え、加法 $+$ をモノイダル積 $\otimes$、$0$ をモノイダル単位 $I$ とする対称モノイダル閉圏を
$$\bar{\mathbb{R}}_+ \;:=\; \left( [0, \infty], \, \ge, \, +, \, 0, \, \ominus \right)$$
と定義する。ここで内部ホム（切り捨て減算 / Truncated Subtraction）$[a, b] := b \ominus a$（すなわち $\ominus: \bar{\mathbb{R}}_+ \times \bar{\mathbb{R}}_+^{\mathrm{op}} \to \bar{\mathbb{R}}_+$、第1引数 $b$ に共変・第2引数 $a$ に反変；内部ホム表記では $[-,-]: \bar{\mathbb{R}}_+^{\mathrm{op}} \times \bar{\mathbb{R}}_+ \to \bar{\mathbb{R}}_+$）は次式で与えられる：
$$b \ominus a \;:=\; \max(b - a, \, 0) \qquad (\text{ただし } \infty \ominus \infty = 0, \; a \ominus \infty = 0, \; \infty \ominus a = \infty \text{ for } a < \infty)$$
任意の $a, b, c \in [0, \infty]$ に対して以下の随伴同値が成立する：
$$\mathrm{Hom}_{\bar{\mathbb{R}}_+}(a + b, \, c) \;\cong\; \mathrm{Hom}_{\bar{\mathbb{R}}_+}(a, \, c \ominus b) \qquad \left(\text{すなわち } a + b \ge c \iff a \ge c \ominus b\right)$$
また、$\bar{\mathbb{R}}_+$ における圏論的積（$\ge$ に関する積）は実数順序の上限 $\sup$ であり、圏論的余積（$\ge$ に関する余積）は実数順序の下限 $\inf$ である。小 $\bar{\mathbb{R}}_+$-豊穣圏 $\mathcal{M} = (\mathrm{Ob}(\mathcal{M}), d_{\mathcal{M}})$ とは、$d_{\mathcal{M}}(x, x) = 0$（恒等射）と $d_{\mathcal{M}}(x, y) + d_{\mathcal{M}}(y, z) \ge d_{\mathcal{M}}(x, z)$（射の合成＝三角不等式）を満たす**Lawvere一般化計量空間（有向擬準距離空間）**である。

### 命題 4.2（ブール真理値基底 $\mathbf{2}$ と計量基底 $\bar{\mathbb{R}}_+$ の間のモノイダル随伴トリプル）
外部（$\mathbf{Set}$ レベル）のブール真理値半順序集合 $\mathbf{2} = (\{\bot \le \top\}, \land, \top)$（射は $\bot \to \top$）と計量基底 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge, +, 0)$（射は $a \ge b$）の間において、以下の3つの単調関手を定義する（なお $\tau_{<\infty}, \tau_0$ は古典的 $\mathbf{2}$ 値であり、非ブール・トポス内部の実数対象上では $r = 0 \lor r > 0$ や $r < \infty \lor r = \infty$ が一般に決定不能であるため、本命題の $\bar{\mathbb{R}}_+$ は外部 $\mathbf{Set}$ レベルの計量基底として扱う）：

1. **離散計量埋め込み関手 $i_{12}: \mathbf{2} \to \bar{\mathbb{R}}_+$**：
   $$i_{12}(\top) \;:=\; 0, \qquad i_{12}(\bot) \;:=\; \infty$$
2. **有限到達可能領域抽出関手（左随伴）$\tau_{<\infty}: \bar{\mathbb{R}}_+ \to \mathbf{2}$**：
   $$\tau_{<\infty}(r) \;:=\; \begin{cases} \top & (r < \infty) \\ \bot & (r = \infty) \end{cases}$$
3. **ゼロ距離核抽出関手（右随伴）$\tau_0: \bar{\mathbb{R}}_+ \to \mathbf{2}$**：
   $$\tau_0(r) \;:=\; \begin{cases} \top & (r = 0) \\ \bot & (r > 0) \end{cases}$$

このとき、これら3つの関手は以下の順序で随伴トリプル（Adjoint Triple）を形成する：
$$\tau_{<\infty} \;\dashv\; i_{12} \;\dashv\; \tau_0 \;:\; \bar{\mathbb{R}}_+ \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{2}$$
さらに命題0.4により、これらは前順序集合の2-圏 $\mathbf{2}\text{-}\mathbf{Cat} = \mathbf{Preord}$ とLawvere計量空間の2-圏 $\bar{\mathbb{R}}_+\text{-}\mathbf{Cat} = \mathbf{LawMet}$ の間の基底変換2-随伴トリプル
$$(\tau_{<\infty})_* \;\dashv\; (i_{12})_* \;\dashv\; (\tau_0)_* \;:\; \mathbf{LawMet} \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Preord}$$
を誘導する。

**証明**：

1. **左随伴性 $\tau_{<\infty} \dashv i_{12}$ の証明**：
   任意の $y \in [0, \infty]$ と $x \in \{\bot, \top\}$ に対し、$\mathrm{Hom}_{\mathbf{2}}(\tau_{<\infty}(y), x) \cong \mathrm{Hom}_{\bar{\mathbb{R}}_+}(y, i_{12}(x))$、すなわち $\tau_{<\infty}(y) \le_{\mathbf{2}} x \iff y \ge_{\mathbb{R}} i_{12}(x)$ を示す。
   * $x = \top$ のとき：左辺 $\tau_{<\infty}(y) \le \top$ はすべての $y \in [0, \infty]$ で真であり、右辺も $i_{12}(\top) = 0$ より $y \ge 0$ となってすべての $y \in [0, \infty]$ で真である。
   * $x = \bot$ のとき：左辺は $\tau_{<\infty}(y) \le \bot \iff \tau_{<\infty}(y) = \bot \iff y = \infty$ であり、右辺は $i_{12}(\bot) = \infty$ より $y \ge \infty \iff y = \infty$ である。よって両辺は一致し、$\tau_{<\infty} \dashv i_{12}$ が成立する。
2. **右随伴性 $i_{12} \dashv \tau_0$ の証明**：
   任意の $x \in \{\bot, \top\}$ と $y \in [0, \infty]$ に対し、$\mathrm{Hom}_{\bar{\mathbb{R}}_+}(i_{12}(x), y) \cong \mathrm{Hom}_{\mathbf{2}}(x, \tau_0(y))$、すなわち $i_{12}(x) \ge_{\mathbb{R}} y \iff x \le_{\mathbf{2}} \tau_0(y)$ を示す。
   * $x = \top$ のとき：左辺は $i_{12}(\top) = 0$ より $0 \ge y \iff y = 0$ であり、右辺は $\top \le \tau_0(y) \iff \tau_0(y) = \top \iff y = 0$ である。
   * $x = \bot$ のとき：左辺は $i_{12}(\bot) = \infty$ より $\infty \ge y$ となって常に真であり、右辺 $\bot \le \tau_0(y)$ も常に真である。よって両辺は一致し、$i_{12} \dashv \tau_0$ が成立する。
3. **モノイダル性と基底変換**：
   $i_{12}, \tau_{<\infty}, \tau_0$ はすべてモノイダル単位とモノイダル積を保存する強モノイダル関手であるため、命題0.4により2-随伴トリプル $(\tau_{<\infty})_* \dashv (i_{12})_* \dashv (\tau_0)_*$ が誘導される。$\square$

> **備考 4.2-B（ゼロ距離核と有限到達領域の随伴的対比およびソリテス・パラドックスのゲージ変換診断）**
> 命題4.2における随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$ は、概念の規定における2つの対照的な抽出操作を定式化している：
> 1. **右随伴 $\tau_0$ による古典的定義核の抽出（情報縮約）**：右随伴 $\tau_0$ は、連続的な類似度・プロトタイプ距離空間から距離が $0$ である点のみを抽出する。これは正の距離を許容せず、規定条件を満たす古典的必要十分条件としての「概念核」を抽出する操作に対応する。
> 2. **左随伴 $\tau_{<\infty}$ による有限到達可能領域の抽出（連結成分化）**：一方、左随伴 $\tau_{<\infty}$ は、有限の距離（$r < \infty$）で到達可能である対象をすべて真（$\top$）へと写し、到達不能な領域（$r = \infty$）のみを偽（$\bot$）として切り離す。これは、距離の大小を問わずに有限の距離連鎖で連結される対象群を単一の前順序クラス（到達可能性領域）として一括抽出する操作に対応する。
> 3. **ソリテス・パラドックス（砂山のパラドックス）のゲージ変換としての分析（第2階層）**：外部 $\mathbf{Set}$ レベルの局所認識論ゲージ $\bar{\mathbb{R}}_+$（第2階層：備考4.5-A(1)）上で、1段階の微小変化（砂粒1粒の減少等）に正の距離コスト $d(x_n, x_{n-1}) = \varepsilon \in (0, \infty)$ を割り当てるとき、$\bar{\mathbb{R}}_+$ のモノイド積は非冪等な加法 $+$ であるため、$k$ 回の反復はコスト $k\varepsilon$ を蓄積し、計量ゲージ内部では矛盾は生じない。これに対し、冪等積 $\land$ を持つ離散的二値基底 $\mathbf{2}$ へ基底変換すると、情報縮約（命題4.8(2)）により両随伴のそれぞれでソリテス的ジレンマの両極が再現される：(i) 左随伴 $(\tau_{<\infty})_*$ は任意の有限距離 $k\varepsilon < \infty$ を $\top$ へ潰すため、推移閉包が全域へ波及して $x_N \le x_0$（「0粒でも砂山」）という帰結の暴走を生じ、(ii) 右随伴 $(\tau_0)_*$ は任意の正の距離 $\varepsilon > 0$ を $\bot$ へ潰すため、1段階の微小変化すら許容されず（$x_n \not\le x_{n-1}$）鋭い境界が強制されて帰納ステップが破綻する。したがって、計量基底 $\bar{\mathbb{R}}_+$ と二値基底 $\mathbf{2}$ の変換界面に着目する本体系の枠組みにおいては、ソリテス・パラドックスは非冪等な計量ゲージ上の局所近似と冪等な二値基底上の推移的帰納法を、基底変換に伴う情報損失を無視して混用するゲージ変換上の構造差として位置づけられる（なお、トポス内部論理［第1階層］における決定可能領域 $\mathrm{Dec}(\varphi) < 1_X$ との階層的関係については第5章備考5.7-B参照）。
> 中心にある埋め込み $i_{12}$（$\top \mapsto 0, \, \bot \mapsto \infty$）を挟んで、古典的定義核（右随伴 $\tau_0$）と有限到達可能領域（左随伴 $\tau_{<\infty}$）が随伴トリプルとして対置される。

---

<a id="toc-heading-31"></a>
## 4.2 ミクロ領域：Nerve–Realisation随伴とメゾ・マクロ領域：$\bar{\mathbb{R}}_+$-豊穣Isbell双対

### 事実 4.3（Nerve–Realisation随伴：Kan 1958; Mac Lane–Moerdijk 1992）
概念の圏 $\mathbf{Con}$ と基本小サイト $\mathcal{C}$ の稠密関手 $i_{\mathcal{C}}: \mathcal{C} \to \mathbf{Con}$ に対し、米田埋め込み $y: \mathcal{C} \hookrightarrow \widehat{\mathcal{C}} = [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}]$ に沿った $i_{\mathcal{C}}$ の左Kan拡張である**幾何学的実現関手** $|-| := \mathrm{Lan}_y i_{\mathcal{C}}: \widehat{\mathcal{C}} \to \mathbf{Con}$ と、制限米田関手である**神経関手（Nerve Functor）** $N: \mathbf{Con} \to \widehat{\mathcal{C}}, \, X \mapsto \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(-), X)$ は随伴対 $|-| \dashv N$ をなす。特に $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ において $i_{\mathcal{C}} = \mathbf{a} \circ y$ のとき、$|-|$ は層化関手 $\mathbf{a}$ に、$N$ は充満忠実な層包含関手 $i$ に一致する。

### 命題 4.4（豊穣Isbell共役 $\mathcal{O} \dashv \mathrm{Spec}$ と $\bar{\mathbb{R}}_+$-上限公式：Lawvere 1986; Willerton 2013）
完備かつ余完備な対称モノイダル閉圏（Bénabou cosmos）$\mathcal{V}$ 上の豊穣小圏 $\mathcal{M}$ に対し、豊穣米田埋め込み $y: \mathcal{M} \hookrightarrow [\mathcal{M}^{\mathrm{op}}, \mathcal{V}]$ および余米田埋め込み $z: \mathcal{M} \hookrightarrow [\mathcal{M}, \mathcal{V}]^{\mathrm{op}}$ から左・右Kan拡張として定まる**外延スペクトル関手** $\mathcal{O} := \mathrm{Lan}_y z$ と**内包スペクトル関手** $\mathrm{Spec} := \mathrm{Ran}_z y$ は、以下のIsbell共役随伴（Isbell Conjugacy Adjunction）をなす：
$$\mathcal{O} \;\dashv\; \mathrm{Spec} \;:\; [\mathcal{M}^{\mathrm{op}}, \mathcal{V}] \;\stackrel{\longrightarrow}{\longleftarrow}\; [\mathcal{M}, \mathcal{V}]^{\mathrm{op}}$$
特に $\mathcal{V} = \bar{\mathbb{R}}_+$ のとき、Lawvere計量空間 $\mathcal{M} = (\mathrm{Ob}(\mathcal{M}), d_{\mathcal{M}})$ 上の反変プロファイル $\varphi: \mathcal{M}^{\mathrm{op}} \to \bar{\mathbb{R}}_+$ と共変プロファイル $\psi: \mathcal{M} \to \bar{\mathbb{R}}_+$ に対するIsbell共役は、以下の明示的な上限公式（熱帯幾何的Legendre–Fenchel変換）で与えられる：
$$\mathcal{O}(\varphi)(c) \;=\; \sup_{x \in \mathcal{M}} \left( d_{\mathcal{M}}(x, c) \ominus \varphi(x) \right), \qquad \mathrm{Spec}(\psi)(x) \;=\; \sup_{c \in \mathcal{M}} \left( d_{\mathcal{M}}(x, c) \ominus \psi(c) \right)$$
随伴 $\mathcal{O} \dashv \mathrm{Spec}$ の不動点部分圏 $\mathcal{E}(\mathcal{M}) := \{(\varphi, \psi) \mid \mathrm{Spec}(\psi) = \varphi, \, \mathcal{O}(\varphi) = \psi\}$（すなわち $\varphi(x) + \psi(c) \ge d_{\mathcal{M}}(x, c)$ を満たす極小対の空間）は、埋め込み $\mathcal{E}(\mathcal{M}) \hookrightarrow [\mathcal{M}^{\mathrm{op}}, \bar{\mathbb{R}}_+]$ が誘導する豊穣ホム計量
$$d_{\mathcal{E}}\bigl((\varphi_1, \psi_1), (\varphi_2, \psi_2)\bigr) \;:=\; \sup_{x \in \mathcal{M}}\bigl(\varphi_2(x) \ominus \varphi_1(x)\bigr) \;=\; \sup_{c \in \mathcal{M}}\bigl(\psi_1(c) \ominus \psi_2(c)\bigr)$$
のもとで $\mathcal{M}$ の**Isbell包絡（Tight Span）**を与え、任意の表現可能プロファイル対 $(d_{\mathcal{M}}(-, a), d_{\mathcal{M}}(a, -))$ は豊穣米田補題により $\mathcal{E}(\mathcal{M})$ の不動点核へ等長的に埋め込まれる。

**証明**：第0章事実0.3および定義4.1において、$\bar{\mathbb{R}}_+$ の内部ホムが切り捨て減算 $v \ominus u = \max(v - u, 0)$ であり、逆順序 $\ge$ に関するエンド（極限）が実数順序の上限 $\sup$ であることから、一般の豊穣エンド公式 $\mathcal{O}(\varphi)(c) = \int_{x \in \mathcal{M}} [\varphi(x), d_{\mathcal{M}}(x, c)]_{\mathcal{V}}$ に代入して直ちに上限公式が得られる。また表現可能対象 $\varphi_a(x) = d_{\mathcal{M}}(x, a)$ に対しては、三角不等式 $d_{\mathcal{M}}(x, a) + d_{\mathcal{M}}(a, c) \ge d_{\mathcal{M}}(x, c)$ と $d_{\mathcal{M}}(a, a) = 0$ より $\mathcal{O}(\varphi_a)(c) = \sup_x (d_{\mathcal{M}}(x, c) \ominus d_{\mathcal{M}}(x, a)) = d_{\mathcal{M}}(a, c) = \psi_a(c)$、同様に $\mathrm{Spec}(\psi_a)(x) = \varphi_a(x)$ が成立する。$\square$

> **備考 4.4-B（外延・内包の随伴双対と普遍論争における表現上の対称性）**
> 命題4.4が示すように、小 $\mathcal{V}$-圏 $\mathcal{M}$ に対する米田埋め込み $y : \mathcal{M} \hookrightarrow [\mathcal{M}^{\mathrm{op}}, \mathcal{V}]$（外延的前層側）と余米田埋め込み $z : \mathcal{M} \hookrightarrow [\mathcal{M}, \mathcal{V}]^{\mathrm{op}}$（内包的余前層側）は、Isbell 共役 $\mathcal{O} \dashv \mathrm{Spec}$ によって双対的に接続され、その不動点部分圏である Isbell 包絡 $\mathcal{E}(\mathcal{M})$ において外延的表現と内包的表現が均衡する（この双対性は、$\mathbf{Con}_{\mathrm{geom}}$ 内部のコエンド・エンド双対［第2章命題2.8］および $\mathrm{is}_B / \mathrm{has}_A$ 双対［第3章命題3.6］とも呼応している）。哲学史上の普遍論争（普遍を根源的実体とする実在論と個物のみを認める唯名論の対立）に対し、表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ は存在論的実在の是非を外部から決着させるものではないが（第12章備考12.4-C）、概念表現の形式構造のレベルにおいては、外延（前層側）と内包（余前層側）のいずれか一方のみを形式的基底として特権化する必要はなく、両者は単一の随伴構造の両極として対称に表現されることを示している。

### 系 4.5（$\mathcal{V}$-プロ関手極性随伴と形式概念分析［古典・$\Omega$-値・Quantale値・計量 FCA］の包摂：Wille 1982; Belohlávek 2002; Lai & Zhang 2009; Shen & Zhang 2013）
完備かつ余完備な対称モノイダル閉圏 $\mathcal{V}$ 上の 2 つの小 $\mathcal{V}$-圏 $\mathcal{A}, \mathcal{B}$ と $\mathcal{V}$-プロ関手（分布子）$I : \mathcal{A}^{\mathrm{op}} \otimes \mathcal{B} \to \mathcal{V}$ に対し、**豊穣極性随伴（一般化 Isbell 共役）** $I^\uparrow \dashv I^\downarrow : [\mathcal{A}^{\mathrm{op}}, \mathcal{V}] \rightleftarrows [\mathcal{B}, \mathcal{V}]^{\mathrm{op}}$ を次式で定義する：
$$I^\uparrow(\varphi)(b) \;:=\; \int_{a \in \mathcal{A}} [\varphi(a), \, I(a, b)]_{\mathcal{V}}, \qquad I^\downarrow(\psi)(a) \;:=\; \int_{b \in \mathcal{B}} [\psi(b), \, I(a, b)]_{\mathcal{V}}$$
その不動点部分圏（核 / Nucleus）を $\mathrm{Nuc}_{\mathcal{V}}(I) := \{(\varphi, \psi) \in [\mathcal{A}^{\mathrm{op}}, \mathcal{V}] \times [\mathcal{B}, \mathcal{V}]^{\mathrm{op}} \mid I^\uparrow(\varphi) \cong \psi, \; I^\downarrow(\psi) \cong \varphi\}$ とおく。このとき以下が成立する：

1. **単一圏 Isbell 包絡との統一**：$\mathcal{A} = \mathcal{B} = \mathcal{M}$ かつ $I = \mathrm{Hom}_{\mathcal{M}}$ のとき、$I^\uparrow \dashv I^\downarrow$ は命題 4.4 の Isbell 共役 $\mathcal{O} \dashv \mathrm{Spec}$ に一致し、$\mathrm{Nuc}_{\mathcal{V}}(\mathrm{Hom}_{\mathcal{M}}) = \mathcal{E}(\mathcal{M})$ となる。
2. **古典・Quantale値・計量 FCA の離散二空間特殊化**：$\mathcal{A} = G$（対象集合）、$\mathcal{B} = M$（属性集合）を離散 $\mathcal{V}$-圏とし、$\mathcal{V}$ を可換クオンタール（完備束をなす対称モノイダル閉薄圏 $(V, \le, \otimes, k, \to)$）とするとき、$I : G \times M \to V$ の極性作用素は
   $$I^\uparrow(A)(m) \;=\; \bigwedge_{g \in G} \bigl(A(g) \to I(g, m)\bigr), \qquad I^\downarrow(B)(g) \;=\; \bigwedge_{m \in M} \bigl(B(m) \to I(g, m)\bigr)$$
   に一致し、不動点核 $\mathrm{Nuc}_{\mathcal{V}}(I)$ は完備 $\mathcal{V}$-束である **$\mathcal{V}$-値概念束 $\mathfrak{B}_{\mathcal{V}}(G, M, I)$** をなす：
   * $\mathcal{V} = \mathbf{2}$ のとき：**古典的形式概念分析（FCA）の概念束 $\mathfrak{B}(G, M, I)$**（Wille 1982）。
   * $\mathcal{V} = \bar{\mathbb{R}}_+$ のとき：逆順序 $\ge$ により $I^\uparrow(A)(m) = \sup_{g \in G}(I(g, m) \ominus A(g))$、$I^\downarrow(B)(g) = \sup_{m \in M}(I(g, m) \ominus B(m))$ を満たす**計量 FCA の概念束 $\mathfrak{B}_{\bar{\mathbb{R}}_+}(G, M, I)$**。さらに命題 4.2 の右随伴 $\tau_0 : \bar{\mathbb{R}}_+ \to \mathbf{2}$ は、計量文脈 $I$ のゼロ距離核 $I_0 := \tau_0 \circ I : G \times M \to \mathbf{2}$ 上の古典 FCA への非単射的情報縮約を誘導する（命題 4.8(2)）。
3. **トポス内部 $\Omega$-値 FCA（追加公理不要の内部構成）**：$\mathbf{Con}_{\mathrm{geom}}$ の任意の 2 対象 $G, M$ と関係部分対象 $I \rightarrowtail G \times M$（特性射 $\chi_I : G \times M \to \Omega$）に対し、内部高階論理で定義される射
   $$I^\uparrow : \Omega^G \longrightarrow \Omega^M, \quad A \longmapsto \lambda m:M.\; \forall g:G.\; \bigl(g \in A \Rightarrow (g, m) \in I\bigr)$$
   $$I^\downarrow : \Omega^M \longrightarrow \Omega^G, \quad B \longmapsto \lambda g:G.\; \forall m:M.\; \bigl(m \in B \Rightarrow (g, m) \in I\bigr)$$
   は内部完備 Heyting 代数 $\Omega^G$ と $(\Omega^M)^{\mathrm{op}}$ の間の内部 Galois 接続 $I^\uparrow \dashv I^\downarrow$ をなし、等化子として定まる不動点対象 $\mathfrak{B}_{\mathbf{Con}}(I) := \{(A, B) \in \Omega^G \times \Omega^M \mid I^\uparrow(A) = B \land I^\downarrow(B) = A\} \rightarrowtail \Omega^G \times \Omega^M$ はトポス内部の完備 $\Omega$-束（直観主義 Heyting 代数値 FCA）を与える。特にブール化部分トポス $\mathbf{Con}_{\neg\neg}$ への制限は完備ブール代数値 FCA を与え、さらに二値トポス（$\mathrm{Sub}(1) \cong \mathbf{2}$、例えば $\mathbf{Set}$）における離散対象上では古典二値 FCA を回収する。

**証明**：
任意の $\varphi \in [\mathcal{A}^{\mathrm{op}}, \mathcal{V}]$ と $\psi \in [\mathcal{B}, \mathcal{V}]$ に対し、$\mathcal{V}$ の対称モノイダル閉性とエンドの Fubini 定理より
$$[\mathcal{B}, \mathcal{V}]\bigl(\psi, \, I^\uparrow(\varphi)\bigr) \;\cong\; \int_{b \in \mathcal{B}} \int_{a \in \mathcal{A}} [\psi(b), \, [\varphi(a), I(a, b)]_{\mathcal{V}}]_{\mathcal{V}} \;\cong\; \int_{a \in \mathcal{A}} \int_{b \in \mathcal{B}} [\varphi(a) \otimes \psi(b), \, I(a, b)]_{\mathcal{V}} \;\cong\; [\mathcal{A}^{\mathrm{op}}, \mathcal{V}]\bigl(\varphi, \, I^\downarrow(\psi)\bigr)$$
が成り立ち、豊穣随伴 $I^\uparrow \dashv I^\downarrow$ が得られる。(1) は $\mathcal{A} = \mathcal{B} = \mathcal{M}, \, I = \mathrm{Hom}_{\mathcal{M}}$ の直接代入である。(2) は離散 $\mathcal{V}$-圏上のエンドが直積（薄圏の完備束では下限 $\bigwedge$、逆順序 $\bar{\mathbb{R}}_+$ では上限 $\sup$）に帰着することから従う。(3) は $\mathbf{Con}_{\mathrm{geom}}$ の内部論理における全称量化子と含意の随伴関係 $\bigl(\forall m.\, (m \in B \Rightarrow \forall g.\, (g \in A \Rightarrow (g, m) \in I))\bigr) \Leftrightarrow \bigl(\forall g.\, (g \in A \Rightarrow \forall m.\, (m \in B \Rightarrow (g, m) \in I))\bigr)$ から直ちに従い、等化子 $\mathfrak{B}_{\mathbf{Con}}(I)$ の存在は有限完備性による。$\square$

> **備考 4.5-A（数理構造の性質と限界：階層分類および拡張 FCA の扱い）**
> 1. **内部構成と外部ゲージの峻別**：系 4.5(3) のトポス内部 $\Omega$-値 FCA は基礎公理（公理 0.1）の $0$-切断のみから追加ゲージなしに構成される（第1階層）。一方、系 4.5(2) における一般の可換クオンタール $Q$ および Lawvere 計量 $\bar{\mathbb{R}}_+$ 上の FCA は、$\Omega$ の冪等積 $\land$ を一般のモノイダル積 $\otimes$ へ置換するため、外部の局所認識論ゲージ（豊穣化基底 $\mathcal{V}$）の指定を要する（第2階層）。
> 2. **多項（Polyadic）FCA の扱い**：$n$ 項関係 $I \rightarrowtail \prod_{r=1}^n K_r$ に対し、任意の $n-1$ 成分を固定して内部論理で残りの 1 成分を導出する $n$-項概念対象自体はトポスの有限積とカリー化により内部構成可能である。ただし $n \ge 3$ の不動点全体は通常の完備束（二項随伴の核）ではなく $n$-項束（$n$-lattice：Lehmann–Wille 1995）をなすため、二項極性随伴 $I^\uparrow \dashv I^\downarrow$ とは代数構造を区別する必要がある。
> 3. **Three-way / Rough FCA と位相 $j$ の峻別**：二値文脈 $(G, M, I)$ と補関係 $I^c$ を対にする質的 Three-way FCA は結合極性として回収される一方、決定理論的 Rough FCA における確率・計量上の閾値カットオフ $(\alpha, \beta)$ は一般に有限積（連言）を保存しないため Lawvere–Tierney 位相 $j$ とは同一視できず、外部計量・確率ゲージ上の閾値スライスとして区別される。また、複数文脈が相互参照する関係概念分析（RCA）の反復スケーリングは束上の状態遷移・不動点反復（第2章2.4節・第6章）として定式化されるべきであり、その非収束（周期振動）を第8章命題 8.10 の非アーベル・コホモロジー障害 $\check{H}^1$ と同一視してはならない。
>

> **備考 4.5-B（形式概念分析［FCA］の静的・薄圏的断面としての位置づけ）**
> 系 4.5 は、ウィレ（Wille 1982）以来の形式概念分析（FCA）およびそのクオンタール・計量拡張が、一般概念論（GTC）の内部に無理なく包摂されることを示している。同時に、この包摂関係は両者の構造的射程の差異も明確にする。すなわち、古典 FCA の概念束 $\mathfrak{B}(G, M, I)$ は、(1) 対象集合 $G$・属性集合 $M$・二項関係 $I$ という単一の文脈を外部から固定し（第6章の批判関手 $\mathcal{K}_X^\exists$ による前提相対化を凍結した状態）、かつ (2) 概念間の関係を高々 1 本の包摂順序（薄圏・完備束）へと縮約して正当化経路の多重性（Proof-Relevance）を捨象した、最も基礎的な静的・離散的局所断面に対応する。これに対し、$\bar{\mathbb{R}}_+$-計量 FCA や命題 4.4 の Isbell 包絡は、離散的本質核（$\mathbf{2}$）と連続的類似度勾配（$\bar{\mathbb{R}}_+$）を単一の豊穣極性随伴の枠組みで接続する。

### 命題 4.6（2極離散空間 $\mathcal{C}_2$ の対称Isbell包絡［対称Tight Span］による連続区間 $[0, 1]$ の代数的生成）
距離 $d(p_0, p_1) = d(p_1, p_0) = 1, \, d(p_i, p_i) = 0$ を持つ2点Lawvere空間 $\mathcal{C}_2 = \{p_0, p_1\}$ に対し、命題4.4の有向Isbell包絡は単位正方形 $\mathcal{E}(\mathcal{C}_2) \cong [0, 1]^2$（非対称計量 $d_{\mathcal{E}}((u_1, v_1), (u_2, v_2)) = \max(u_2 \ominus u_1, v_2 \ominus v_1)$）となる。そのうち自己双対（対称）条件 $\varphi = \psi$（すなわち $\mathcal{O}(\varphi) = \varphi$）を満たす部分空間として定まる**対称Isbell包絡（対称Tight Span）** $\mathcal{E}^{\mathrm{sym}}(\mathcal{C}_2) := \{(\varphi, \psi) \in \mathcal{E}(\mathcal{C}_2) \mid \varphi = \psi\}$ は、ユークリッド閉区間 $[0, 1]$ と等長同型である：
$$\mathcal{E}^{\mathrm{sym}}(\mathcal{C}_2) \;=\; \left\{ (\varphi(p_0), \varphi(p_1)) = (t, \, 1 - t) \;\middle|\; t \in [0, 1] \right\} \;\xrightarrow{\;\sim\;}\; [0, 1]$$

**証明**：命題4.4の上限公式を2点空間 $\mathcal{C}_2$ 上の $\varphi = (u, v) \in [0, \infty]^2$ に適用すると、$\psi := \mathcal{O}(\varphi) = (1 \ominus v, \, 1 \ominus u)$ であり、さらに $\mathrm{Spec}(\psi)(p_0) = \max(0 \ominus (1 \ominus v), \, 1 \ominus (1 \ominus u)) = \min(u, 1)$、$\mathrm{Spec}(\psi)(p_1) = \min(v, 1)$ となるため、有向Isbell不動点条件 $\mathrm{Spec}(\mathcal{O}(\varphi)) = \varphi$ は $(u, v) \in [0, 1]^2$ と同値である（ゆえに $\mathcal{E}(\mathcal{C}_2) \cong [0, 1]^2$）。これに対し対称不動点条件 $\mathcal{O}(\varphi) = \varphi$（すなわち $\varphi = \psi$）は $u = \max(1 - v, 0)$ かつ $v = \max(1 - u, 0)$、すなわち $u + v = 1$（$u, v \ge 0$）と同値であり、$\varphi_t := (t, 1 - t)$（$t \in [0, 1]$）と一意に表される。さらに命題4.4で定めた $\mathcal{E}(\mathcal{C}_2)$ 上の誘導計量 $d_{\mathcal{E}}$ を $\mathcal{E}^{\mathrm{sym}}(\mathcal{C}_2)$ へ制限すると、任意の $t, s \in [0, 1]$ に対し
$$d_{\mathcal{E}}(\varphi_t, \varphi_s) \;=\; \max\bigl(s \ominus t,\; (1 - s) \ominus (1 - t)\bigr) \;=\; \max\bigl(\max(s - t, 0),\; \max(t - s, 0)\bigr) \;=\; |s - t|$$
となるため、対応 $\varphi_t \mapsto t$ はユークリッド閉区間 $[0, 1]$ との等長同型を与える。$\square$

> **備考 4.6-A（凝集 4 連随伴の局所サイト・モジュールとしての位置づけ）**
> 一般の Grothendieck トポス $\mathbf{Con}_{\mathrm{geom}} = \mathrm{Sh}(\mathcal{C}, J)$ には定数層関手と大域切断の随伴 $\Delta_0 \dashv \Gamma$ が常に存在するが、Lawvere（2007）の凝集トポスにおける 4 連随伴 $\Pi_0 \dashv \Delta_0 \dashv \Gamma \dashv \nabla$（および誘導される離散化コモナド $\flat \dashv$ 密着化モナド $\sharp$）が成立するためには、サイト $(\mathcal{C}, J)$ に局所連結性や密着構造などの強い幾何学的制約が必要となる。これを基礎公理（公理 0.1）へ組み込むと離散サイトや第11章の Kripke 的形式認識論モデルへの適用一般性が損なわれるため、凝集 4 連随伴は基礎公理ではなく、連続性・空間性（質と量の弁証法や合成微分幾何学の微小量構造等）を扱う際の**局所サイト仕様パラメータ（第3種モジュール）**として位置づける。
>

> **備考 4.6-B（プロトタイプ理論と典型性の勾配）**
> プロトタイプ理論では、自然言語における概念（「鳥」「家具」等）の境界は古典的な2値的境界（「属するか否か」）ではなく、中心的な典型事例（プロトタイプ）からの連続的な類似度勾配（距離）によって組織されると論じられている。命題4.6において、2つの対立する離散的極点 $\mathcal{C}_2 = \{p_0, p_1\}$ から対称Isbell包絡（対称Tight Span $\mathcal{E}^{\mathrm{sym}}(\mathcal{C}_2)$）によって連続区間 $[0, 1]$ が代数的に構成されることは、対立概念の間の連続的なグラデーションや典型性の濃淡構造が、豊穣圏の随伴（Isbell共役）を通じて表現され得ることを示している。

---

<a id="toc-heading-32"></a>
## 4.3 距離プロファイル・ゼロ距離核と本質表現の関手的対応

### 定義 4.7（距離プロファイル $L_A$・$\varepsilon$-近傍切片とゼロ距離核 $U_0(A)$）
Lawvere計量空間 $\mathcal{M} = (\mathrm{Ob}(\mathcal{M}), d_{\mathcal{M}})$ において、対象 $A \in \mathrm{Ob}(\mathcal{M})$ が誘導する反変米田距離プロファイルを
$$L_A \;:=\; y_{\bar{\mathbb{R}}_+}(A) \;=\; d_{\mathcal{M}}(-, A) \;:\; \mathcal{M}^{\mathrm{op}} \longrightarrow \bar{\mathbb{R}}_+$$
と記す。任意の閾値 $\varepsilon \in [0, \infty)$ に対し、部分集合 $U_\varepsilon(A) := \{x \in \mathrm{Ob}(\mathcal{M}) \mid d_{\mathcal{M}}(x, A) \le \varepsilon\}$ を $A$ の**$\varepsilon$-外延近傍（プロトタイプ近傍切片）**と呼ぶ。特に $\varepsilon = 0$ の切片は、命題4.2の右随伴 $\tau_0: \bar{\mathbb{R}}_+ \to \mathbf{2}$ を合成して得られる**ゼロ距離核（Zero-Distance Kernel）**に一致する：
$$\tau_0 \circ L_A \;:\; \mathcal{M}^{\mathrm{op}} \longrightarrow \mathbf{2}, \qquad (\tau_0 \circ L_A)(x) = \top \;\Longleftrightarrow\; d_{\mathcal{M}}(x, A) = 0 \;\Longleftrightarrow\; x \in U_0(A)$$

### 命題 4.8（本質表現の関手的対応と基底変換 $\tau_0$ による情報縮約）
概念対象 $A$ を特徴づける諸表現の間には、以下の関手的関係が成立する：

1. **同一豊穣基底内における充満忠実な一対一対応**：
   * **（米田表現と神経表現の同型）**：層トポス $\mathbf{Con} \simeq \mathrm{Sh}(\mathcal{C}, J)$ において、対象 $A \in \mathrm{Ob}(\mathbf{Con})$ の同型類、大域的な被規定関手 $\mathrm{is}_A = y(A) \in [\mathbf{Con}^{\mathrm{op}}, \mathbf{Set}]$ の自然同型類、および小サイト $\mathcal{C}$ 上の神経プロファイル $N(A) \in \widehat{\mathcal{C}}$ の自然同型類は、充満忠実関手 $y$ および $N$ によって一対一に対応する（事実3.4、事実4.3）。
   * **（計量米田表現とIsbell不動点の等長対応）**：Lawvere計量空間 $\mathcal{M}$ において、対象 $A \in \mathrm{Ob}(\mathcal{M})$ の等長同型類、距離プロファイル $L_A = d_{\mathcal{M}}(-, A)$、およびIsbell包絡 $\mathcal{E}(\mathcal{M})$ 内の表現可能不動点対 $(d_{\mathcal{M}}(-, A), d_{\mathcal{M}}(A, -))$ は、充満忠実な豊穣米田埋め込みによって一対一に対応する（命題4.4）。
   * **（累積的宇宙階層における階層的コード化対応）**：単価宇宙階層 $\{\mathcal{U}_i\}$ において、宇宙 $\mathbf{C}_i = \mathcal{U}_i$ 上の述語族 $\varphi : Z \times \mathbf{C}_i \to \Omega$（または作用族 $\psi : Z \times \mathbf{C}_i \to \mathbf{C}_i$）と上位宇宙 $\mathcal{U}_{i+1}$ 内のカリー化コード $\tilde{\varphi} : Z \to [\mathbf{C}_i, \Omega]$（$\tilde{\psi} : Z \to [\mathbf{C}_i, \mathbf{C}_i]$）は評価射 $\mathrm{ev}$ によって一対一に対応する（定理 3.12）。
2. **基底変換 $\tau_0$ に伴う非単射的射影（情報縮約）**：
   一方、$\bar{\mathbb{R}}_+$-豊穣プロファイル $L: \mathcal{M}^{\mathrm{op}} \to \bar{\mathbb{R}}_+$ から命題4.2の右随伴 $\tau_0: \bar{\mathbb{R}}_+ \to \mathbf{2}$ によってゼロ距離核 $U_0(L) = \tau_0 \circ L: \mathcal{M}^{\mathrm{op}} \to \mathbf{2}$ を取り出す操作は**単射ではない（情報を失う忘却的射影である）**。すなわち、表現可能プロファイル $L_A = d_{\mathcal{M}}(-, A)$ に対しては $A \in U_0(A)$ によって中心点 $A$（$d(x, A)=0 \iff x \le A$）の論理的順序核が復元されるが、一般の異なる2つの距離プロファイル $L_1 \neq L_2$（正の距離 $d > 0$ の勾配分布のみが異なるプロファイル）は同一のゼロ距離核 $\tau_0 \circ L_1 = \tau_0 \circ L_2$ へと潰れる。

**証明**：(1)は事実3.4、事実4.3、命題4.4、および定理3.12から直ちに従う。(2) 任意の反変 $\bar{\mathbb{R}}_+$-関手 $L_1: \mathcal{M}^{\mathrm{op}} \to \bar{\mathbb{R}}_+$（1-Lipschitz 条件 $L_1(x) \ominus L_1(y) \le d_{\mathcal{M}}(x, y)$ を満たす）に対し、縮小係数 $\lambda \in (0, 1)$（例えば $\lambda = \frac{1}{2}$）による定数倍 $L_2 := \frac{1}{2} L_1$（$\frac{1}{2} \cdot \infty := \infty$）は、切り捨て減算の正斉次性より
$$\frac{1}{2} L_1(x) \ominus \frac{1}{2} L_1(y) \;=\; \frac{1}{2}\bigl(L_1(x) \ominus L_1(y)\bigr) \;\le\; \frac{1}{2} d_{\mathcal{M}}(x, y) \;\le\; d_{\mathcal{M}}(x, y)$$
を満たすため再び $\bar{\mathbb{R}}_+$-関手となる。一方、$\tau_0: [0, \infty] \to \{\bot, \top\}$ は $(0, \infty]$ のすべての元を $\bot$ に写すため、すべての $x \in \mathrm{Ob}(\mathcal{M})$ で $\tau_0(\frac{1}{2} L_1(x)) = \tau_0(L_1(x))$、すなわち $(\tau_0)_*(L_2) = \tau_0 \circ L_2 = \tau_0 \circ L_1 = (\tau_0)_*(L_1)$ が成り立つ。具体例として、命題4.6の2点Lawvere空間 $\mathcal{C}_2 = \{p_0, p_1\}$（$d(p_0, p_1) = d(p_1, p_0) = 1$）上で $L_1 := L_{p_0} = (0, 1)$ および $L_2 := \frac{1}{2} L_1 = (0, \frac{1}{2})$ をとれば、両者は $\bar{\mathbb{R}}_+$-関手であって $L_1 \neq L_2$ かつ $(\tau_0)_*(L_1) = (\top, \bot) = (\tau_0)_*(L_2)$ となる。$\square$

> **備考 4.8-B（古典的定義核への縮約とプロトタイプ情報の不可逆性）**
> 命題4.8(2)が示すように、連続的な距離プロファイル $L_A$ から基底変換 $\tau_0$ によってゼロ距離核 $U_0(A)$ を取り出す操作は、正の距離勾配（典型性の濃淡情報）を切り捨てる不可逆な情報縮約である。古典的な必要十分条件による定義は、この縮約された核 $U_0(A)$ のみに着目する立場に対応し、認知言語学・プロトタイプ理論が扱う典型性の勾配構造（$L_A(x) = d(x, A)$）は、計量基底 $\bar{\mathbb{R}}_+$ を基底変換 $\tau_0$ によってブール基底 $\mathbf{2}$ へ写したときに失われる情報として位置づけられる。

---

<a id="toc-heading-33"></a>
## 4.4 単体的Nerve $N(\bar{\mathbb{R}}_+)$ の可縮性アポリアと実数計量の局所ゲージ化・更新コスト $c_X(\mathbb{T})$

### 命題 4.9（計量基底 $\bar{\mathbb{R}}_+$ の単体的Nerveの可縮性と局所ゲージとしての位置づけ）
定義4.1の拡張非負実数圏 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge)$ に対し、単体的集合の圏 $\mathbf{sSet}$ におけるその単体的神経（Simplicial Nerve）$N(\bar{\mathbb{R}}_+) \in \mathrm{Ob}(\mathbf{sSet})$ を考える。このとき以下が成立する：

1. **Nerve $N(\bar{\mathbb{R}}_+)$ のホモトピー可縮性（可縮性アポリア）**：
   薄圏 $\bar{\mathbb{R}}_+$ は逆順序 $\ge$ に関して始対象 $\infty$（任意の $r \in [0, \infty]$ に対して $\infty \ge r$）および終対象 $0$（任意の $r \in [0, \infty]$ に対して $r \ge 0$）を持つ。したがって、その単体的神経 $N(\bar{\mathbb{R}}_+)$（および幾何学的実現 $|N(\bar{\mathbb{R}}_+)|$）はホモトピー的に**可縮（Contractible）**であり、連結成分は一点に同型かつすべての高次ホモトピー群が消滅する：
   $$|N(\bar{\mathbb{R}}_+)| \;\simeq\; *, \qquad \pi_0\bigl(|N(\bar{\mathbb{R}}_+)|\bigr) \;\cong\; *, \qquad \pi_k\bigl(|N(\bar{\mathbb{R}}_+)|, \, 0\bigr) \;=\; 0 \quad (\forall k \ge 1)$$
2. **マクロ領域の位相的未達性とメゾ領域の局所ゲージ射影の役割分担**：
   上記(1)により、実数直線 $[0, \infty]$ の順序位相・ホモトピー構造それ自体の中には、$r > 0$ から $0$ への連続的到達を阻む位相的障害（非自明なコホモロジー類や空なパス空間）は存在しない。したがって、有限提示理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ から理念的真理 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ への未達性は、実数距離に先立ってマクロ領域（第8章の非アーベルコホモロジー障害 $\check{H}^2, \check{H}^1$ および第9章定理9.12の $\mathrm{Verity} \notin \mathrm{EssIm}(i_{\mathrm{Th}})$）によって圏論的・位相的に示される必要があり、$\bar{\mathbb{R}}_+$-豊穣ゲージ $d_X$ は、そのマクロ領域の非同値性（$\mathbb{T}_1 \not\simeq \mathbb{T}_2$）を個別文脈 $X$ における正のコスト値 $d_X(\mathbb{T}_1, \mathbb{T}_2) > 0$ へと数値化する**メゾ領域の局所評価ゲージ（Local Evaluation Gauge）**として機能する。

**証明**：(1) 任意の圏 $\mathcal{A}$ が終対象 $t$（または始対象）を持つとき、定数関手 $c_t: \mathcal{A} \to \mathcal{A}, \, x \mapsto t$ と恒等関手 $\mathrm{Id}_{\mathcal{A}}$ の間には一意な自然変換 $\eta_x: x \to t$ が存在する。単体的神経関手 $N: \mathbf{Cat} \to \mathbf{sSet}$ は自然変換を単体的ホモトピー $N(\mathcal{A}) \times \Delta^1 \to N(\mathcal{A})$ へ写すため（Quillen 1973, Theorem A / Corollary 2）、$N(\bar{\mathbb{R}}_+)$ は1点単体的集合 $\Delta^0 = *$ と強変位レトラクト同値（可縮）である。(2)は(1)の直接的帰結および以下の定義4.10・命題4.11の構成による。$\square$

### 定義 4.10（理論空間 $\mathbf{Th}_{\mathrm{arith}}$ 上の文脈別非退化ゲージ $d_X$ と更新コスト $c_X$）
第0章定義0.9で定めた有限提示算術的理論の小前順序圏（またはその骨格）$\mathbf{Th}_{\mathrm{arith}}$ に対し、文脈 $X$ における理論間の翻訳・拡張コストを測るメゾ領域局所ゲージ関数
$$d_X \;:\; \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}) \times \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}) \longrightarrow [0, \infty]$$
が以下のLawvereゲージ条件を満たすとする：

1. **反射律と三角不等式**：$d_X(\mathbb{T}, \mathbb{T}) = 0$ かつ $d_X(\mathbb{T}_1, \mathbb{T}_2) + d_X(\mathbb{T}_2, \mathbb{T}_3) \ge d_X(\mathbb{T}_1, \mathbb{T}_3)$。
2. **演繹同値非退化性（Separation Property）**：
   $$d_X(\mathbb{T}_1, \mathbb{T}_2) = 0 \quad\text{かつ}\quad d_X(\mathbb{T}_2, \mathbb{T}_1) = 0 \;\Longrightarrow\; \mathbb{T}_1 \simeq \mathbb{T}_2$$
   （例えば、$\mathbb{T}_1$ から $\mathbb{T}_2$ への拡張で新たに独立に追加される公理の最小Gödel記述長や、対応する分類トポス上の確率測度間のKullback–Leibler情報量・1-Wasserstein距離から誘導される非退化擬距離）。

このとき、第9章定義9.9で定義される1段階自己反省拡張関手（哲学関手）$\mathrm{Philo}_0: \mathbf{Th}_{\mathrm{arith}} \to \mathbf{Th}_{\mathrm{arith}}, \, \mathbb{T} \mapsto \mathbb{T} + \mathrm{Con}(\mathbb{T})$ に伴う**1ステップ反省更新コスト関数**を次式で定義する：
$$c_X(\mathbb{T}) \;:=\; d_X\left(\mathbb{T}, \, \mathrm{Philo}_0(\mathbb{T})\right) + d_X\left(\mathrm{Philo}_0(\mathbb{T}), \, \mathbb{T}\right) \;\in\; [0, \infty]$$

### 命題 4.11（1ステップ反省更新コスト $c_X(\mathbb{T})$ の厳密正値性）
定義4.10の非退化ゲージ $d_X$ を備えた理論圏 $\mathbf{Th}_{\mathrm{arith}}$ において、任意の理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対し、第9章定理9.12(1)（Gödelの第2不完全性定理による非不動点性 $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$）のもとで、常に以下の厳密不等式が成立する：
$$c_X(\mathbb{T}) \;>\; 0$$
さらに、反復列 $\mathbb{T}^{(n)} := \mathrm{Philo}_0^n(\mathbb{T})$ のすべての段階 $n < \omega$ において、各ステップの更新増分は $0$ にならない（$c_X(\mathbb{T}^{(n)}) > 0$）。

**証明**：各 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は $\Sigma^0_1$-健全（したがって無矛盾）な有限提示算術的理論であるため、第9章定理9.12(1)により $\mathrm{Philo}_0(\mathbb{T}) = \mathbb{T} + \mathrm{Con}(\mathbb{T}) \not\simeq \mathbb{T}$ であり、任意の $n < \omega$ についても帰納的に $\mathbb{T}^{(n)} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ ゆえ $\mathbb{T}^{(n+1)} \not\simeq \mathbb{T}^{(n)}$ が成立する。もしある $n$ で $c_X(\mathbb{T}^{(n)}) = 0$ であれば、非負性より $d_X(\mathbb{T}^{(n)}, \mathbb{T}^{(n+1)}) = 0$ かつ $d_X(\mathbb{T}^{(n+1)}, \mathbb{T}^{(n)}) = 0$ となり、定義4.10(2)の演繹同値非退化性から $\mathbb{T}^{(n)} \simeq \mathbb{T}^{(n+1)}$ が導かれ矛盾する。ゆえにすべての $n < \omega$ で $c_X(\mathbb{T}^{(n)}) > 0$ である。$\square$

> **備考 4.11-A（数理構造の性質と限界）**
> 命題4.11は「非退化ゲージ $d_X$ の定義」と「$\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$」の2つから導かれる。なお、定義4.10(2)の演繹同値非退化性は両方向の $0$ 距離から同値を導く反対称条件であるため、非対称 Lawvere ゲージ一般に適用するためには対称和 $c_X(\mathbb{T}) = d_X(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) + d_X(\mathrm{Philo}_0(\mathbb{T}), \mathbb{T})$ をとる必要がある。また、各ステップの増分 $\Delta_n := c_X(\mathbb{T}^{(n)}) > 0$ がすべての $n$ で正であることと、無限累積和 $\sum_{n=0}^{\infty} \Delta_n$ が発散するか有限値に収束するかは別の問題である（公理記述長のように $\Delta_n \ge 1$ であれば $\sum \Delta_n = \infty$ に発散し、割引距離 $d_X = \sum_k 2^{-k} d_k$ のように構成すれば有限値に収束し得る）。いずれの場合も、有限段階 $N < \omega$ で更新コストが $0$ に到達して停止することはない。
>

> **備考 4.11-B（極限理論の非還元性と反省更新コストの正値性）**
> 命題4.9（可縮性アポリア）と命題4.11は、理論の更新と極限理論 $\mathrm{Verity}$ の関係を実数距離の縮小のみに還元できない理由を示している。実数半直線 $[0, \infty]$ の順序圏の神経自体は可縮（$|N(\bar{\mathbb{R}}_+)| \simeq *$）であるため、有限提示理論と極限理論の非同型性は、第9章で示される不完全性定理とPro-理論圏における哲学関手 $\mathrm{Philo}$ の極限境界構造（マクロ領域）によって導かれる。$c_X(\mathbb{T}) > 0$ は、その構造的非同型性が個別の文脈 $X$ 上の非退化ゲージに射影された際の1ステップ反省更新コストの正値性を表しており、更新作用本体である $\mathrm{Philo}_0$ からは区別される。

---

<a id="toc-heading-34"></a>
# 第5章：内部論理・Kripke–Joyal意味論と排中律成立部分対象

本章では、トポス $\mathbf{Con}$ の内部論理とKripke–Joyal局所強制意味論、「開Lawvere–Tierney閉包モナド $j_U$」と「前順序S4開核コモナド $\Box_R$」の分離およびS5不成立の具体的反例モデル（第5.3節）、排中律成立部分対象 $\mathrm{Dec}(\varphi)$ の非零性・二重否定稠密性・スライス非ブール性の特徴づけ（第5.4節定理5.10）、ならびに**文脈的開近傍基 $O_{(X, M_X, U)}$ と局所特殊化前順序 $\le_{(X, M_X)}$ による条件付き真理性比較および位相フィルトレーション（時間の幾何学：第5.5節）**を示す。

---

<a id="toc-heading-35"></a>
## 5.1 位相・様相・部分トポスの対応とKripke–Joyal局所強制意味論

### 定義 5.1（随伴トリプルが誘導するモナドとコモナド）
第2章事実2.3により、任意の規定射 $f: X \to Y$ に沿った基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f: \mathbf{Con}/X \rightleftarrows \mathbf{Con}/Y$（および部分対象束上の $\exists_f \dashv f^* \dashv \forall_f: \mathrm{Sub}(X) \rightleftarrows \mathrm{Sub}(Y)$）は、随伴の一般論（$L \dashv R$ に対し $RL$ は定義域上のモナド、$LR$ は余定義域上のコモナド）に従い、以下の4つの自己関手（および部分対象束上の様相作用素）を誘導する：

1. **$\mathbf{Con}/Y$ 上の随伴対（$\Sigma_f \dashv f^*$ および $f^* \dashv \Pi_f$ の合成）**：
   * **外延的制限コモナド（可能性・焦点化様相）**：$\mathcal{C}_f := \Sigma_f \circ f^* : \mathbf{Con}/Y \to \mathbf{Con}/Y$（余単位 $\varepsilon: \Sigma_f f^* \Rightarrow \mathrm{Id}$）。特に $f = i_U: U \rightarrowtail Y$ がモノ射のとき、$P \in \mathrm{Sub}(Y)$ に対して $\exists_{i_U} i_U^*(P) = P \land U \le P$。
   * **内包的含意モナド（開位相閉包様相）**：$\mathcal{M}_f := \Pi_f \circ f^* : \mathbf{Con}/Y \to \mathbf{Con}/Y$（単位 $\eta: \mathrm{Id} \Rightarrow \Pi_f f^*$）。特に $f = i_U: U \rightarrowtail Y$ がモノ射のとき、$P \in \mathrm{Sub}(Y)$ に対して $\forall_{i_U} i_U^*(P) = (U \Rightarrow P) \ge P$。
2. **$\mathbf{Con}/X$ 上の随伴対（降下モナドと降下コモナド：第10章定義10.7・定理10.8）**：
   * **降下モナド**：$\mathbb{M}_f := f^* \circ \Sigma_f : \mathbf{Con}/X \to \mathbf{Con}/X$（単位 $\eta: \mathrm{Id} \Rightarrow f^* \Sigma_f$）。
   * **降下コモナド**：$\mathbb{G}_f := f^* \circ \Pi_f : \mathbf{Con}/X \to \mathbf{Con}/X$（余単位 $\varepsilon: f^* \Pi_f \Rightarrow \mathrm{Id}$）。

### 定義 5.2（Kripke–Joyal局所強制関係 $U \Vdash \varphi(\alpha)$）
対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上の述語 $\varphi: X \to \Omega$（対応する部分対象を $[\![\varphi]\!] \rightarrowtail X$ と記す）および文脈対象 $U \in \mathrm{Ob}(\mathbf{Con})$ からの一般化要素 $\alpha: U \to X$ に対し、**$U$ が $\varphi(\alpha)$ を強制する（$U \Vdash \varphi(\alpha)$）**とは、$\alpha$ が部分対象 $[\![\varphi]\!] \rightarrowtail X$ を経由して分解されることと定義する：
$$U \Vdash \varphi(\alpha) \;\stackrel{\mathrm{def}}{\Longleftrightarrow}\; \mathrm{Im}(\alpha) \le [\![\varphi]\!] \text{ in } \mathrm{Sub}(X) \;\Longleftrightarrow\; \varphi \circ \alpha = \top \circ !_U$$

### 事実 5.3（Kripke–Joyal意味論の帰納的強制規則：Mac Lane–Moerdijk 1992, Theorem VI.6.1）
任意の文脈 $U \in \mathrm{Ob}(\mathbf{Con})$、一般化要素 $\alpha: U \to X$、および述語 $\varphi, \psi: X \to \Omega$ に対し、以下の強制規則が成立する：

1. **単調性と局所性**：$U \Vdash \varphi(\alpha)$ かつ $f: V \to U$ ならば $V \Vdash \varphi(\alpha \circ f)$。また有効エピ被覆 $\{f_i: U_i \to U\}$ に対してすべての $i$ で $U_i \Vdash \varphi(\alpha \circ f_i)$ ならば $U \Vdash \varphi(\alpha)$。
2. **連言・選言**：
   * $U \Vdash (\varphi \land \psi)(\alpha) \iff U \Vdash \varphi(\alpha) \text{ かつ } U \Vdash \psi(\alpha)$。
   * $U \Vdash (\varphi \lor \psi)(\alpha) \iff$ ある有効エピ被覆 $\{f_i: U_i \to U\}$ が存在し、各 $i$ で $U_i \Vdash \varphi(\alpha \circ f_i)$ または $U_i \Vdash \psi(\alpha \circ f_i)$。
3. **含意・否定**：
   * $U \Vdash (\varphi \Rightarrow \psi)(\alpha) \iff$ 任意の射 $f: V \to U$ に対し、$V \Vdash \varphi(\alpha \circ f) \implies V \Vdash \psi(\alpha \circ f)$。
   * $U \Vdash (\neg\varphi)(\alpha) \iff$ 任意の射 $f: V \to U$ に対し、$V \Vdash \varphi(\alpha \circ f) \implies V \cong 0$。
4. **存在量化・全称量化**（$\theta: X \times Y \to \Omega$）：
   * $U \Vdash (\exists y \in Y.\, \theta(x, y))(\alpha) \iff$ ある有効エピ射 $p: V \twoheadrightarrow U$ と $\beta: V \to Y$ が存在し、$V \Vdash \theta(\langle \alpha \circ p, \beta \rangle)$。
   * $U \Vdash (\forall y \in Y.\, \theta(x, y))(\alpha) \iff$ 任意の $f: V \to U$ と任意の $\beta: V \to Y$ に対し、$V \Vdash \theta(\langle \alpha \circ f, \beta \rangle)$。

### 命題 5.4（直観主義的否定の幾何学：引き戻し安定な実質的排他性）
文脈 $U \in \mathrm{Ob}(\mathbf{Con})$ 上の命題 $\varphi: U \to \Omega$ に対し、否定の部分対象 $[\![\neg\varphi]\!] \rightarrowtail U$ は、$[\![\varphi]\!] \rightarrowtail U$ とのファイバー積（引き戻し）が始対象 $0$ に潰れるような $\mathrm{Sub}(U)$ の最大部分対象（擬補元）に一致する：
$$[\![\neg\varphi]\!] \;=\; \max \left\{ W \rightarrowtail U \;\middle|\; W \times_U [\![\varphi]\!] \cong 0 \right\}$$

**証明**：事実5.3(3)および命題3.9（始対象 $0$ の厳密性：$V \to 0$ が存在すれば $V \cong 0$）より、$W \Vdash \neg\varphi \iff W \times_U [\![\varphi]\!] \cong 0$ が直ちに従う。$\square$

> **備考 5.4-B（正当化主義的意味論とブランダムの「実質的両立不可能性」）**
> 1. **真理の対応説から文脈的正当化説へ**：Kripke–Joyal意味論（定義5.2・事実5.3）は、命題の意味を「人間の認識から独立した客観的事実との静的な一対一対応（古典的対応説）」に求めるのではなく、具体的な探求の文脈 $U$ において「いかなる証拠・保証があればその言明を主張しうるか（正当化可能性 / warranted assertibility：デューイ、ダメット）」という動的な強制関係 $U \Vdash \varphi$ として規定する。特に選言 $U \Vdash \varphi \lor \psi$ や存在 $U \Vdash \exists y.\,\theta$ の成立に「有効エピ被覆 $\{U_i \to U\}$（文脈のさらなる場合分けや局所的証拠の提示）」が要求される点は、今ここで直ちに単一の証拠を指し示せなくとも、適切な調査・分割を行えば証拠に到達できるという探求の構造に対応している。
> 2. **単なる無知ではない「実質的排他性」としての否定**：命題5.4は、直観主義的否定 $U \Vdash \neg\varphi$ が「現時点ではまだ $\varphi$ の証拠が見つかっていない（消極的無知）」という意味ではないことを示している。否定が強制されるとは、現在の文脈 $U$ のいかなる下位文脈 $W \to U$ においても、$\varphi$ との共通領域が空（$W \times_U [\![\varphi]\!] \cong 0$）になることであり、ロバート・ブランダムの「実質的両立不可能性（Material Incompatibility）」（例：『この果実が熟したイチゴである』ことと『これが緑色である』ことの両立不可能性）に対応する。

---

<a id="toc-heading-36"></a>
## 5.2 排中律成立部分対象 $\mathrm{Dec}(\varphi)$ と局所ブール化

### 定義 5.5（排中律成立部分対象［決定部分対象］$\mathrm{Dec}(\varphi)$ と排中律非全域的命題）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上の命題 $\varphi: X \to \Omega$（対応する部分対象 $P := [\![\varphi]\!] \in \mathrm{Sub}(X)$）に対し：

1. 排中律述語 $\varphi \lor \neg\varphi: X \to \Omega$ が分類する部分対象を $\varphi$ の**排中律成立部分対象（Excluded-Middle Subobject / 決定部分対象）**と定義し、$\mathrm{Dec}(\varphi)$（または $\mathrm{Dec}(P)$）と記す：
   $$\mathrm{Dec}(\varphi) \;:=\; [\![\varphi \lor \neg\varphi]\!] \;=\; P \lor \neg P \;\cong\; P \amalg \neg P \;\rightarrowtail\; X$$
   （ここで命題5.4より $P \land \neg P = 0_X$ であり、公理G6より互いに素な部分対象の結びは直和 $\amalg$ と同型である。）
2. $\mathrm{Dec}(\varphi) = 1_X$ を満たすとき、$\varphi$ は $X$ 上で**大域的に決定可能（Globally Decidable）**であるという。一方、$\mathrm{Dec}(\varphi) < 1_X$（$\mathrm{Dec}(\varphi) \neq 1_X$）であるとき、$\varphi$ は $X$ 上で**排中律非全域的（Non-omnipresent EM / 局所的未決定）**であるという。

### 命題 5.6（閉命題の排中律決定と開述語の切断探索のスライス圏同値）
外延的・幾何学的層トポス $\mathbf{Con}$ における任意の対象 $U, X \in \mathrm{Ob}(\mathbf{Con})$、基底 $X$ 上の1項述語 $\chi_P: X \to \Omega$（真射 $\top: 1 \to \Omega$ に沿う引き戻しとして定まる外延部分対象を $m_P: [\![P]\!] \rightarrowtail X$、排中律成立部分対象を $\mathrm{Dec}(P) := [\![\chi_P \lor \neg\chi_P]\!] \cong [\![P]\!] \amalg [\![\neg P]\!] \rightarrowtail X$ と記す）、および任意の一般化要素 $u: U \to X$ に対し、文脈化関手 $F_X := {!_X}^*: \mathbf{Con} \to \mathbf{Con}/X$ を介して以下が成立する：

1. **スライス圏における閉命題への変換**：
   大域圏 $\mathbf{Con}$ における $X$ 上の1項述語 $\chi_P: X \to \Omega$ は、スライス・トポス $\mathbf{Con}/X$ における局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ から局所部分対象分類子 $\Omega_X = F_X(\Omega) = (\pi_2: \Omega \times X \to X)$ への閉じた命題射 $\tilde{\chi}_P := \langle \chi_P, \mathrm{id}_X \rangle: 1_{\mathbf{Con}/X} \to \Omega_X$ に一意に対応する。この対応のもとで部分対象束のHeyting代数同型 $\mathrm{Sub}_{\mathbf{Con}}(X) \cong \mathrm{Sub}_{\mathbf{Con}/X}(1_{\mathbf{Con}/X})$ が成立し、$[\![P]\!] \rightarrowtail X$ は $[\![\tilde{\chi}_P]\!] \rightarrowtail 1_{\mathbf{Con}/X}$ に、$\mathrm{Dec}(P) \rightarrowtail X$ は $\mathrm{Dec}(\tilde{\chi}_P) = [\![\tilde{\chi}_P \lor \neg\tilde{\chi}_P]\!] \rightarrowtail 1_{\mathbf{Con}/X}$ にそれぞれ対応する。
2. **外延部分対象への因子分解と閉命題強制の一対一対応**：
   一般化要素 $u: U \to X$ が外延部分対象 $m_P: [\![P]\!] \rightarrowtail X$ を経由して因子分解すること（すなわち $m_P \circ a = u$ を満たす局所切断 $a: U \to [\![P]\!]$ が存在すること；$U \Vdash_{\mathbf{Con}} \chi_P(u)$）は、スライス・トポス $\mathbf{Con}/X$ の対象 $(U \xrightarrow{u} X)$ において閉命題 $\tilde{\chi}_P$ が強制されること（$(U \xrightarrow{u} X) \Vdash_{\mathbf{Con}/X} \tilde{\chi}_P$）と一対一に対応する。
3. **排中律成立部分対象への因子分解と閉命題の排中律強制の一対一対応**：
   一般化要素 $u: U \to X$ が排中律成立部分対象 $\mathrm{Dec}(P) = [\![P]\!] \amalg [\![\neg P]\!] \rightarrowtail X$ を経由して因子分解すること（$U \Vdash_{\mathbf{Con}} (\chi_P \lor \neg\chi_P)(u)$）は、スライス・トポス $\mathbf{Con}/X$ の対象 $(U \xrightarrow{u} X)$ において閉命題 $\tilde{\chi}_P$ の排中律が強制されること（$(U \xrightarrow{u} X) \Vdash_{\mathbf{Con}/X} \tilde{\chi}_P \lor \neg\tilde{\chi}_P$）と一対一に対応する。

**証明**：随伴 $\mathcal{K}_X^{\exists} \dashv F_X$（$\Sigma_{!_X} \dashv {!_X}^*$）により $\mathrm{Hom}_{\mathbf{Con}}(X, \Omega) \cong \mathrm{Hom}_{\mathbf{Con}/X}(1_{\mathbf{Con}/X}, F_X(\Omega))$ が自然同型として成立し、$\chi_P$ は $\tilde{\chi}_P = \langle \chi_P, \mathrm{id}_X \rangle$ に写される。スライス・トポス $\mathbf{Con}/X$ の真射 $\top_X = \langle \top \circ !_X, \mathrm{id}_X \rangle: 1_{\mathbf{Con}/X} \to \Omega_X$ を $\tilde{\chi}_P$ に沿って引き戻した部分対象は $([\![P]\!] \xrightarrow{m_P} X) \rightarrowtail 1_{\mathbf{Con}/X}$ に一致するため、$\mathrm{Sub}_{\mathbf{Con}}(X) \cong \mathrm{Sub}_{\mathbf{Con}/X}(1_{\mathbf{Con}/X})$ はHeyting代数同型となり、結びと擬補元を保存して $\mathrm{Dec}(P)$ を $\mathrm{Dec}(\tilde{\chi}_P)$ へ写す（以上(1)）。任意の $u: U \to X$ に対し、スライス圏 $\mathbf{Con}/X$ における対象 $(U \xrightarrow{u} X)$ から局所終対象 $1_{\mathbf{Con}/X}$ への一意射の台射は $u$ である。定義5.2により、$(U \xrightarrow{u} X) \Vdash_{\mathbf{Con}/X} \tilde{\chi}_P$ が成立することは、この一意射が $[\![\tilde{\chi}_P]\!] \rightarrowtail 1_{\mathbf{Con}/X}$ を経由することと同値であり、これは $\mathbf{Con}$ において $u$ が $m_P: [\![P]\!] \rightarrowtail X$ を経由すること（$m_P$ がモノ射ゆえ $m_P \circ a = u$ を満たす $a: U \to [\![P]\!]$ は存在すれば一意）と一対一に対応する（以上(2)）。$[\![P]\!]$ と $\tilde{\chi}_P$ をそれぞれ $\mathrm{Dec}(P)$ と $\tilde{\chi}_P \lor \neg\tilde{\chi}_P$ に置き換えれば、(3) も同様に得られる（なお $P = 0_X$ かつ $U \not\cong 0$ のとき $\mathrm{Dec}(0_X) = 1_X$ ゆえ (3) は成立する一方、$U \to 0_X$ は存在しないため (2) は成立せず、両者は異なる条件である）。$\square$

### 命題 5.7（排中律成立部分対象の同値特徴づけと局所ブール化：Mac Lane–Moerdijk 1992, VI.1）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上の命題 $\varphi: X \to \Omega$（$P = [\![\varphi]\!]$、決定部分対象 $D := \mathrm{Dec}(\varphi) = P \lor \neg P \rightarrowtail X$）と、部分対象 $i_U: U \rightarrowtail X$ に対し、以下の5条件はすべて同値である：

1. **（Kripke–Joyal排中律強制）**：$U \Vdash (\varphi \lor \neg\varphi)(i_U)$。
2. **（決定部分対象への包含）**：$\mathrm{Sub}(X)$ において $U \le D$（すなわち $U \land D = U$）。
3. **（開位相による局所恒真化）**：$U$ が定める開Lawvere–Tierney位相 $j_U(Q) := (U \Rightarrow Q)$ に関して、$j_U(D) = 1_X$（すなわち $D$ が $j_U$-稠密であり、開部分トポス $\mathrm{Sh}_{j_U}(\mathbf{Con}/X) \simeq \mathbf{Con}/U$ において終対象に層化される）。
4. **（非交直和分解）**：真領域 $U_+ := U \land P$ と偽領域 $U_- := U \land \neg P$ の包含射から誘導される正準射 $U_+ \amalg U_- \to U$ が同型である（$U_+ \times_U U_- \cong 0$）。
5. **（スライス束におけるブール相補元化）**：スライス束 $\mathrm{Sub}(U)$ において引き戻し $i_U^*(P)$ が相補元 $\neg_U i_U^*(P)$ を持ち、$i_U^*(P) \lor \neg_U i_U^*(P) = 1_U$（特に $i_U^*(\neg\neg P) = i_U^*(P)$）を満たす。

さらに、任意のトポス $\mathcal{E}$（特に $\mathbf{Con}/U$）に対して二重否定位相 $j_{\neg\neg}(p) := \neg\neg p$ による層化を適用した部分トポス $\mathrm{Sh}_{j_{\neg\neg}}(\mathbf{Con}/U)$ は、すべての内部命題に対して排中律が成立するブール・トポス（Boolean Topos）となる（Lawvere–Tierney の定理／Tierney の定理）。

**証明**：(1)$\iff$(2)は定義5.2および定義5.5による。(2)$\iff$(3)はHeyting代数の含意随伴性 $U \le D \iff (U \land 1_X \le D) \iff 1_X \le (U \Rightarrow D) = j_U(D)$ から直ちに従う。(2)$\iff$(4)はHeyting代数の分配律 $U \land (P \lor \neg P) = (U \land P) \lor (U \land \neg P) = U_+ \lor U_-$ と公理G6（互いに素な部分対象 $U_+ \land U_- = U \land P \land \neg P = 0_X$ の結びと直和の同型）による。(4)$\iff$(5)は引き戻し関手 $i_U^*: \mathrm{Sub}(X) \to \mathrm{Sub}(U), \, Q \mapsto U \land Q$ がHeyting代数準同型であり $i_U^*(D) = i_U^*(P) \lor \neg_U i_U^*(P)$ を満たすことから従う。$\square$

> **備考 5.7-B（反実在論的留保と二重否定による古典化射影）**
> 1. **排中律の局所化と未決定領域の明示**：古典的実在論は、認識可能性にかかわらずあらゆる命題について「真であるか偽であるかのいずれかがあらかじめ決定されている（全域的排中律）」と仮定する。これに対し定義5.5および命題5.7は、排中律を無条件の公理から「文脈 $X$ において真偽が決定している部分対象 $\mathrm{Dec}(\varphi) \rightarrowtail X$」として定式化する。未決定領域（$U \not\le \mathrm{Dec}(\varphi)$）においては2値判定を留保し、条件が限定された局所文脈（$U \le \mathrm{Dec}(\varphi)$）においてのみ2値的直和分解（$U \cong U_+ \amalg U_-$）が成立するこの構造は、実在論と反実在論の対立を文脈の限定条件の問題として整理している。同様に、曖昧述語をめぐるソリテス・パラドックスに対しても、本体系の枠組みにおいては、第1階層（トポス内部論理）では境界領域が排中律成立部分対象 $\mathrm{Dec}(\varphi) < 1_X$ の外部に留まり全域的排中律の強制が抑止される一方、第2階層（外部計量ゲージ $\bar{\mathbb{R}}_+ \rightleftarrows \mathbf{2}$）では非冪等積 $+$ と冪等積 $\land$ の変換に伴う情報縮約として位置づけられる（第4章備考4.2-B）。
> 2. **二重否定層化による古典化射影（Gödel–Gentzen 翻訳の幾何学的対応）**：一方で、二重否定位相 $j_{\neg\neg}$ による層化トポス $\mathrm{Sh}_{j_{\neg\neg}}(\mathbf{Con}/U)$ が常にブール・トポスとなる（命題5.7後半）ことは、二重否定層化が「$j_{\neg\neg}$-稠密な決定領域 $\mathrm{Dec}(\varphi)$ を全体 $1_U$ へと同型化し（未決定な境界余白を縮約し）、二重否定に関して不変な正則命題（$\neg\neg\varphi = \varphi$）のみを抽出する古典化射影」であることを示している。これは、非ブール的な探求文脈の内部から古典的2値論理の領域を純粋に取り出す極限的モデルとして機能する。

---

<a id="toc-heading-37"></a>
## 5.3 スライス終対象落差定理と2種類の様相構造（閉包モナド $j_U$ とS4開核コモナド $\Box_R$）の峻別

### 定理 5.8（文脈の内部終対象性と外延的批判関手 $\mathcal{K}_X^{\exists}$ による終対象非保存性）
大域終対象と同型ではない任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$（$X \not\cong 1_{\mathbf{Con}}$）に対し、系2.4の随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ に関して以下が成立する：

1. **文脈の内部終対象性**：
   スライス・トポス $\mathbf{Con}/X$ の内部において、基底対象 $X$ 自身の恒等射 $\mathrm{id}_X: X \to X$ は**局所終対象 $1_{\mathbf{Con}/X}$** であり、内部命題束 $\mathrm{Sub}_{\mathbf{Con}/X}(1_{\mathbf{Con}/X}) = \mathrm{Sub}(X)$ の最大元（恒真命題 $\top_X = 1_X$）を与える：
   $$1_{\mathbf{Con}/X} \;=\; (\mathrm{id}_X: X \to X), \qquad X \Vdash \top_X$$
2. **外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性（外部相対化）**：
   左随伴である依存和関手（外延的批判関手）$\mathcal{K}_X^{\exists} = \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}, \, (p: A \to X) \mapsto A$ を局所終対象 $1_{\mathbf{Con}/X}$ に適用すると、その像は大域終対象 $1_{\mathbf{Con}}$ とは同型にならない：
   $$\mathcal{K}_X^{\exists}\left( 1_{\mathbf{Con}/X} \right) \;=\; \mathcal{K}_X^{\exists}(\mathrm{id}_X: X \to X) \;=\; X \;\not\cong\; 1_{\mathbf{Con}}$$

**証明**：(1) 任意の $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ に対し $\mathrm{id}_X \circ h = p \iff h = p$ より $\mathrm{id}_X$ は終対象である。(2) $\Sigma_{!_X}(\mathrm{id}_X) = {!_X} \circ \mathrm{id}_X = {!_X}: X \to 1_{\mathbf{Con}}$ は $\mathbf{Con}/1_{\mathbf{Con}} \simeq \mathbf{Con}$ における対象 $X$ であり、仮定 $X \not\cong 1_{\mathbf{Con}}$ より終対象と非同型である。$\square$

> **備考 5.8-B（内部必然と外部偶然の転化、および外延的全称性と論証的必然性の峻別）**
> 1. **内部必然と外部偶然の随伴的転化**：定理5.8は、ある前提文脈 $X \not\cong 1_{\mathbf{Con}}$ の内部（スライス圏 $\mathbf{Con}/X$）に視座を限定する限り、前提 $X$ 自身が局所終対象 $1_{\mathbf{Con}/X} = \mathrm{id}_X$ として自明の基準（内部必然）として機能する一方、外延的批判関手 $\mathcal{K}_X^{\exists}$ によって脱文脈化すると $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ となり、大域圏 $\mathbf{Con}$ における選択可能な一対象（外部偶然）へと相対化される構造を示している。外部から見れば偶然的な一選択である前提 $X$ を局所終対象として引き受けることで初めてその内部に論理的必然が立ち上がり、批判関手によって再び外部偶然へ差し戻される往復運動が生じる。
> 2. **外延的モデル全称性と論証的必然性の峻別（完全性をめぐる断絶）**：標準的な可能世界意味論では、固定された世界集合 $W$ のすべての元で命題が成立すること（外延的全一致）をもって必然性が定義される。しかし、固定されたモデル群での全一致には「なぜそうでなければならないか」という根拠づけの構造が欠けており、また「どの世界集合や基底文脈 $X$ を前提するか」という選択自体が定理5.8(2)の意味で外部偶然性を免れない。さらに高階・自己言及領域では、有限の構成的論証（始代数 $\mu F$）と無限のモデル観測（終余代数 $\nu F$）の間に非同型なギャップが生じる（第2章・第9章・第12章）。本体系では、単なる事実的射影による外延的全一致と、有効降下データ（第10章定理10.8）・S4開核コモナド $\Box_R$（命題5.9）・高次様相による直交分解（第9章命題9.5）に基づく構造的必然性とを区別して扱う。

### 命題 5.9（開Lawvere–Tierney閉包モナド $j_U$ と前順序S4開核コモナド $\Box_R$ の峻別およびS5不成立の反例）
文脈対象 $W \in \mathrm{Ob}(\mathbf{Con})$ の部分対象束（完備Heyting代数）$\mathrm{Sub}(W)$ 上において、以下の2種類の様相作用素は互いに双対な代数的性格（モナドとコモナド）を持つ別個の構造として区別される：

1. **部分対象 $U \in \mathrm{Sub}(W)$（特に $W=1$ のとき部分終対象 $U \rightarrowtail 1$）が定める開Lawvere–Tierney閉包モナド $j_U$**：
   包含モノ射 $i_U: U \rightarrowtail W$ に対する定義5.1(1)の含意モナド（または一般射 $f: X \to W$ に対する $\forall_f f^*(P) = (\exists_f(\top_X) \Rightarrow P)$）
   $$j_U(P) \;:=\; \forall_{i_U}(i_U^*(P)) \;=\; (U \Rightarrow P) \;\in\; \mathrm{Sub}(W) \qquad (P \in \mathrm{Sub}(W))$$
   は、以下の乗法的閉包モナド（Lax Modality）の公理を満たす：
   * **積の保存（K公理）**：$j_U(1_W) = 1_W$ かつ $j_U(P \land Q) = j_U(P) \land j_U(Q)$。
   * **拡大性（Inflationarity / モナド単位律）**：$P \le j_U(P)$（注：これはモナドの単位律であり、知識様相の事実性 $\Box P \le P$ とは不等号の向きが逆である）。
   * **べき等律（モナド乗法律）**：$j_U(j_U(P)) = (U \Rightarrow (U \Rightarrow P)) = (U \land U \Rightarrow P) = j_U(P)$。
   このとき、$j_U$-層の部分トポスはスライス・トポスと同値になる：$\mathrm{Sh}_{j_U}(\mathbf{Con}/W) \simeq \mathbf{Con}/U$。
2. **前順序Kripke関係 $R \rightarrowtail W \times W$ が定めるS4知識開核コモナド $\Box_R$**：
   対象 $W$ 上の内部関係 $\langle p_1, p_2 \rangle: R \rightarrowtail W \times W$ が**反射的**（対角部分対象 $\Delta_W: W \rightarrowtail W \times W$ が $\Delta_W \le R$ を満たす）かつ**推移的**（関係合成 $R \circ R := \mathrm{Im}(\langle p_1 \circ q_1, p_2 \circ q_2 \rangle : R \times_W R \to W \times W) \le R$ を満たす）であるとき、第2射影で引き戻して第1射影に沿って全称量化（右随伴 $\forall_{p_1}$）する作用素
   $$\Box_R(P) \;:=\; \forall_{p_1}\left( p_2^*(P) \right) \;\in\; \mathrm{Sub}(W) \qquad \left( \text{内部論理表記：} w \in \Box_R(P) \iff \forall w' \in W.\, (w R w' \Rightarrow w' \in P) \right)$$
   は、以下の直観主義S4開核コモナド（Interior Comonad）の公理を満たす：
   * **正規性（K公理）**：$\Box_R(1_W) = 1_W$ かつ $\Box_R(P \land Q) = \Box_R(P) \land \Box_R(Q)$（したがって $\Box_R(P \Rightarrow Q) \le (\Box_R(P) \Rightarrow \Box_R(Q))$）。
   * **事実性（T公理 / コモナド余単位律）**：反射律 $\Delta_W \le R$ により、任意の $P \in \mathrm{Sub}(W)$ に対して
     $$\Box_R(P) \;\le\; P$$
   * **正の内省（4公理 / コモナド余乗法律）**：推移律 $R \circ R \le R$ により、任意の $P \in \mathrm{Sub}(W)$ に対して
     $$\Box_R(P) \;\le\; \Box_R\left(\Box_R(P)\right)$$
3. **非対称な前順序フレームにおけるS5公理（負の内省）の不成立と具体的反例**：
   上記(2)のS4作用素 $\Box_R$ において、**5公理（負の内省：$\neg \Box_R(P) \le \Box_R(\neg \Box_R(P))$）**は、前順序関係 $R$ が対称性（Euclid性：$w R w' \implies w' R w$）を持たない限り一般には**成立しない**。
   **【具体的反例モデル】**：$\mathbf{Con} = \mathbf{Set}$ において、2点集合 $W = \{a, b\}$ 上に反射的・推移的だが非対称な順序関係 $R = \{(a, a), (a, b), (b, b)\}$（$a \le b$ だが $b \not\le a$）を定め、部分集合 $P = \{b\} \subset W$ をとる。このとき：
   * 点 $a$ からは $(a, b) \in R$ かつ $b \in P$ であるが $(a, a) \in R$ かつ $a \notin P$ であるため $a \notin \Box_R(P)$。一方、点 $b$ からは $R$ で到達可能な点は $b \in P$ のみであるため $b \in \Box_R(P)$。ゆえに $\Box_R(P) = \{b\}$ である。
   * $\mathrm{Sub}(W) = \mathcal{P}(W)$ における補集合（否定）をとると、$\neg \Box_R(P) = W \setminus \{b\} = \{a\}$ である。
   * これに再び $\Box_R$ を適用すると、点 $a$ から $(a, b) \in R$ によって $b \notin \{a\}$ へ到達してしまうため $a \notin \Box_R(\neg \Box_R(P))$ となり、また $b \notin \{a\}$ より $b \notin \Box_R(\neg \Box_R(P))$ となる。ゆえに $\Box_R(\neg \Box_R(P)) = \emptyset$ である。
   * したがって $\mathbf{Set}$ 内の内部非対称前順序フレーム $(W, R)$ において $\neg \Box_R(P) = \{a\} \not\subseteq \emptyset = \Box_R(\neg \Box_R(P))$ となり、5公理（負の内省）は成立しない。
   * また、前層トポス $[\mathbf{2}, \mathbf{Set}]$（$\mathbf{2} = \{a \to b\}$）等の直観主義トポスにおいては、上閉部分対象 $P = \{b\}$ に対する直観主義否定が $\neg P = \emptyset$ かつ $\neg\neg P = \{a, b\} \neq P$ となるため、$\Box$ と $\Diamond$ の古典的双対性（$\Diamond \equiv \neg\Box\neg$）自体が不成立となり、大域的なS5様相論理は一般に破綻する。

**証明**：(1)は定義1.13および定義5.1(1)の開位相の標準的性質による。(2) $p_2^*: \mathrm{Sub}(W) \to \mathrm{Sub}(R)$ と $\forall_{p_1}: \mathrm{Sub}(R) \to \mathrm{Sub}(W)$ はともに右随伴であるため積 $\top, \land$ を保存しK公理を満たす。反射律 $i_\Delta: W \rightarrowtail R$（$p_1 \circ i_\Delta = p_2 \circ i_\Delta = \mathrm{id}_W$）に対し、随伴 $\forall_{p_1}$ の余単位 $p_1^* \forall_{p_1} \le \mathrm{id}$ に $i_\Delta^*$ を適用すると $\Box_R(P) = i_\Delta^* p_1^* \forall_{p_1} p_2^*(P) \le i_\Delta^* p_2^*(P) = P$（T公理）が得られる。同様に推移律 $m: R \times_W R \to R$ とBeck–Chevalley条件から $\Box_R(P) \le \Box_R(\Box_R(P))$（4公理）が従う。(3)は本文中の集合計算により直接検証される。$\square$

> **備考 5.9-B（「仮説的想定」と「事実的知識」の峻別、および文脈精緻化におけるS5不成立）**
> 1. **仮説的モナドと知識コモナドの逆向きの極性**：日常の議論では「もし前提 $U$ に立つならば $P$ とみなせる（仮説的閉包 $j_U(P) = U \Rightarrow P$）」という想定と、「$P$ であることが確実に知られている（事実的知識 $\Box_R(P)$）」という認識がしばしば同じ「必然性」の言葉で混同される。命題5.9(1)(2)は、前者が現在の主張を緩和・拡大するモナド（$P \le j_U(P)$：根拠を $U$ に預けることで主張しやすくなる）であるのに対し、後者は現在の主張をより厳格に絞り込むコモナド（$\Box_R(P) \le P$：実際に真であるだけでなく、さらなる反証可能性に耐えたものだけが残る）であるという互いに逆向きの論理的極性を明示している。
> 2. **文脈精緻化の非対称性による負の内省（S5公理）の不成立**：標準的な認識論理では、到達可能性を対称な同値関係（S5様相）でモデル化し、負の内省（$\neg\Box P \le \Box\neg\Box P$）を公理として採用することが多い。しかし命題5.9(3)の反例モデルが示す通り、文脈の精緻化が非対称な前順序関係（$a \le b$ かつ $b \not\le a$）をなす場合、粗い文脈 $a$ において $P$ が未確定（$a \in \neg\Box_R P$）であっても、より精緻化された文脈 $b$ では $P$ が確定しうる（$b \in \Box_R P$）。このため、$\neg\Box_R P$ は文脈の精緻化に沿って保存されず、S5公理は破綻する。

---

<a id="toc-heading-38"></a>
## 5.4 排中律成立部分対象 $\mathrm{Dec}(\varphi)$ の非零性・二重否定稠密性と非ブール性判定

### 定理 5.10（排中律成立部分対象 $\mathrm{Dec}(\varphi)$ の非零性・二重否定稠密性・否定不動点非存在・非ブール性判定）
非退化なトポス $\mathbf{Con}$（$0 \not\cong 1$）における任意の非空な文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$（$X \not\cong 0$）と、$X$ 上の任意の命題 $\varphi: X \to \Omega$（対応する部分対象 $P := [\![\varphi]\!] \in \mathrm{Sub}(X)$、排中律成立部分対象 $\mathrm{Dec}(\varphi) = P \lor \neg P \in \mathrm{Sub}(X)$）に対し、以下の4つの性質が成立する：

1. **排中律の否定の消滅と $\mathrm{Dec}(\varphi)$ の非零性（$\mathrm{Dec}(\varphi) \neq 0_X$）**：
   完備Heyting代数 $\mathrm{Sub}(X)$ において、排中律の否定は最小元 $0_X$ に等しい：
   $$\neg \mathrm{Dec}(\varphi) \;=\; \neg(P \lor \neg P) \;=\; \neg P \land \neg\neg P \;=\; 0_X$$
   したがって、非空文脈 $X \not\cong 0$（$0_X \neq 1_X$）上において、排中律成立部分対象が始対象 $0_X$ に一致することは**いかなる命題 $\varphi$ に対しても生じない**：
   $$\mathrm{Dec}(\varphi) \;\neq\; 0_X$$
2. **二重否定稠密性（Glivenkoの定理の幾何学的表現）**：
   任意の命題 $\varphi: X \to \Omega$ に対し、$\mathrm{Dec}(\varphi)$ の二重否定閉包は文脈全体 $1_X$ に一致する（すなわち $\mathrm{Dec}(\varphi) \rightarrowtail X$ は常に $j_{\neg\neg}$-稠密である）：
   $$\neg\neg \mathrm{Dec}(\varphi) \;=\; \neg\neg(P \lor \neg P) \;=\; 1_X$$
3. **非空文脈上における論理的否定不動点の非存在（$P \neq \neg P$）**：
   非空文脈 $X \not\cong 0$ の部分対象束 $\mathrm{Sub}(X)$ において、$P = \neg P$ を満たす部分対象 $P$ は**存在しない**。
4. **部分対象束 $\mathrm{Sub}(X)$ およびスライス・トポス $\mathbf{Con}/X$ の非ブール性の特徴づけ**：
   * 完備Heyting代数 $\mathrm{Sub}(X)$ がブール代数ではないための必要十分条件は、ある命題 $\varphi: X \to \Omega$ が存在して、その排中律成立部分対象が $0_X$ でも $1_X$ でもない真の中間部分対象となることである：
     $$\mathrm{Sub}(X) \text{ が非ブール代数} \;\Longleftrightarrow\; \exists \varphi: X \to \Omega, \quad 0_X \;<\; \mathrm{Dec}(\varphi) \;<\; 1_X$$
   * スライス・トポス $\mathbf{Con}/X$ がブール・トポスではないための必要十分条件は、あるスライス対象 $(p: Y \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$（$Y \not\cong 0$）とある命題 $\psi: Y \to \Omega$ が存在して、$\mathrm{Sub}(Y)$ において $0_Y < \mathrm{Dec}(\psi) < 1_Y$（すなわち $\mathrm{Dec}(\psi) \neq 1_Y$）を満たすことである。

**証明**：

1. 任意のHeyting代数においてド・モルガンの法則 $\neg(A \lor B) = \neg A \land \neg B$ が成立する。これに $A = P, \, B = \neg P$ を代入すると、無矛盾律より $\neg(P \lor \neg P) = \neg P \land \neg\neg P = 0_X$ が得られる。もし $\mathrm{Dec}(\varphi) = 0_X$ であれば、両辺の否定をとって $\neg \mathrm{Dec}(\varphi) = \neg 0_X = 1_X$ となるが、同時に $\neg \mathrm{Dec}(\varphi) = 0_X$ であるから $1_X = 0_X$ すなわち $X \cong 0$ となり、仮定 $X \not\cong 0$ に矛盾する。ゆえに $\mathrm{Dec}(\varphi) \neq 0_X$ である。
2. (1)の等式 $\neg \mathrm{Dec}(\varphi) = 0_X$ の両辺の否定をとると、$\neg\neg \mathrm{Dec}(\varphi) = \neg 0_X = 1_X$ が直ちに従う。
3. もしある $P \in \mathrm{Sub}(X)$ が $P = \neg P$ を満たせば、$P = P \land P = P \land \neg P = 0_X$ となり、同時に $P = \neg P = \neg 0_X = 1_X$ となるため $0_X = 1_X$ すなわち $X \cong 0$ となり、$X \not\cong 0$ に矛盾する。
4. $\mathrm{Sub}(X)$ がブール代数であるとは、すべての $P \in \mathrm{Sub}(X)$ が補元を持つこと（$\mathrm{Dec}(P) = 1_X$）であるため、その否定は「ある $\varphi$ で $0_X < \mathrm{Dec}(\varphi) < 1_X$」と同値になる。またトポス $\mathbf{Con}/X$ がブール・トポスであるとは、そのすべてのスライス対象 $(Y \to X)$ の部分対象束 $\mathrm{Sub}_{\mathbf{Con}/X}(Y \to X) \cong \mathrm{Sub}_{\mathbf{Con}}(Y)$ がブール代数であることと同値である（Mac Lane–Moerdijk 1992, Proposition VI.1.2）。よって主張が従う。$\square$

> **備考 5.10-B（「問い」の圏論的構造と前提 $X$ の3重の正当性条件）**
> 1. **肯否疑問文と補充疑問文の統一**：命題5.6は、自然言語および論理学における2つの主要な疑問形式——「$P$ は真か？（肯否疑問文：命題論理的）」と「$P(x)$ を満たす $x$ は何か？（補充疑問文：述語論理的）」——が、トポス $\mathbf{Con}$ においては「引き戻し関手 $F_X$ によるスライス圏 $\mathbf{Con}/X$（探索地平）の画定」と「その局所終対象 $1_{\mathbf{Con}/X}$ 上の部分対象（切断）の決定」という単一の幾何学的操作の2つの側面として表されることを示している。
> 2. **「問い」の成立における前提 $X$ の3重の正当性条件**：命題5.6および定理5.10により、ある問い（基底 $X$ 上の探索空間 $\mathbf{Con}/X$ と述語 $\chi_P: X \to \Omega$）が空虚な疑似問題に陥らず、有意味かつ決定可能な問いとして成立するためには、その前提（基底文脈）$X$ 自体が以下の3段階の正当性条件を満たさなければならない：
>    * **第1条件（存在論的・意味論的正当性：基底の非空支持条件）**：前提対象 $X$ が始対象（空対象）に潰れていないこと（$X \not\cong 0_{\mathbf{Con}}$、特に大域要素 $1 \to X$ または全射的規定射 $!_X: X \twoheadrightarrow 1$ が存在すること）。もし「現在のフランス王」や「四角い丸」のように $X \cong 0_{\mathbf{Con}}$ であれば、スライス圏 $\mathbf{Con}/0 \simeq \mathbf{1}$ は一点圏へ退化し、すべての命題が真かつ偽となる爆発律（$0_X = 1_X$）が生じて問い自体が機能不全に陥る。
>    * **第2条件（認識論的・論理的正当性：決定領域 $\mathrm{Dec}(P)$ への適合条件）**：考慮している局所文脈 $U \to X$ が、述語 $P$ の排中律成立部分対象 $\mathrm{Dec}(P) = P \lor \neg P \rightarrowtail X$ の内部へ因子分解すること（$U \Vdash P \lor \neg P$）。定理5.10が示した通り、非ブール的な概念空間では一般に $\mathrm{Dec}(P) < 1_X$（真部分対象）となるため、前提文脈 $U$ の設定が粗すぎる（またはカテゴリーが不適合である）場合、問いは未決定余白に取り残される。ただし二重否定稠密性 $\neg\neg\mathrm{Dec}(P) = 1_X$（定理5.10(2)）により、いかなる未決定文脈からもさらなる文脈精緻化 $V \to U$ によって決定可能な領域へ到達しうることが保証されている。
>    * **第3条件（弁証法的・反省的正当性：批判関手 $\mathcal{K}_X^{\exists}$ による根拠づけ）**：スライス圏 $\mathbf{Con}/X$ の内部では前提 $X$ は局所終対象 $1_{\mathbf{Con}/X} = \mathrm{id}_X$ として自明視されるが、第6章の外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ を適用して $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ として大域圏へ取り出した際、その前提 $X$ 自身がより上位の文脈・根拠 $Y$ からの規定射によって正当化（あるいは再文脈化）されうること。この第3条件の問い直しが第6章の「合目的的批判」へと接続する。

### 命題 5.11（双Heyting文脈における余Heyting否定 $\sim$・境界 $\partial A$ と決定領域の双対性）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$（または第1章の前層定立段階 $\widehat{\mathcal{C}} = [\mathcal{C}^{\mathrm{op}}, \mathbf{Set}]$ の対象 $X$）の部分対象束 $\mathrm{Sub}(X)$ が完備双Heyting代数（Complete Bi-Heyting Algebra）をなすとする。任意の前層トポス $\widehat{\mathcal{C}}$ においては、任意の対象 $X \in \mathrm{Ob}(\widehat{\mathcal{C}})$ の部分対象束 $\mathrm{Sub}_{\widehat{\mathcal{C}}}(X)$ は追加のサイト条件なしに完備双Heyting代数となり（Lawvere 1991; Reyes–Zolfaghari 1996）、各 $U \in \mathrm{Ob}(\mathcal{C})$ と $x \in X(U)$ に対して 2 種の否定は以下のように特徴づけられる：

* **Heyting否定（細分化による厳格な排除）**：
  $$x \in (\neg A)(U) \;\Longleftrightarrow\; \forall (f: V \to U),\; X(f)(x) \notin A(V)$$
* **余Heyting否定（上位文脈への遡行による下方閉包）**：
  $$x \in (\sim A)(U) \;\Longleftrightarrow\; \exists (g: U \to W),\; \exists y \in X(W)\ \text{s.t.}\ X(g)(y) = x \land y \notin A(W)$$

一般に完備双Heyting代数 $\mathrm{Sub}(X)$ において、任意の部分対象 $A \in \mathrm{Sub}(X)$ に対し、$A \lor B = 1_X$ を満たす最小の部分対象として定義される**余Heyting否定（双対擬補元）** $\sim A := (1_X \setminus A) \in \mathrm{Sub}(X)$、および**境界部分対象** $\partial A := A \land \sim A \in \mathrm{Sub}(X)$ に関して、以下が成立する：

1. **2種の否定の順序関係**：$\neg A \le \sim A$、かつ $A \lor \sim A = 1_X$ が常に成立する。
2. **排中律成立と境界消滅の同値性、および未決定領域の切り出し**：
   $$\mathrm{Dec}(A) = 1_X \;\Longleftrightarrow\; \neg A = \sim A \;\Longleftrightarrow\; \partial A = 0_X$$
   逆に $\mathrm{Dec}(A) < 1_X$（非全域的未決定性）のとき、Heyting否定では常に $\neg\mathrm{Dec}(A) = 0_X$（定理5.10(1)）となる一方、余Heyting否定によれば $\sim\mathrm{Dec}(A) \neq 0_X$ として未決定領域が非空部分対象として切り出される。
3. **有効な結びによる局所終対象の復元**：トポスにおける部分対象の結びの有効性（降下性）により、$A$ と $\sim A$ を共通境界 $\partial A$ に沿って貼り合わせた押し出し（Pushout）は、スライス圏 $\mathbf{Con}/X$（または $\widehat{\mathcal{C}}/X$）の局所終対象に正準同型となる：
   $$A \sqcup_{\partial A} \sim A \;\cong\; A \cup \sim A \;=\; 1_{\mathbf{Con}/X}$$
4. **二重否定ブール化トポスにおける境界の消滅**：二重否定位相 $j_{\neg\neg}$ による層化トポス $\mathrm{Sh}_{\neg\neg}(\mathbf{Con}/X)$ はブール・トポスであるため、任意の部分対象 $B \in \mathrm{Sub}_{\mathrm{Sh}_{\neg\neg}}(\mathbf{a}_{\neg\neg}(X))$（特に $B = \mathbf{a}_{\neg\neg}(A)$）に対し、ブール化トポス内部のHeyting否定 $\neg_{\neg\neg}$ と余Heyting否定 $\sim_{\neg\neg}$ は一致し、内部境界は空対象に潰れる（$\partial_{\neg\neg}(B) := B \land \sim_{\neg\neg} B = 0$）。

**証明**：
(0) 前層トポス $\widehat{\mathcal{C}}$ での特徴づけ：$\sim A$ として右辺の条件で定まる族をとると、任意の射 $h: V \to U$ に対し $X(h)(x) = X(g \circ h)(y)$ かつ $y \notin A(W)$ より $\sim A$ は部分前層をなす。また任意の $x \in X(U)$ について $x \notin A(U)$ ならば $W = U, \, g = \mathrm{id}_U, \, y = x$ により $x \in (\sim A)(U)$ となるため $A \cup \sim A = X$ である。さらに $A \cup B = X$ を満たす任意の部分前層 $B \rightarrowtail X$ と $x \in (\sim A)(U)$ に対し、$X(g)(y) = x$ かつ $y \notin A(W)$ より $y \in B(W)$、したがって $x = X(g)(y) \in B(U)$ となり最小性 $\sim A \le B$ が従う。
(1) $A \lor \sim A = 1_X$ より、分配律を用いて $\neg A = \neg A \land (A \lor \sim A) = (\neg A \land A) \lor (\neg A \land \sim A) = 0_X \lor (\neg A \land \sim A) = \neg A \land \sim A$、ゆえに $\neg A \le \sim A$。
(2) $\mathrm{Dec}(A) = 1_X$ ならば $A \lor \neg A = 1_X$ であり、$\sim A$ の最小性より $\sim A \le \neg A$。(1) と合わせて $\neg A = \sim A$ となり、$\partial A = A \land \sim A = A \land \neg A = 0_X$。逆に $\partial A = 0_X$ ならば $A \land \sim A = 0_X$ よりHeyting否定の最大性から $\sim A \le \neg A$ が従い、$1_X = A \lor \sim A \le A \lor \neg A = \mathrm{Dec}(A) \le 1_X$ を得る。また $\mathrm{Dec}(A) < 1_X$ のとき $\mathrm{Dec}(A) \lor \sim\mathrm{Dec}(A) = 1_X$ より $\sim\mathrm{Dec}(A) \neq 0_X$ である。
(3) 任意のトポスにおいて 2 つの部分対象 $A, B \rightarrowtail X$ の結び $A \cup B$ は交わり（引き戻し）$A \cap B$ に沿う押し出し $A \sqcup_{A \cap B} B$ と正準同型である（Johnstone 2002, Lemma A1.4.3）。$B = \sim A$ とおけば $A \cap \sim A = \partial A$ および $A \cup \sim A = 1_{\mathbf{Con}/X}$ より主張が従う。
(4) $\mathrm{Sh}_{\neg\neg}(\mathbf{Con}/X)$ はブール・トポスであるため任意の部分対象 $B$ に対し $\mathrm{Dec}_{\neg\neg}(B) = 1$ が成立し、(2) より $\neg_{\neg\neg} B = \sim_{\neg\neg} B$ および $\partial_{\neg\neg}(B) = 0$ が従う。$\square$

> **備考 5.11-A（サイト条件への依存・層化による $\sim$ 非保存・基盤論理の保護）**
> 1. **サイト条件と層化関手の非保存性**：任意の前層トポス $\widehat{\mathcal{C}}$ は追加仮定なしに双Heyting構造を持つが、一般の Grothendieck 位相 $J$ による層化関手 $\mathbf{a}_J$（特に二重否定層化 $\mathbf{a}_{\neg\neg}$）は余Heyting否定 $\sim$ を必ずしも保存しない。例えば $\mathcal{C} = \mathbf{2} = \{0 \to 1\}$ 上の前層トポス $\widehat{\mathbf{2}}$ における終対象 $1$ の非自明部分対象 $A_0$（$A_0(0)=\{*\}, \, A_0(1)=\emptyset$）に対しては $\sim A_0 = 1$、$\partial A_0 = A_0$ であるが、$A_0$ は $j_{\neg\neg}$-稠密ゆえ $\mathbf{a}_{\neg\neg}(\partial A_0) \cong 1 \not\cong 0$ となる一方、層化後のブール・トポス内部での境界は $\partial_{\neg\neg}(\mathbf{a}_{\neg\neg}(A_0)) = 0$ である。したがって双Heyting構造は基礎公理ではなく、前層定立段階または双Heyting性を備える特定のサイト条件上の局所構造として位置づける。
> 2. **モーダス・ポネンスと Liar 型処理の保護**：矛盾許容論理 LP の含意 $A \supset B := \neg A \lor B$ ではモーダス・ポネンスが破綻するため、文脈 $\mathbf{Con}/X$ の基盤論理（直観主義論理と射の合成＝カリー＝ハワード同型）そのものを LP に置き換えることはできない。また、Heyting否定 $\neg$ による自己否定不動点の非存在（定理5.10(3)、第10章定理10.1）は余Heyting否定 $\sim$ の導入によって変更されない。
>

> **備考 5.11-B（双ハイティング境界と「情報の潰れ」）**
> 命題5.11 の前層特徴づけが示す通り、$x \in (\partial A)(U)$ とは「細分化された局所文脈 $U$ では $A$ に属しているが、上位文脈 $W$ へ遡ると $A$ からはみ出している」という文脈移行に伴う境界的揺らぎである。境界文脈上のスライス $\mathbf{Con}/\partial A$（または $\widehat{\mathcal{C}}/\partial A$）においては、トポス全体を爆発（$0 \cong 1$）させることなく、余ハイティング否定 $\sim$ に関して「$A$ であり、かつ $\sim A$ である」領域が保持される（これは単一の否定をもつプリースト［Priest 1979］の矛盾許容論理 LP の真理値 $i$［Glut］と構造的な類比を持つが、備考 5.11-A(2) の通り基盤のハイティング否定 $\neg$ や推論体系そのものを LP に置き換えるものではない）。ハイティング側の排中律欠如（Gap：$\mathrm{Dec}(A) < 1_X$）と余ハイティング側の非空境界（Glut：$\partial A \neq 0_X$）は同一の非ブール性の双対的な表裏であり、第5.5節の位相フィルトレーション $j_0 \preceq \cdots \preceq j_{\neg\neg}$ に伴う「情報の潰れ」とは、前層段階の境界 $\partial A$ を縮約して古典的2値領域を抽出する過程に対応する。

---

<a id="toc-heading-39"></a>
## 5.5 文脈的開近傍基 $O_{(X, M_X, U)}$・局所特殊化前順序 $\le_{(X, M_X)}$ と位相フィルトレーション（時間の幾何学）

### 定義 5.12（理論の文脈的充足部分対象 $[\![\mathbb{T}]\!]_{M_X}$ と文脈的開近傍基 $O_{(X, M_X, U)}$）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ とその上の解釈構造 $M_X$ の対（**文脈モデル対** $(X, M_X)$）に対し、理論の文脈的充足部分対象を以下の通り定義する：

* シグネチャ $\Sigma$ を固定した有限提示幾何学的理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{geom}}(\Sigma))$ に対しては、$\mathbf{Con}/X$ 内の固定された $\Sigma$-解釈構造 $M_X$ において $\mathbb{T}$ の公理連言が充足される最大部分対象（充足領域）$[\![\mathbb{T}]\!]_{M_X} \in \mathrm{Sub}(X)$ として定義する。
* 有限拡張提示算術的理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対しては、$\mathbf{Con}/X$ 内の（一般には非標準なモデルを含む）内部 $\mathrm{HA}$-モデル構造 $M_X$（例えば古典的非標準 $\mathrm{PA}$-モデルの定数層 $\Delta(M)$ や、算術理論の分類トポス・切片における内部モデル）上の解釈として、標準同型 $\mathrm{Sub}_{\mathbf{Con}/X}(1_X) \simeq \mathrm{Sub}_{\mathbf{Con}}(X)$ のもとで $[\![\mathbb{T}]\!]_{M_X} := [\![\bigwedge A_{\mathbb{T}}]\!]_{M_X} \in \mathrm{Sub}(X)$（文脈モデル対が明らかな場合は $[\![\mathbb{T}]\!]_X$ と略記；$\mathbb{T}_1 \vdash \mathbb{T}_2 \implies [\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$）と定義する。（注：Grothendieck トポス $\mathbf{Con}_{\mathrm{geom}}$ の標準自然数対象 $N \cong \Delta(\mathbb{N})$ から得られる定数層 $N_X := F_X(N)$ は $\mathbb{N}$-真な全閉文を恒等的に $1_X$ と解釈するため、$\mathbf{Th}_{\mathrm{arith}}$ の全対象に対し $[\![\mathbb{T}]\!]_{N_X} = 1_X$ へと退化する。理論間の非自明な分離・比較には、一般の非標準内部 $\mathrm{HA}$-モデル $M_X$ を含む文脈モデル対 $(X, M_X)$ の採用が不可欠である。）

任意の非空部分文脈 $i_U: U \rightarrowtail X$（$U \not\cong 0$）に対し、$(X, M_X)$ の制限 $U$ 上で公理系がKripke–Joyal強制される理論の集合を
$$O_{(X, M_X, U)} \;:=\; \left\{ \mathbb{T} \;\middle|\; U \Vdash [\![\mathbb{T}]\!]_{M_X}(i_U) \right\} \;=\; \left\{ \mathbb{T} \;\middle|\; U \le [\![\mathbb{T}]\!]_{M_X} \text{ in } \mathrm{Sub}(X) \right\}$$
と定義し、これを局所文脈モデル対 $(X, M_X, U)$ が定める**文脈的開近傍基（Contextual Basic Open Neighborhood）**と呼ぶ。

### 命題 5.13（局所特殊化前順序 $\le_{(X, M_X)}$ による条件付き真理性比較と演繹順序の反映）
文脈モデル対 $(X, M_X)$ と非空部分対象族 $\mathcal{U}_X \subseteq \mathrm{Sub}(X) \setminus \{0_X\}$ に対し、開近傍族 $\{O_{(X, M_X, U)}\}_{U \in \mathcal{U}_X}$ が理論空間上に誘導する**局所特殊化前順序（Local Specialization Preorder）** $\le_{(X, M_X)}$（文脈上明らかな場合は $\le_X$ と略記）を次式で定義する：
$$\mathbb{T}_1 \;\le_{(X, M_X)}\; \mathbb{T}_2 \;\stackrel{\mathrm{def}}{\Longleftrightarrow}\; \left( \forall U \in \mathcal{U}_X, \;\; \mathbb{T}_1 \in O_{(X, M_X, U)} \implies \mathbb{T}_2 \in O_{(X, M_X, U)} \right)$$
このとき、以下の性質が成立する：

1. **部分対象束の包含順序との一致**：
   $\mathcal{U}_X = \mathrm{Sub}(X) \setminus \{0_X\}$ のとき、米田順序補題により、局所特殊化前順序は文脈モデル対 $(X, M_X)$ における充足領域の包含関係と一致する：
   $$\mathbb{T}_1 \;\le_{(X, M_X)}\; \mathbb{T}_2 \;\Longleftrightarrow\; [\![\mathbb{T}_1]\!]_{M_X} \;\le\; [\![\mathbb{T}_2]\!]_{M_X} \quad \text{in } \mathrm{Sub}(X)$$
2. **演繹的含意関係 $\mathbb{T}_1 \vdash \mathbb{T}_2$ の反映**：
   理論 $\mathbb{T}_1$ が理論 $\mathbb{T}_2$ を演繹的に含意する（$\mathbb{T}_1 \vdash \mathbb{T}_2$：$\mathbb{T}_1$ の方がより強い・特殊な理論である）ならば、任意の文脈モデル対 $(X, M_X)$ において $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ が成立し、したがってすべての非空 $U \in \mathrm{Sub}(X) \setminus \{0_X\}$ について
   $$\mathbb{T}_1 \vdash \mathbb{T}_2 \;\Longrightarrow\; \left( \mathbb{T}_1 \in O_{(X, M_X, U)} \implies \mathbb{T}_2 \in O_{(X, M_X, U)} \right) \;\Longleftrightarrow\; \mathbb{T}_1 \le_{(X, M_X)} \mathbb{T}_2$$
   が成立する。これにより、極限真理 $\mathrm{Verity}$ との距離を直接測ることができない場合であっても、手元の局所文脈モデル対 $(X, M_X, U)$ を固定すれば、2つの理論の条件付き妥当性（被覆度）を前順序 $\le_{(X, M_X)}$ によって構成的に比較・判定することができる。

**証明**：(1) $[\![\mathbb{T}_1]\!]_{M_X} = 0_X$ のときは最小元として $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ が自明に成立する。$[\![\mathbb{T}_1]\!]_{M_X} \neq 0_X$ のとき、任意の非空部分対象 $U \in \mathrm{Sub}(X) \setminus \{0_X\}$ に対して $U \le [\![\mathbb{T}_1]\!]_{M_X} \implies U \le [\![\mathbb{T}_2]\!]_{M_X}$ が成り立つならば、特に $U = [\![\mathbb{T}_1]\!]_{M_X}$ を代入して $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ が得られ、逆は順序の推移律から明らかである。(2) Kripke–Joyal意味論の健全性により、$\mathbb{T}_1 \vdash \mathbb{T}_2$ ならば任意の内部 $\mathrm{HA}$-モデル解釈 $M_X$ で $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ が成立するため、(1)より直ちに従う。$\square$

### 命題 5.14（位相フィルトレーションに伴う排中律成立部分対象の単調拡大：時間の幾何学）
トポス $\mathbf{Con}$ 上のLawvere–Tierney位相の半順序列（情報・検証段階のフィルトレーション）
$$j_0 = \mathrm{id}_\Omega \;\preceq\; j_1 \;\preceq\; j_2 \;\preceq\; \cdots \;\preceq\; j_{\neg\neg} \qquad \left( j_a \preceq j_b \;\stackrel{\mathrm{def}}{\Longleftrightarrow}\; \forall X \in \mathrm{Ob}(\mathbf{Con}),\; \forall P \in \mathrm{Sub}(X), \; \overline{P}^{j_a} \le \overline{P}^{j_b} \right)$$
に対し、任意の非空文脈 $X \not\cong 0$ 上の命題 $\varphi: X \to \Omega$ の $j_k$-閉包決定部分対象 $\mathrm{Dec}_{j_k}(\varphi) := \overline{\mathrm{Dec}(\varphi)}^{j_k} = [\![j_k(\varphi \lor \neg\varphi)]\!]$ は、定理5.10(1)(2)により以下の単調増加列をなし、二重否定位相 $j_{\neg\neg}$ において文脈全体 $1_X$ に到達する：
$$0_X \;<\; \mathrm{Dec}(\varphi) = \mathrm{Dec}_{j_0}(\varphi) \;\le\; \mathrm{Dec}_{j_1}(\varphi) \;\le\; \mathrm{Dec}_{j_2}(\varphi) \;\le\; \cdots \;\le\; \mathrm{Dec}_{j_{\neg\neg}}(\varphi) \;=\; 1_X$$
さらに、部分トポスの包含列は逆向きの単調縮小列（層条件の厳格化）をなす：
$$\mathbf{Con} = \mathrm{Sh}_{j_0}(\mathbf{Con}) \;\supseteq\; \mathrm{Sh}_{j_1}(\mathbf{Con}) \;\supseteq\; \mathrm{Sh}_{j_2}(\mathbf{Con}) \;\supseteq\; \cdots \;\supseteq\; \mathrm{Sh}_{j_{\neg\neg}}(\mathbf{Con})$$

**証明**：定理5.10(1)より $0_X < \mathrm{Dec}(\varphi) = \mathrm{Dec}_{j_0}(\varphi)$ であり、位相の順序 $j_a \preceq j_b$ の定義から $\mathrm{Dec}_{j_a}(\varphi) \le \mathrm{Dec}_{j_b}(\varphi)$ が従う。また定理5.10(2)より $\mathrm{Dec}_{j_{\neg\neg}}(\varphi) = \neg\neg\mathrm{Dec}(\varphi) = 1_X$ である。部分トポスの包含の逆転は事実1.15の3者同値から直ちに従う。$\square$

> **備考 5.14-B（「意味論的前提」と「推論的前提」の峻別、および位相フィルトレーションによる決定領域の拡大）**
> 1. **前提の二重性**：「$P(x)$ を真とするような解 $x$ を求める」という問いの操作において、前提は以下の2つの異なる圏論的レベルで関与する：
>    * **地平的・意味論的前提（Presupposition）**：述語 $\chi_P: X \to \Omega$ がそもそも定義されるための定義域（スライス基底 $X$）の設定である。基底 $X$ が与えられなければ引き戻し $[\![P]\!] \rightarrowtail X$ も排中律成立部分対象 $\mathrm{Dec}(P) \rightarrowtail X$ も定義されない。さらに定理5.10(4)が示す通り、非ブール文脈 $X$ においては大域的には $\mathrm{Dec}(P) < 1_X$（真偽未決定の境界余白が残る状態）であり、追加の文脈制限 $U \rightarrowtail \mathrm{Dec}(P)$ を導入して初めて「$x$ が解であるか否か」の2値的判定（命題5.7の $U \cong U_+ \amalg U_-$）が可能になる。
>    * **論理学的・推論的前提（Premise / 推件）**：スライス圏 $\mathbf{Con}/X$ の内部において、ある既知の部分対象 $[\![Q]\!] \rightarrowtail X$ から解空間 $[\![P]\!] \rightarrowtail X$ への包含射 $[\![Q]\!] \hookrightarrow [\![P]\!]$（$\mathrm{Sub}(X)$ における順序 $Q \le P$、内部含意 $X \Vdash Q \Rightarrow P$）を与える操作である。前者が「問いが成立するための探索座標系の画定（必要条件）」であるのに対し、後者は「その座標系の内部で解を導出するための根拠の供給（十分条件）」として区別される。
> 2. **位相フィルトレーションに伴う決定領域の拡大と層圏の縮減**：命題5.14におけるLawvere–Tierney位相の順序鎖 $j_0 \preceq j_1 \preceq \cdots \preceq j_{\neg\neg}$ は、「初期の純粋概念空間 $j_0 = \mathrm{id}_\Omega$ では排中律成立部分対象 $\mathrm{Dec}(\varphi)$ が真部分対象にとどまり未決定の境界余白が残る状態から、追加の規定条件・局所化位相 $j_k$ を強めるに従って決定済み領域 $\mathrm{Dec}_{j_k}(\varphi)$ が単調に拡大し、二重否定位相 $j_{\neg\neg}$ において全域が2値的に確定する」という位相条件の強化と層部分トポスの縮減の反変的双対関係（$\mathrm{Dec}_{j_k}(\varphi)$ の単調増大と $\mathrm{Sh}_{j_k}(\mathbf{Con})$ の単調減少）を記述している。

### 事実 5.15（幾何論理の引き戻し不変性：Johnstone 2002, D1.2）
トポス間の任意の幾何学的射 $f: \mathcal{E} \to \mathcal{F}$（逆像関手 $f^* \dashv f_*$）に対し、有限連言（$\top, \land$）、任意の小選言（$\bigvee_{i \in I}$）、および存在量化（$\exists$）のみから構成される幾何論理式（Geometric Formula）と幾何学的シークエント $\varphi \vdash_{\vec{x}} \psi$ の充足関係は、逆像関手 $f^*$ によって保存される。一方、含意 $\Rightarrow$、否定 $\neg$、および全称量化 $\forall$ は右随伴 $\Pi$ に依存するため一般の $f^*$ では保存されず、文脈精緻化全体にわたるKripke–Joyal大域条件（事実5.3(3)(4)）によって規定される。

---

<a id="toc-heading-40"></a>
# 第6章：批判関手・状態遷移余代数と意味の随伴構造

本章では、外延的・幾何学的概念トポス $\mathbf{Con} := \mathbf{Con}_{\mathrm{geom}}$（および一般の初等トポス）における一意射 $!_X: X \to 1$ に沿った基本随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ を「文脈化（限定）と脱文脈化（批判・必然化）」の力学として定式化する。外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性による前提の相対化（定理6.4）、無限判断の関手論的定式化（命題6.5）、および文脈内対立の押し出し（Aufhebung）と批判関手による前提露出の同型定理（定理6.6）、直積コモナド $T_X = (-)\times X$ の余代数圏とスライス圏の圏同値 $\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$ および指数モナド $\Box_X = (-)^X$ のEilenberg–Moore代数圏がスライス圏と同値にならないことの反例（定理6.7・命題6.11）、状態遷移系（決定性オートマトン）としての余代数の無限ストリーム展開（定理6.9）、形式的閉包対象における関手的不動点同値性（命題6.13）、ならびに理論更新軌道の非周期性・不動点非到達性（定理6.15）を示す。

---

<a id="toc-heading-41"></a>
## 6.1 文脈化関手 $F_X$ と脱文脈化随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$

### 定義 6.1（文脈化関手・外延的批判関手・内包的必然化関手）
概念トポス $\mathbf{Con}$ における任意の対象（前提文脈）$X \in \mathrm{Ob}(\mathbf{Con})$ と、大域終対象への一意射 $!_X: X \to 1$ に対し、大域圏 $\mathbf{Con} \simeq \mathbf{Con}/1$ と局所スライス圏 $\mathbf{Con}/X$ を結ぶ以下の3つの関手を定義する：

1. **文脈化関手（限定関手 / Contextualization Functor）$F_X$**：
   一意射 $!_X: X \to 1$ に沿った引き戻し関手であり、任意の大域概念 $B \in \mathrm{Ob}(\mathbf{Con})$ を文脈 $X$ 上の定数ファイバー対象へと制限する関手：
   $$F_X \;:=\; {!_X}^* \;:\; \mathbf{Con} \longrightarrow \mathbf{Con}/X, \qquad B \longmapsto \left( B \times X \xrightarrow{\;\pi_2\;} X \right)$$
2. **外延的批判関手（外延的脱文脈化関手 / Extensional Critique Functor）$\mathcal{K}_X^{\exists}$**：
   一意射 $!_X: X \to 1$ に沿った依存和関手（スライス基底の忘却関手）であり、局所スライス対象 $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ から基底への射影 $p$ を忘却して全空間 $A$ を大域圏へ取り出す関手：
   $$\mathcal{K}_X^{\exists} \;:=\; \Sigma_{!_X} \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}, \qquad (p: A \to X) \longmapsto A$$
3. **内包的必然化関手（内包的脱文脈化関手 / Intensional Necessitation Functor）$\mathcal{K}_X^{\forall}$**：
   一意射 $!_X: X \to 1$ に沿った依存積関手（文脈 $X$ 全体にわたる大域切断空間の形成関手）であり、$F_X$ の右随伴として定まる関手：
   $$\mathcal{K}_X^{\forall} \;:=\; \Pi_{!_X} \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}, \qquad (p: A \to X) \longmapsto \Pi_{!_X}(p)$$

### 定理 6.2（文脈化・脱文脈化の基本随伴トリプルと極限・余極限保存性）
任意の文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、定義6.1の3つの関手は以下の基本随伴トリプルをなす：
$$\mathcal{K}_X^{\exists} \;\dashv\; F_X \;\dashv\; \mathcal{K}_X^{\forall} \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}$$
すなわち、任意の局所概念 $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$, $(q: C \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ および大域概念 $B \in \mathrm{Ob}(\mathbf{Con})$ に対して、以下の2つの自然全単射が同時に成立する：
$$\mathrm{Hom}_{\mathbf{Con}}\left( \mathcal{K}_X^{\exists}(p), \, B \right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}/X}\left( p, \, F_X(B) \right), \qquad \mathrm{Hom}_{\mathbf{Con}/X}\left( F_X(B), \, q \right) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}\left( B, \, \mathcal{K}_X^{\forall}(q) \right)$$
さらに、各関手の極限・余極限保存性について以下が成立する：

1. **文脈化関手 $F_X$ の完全連続・余連続性**：$F_X$ は左随伴 $\mathcal{K}_X^{\exists}$ と右随伴 $\mathcal{K}_X^{\forall}$ の双方を持つため、**すべての小極限およびすべての小余極限を保存する**（特に終対象 $F_X(1_{\mathbf{Con}}) = (\mathrm{id}_X: X \to X) = 1_{\mathbf{Con}/X}$ および始対象 $F_X(0_{\mathbf{Con}}) = (0 \to X) = 0_{\mathbf{Con}/X}$ を保存する）。
2. **外延的批判関手 $\mathcal{K}_X^{\exists}$ の余連続性と連結極限保存性**：$\mathcal{K}_X^{\exists}$ は左随伴であるため**すべての小余極限を保存し**、またスライス忘却関手の性質として**すべての非空な連結小極限（引き戻し・イコライザー等）を保存する**が、空極限である**終対象は一般には保存しない**。
3. **内包的必然化関手 $\mathcal{K}_X^{\forall}$ の連続性**：$\mathcal{K}_X^{\forall}$ は右随伴であるため**すべての小極限（特に終対象 $\mathcal{K}_X^{\forall}(1_{\mathbf{Con}/X}) \cong 1_{\mathbf{Con}}$）を保存する**が、一般には余極限を保存しない。

**証明**：第2章事実2.3および系2.4より $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ が直ちに従う。第1の随伴全単射は、射 $g: A \to B$ とスライス射 $\langle g, p \rangle: (A, p) \to (B \times X, \pi_2)$ の一対一対応によって与えられ、第2の随伴全単射は局所デカルト閉性による依存積の普遍性によって与えられる。(1)〜(3)の極限・余極限保存性は随伴関手の一般性質およびスライス圏の引き戻しが大域圏の引き戻しとして計算されることから従う。$\square$

### 命題 6.3（相対的外延的批判関手 $\mathcal{K}_f^{\exists} = \Sigma_f$ と再文脈化・内包的価値選別による合目的的批判）
定義6.1および定理6.2における外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}$ は、終対象への一意射 $!_X: X \to 1_{\mathbf{Con}}$ に沿った完全な前提忘却であるが、これを任意の上位文脈（目的・規範・上位理論の基底対象）$Y \in \mathrm{Ob}(\mathbf{Con})$ へと一般化することで、特定の方向性・価値基準を持った**合目的的批判（Purposive Critique / Directed Suspension of Presuppositions）**が以下の3つの圏論的機構として定式化される：

1. **上位文脈 $Y$ への相対的批判関手（押し出し基底変換）$\mathcal{K}_f^{\exists}$**：
   現在の前提文脈 $X$ から上位の目的・価値文脈 $Y$ への規定射 $f: X \to Y$ に沿った基本随伴トリプル（第2章事実2.3）
   $$\mathcal{K}_f^{\exists} := \Sigma_f \;\dashv\; F_f := f^* \;\dashv\; \mathcal{K}_f^{\forall} := \Pi_f \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}/Y$$
   において、左随伴 $\mathcal{K}_f^{\exists} = \Sigma_f: (p: A \to X) \mapsto (f \circ p: A \to Y)$ を $f$ に沿った**相対的外延的批判関手**と呼ぶ（$Y = 1_{\mathbf{Con}}, \, f = !_X$ のとき $\mathcal{K}_{!_X}^{\exists} = \mathcal{K}_X^{\exists}$ に一致する）。
   このとき、局所文脈 $X$ における局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ は、
   $$\mathcal{K}_f^{\exists}\left( 1_{\mathbf{Con}/X} \right) \;=\; \Sigma_f(\mathrm{id}_X) \;=\; (f: X \longrightarrow Y) \;\in\; \mathrm{Ob}(\mathbf{Con}/Y)$$
   へと写される。特に $f$ が同型射でない限り $(f: X \to Y) \not\cong 1_{\mathbf{Con}/Y} = \mathrm{id}_Y$ であり、旧前提 $X$ は無制約の空間へ廃棄されるのではなく、**上位文脈 $Y$ の内部における一対象（上位目的 $Y$ に従属する一手段・特殊事例）として相対化されつつ包摂**される。
2. **脱文脈化と再文脈化の合成（止揚作用素 $F_Y \circ \mathcal{K}_X^{\exists}$）**：
   旧前提 $X$ と新文脈 $Y$ の間に直接の射 $f: X \to Y$ が事前に与えられていない場合、一度 $\mathcal{K}_X^{\exists}: \mathbf{Con}/X \to \mathbf{Con}$ によって $X$ の前提拘束を解除した後に、新文脈 $Y$ の文脈化関手 $F_Y = {!_Y}^*: \mathbf{Con} \to \mathbf{Con}/Y$ を適用する合成関手
   $$\mathcal{R}_{X \to Y} \;:=\; F_Y \circ \mathcal{K}_X^{\exists} \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/Y, \qquad (p: A \to X) \longmapsto \left( \pi_2: A \times Y \longrightarrow Y \right)$$
   （または共通核 $G$ を介したホモトピー押し出し文脈 $Y = X_1 \amalg_G^{\mathbb{L}} X_2$ への埋め込み）が、対象 $A$ を旧前提 $X$ から切り離して新たな価値地平 $Y$ のもとで再規定する操作を与える。
3. **内包的価値述語 $\varphi_{\mathrm{val}}$ による前提の部分留保（フィルタリング）**：
   文脈 $X$ 上で保持すべき規範・価値基準が特性射 $\varphi_{\mathrm{val}}: X \to \Omega$（すなわち指数対象 $\Omega^X$ の大域要素 $\ulcorner \varphi_{\mathrm{val}} \urcorner: 1 \to \Omega^X$）として与えられるとき、その外延部分対象 $i_{\mathrm{val}}: X_{\mathrm{val}} := [\![\varphi_{\mathrm{val}}]\!] \rightarrowtail X$ に沿った引き戻し関手
   $$F_{i_{\mathrm{val}}} := i_{\mathrm{val}}^* \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/X_{\mathrm{val}}, \qquad (p: A \to X) \longmapsto \left( A \times_X X_{\mathrm{val}} \longrightarrow X_{\mathrm{val}} \right)$$
   は、前提 $X$ のうち価値基準 $\varphi_{\mathrm{val}}$ を充足する有効部分領域のみを保存し、充足しない部分を留保・棄却する選別的基底変換を与える。

**証明**：(1) 第2章事実2.3より $\Sigma_f(p) = f \circ p$ であるため、$p = \mathrm{id}_X$ を代入すれば $\Sigma_f(\mathrm{id}_X) = f: X \to Y$ となる。これが $\mathbf{Con}/Y$ の終対象 $\mathrm{id}_Y: Y \to Y$ と同型になるのは $f$ が同型射のときかつそのときに限られる。(2) $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ はすべての小余極限および非空連結小極限を保存し、$F_Y = {!_Y}^*$ はすべての小極限および小余極限を保存するため、合成 $\mathcal{R}_{X \to Y} = F_Y \circ \mathcal{K}_X^{\exists}$ はすべての小余極限（随伴合成 $\mathcal{K}_X^{\exists} \dashv F_X$ と $F_Y \dashv \mathcal{K}_Y^{\forall}$ より右随伴 $F_X \circ \mathcal{K}_Y^{\forall}$ を持つ）および非空連結小極限を保存する関手となる。(3) トポス $\mathbf{Con}/X$ における部分対象 $i_{\mathrm{val}}: X_{\mathrm{val}} \rightarrowtail X$ に沿う引き戻し $i_{\mathrm{val}}^*$ は開部分トポスへの幾何学的射の逆像関手であり、極限と余極限をともに保存する。$\square$

> **備考 6.2-B（デカルト的「方法的懐疑」とヘーゲル的「内在的批判・止揚」の対比）**
> 1. **批判の3つの作用方向**：定理6.2の随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ は、前提文脈 $X$ に関わる3つの基本的な関手的操作を表現している。中央の文脈化関手 $F_X$ は、前提 $X$ を基底に据えて概念を局所文脈 $\mathbf{Con}/X$ へ引き戻す操作である。これに対し左随伴 $\mathcal{K}_X^{\exists}$ は、局所文脈内の対象を「前提 $X$ の上の構造である」として大域圏へ取り出して対象化する「外延的批判（相対化）」であり、右随伴 $\mathcal{K}_X^{\forall}$ は「前提 $X$ の全領域にわたって成立する切断空間（$B^X$）」を抽出する「内包的必然化」である。
> 2. **無前提化と相対的批判の区別**：さらに命題6.3は、2種類の「批判」の構造的相違を明示している。前提を終対象 $1_{\mathbf{Con}}$ への一意射に沿って忘却する操作（$\mathcal{K}_X^{\exists} = \Sigma_{!_X}$：デカルト的な方法的懐疑に対応）に対し、上位の文脈や目的 $Y$ への射 $f: X \to Y$ に沿って基底を変換する操作は「合目的的・内在的批判（$\mathcal{K}_f^{\exists} = \Sigma_f$ および再文脈化作用素 $\mathcal{R}_{X \to Y}$）」に対応する。後者において旧前提 $X$ は廃棄されるのではなく、上位文脈 $Y$ における一対象（$f: X \to Y$）として相対化されつつ包摂される（ヘーゲル的止揚 Aufhebung の関手論的表現）。

---

<a id="toc-heading-42"></a>
## 6.2 終対象非保存性による前提の相対化と無限判断の関手論的定式化

### 定理 6.4（外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性と局所終対象の相対化）
大域終対象と同型ではない任意の非自明な文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$（$X \not\cong 1_{\mathbf{Con}}$）に対し、以下の性質が成立する：

1. **局所終対象の大域的相対化（終対象落差）**：
   スライス・トポス $\mathbf{Con}/X$ において恒真（局所終対象）として機能する $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ に外延的批判関手 $\mathcal{K}_X^{\exists}$ を適用すると、その像は大域終対象 $1_{\mathbf{Con}}$ にはならず、一般対象 $X$ へと還元される：
   $$\mathcal{K}_X^{\exists}\left( 1_{\mathbf{Con}/X} \right) \;=\; \mathcal{K}_X^{\exists}(\mathrm{id}_X: X \to X) \;=\; X \;\not\cong\; 1_{\mathbf{Con}}$$
2. **随伴単位・余単位の非同型性（対称性の破れ）**：
   随伴 $\mathcal{K}_X^{\exists} \dashv F_X$ の余単位 $\varepsilon_B: \mathcal{K}_X^{\exists} F_X(B) \to B$（ここで $\varepsilon_B = \pi_1: B \times X \to B$）および単位 $\eta_p: p \to F_X \mathcal{K}_X^{\exists}(p)$（ここで $\eta_p = \langle \mathrm{id}_A, p \rangle: A \to A \times X$）に関して、以下が成立する：
   * $X \not\cong 1_{\mathbf{Con}}$ のとき、余単位 $\varepsilon$ は自然同型にならない（$\varepsilon \not\simeq \mathrm{id}$）。
   * さらに $X$ が部分終対象（$!_X: X \rightarrowtail 1_{\mathbf{Con}}$ がモノ射）でないとき（同値には対角射 $\Delta_X: X \to X \times X$ が同型でないとき）、単位 $\eta$ も自然同型にならない（$\eta \not\simeq \mathrm{id}$）。特に局所終対象 $1_{\mathbf{Con}/X}$ における成分 $\eta_{1_{\mathbf{Con}/X}} = \Delta_X: (\mathrm{id}_X: X \to X) \to (\pi_2: X \times X \to X)$ は同型射にならない（逆に $X$ が部分終対象のときは、任意の $p: A \to X$ に対し $\pi_1: A \times X \to A$ が $\mathbf{Con}/X$ における $\eta_p$ の逆射となり $\eta \simeq \mathrm{id}$ である）。

**証明**：(1)は定理5.8(2)で証明済みである。(2)もし余単位 $\varepsilon$ が自然同型であれば、$B = 1_{\mathbf{Con}}$ における成分 $\varepsilon_1 = {!_X}: 1_{\mathbf{Con}} \times X \cong X \to 1_{\mathbf{Con}}$ が同型となり $X \cong 1_{\mathbf{Con}}$ となって仮定に反する。次に単位 $\eta$ について、$X$ が部分終対象であれば任意の $p: A \to X$ に対し $p \circ \pi_1 = \pi_2: A \times X \to X$ が成り立つため、$\pi_1: (A \times X \xrightarrow{\pi_2} X) \to (A \xrightarrow{p} X)$ は $\mathbf{Con}/X$ の射であり、$\pi_1 \circ \eta_p = \mathrm{id}_A$ かつ $\eta_p \circ \pi_1 = \langle \pi_1, p \circ \pi_1 \rangle = \langle \pi_1, \pi_2 \rangle = \mathrm{id}_{A \times X}$ ゆえすべての $p$ で $\eta_p$ は同型となる。逆に $\eta_{1_{\mathbf{Con}/X}} = \Delta_X: X \to X \times X$ が同型であることは、$\pi_1 \circ \Delta_X = \mathrm{id}_X = \pi_2 \circ \Delta_X$ と $\Delta_X$ のエピ性により $\pi_1 = \pi_2: X \times X \rightrightarrows X$ であること、すなわち $!_X: X \to 1_{\mathbf{Con}}$ がモノ射（$X$ が部分終対象）であることと同値である（定理6.7(3)）。ゆえに $X$ が部分終対象でないとき $\eta \not\simeq \mathrm{id}$ である。$\square$

### 命題 6.5（肯定判断・否定判断・無限判断の3分類と関手論的脱文脈化）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ とその上の述語 $\varphi: X \to \Omega$（部分対象 $P := [\![\varphi]\!] \rightarrowtail X$）に対し、判断の3様態はトポス論的に以下の通り定式化される：

1. **肯定判断（Affirmative Judgment）**：
   スライス圏 $\mathbf{Con}/X$ の内部において、与えられた局所対象 $u: U \to X$ が正の部分対象 $P \rightarrowtail X$ を経由して分解されること（$U \Vdash \varphi(u) \iff \mathrm{Im}(u) \le P$）。
2. **内部否定判断（Negative Judgment）**：
   スライス圏 $\mathbf{Con}/X$ の内部にとどまったまま、局所対象 $u: U \to X$ が直観主義的擬補元 $\neg P = (P \Rightarrow 0_X) \rightarrowtail X$ を経由して分解されること（$U \Vdash \neg\varphi(u) \iff U \times_X P \cong 0$）。肯定判断と内部否定判断はいずれも、前提文脈 $X$（局所終対象 $1_{\mathbf{Con}/X}$）の妥当性そのものは自明な土台として保存し、排中律成立部分対象 $\mathrm{Dec}(\varphi) = P \amalg \neg P \rightarrowtail X$ の内部での振り分けを行う操作である。
3. **無限判断（Infinite / Metatheoretic Critique Judgment）**：
   局所対象が $P$ にも $\neg P$ にも属さない未決定領域に関わる場合、あるいは前提文脈 $X$ という問題設定（カテゴリー枠組み）自体の妥当性を退ける場合、スライス圏 $\mathbf{Con}/X$ から外延的批判関手 $\mathcal{K}_X^{\exists}: \mathbf{Con}/X \to \mathbf{Con}$（またはより広い上位文脈 $Y$ への依存和 $\Sigma_f: \mathbf{Con}/X \to \mathbf{Con}/Y$）を適用して局所終対象 $1_{\mathbf{Con}/X}$ を大域空間内の単なる一部分対象 $X \rightarrowtail Y$ へと脱文脈化し、外部余領域 $\neg_Y X = (X \Rightarrow 0_Y) \rightarrowtail Y$ を顕在化させる基底転換操作として定式化される。

**証明**：(1)(2)は第5章定義5.2および命題5.7の直接の帰結である。(3)スライス圏 $\mathbf{Con}/X$ の内部論理においては $\neg_X(1_X) = 0_X$ であるため、基底文脈 $X$ 自身の外部（$\neg X$）は $\mathbf{Con}/X$ の内部では常に空対象 $0_X$ に潰れて表現不可能である。しかるに $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$（または包含 $i_X: X \rightarrowtail Y$ に沿う $\Sigma_{i_X}$）を適用して上位文脈 $\mathbf{Con}/Y$ へ移行すると、$\Sigma_{i_X}(1_{\mathbf{Con}/X}) = i_X \in \mathrm{Sub}(Y)$ となり、上位束 $\mathrm{Sub}(Y)$ において初めて非空な外部余領域 $\neg_Y X \in \mathrm{Sub}(Y)$ が構成可能となる。$\square$

> **備考 6.5-B（「問いと議論」の随伴力学とカント的無限判断）**
> 1. **問いの措定と議論の展開**：文脈化関手 $F_X = {!_X}^*: \mathbf{Con} \to \mathbf{Con}/X$ は、大域的な概念空間に特定の問題設定（前提 $X$）を導入して局所宇宙 $\mathbf{Con}/X$ を切り出す「問いの成立」に対応する。問いの内部にいる限り、前提 $X$ は局所終対象 $1_{\mathbf{Con}/X}$（疑い得ない自明な地平）として不可視化され、その内部での肯定・否定の推論（射の合成）として「議論」が展開される。
> 2. **批判による問いの相対化と無限判断（および普遍分類表への批判）**：議論がアポリア（未決定領域や矛盾）に逢着したとき、外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ が作動する。定理6.4（$\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$）は、内部で自明視されていた問いの前提 $X$ を大域空間へ取り出し、「その前提 $X$ 自体が一つの特殊な対象・仮説である」と明示する批判（Critique）の構造を数学的に表現している。思想史的には、17世紀のジョン・ウィルキンズ（Wilkins 1668）が「事物そのものの普遍的分類表（Real Character）」を構築したとみなした哲学言語に対し、エーコ（Eco 1993）が同時代の英語辞書と文化的常識の暗黙の混入を指摘した議論も、局所辞書 $\mathbf{Con}/X$ 内で自明化されていた局所終対象 $1_{\mathbf{Con}/X}$ が脱文脈化 $\mathcal{K}_X^{\exists}$ によって特殊な歴史的文脈 $X$ へと露出・相対化される構造の例証として整理できる。また命題6.5(3)は、カントが『純粋理性批判』における「無限判断（Sは非Pである：SをPの外部の無限領域に置く判断）」が、スライス圏内部の否定（$\neg_X P$）ではなく、スライス基底 $X$ 自体から脱出する関手的操作（$\mathcal{K}_X^{\exists}$）と構造的に対応する理由を示している。

### 定理 6.6（文脈内対立の押し出し［Aufhebung］と批判関手による前提露出の同型定理）
非自明な文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$（$X \not\cong 1_{\mathbf{Con}}$）上のスライス・トポス $\mathbf{Con}/X$ において、2つの部分対象（モノ射）$m_A : A \rightarrowtail X$ および $m_B : B \rightarrowtail X$ が、全体性の網羅（$A \cup B \cong 1_{\mathbf{Con}/X}$）および非空な共通境界（引き戻し $C := A \times_X B = A \cap B \not\cong 0_X$）を満たすとする（標準例として、第5章命題5.11 の双Heyting文脈における $B := \sim A,\; C := \partial A$ が挙げられる）。このとき以下が成立する：

1. **大域的批判による前提概念 $X$ の露出**：
   外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X} : \mathbf{Con}/X \to \mathbf{Con}$ は左随伴として押し出し（Pushout）を保存するため（定理6.2(2)）、文脈内の対立を共通境界 $C$ で貼り合わせた押し出し対象は、大域圏 $\mathbf{Con}$ において暗黙の前提概念 $X$ 自身と正準同型となる：
   $$\mathcal{K}_X^{\exists}(A) \sqcup_{\mathcal{K}_X^{\exists}(C)} \mathcal{K}_X^{\exists}(B) \;\cong\; \mathcal{K}_X^{\exists}\!\left(A \sqcup_C B\right) \;\cong\; \mathcal{K}_X^{\exists}\!\left(1_{\mathbf{Con}/X}\right) \;=\; X \;\not\cong\; 1_{\mathbf{Con}}$$
2. **合目的的（相対的）批判による上位文脈 $Y$ への包摂**：
   上位文脈 $Y \in \mathrm{Ob}(\mathbf{Con})$ への非同型な規定射 $f : X \to Y$ に沿う相対的外延的批判関手 $\mathcal{K}_f^{\exists} = \Sigma_f : \mathbf{Con}/X \to \mathbf{Con}/Y$（命題6.3）についても押し出しが保存され、止揚の結果は上位文脈 $Y$ 内で相対化された対象としての前提 $X$ に一致する：
   $$\mathcal{K}_f^{\exists}(A) \sqcup_{\mathcal{K}_f^{\exists}(C)} \mathcal{K}_f^{\exists}(B) \;\cong\; \mathcal{K}_f^{\exists}\!\left(1_{\mathbf{Con}/X}\right) \;=\; (f : X \longrightarrow Y) \;\not\cong\; 1_{\mathbf{Con}/Y}$$
3. **局所的対立における最小前提 $U$ の露出**：
   $A$ と $B$ が $X$ 全体ではなく真部分対象 $U := A \cup B \subsetneq 1_{\mathbf{Con}/X}$ のみを覆う場合、$\mathcal{K}_X^{\exists}(A) \sqcup_{\mathcal{K}_X^{\exists}(C)} \mathcal{K}_X^{\exists}(B) \cong U$ となり、その対立を直接支えていた最小の局所前提 $U \rightarrowtail X$ のみが露出する。
4. **高次トポス $\mathbf{Con}_\infty$ および批判概念 $k_i$ への内部化**：
   基礎公理（公理 0.1）の $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ において $X : \mathcal{U}_i$（$X \not\simeq \mathbf{1}$）上の 2 つの部分対象（$(-1)$-切断射）$A, B \rightarrowtail X$ が $A \cup B \simeq \mathbf{1}_{/X}$ を満たすとする。ここでホモトピー押し出し $A \sqcup_C B$ は $\mathbf{Ctx}_i$ 内部ではなくスライス $(\infty, 1)$-圏 $(\mathbf{Con}_\infty)_{/X}$ で取られる（同様に左辺の押し出しは $(\mathbf{Con}_\infty)_{/\mathbf{1}} \simeq \mathbf{Con}_\infty$ で取られる）。有効な結び（降下性）と第7章の完全脱文脈化写像 $\mathcal{K}_i^\exists \in k_i$（定義7.4・定理7.5、スライス上では $\Sigma_{!_X}$ に一致）のホモトピー押し出し保存性により、
   $$\mathcal{K}_i^\exists(A) \sqcup_{\mathcal{K}_i^\exists(C)} \mathcal{K}_i^\exists(B) \;\simeq\; \mathcal{K}_i^\exists(A \sqcup_C B) \;\simeq\; \mathcal{K}_i^\exists(\mathbf{1}_{/X}) \;=\; (X \xrightarrow{\,!_X\,} \mathbf{1}) \;\not\simeq\; \mathbf{1}_{/\mathbf{1}}$$
   が成立する。

**証明**：トポス $\mathbf{Con}/X$（および $(\infty, 1)$-トポス $\mathbf{Con}_\infty/X$）における部分対象の結びの有効性により、2 つの部分対象 $A, B \rightarrowtail X$ の結びは交わり（引き戻し）$C = A \cap B$ に沿う押し出し（ホモトピー押し出し）と正準同型（同値）$A \sqcup_C B \cong A \cup B$ となる（Johnstone 2002, Lemma A1.4.3; Lurie 2009, §6.1）。$\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ および $\mathcal{K}_f^{\exists} = \Sigma_f$ は左随伴関手ゆえすべての小余極限（とくに押し出し）を保存する（定理6.2(2)）。これに定理6.4(1)（$\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X$）、命題6.3(1)（$\Sigma_f(1_{\mathbf{Con}/X}) = (f: X \to Y)$）、および第7章定理7.5を結合すれば (1)〜(4) が直ちに従う。$\square$

> **備考 6.6-A（古典的分断・高次被覆・Lawvere弁証法機構の体系内回収）**
> 1. **古典的分断および高次被覆との差異**：ブール化された文脈（$C \cong 0_X$）では押し出しは単なる非交和 $A \amalg B$ となり、媒介境界を欠いた古典的分断に退化する。また、高次トポス $\mathbf{Con}_\infty$ において $A, B \to X$ が部分対象（$(-1)$-切断射）ではなく一般の被覆射（重複する複数視点）をとる場合、1 回のホモトピー押し出し $A \amalg_{A \times_X B}^{\mathbb{L}} B$ は $X$ そのものではなく非自明な高次ループ（$\pi_1 \neq 0$）という創発的剰余を帯び、前提 $X$ の復元には有効全射 $f : A \amalg B \twoheadrightarrow X$ のチェフ神経（Čech nerve）$C_\bullet(f)$ の幾何学的実現 $|C_\bullet(f)| \simeq X$（Lurie 2009, §6.2.3）を要する（第3章命題3.3および第8章・第9章）。さらに第9章命題9.5(1) の $0$-切断様相 $\tau_{\le 0}$ に伴う安定直交分解系 $(0\text{-連結射}, \, 0\text{-切断射})$ において、任意の射 $f \simeq m \circ e$ の $0$-連結成分 $e$（同値経路のファイバー）は $0$-切断反射 $\tau_{\le 0} : \mathbf{Con}_\infty \to \mathbf{Con}_{\mathrm{geom}}$ によって潰れるため、1-トポス $\mathbf{Con}_{\mathrm{geom}}$ の批判関手 $\mathcal{K}_X^\exists$ が捉えるのは外延的な $0$-切断成分 $m$ に限られる。
> 2. **その他のLawvere弁証法機構の体系内回収と非退化性制約**：Lawvere（1991, 2007）による圏論的弁証法の諸契機のうち、「否定の否定」は二重否定位相 $j_{\neg\neg}$ の層化随伴 $\mathbf{a}_{\neg\neg} \dashv i_{\neg\neg}$（第5章）に、「対立物の統一」は基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ が誘導する双対様相（第6.3節の $T_X \dashv \Box_X$ 等）に、「同一性と非同一性の同一性」は公理 0.1 の一価性公理とホモトピー押し出しに、「原初的対立」は一点圏への忘却関手 $!$ に対する随伴 $\mathbf{0} \dashv ! \dashv \mathbf{1}$ に追加公理なしで直接回収される。一方、純粋存在と純粋無の零対象への大域的崩壊（$\mathbf{0} \simeq \mathbf{1}$）は公理 0.1 の非退化性により禁止され、退化スライス $\mathbf{Con}/0 \simeq \mathbf{1}_{\mathrm{cat}}$ および無内容な限界起点 $\mathbf{1}$ として局所回収される。また凝集トポスの 4 連随伴は基礎公理に入れず、第4章備考4.6-A のサイト仕様パラメータとして位置づける。
>

> **備考 6.6-B（水平的止揚と垂直的批判の統一、および静的存在論）**
> 定理6.6 は、ローヴェアによる「対象内部の水平的生成（Aufhebung 図式）」と一般概念論における「前提文脈を相対化する垂直的反省（無限判断・批判関手）」を、同一の圏論的現象の表裏として結合する。文脈 $X$ の内側で対立する $A$ と $B$ を共通境界 $C$（とくに第5章命題5.11 の双ハイティング境界 $\partial A = A \land \sim A$）で貼り合わせて止揚する操作は、そのまま「その対立を裏側から支えていた暗黙の根拠（Grund）＝前提概念 $X$」を批判的に露呈させる操作に一致する。なお、ここで扱われる概念・対立・境界・止揚（$A, B, C, X, Y$）は、外部の時間ステップや計算モデルを仮定せず基礎トポス $\mathbf{Con}_\infty$ の内部に静的に含まれている。

---

<a id="toc-heading-43"></a>
## 6.3 直積コモナド $T_X$・指数モナド $\Box_X$・弁証法Writerモナド

### 定理 6.7（随伴トリプルが誘導する直積コモナド $T_X$ と指数モナド $\Box_X$、およびモノイド文脈上の弁証法モナド）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、定理6.2の随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ から大域圏 $\mathbf{Con}$ 上に誘導される2つの自己関手
$$T_X \;:=\; \mathcal{K}_X^{\exists} \circ F_X \;=\; (-) \times X \;:\; \mathbf{Con} \longrightarrow \mathbf{Con}$$
$$\Box_X \;:=\; \mathcal{K}_X^{\forall} \circ F_X \;\cong\; (-)^X \;:\; \mathbf{Con} \longrightarrow \mathbf{Con}$$
は以下の代数的構造を備える：

1. **任意の文脈対象 $X$ が誘導する直積コモナド $T_X$ と指数モナド $\Box_X$ の随伴対**：
   デカルト圏 $\mathbf{Con}$ における任意の対象 $X$ は、対角射 $\Delta_X = \langle \mathrm{id}_X, \mathrm{id}_X \rangle: X \to X \times X$ と終射 $!_X: X \to 1$ によって一意な内部余モノイド構造 $(X, \Delta_X, !_X)$ を持つ。これにより、
   * $T_X = \mathcal{K}_X^{\exists} \circ F_X = (-)\times X$ は、余単位 $\varepsilon_A := \pi_1: A \times X \to A$ および余乗法 $\delta_A := \mathrm{id}_A \times \Delta_X: A \times X \to A \times X \times X$ を備えた $\mathbf{Con}$ 上の**コモナド（Product Comonad / 環境付与コモナド）**をなす。
   * $\Box_X = \mathcal{K}_X^{\forall} \circ F_X \cong (-)^X$ は、単位 $\eta_A := \ulcorner \pi_1 \urcorner: A \to A^X$ および乗法 $\mu_A := A^{\Delta_X}: (A^X)^X \cong A^{X \times X} \to A^X$ を備えた $\mathbf{Con}$ 上の**モナド（Reader Monad / 文脈読み取りモナド）**をなす。
   * さらに、関手として $T_X \dashv \Box_X$（すなわち $(-)\times X \dashv (-)^X$）の随伴が成立する。
2. **内部モノイド構造を持つ文脈対象 $X$ 上のWriterモナド（弁証法モナド）**：
   文脈対象 $X$ がさらに内部モノイド構造 $(X, m_X: X \times X \to X, e_X: 1 \to X)$（文脈履歴の合成演算と初期単位文脈）を備えるとき、自己関手 $T_X = (-)\times X$ は、単位 $\eta_A^{\mathrm{W}} := \langle \mathrm{id}_A, e_X \circ !_A \rangle: A \to A \times X$ および乗法 $\mu_A^{\mathrm{W}} := \mathrm{id}_A \times m_X: (A \times X) \times X \to A \times X$ によって $\mathbf{Con}$ 上の**モナド（Writer Monad / 履歴蓄積モナド）**をも形成し、(1)の余モノイド構造と合わせて双モナド的（Bimonadic）な状態更新構造を与える。
3. **スライス圏 $\mathbf{Con}/X$ 上の脱文脈化・再限定モナド $\mathbb{M}_{!_X} := F_X \circ \mathcal{K}_X^{\exists}$ と随伴単位 $\eta_p$ の非同型性**：
   同じ随伴対 $\mathcal{K}_X^{\exists} \dashv F_X$ は、スライス圏 $\mathbf{Con}/X$ の側にはモナド（第10章定義10.7の降下モナド $\mathbb{M}_f = f^*\Sigma_f$ における $f = {!_X}$ の特殊例）
   $$\mathbb{M}_{!_X} \;:=\; F_X \circ \mathcal{K}_X^{\exists} \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/X, \qquad (p: A \to X) \longmapsto (A \times X \xrightarrow{\pi_2} X)$$
   を誘導する。その随伴単位 $\eta_p := \langle \mathrm{id}_A, p \rangle: (p: A \to X) \to (A \times X \xrightarrow{\pi_2} X)$ は $\mathbf{Con}$ における分裂モノ射であるが、特に局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ 上での成分 $\eta_{\mathrm{id}_X} = \Delta_X: X \to X \times X$ が同型となるための必要十分条件は、$X$ が**部分終対象（Subterminal Object：$!_X: X \rightarrowtail 1_{\mathbf{Con}}$ がモノ射）**であることである。したがって、複数の一般化要素を区別する非自明な文脈 $X$ においては $\eta_{\mathrm{id}_X}$ は同型にならず、脱文脈化と再限定の往復は恒等変換に退化しない。

**証明**：(1)随伴 $\mathcal{K}_X^{\exists} \dashv F_X$（$L = \mathcal{K}_X^{\exists}, R = F_X$）において、余定義域 $\mathbf{Con}$ 上の合成 $LR = \mathcal{K}_X^{\exists} F_X = (-)\times X$ は標準的にコモナドをなし、随伴 $F_X \dashv \mathcal{K}_X^{\forall}$（$L' = F_X, R' = \mathcal{K}_X^{\forall}$）において、定義域 $\mathbf{Con}$ 上の合成 $R'L' = \mathcal{K}_X^{\forall} F_X \cong (-)^X$ は標準的にモナドをなす（第5章定義5.1と同型）。またデカルト閉性より $T_X \dashv \Box_X$ である。(2)モノイド $(X, m_X, e_X)$ に対する $(-)\times X$ のモナド則（結合律と左右単位律）は $m_X$ の結合律と $e_X$ の単位律から図式追跡により直ちに従う。(3)随伴 $\mathcal{K}_X^{\exists} \dashv F_X$ の定義域 $\mathbf{Con}/X$ 上の合成 $RL = F_X \mathcal{K}_X^{\exists}$ は標準的にモナドをなし、単位 $\eta_p = \langle \mathrm{id}_A, p \rangle$ は $\pi_2 \circ \langle \mathrm{id}_A, p \rangle = p$ により $\mathbf{Con}/X$ の射である。$\eta_{\mathrm{id}_X} = \Delta_X: X \to X \times X$ が同型であることは、2つの射影 $\pi_1, \pi_2: X \times X \rightrightarrows X$ が一致すること（$\pi_1 \circ \Delta_X = \mathrm{id}_X = \pi_2 \circ \Delta_X$ と $\Delta_X$ のエピ性より）と同値であり、これは任意の対象 $Y$ からの任意の2射 $g_1, g_2: Y \rightrightarrows X$ が等しいこと、すなわち $!_X: X \to 1_{\mathbf{Con}}$ がモノ射であることと同値である。$\square$

> **備考 6.7-B（文脈の付与と文脈への関数応答、および履歴の蓄積）**
> 1. **文脈付与コモナドと関数応答モナド**：定理6.7(1)が示す直積コモナド $T_X = (-)\times X$ と指数モナド $\Box_X = (-)^X$ の随伴対は、概念が文脈 $X$ と関わる双対的な構造を定式化している。コモナド $T_X(A) = A \times X$ は、概念 $A$ に特定の前提文脈 $X$ を直積因子として付与する構造を表す（余単位 $\varepsilon_A$ は文脈因子 $X$ の忘却射影、余乗法 $\delta_A$ は対角射 $\Delta_X$ による文脈因子の複製に対応する）。一方、モナド $\Box_X(A) = A^X$ は、文脈 $X$ を入力として規定 $A$ を返す関数空間構造を表している。
> 2. **履歴蓄積としてのWriterモナド**：さらに定理6.7(2)が示す通り、文脈 $X$ がモノイド構造 $(X, m_X: X \times X \to X, e_X: 1 \to X)$ を備えるとき、同じ自己関手 $T_X = (-)\times X$ は文脈の履歴をモノイド積によって合成・蓄積するWriterモナドをなす。これは、段階的な文脈規定 $X_1, X_2$ が合成射 $m_X(X_1, X_2)$ を介して単一の複合文脈として保持される構造を定式化している。

---

<a id="toc-heading-44"></a>
## 6.4 状態遷移系（決定性オートマトン）としての余代数と無限ストリーム展開

### 定義 6.8（文脈作用代数と状態遷移余代数［決定性オートマトン］）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ と概念対象 $A \in \mathrm{Ob}(\mathbf{Con})$ に対し、以下の双対的な動的構造を定義する：

1. **文脈作用射（遷移作用）**$h: A \times X \to A$：
   状態 $A$ に文脈入力 $X$ が作用して新たな状態 $A$ を出力する射（デカルト閉カリー化により状態から遷移関数への射 $\hat{h}: A \to A^X = \Box_X(A)$ と一対一に対応する）。特に $X$ がモノイド $(X, m_X, e_X)$ であり $h$ が作用公理を満たすとき、$(A, h)$ はWriterモナド $T_X$ のEilenberg–Moore代数である。
2. **文脈観測・展開余代数（State-Observation Coalgebra）**$\alpha: A \to B_0 \times (A \times X)$（または単純形 $\alpha = \langle \mathrm{next}, \mathrm{out} \rangle: A \to A \times X$）：
   概念状態 $A$ を、現在の観測出力 $B_0$（または文脈出力 $\mathrm{out}: A \to X$）と次段階の概念状態 $\mathrm{next}: A \to A$ へと分解・展開する余代数構造射である。

### 定理 6.9（状態遷移余代数から無限文脈ストリーム終余代数への一意展開定理）
自然数対象 $N$ を持つトポス $\mathbf{Con}$ において、状態遷移関手 $H_X(Z) := X \times Z$（または対称形 $G_X(Z) := Z \times X$、より一般に出力対象 $B_0$ を伴う $G_{B_0, X}(Z) := B_0 \times X \times Z$）を考える。このとき：

1. **無限文脈ストリーム終余代数の存在と非自明性**：
   任意の対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、関手 $H_X(Z) := X \times Z$（および $G_X(Z) = Z \times X$）の終余代数は、自然数対象 $N$ からの指数対象（無限文脈ストリーム空間）
   $$\nu H_X \;\cong\; X^N$$
   によって与えられる（ここで構造同型射 $\mathrm{out}_{\infty} = \langle \mathrm{head}, \mathrm{tail} \rangle: X^N \xrightarrow{\sim} X \times X^N$ は、$0: 1 \to N$ に沿う評価 $\mathrm{head} := X^0: X^N \to X$ と後者射 $s: N \to N$ に沿う前合成シフト $\mathrm{tail} := X^s: X^N \to X^N$ で与えられる）。特に、対象 $X$ が非自明（終対象と同型でない：$X \not\cong 1$）であるとき、終余代数もまた非自明（$\nu H_X \cong X^N \not\cong 1$）である（一方 $X \cong 1$ のときは $\nu H_1 \cong 1^N \cong 1$ に退化する）。
2. **余帰納的展開射（Anamorphism）の一意存在**：
   任意の対象 $A \in \mathrm{Ob}(\mathbf{Con})$ 上の遷移・文脈出力構造 $\beta = \langle \mathrm{out}, \mathrm{next} \rangle: A \to X \times A$（すなわち $H_X$-余代数）に対し、以下の図式を可換にする**無限文脈履歴展開射（行動プロファイル射）** $\mathrm{unfold}(\beta): A \to X^N$ が一意に存在する：
   $$\begin{array}{ccc}
   A & \xrightarrow{\;\beta = \langle \mathrm{out}, \mathrm{next} \rangle\;} & X \times A \\
   \mathrm{unfold}(\beta) \downarrow \phantom{\mathrm{unfold}(\beta)} & & \phantom{\mathrm{id}_X \times \mathrm{unfold}(\beta)} \downarrow \mathrm{id}_X \times \mathrm{unfold}(\beta) \\
   X^N & \xrightarrow[\;\langle \mathrm{head}, \mathrm{tail} \rangle\;]{\sim} & X \times X^N
   \end{array}$$

**証明**：(1)公理1.1(5)（自然数対象 $N$ の普遍性）において、余積分解 $1 \amalg N \xrightarrow{[0, s]} N$ は同型射である（Lambekの補題）。反変べき関手 $X^{(-)}: \mathbf{Con}^{\mathrm{op}} \to \mathbf{Con}$ は余積を積に変換するため、$X^N \xrightarrow{\langle X^0, X^s \rangle} X^1 \times X^N \cong X \times X^N$ は同型射となる。また $!_N \circ 0 = \mathrm{id}_1: 1 \to N \to 1$ に $X^{(-)}$ を適用すると $\mathrm{head} \circ X^{!_N} = \mathrm{id}_X: X \to X^N \to X$ となり、$X$ は $X^N$ のレトラクト（分裂部分対象）である。終対象 $1$ のレトラクトは $1$ と同型であるため、対偶により $X \not\cong 1 \implies X^N \not\cong 1$ が従う。(2)任意の $H_X$-余代数 $(A, \langle \mathrm{out}, \mathrm{next} \rangle)$ に対し、デカルト閉性により射 $\mathrm{unfold}(\beta): A \to X^N$ を与えることは射 $u: N \times A \to X$ を与えることと同値である。まずパラメータ付き自然数対象の原始再帰性（Johnstone 2002, A2.5）により、$v \circ \langle 0 \circ !_A, \mathrm{id}_A \rangle = \mathrm{id}_A$ かつ $v \circ (s \times \mathrm{id}_A) = \mathrm{next} \circ v$ を満たす状態反復射 $v: N \times A \to A$ を一意に構成し、$u := \mathrm{out} \circ v: N \times A \to X$ とおく。この $u$ は $u \circ \langle 0 \circ !_A, \mathrm{id}_A \rangle = \mathrm{out}$ および $u \circ (s \times \mathrm{id}_A) = u \circ (\mathrm{id}_N \times \mathrm{next})$（$v \circ (\mathrm{id}_N \times \mathrm{next}) = \mathrm{next} \circ v$ は $N$ に関する帰納法より従う）を満たす一意の射であり、そのカリー化転置 $\mathrm{unfold}(\beta) := \ulcorner u \urcorner: A \to X^N$ が求める一意な余代数準同型射を与える。$\square$

> **備考 6.9-B（状態遷移余代数による無限文脈出力列の展開）**
> 伝統的な実体主義は、概念 $A$ の本質を静的な内的属性に求めてきた。これに対し定義6.8および定理6.9の余代数的定式化は、概念 $A$ の内部要素を直接規定しなくとも、出力射 $\mathrm{out}: A \to X$ と状態遷移射 $\mathrm{next}: A \to A$ からなる余代数構造 $\beta: A \to X \times A$ が与えられれば、終余代数 $\nu H_X \cong X^N$ への一意な余帰納的展開射 $\mathrm{unfold}(\beta): A \to X^N$ によって、その概念の無限文脈出力列（外在的行動プロファイル）が一意に決定されることを示している。これは、対象を「内部に何を持つか」ではなく「どのような遷移と観測出力の系列を生成するか」という関係的・余帰納的構造として特徴づける視点を与える。

---

<a id="toc-heading-45"></a>
## 6.5 直積コモナド余代数とスライス圏の圏同値、および指数モナドの非同値性

### 定義 6.10（局所意味プロファイルと脱文脈化批判プロファイル）
文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上の局所概念 $(p: A \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ に対し：
1. スライス圏 $\mathbf{Con}/X$ 内において文脈化された大域概念群 $F_X(-)$ へ至る射の族を表す共変関手を、$p$ の**文脈内意味プロファイル**と定義する：
   $$\mathrm{Mean}_X(p) \;:=\; \mathrm{Hom}_{\mathbf{Con}/X}\left(p, \, F_X(-)\right) \;:\; \mathbf{Con} \longrightarrow \mathbf{Set}$$
2. 外延的批判関手 $\mathcal{K}_X^{\exists}$ によって脱文脈化された対象 $\mathcal{K}_X^{\exists}(p) = A$ から大域概念群へ至る射の族を表す共変関手を、$p$ の**脱文脈化批判プロファイル**と定義する：
   $$\mathrm{Crit}_X(p) \;:=\; \mathrm{Hom}_{\mathbf{Con}}\left(\mathcal{K}_X^{\exists}(p), \, -\right) \;:\; \mathbf{Con} \longrightarrow \mathbf{Set}$$

### 命題 6.11（直積コモナド余代数圏とスライス圏の圏同値、および指数モナド代数圏の非同値性）
任意の文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ に対し、以下の3つの数学的命題が成立する：

1. **意味プロファイルと批判プロファイルの随伴自然同型**：
   任意の局所概念 $p \in \mathrm{Ob}(\mathbf{Con}/X)$ に対し、随伴 $\mathcal{K}_X^{\exists} \dashv F_X$ により以下の関手の自然同型が成立する：
   $$\mathrm{Crit}_X(p) \;\xrightarrow{\;\sim\;}\; \mathrm{Mean}_X(p)$$
2. **直積コモナド $T_X = (-)\times X$ のEilenberg–Moore余代数圏とスライス圏 $\mathbf{Con}/X$ の圏同値**：
   外延的批判関手 $\mathcal{K}_X^{\exists}: \mathbf{Con}/X \to \mathbf{Con}$ はコモナド的（Comonadic）である。すなわち、定理6.7(1)の直積コモナド $T_X = \mathcal{K}_X^{\exists} \circ F_X = (-)\times X$ に対するEilenberg–Moore余代数圏 $\mathbf{Con}_{T_X\text{-Coalg}}$ とスライス圏 $\mathbf{Con}/X$ の間には、以下の比較関手による**圏同値（実際には圏の同型）**が成立する：
   $$\Psi_X \;:\; \mathbf{Con}/X \;\xrightarrow{\;\sim\;}\; \mathbf{Con}_{T_X\text{-Coalg}}, \qquad (p: A \to X) \longmapsto \left( A, \; \gamma_p := \langle \mathrm{id}_A, p \rangle: A \to A \times X \right)$$
   $$\Psi_X^{-1} \;:\; \mathbf{Con}_{T_X\text{-Coalg}} \;\xrightarrow{\;\sim\;}\; \mathbf{Con}/X, \qquad (A, \; \gamma: A \to A \times X) \longmapsto \left( p_\gamma := \pi_2 \circ \gamma: A \to X \right)$$
3. **指数モナド $\Box_X = (-)^X$ のEilenberg–Moore代数圏の非同値性と反例（$\mathbf{Set}^{\Box_2\text{-Alg}} \not\simeq \mathbf{Set}/2$）**：
   一方、右随伴である内包的必然化関手 $\mathcal{K}_X^{\forall}: \mathbf{Con}/X \to \mathbf{Con}$ は一般にはモナド的ではなく、定理6.7(1)のReaderモナド $\Box_X = \mathcal{K}_X^{\forall} \circ F_X \cong (-)^X$ のEilenberg–Moore代数圏 $\mathbf{Con}^{\Box_X\text{-Alg}}$ は、一般の $X$ に対してスライス圏 $\mathbf{Con}/X$ と**圏同値にはならない**：
   $$\mathbf{Con}^{\Box_X\text{-Alg}} \;\not\simeq\; \mathbf{Con}/X \qquad (\text{一般の } X \in \mathrm{Ob}(\mathbf{Con}))$$
   **【具体的反例（$\mathbf{Con} = \mathbf{Set}, \, X = 2 = \{0, 1\}$）】**：$\mathbf{Con} = \mathbf{Set}$ とし、2点集合 $X = 2 = \{0, 1\}$ 上のReaderモナド $\Box_2 = (-)^2$ を考える。このとき、Eilenberg–Moore代数圏 $\mathbf{Set}^{\Box_2\text{-Alg}}$ の終対象 $1_{\mathrm{Alg}}$ の部分対象束の濃度は $2$ であるのに対し、スライス圏 $\mathbf{Set}/2$ の終対象 $1_{\mathbf{Set}/2} = (\mathrm{id}_2: 2 \to 2)$ の部分対象束の濃度は $4$ である：
   $$\left|\mathrm{Sub}_{\mathbf{Set}^{\Box_2\text{-Alg}}}\left(1_{\mathrm{Alg}}\right)\right| \;=\; 2 \;\neq\; 4 \;=\; \left|\mathrm{Sub}_{\mathbf{Set}/2}\left(1_{\mathbf{Set}/2}\right)\right|$$
   圏同値は終対象およびその部分対象束（したがってその濃度）を保存するから、いかなる圏同値関手に対しても $\mathbf{Set}^{\Box_2\text{-Alg}} \not\simeq \mathbf{Set}/2$ が成立する。（なお比較関手 $K^{\Box_2}: \mathbf{Set}/2 \to \mathbf{Set}^{\Box_2\text{-Alg}}$ のレベルでも、2つの1点スライス対象 $p: \{0\} \to 2$ と $q: \{1\} \to 2$ は $\mathcal{K}_2^{\forall}(p) = \mathcal{K}_2^{\forall}(q) = \varnothing$ となり同一の空代数に潰れる。）

**証明**：
(1)は定理6.2の随伴同型に米田の補題を適用したものである。
(2)任意の対象 $A$ と射 $\gamma: A \to A \times X$ がコモナド $T_X = (-)\times X$ の余代数であるための必要十分条件は、(i) 余単位条件 $\pi_1 \circ \gamma = \mathrm{id}_A$、および (ii) 余結合律 $(\mathrm{id}_A \times \Delta_X) \circ \gamma = (\gamma \times \mathrm{id}_X) \circ \gamma$ を満たすことである。条件(i)より $\gamma$ はある射 $p := \pi_2 \circ \gamma: A \to X$ を用いて一意に $\gamma = \langle \mathrm{id}_A, p \rangle$ の形に書ける。このとき条件(ii)の両辺はともに $\langle \mathrm{id}_A, p, p \rangle: A \to A \times X \times X$ となって自動的に満たされる。また余代数準同型 $h: (A, \langle \mathrm{id}_A, p \rangle) \to (A', \langle \mathrm{id}_{A'}, p' \rangle)$ の条件 $(h \times \mathrm{id}_X) \circ \langle \mathrm{id}_A, p \rangle = \langle \mathrm{id}_{A'}, p' \rangle \circ h$ は第2成分の比較により $p' \circ h = p$（スライス射の条件）と同値である。よって $\Psi_X$ は圏の同型を与える。
(3)Eilenberg–Moore代数圏からの忘却関手 $U: \mathbf{Set}^{\Box_2\text{-Alg}} \to \mathbf{Set}$ はすべての極限を創出し、かつモノ射（引き戻し $\mathrm{KerPair}(m) \cong \Delta$ により特徴づけられるため）を保存および反映する。したがって終対象 $1_{\mathrm{Alg}} \in \mathrm{Ob}(\mathbf{Set}^{\Box_2\text{-Alg}})$ の台集合は $U(1_{\mathrm{Alg}}) = 1$（一点集合）であり、任意のモノ射 $m: (S, \alpha_S) \rightarrowtail 1_{\mathrm{Alg}}$ に対し $U(m): S \rightarrowtail 1$ は $\mathbf{Set}$ の単射であるから $S \cong \varnothing$ または $S \cong 1$ のいずれかに同型である。さらに $\varnothing^2 = \varnothing$ および $1^2 = 1$ 上にはそれぞれ唯一の $\Box_2$-代数構造（$\mathrm{id}_\varnothing$ および $\mathrm{id}_1$）しか存在しないため、$\mathrm{Sub}_{\mathbf{Set}^{\Box_2\text{-Alg}}}(1_{\mathrm{Alg}})$ はちょうど2元からなる。他方、$\mathbf{Set}/2$ における終対象 $1_{\mathbf{Set}/2} = (\mathrm{id}_2: 2 \to 2)$ の部分対象は $2 = \{0, 1\}$ の部分集合と一対一に対応し、$|\mathrm{Sub}_{\mathbf{Set}/2}(1_{\mathbf{Set}/2})| = |\mathcal{P}(2)| = 2^2 = 4$ である。圏同値は終対象と部分対象束の同型を誘導するため、$2 \neq 4$ より $\mathbf{Set}^{\Box_2\text{-Alg}} \not\simeq \mathbf{Set}/2$ が結論される。$\square$

> **備考 6.11-A（数理構造の性質と限界）**
> 命題6.11(2)(3)が示す通り、スライス圏 $\mathbf{Con}/X$ を大域圏 $\mathbf{Con}$ 上のEilenberg–Moore圏として復元するのは、左随伴 $\mathcal{K}_X^{\exists}$ から生じる**直積コモナド $T_X = (-)\times X$ の余代数圏**である（注：部分終対象 $U \rightarrowtail 1$ に対しては第5章命題5.9(1)の通り開Lawvere–Tierney閉包モナド $j_U(P) = (U \Rightarrow P)$ の層圏 $\mathrm{Sh}_{j_U}(\mathbf{Con}) \simeq \mathbf{Con}/U$ として復元されるが、これは部分対象分類子 $\Omega$ 上の閉包構造であり、対象全体の指数モナド $(-)^X$ の代数圏とは異なる）。
>

> **備考 6.11-B（「意味とは批判の余代数的状態遷移である」）**
> 命題6.11(1)(2)は、「ある文脈 $X$ において概念の意味（$\mathrm{Mean}_X(p)$、すなわちスライス対象 $p: A \to X$）を規定することは、その概念を脱文脈化して文脈 $X$ との相互作用のもとに置く余代数構造（$\gamma_p = \langle \mathrm{id}_A, p \rangle: A \to A \times X$、批判プロファイル $\mathrm{Crit}_X(p)$）を与えることと同値である」という対応を圏論的に定式化している。さらに命題6.11(3)の非対称性（コモナド余代数では復元されるが、モナド代数では情報が失われること）は、文脈 $X$ の全称的必然化 $\mathcal{K}_X^{\forall}$ のみでは局所的な差異（$p$ と $q$ の違い）が保存されないため、個別的な意味を保持する枠組みとして外延的批判関手 $\mathcal{K}_X^{\exists}$ に基づく余代数的表現が適していることを示している。なお、計算論的意味論との構造的類比の観点からは、未解釈の構文（自由モナド $T_\Sigma$）と文脈ごとの解釈（Eilenberg–Moore 代数としてのハンドラ）を随伴によって切り離す「代数的効果とハンドラ」の発想が、理論 $\mathbb{T}$ と局所文脈モデルを分離する本体系の設計と響き合う（ただし命題6.11(2)(3)が示す通り、文脈依存性そのものの圏論的復元はモナド代数ではなくコモナド余代数 $\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$ によって担われる）。また、双代数的意味論における GSOS 分配法則の自然性が対象の内部構造を覗かず観測可能な関係性のみから振る舞いを規定する点、および順序単調性に縛られず否定前提を許容する点は、被規定性原理（$P_2$）や第5章の双ハイティング境界・批判条件（第7章定義7.4）とも緩やかな構造的共鳴を示す。

### 命題 6.12（文脈的事実性と志向性の3階層双対構造）
非自明な前提文脈 $X \in \mathrm{Ob}(\mathbf{Con})$（$X \not\cong 1_{\mathbf{Con}}$）に対するスライス・トポス $\mathcal{E}_X := \mathbf{Con}/X$、および $\mathcal{E}_X$ 内の小意味領域（有限提示対象・観測プローブの充満部分圏等）$\mathcal{S}_{X,0} \hookrightarrow \mathcal{E}_X$ の $\mathbb{V}_\kappa$-Pro/Ind 完備化境界 $\partial\mathcal{S}_{X,0}$（第8章定義8.12）に関し、文脈への先行拘束（**文脈的事実性**）と本質へ向かう規定運動（**志向性**）の間には、以下の3階層の双対構造が成立する：

1. **【第1階層：随伴双対】事実性コモナド $T_X$ と志向性モナド $\Box_X$ のデカルト閉随伴**：
   基本随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ が大域圏 $\mathbf{Con}$ 上に誘導する直積コモナド $T_X = \mathcal{K}_X^{\exists} \circ F_X = (-)\times X$（命題6.11(2)によりその余代数圏 $\mathbf{Con}_{T_X\text{-Coalg}}$ は $\mathbf{Con}/X$ と圏同型）と、指数モナド $\Box_X = \mathcal{K}_X^{\forall} \circ F_X \cong (-)^X$（文脈 $X$ のもとで代表対象 $B$ へ向かう規定射の内部空間 $B^X$）は、任意の対象 $A, B \in \mathrm{Ob}(\mathbf{Con})$ について自然全単射
   $$\mathrm{Hom}_{\mathbf{Con}}\big(T_X(A), \, B\big) \;=\; \mathrm{Hom}_{\mathbf{Con}}(A \times X, \, B) \;\cong\; \mathrm{Hom}_{\mathbf{Con}}(A, \, B^X) \;=\; \mathrm{Hom}_{\mathbf{Con}}\big(A, \, \Box_X(B)\big)$$
   によって随伴双対 $T_X \dashv \Box_X$ をなす。すなわち、「対象 $A$ が前提 $X$ の拘束のもとで対象 $B$ として規定されること」と「対象 $A$ が『$X$ のもとで $B$ へ向かう志向空間 $\Box_X(B)$』へ写像されること」は論理的に同値である。
2. **【第2階層：極性双対】前提自身の本質（局所終対象 $1_{\mathcal{E}_X}$）と文脈内概念の純粋本質（完備化境界 $\partial\mathcal{S}_{X,0}$）**：
   スライス圏 $\mathcal{E}_X = \mathbf{Con}/X$ の内部において、述語化の代表対象としての「本質」（第3章命題3.6）は以下の2極に分極する：
   * **事実性の極（前提 $X$ 自身の本質）**：前提概念 $X$ 自身の被規定関手の代表対象は**局所終対象** $1_{\mathcal{E}_X} = (\mathrm{id}_X: X \to X)$ に一致し、任意の文脈内対象 $(p_A: A \to X) \in \mathrm{Ob}(\mathcal{E}_X)$ に対して
     $$\mathrm{Hom}_{\mathcal{E}_X}\big((p_A: A \to X), \; (\mathrm{id}_X: X \to X)\big) \;=\; \{p_A\} \;\cong\; 1$$
     を満たす。すなわち、文脈 $X$ の内部ではすべての対象が構造射 $p_A$ を通じて一意に $1_{\mathcal{E}_X}$ へ帰属しており、$X$ 自身の本質は自明化された基盤として機能している。
   * **志向性の極（文脈内概念の純粋本質）**：一方、$\mathcal{S}_{X,0}$ 内の非定常な（余）フィルター図式 $\{D_\alpha\}$ で特徴づけられ $\mathcal{S}_{X,0}$ 内部では表現可能でない本質は、完備化境界対象 $\hat{p} \in \partial\mathcal{S}_{X,0}$ としてのみ実現される。$\mathcal{S}_{X,0}$ が冪等完備であるとき、$\hat{p}$ は $\mathrm{EssIm}(i)$ の稠密（または余稠密）包摂に属しつつ非（余）コンパクトな未達極をなす（第8章命題8.14）。
3. **【第3階層：動的反転双対】脱文脈化 $\mathcal{K}_X^{\exists}$ と合目的的再文脈化 $\mathcal{R}_{X \to Y}$ による相互反転**：
   * **事実性から志向対象への反転（脱文脈化）**：外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ の終対象非保存性 $\mathcal{K}_X^{\exists}(1_{\mathcal{E}_X}) = X \not\cong 1_{\mathbf{Con}}$（定理6.4）およびスライスモナド $\mathbb{M}_{!_X} = F_X \mathcal{K}_X^{\exists}$ の単位の非同型性 $\eta_{\mathrm{id}_X} = \Delta_X \notin \mathrm{Iso}$（$X$ が部分終対象でないとき：定理6.7(3)）により、文脈内部で自明基盤であった $1_{\mathcal{E}_X}$ は大域圏の一対象 $X$ へと相対化され、以後の規定・近似の対象へと反転する。
   * **志向対象から新たな事実性への沈殿（再文脈化）**：高次文脈 $Y \in \mathrm{Ob}(\mathbf{Con})$ への合目的的再文脈化 $\mathcal{R}_{X \to Y} := F_Y \circ \mathcal{K}_X^{\exists}: \mathbf{Con}/X \to \mathbf{Con}/Y$（および文脈射 $f: X \to Y$ に沿う相対的批判 $\Sigma_f$: 命題6.3）のもとでは、$Y$ 自身が新たな局所終対象 $1_{\mathcal{E}_Y} = (\mathrm{id}_Y: Y \to Y)$ へ縮退して次なる事実的基盤となり、旧前提 $X$ は $Y$ 上の一対象 $\Sigma_f(1_{\mathcal{E}_X}) = (f: X \to Y)$ として包摂される。

**証明**：(1)は定理6.7(1)の随伴 $T_X \dashv \Box_X$ と命題6.11(2)の圏同型 $\Psi_X: \mathbf{Con}/X \xrightarrow{\sim} \mathbf{Con}_{T_X\text{-Coalg}}$ の直接の結合である。(2)の前半はスライス圏 $\mathbf{Con}/X$ の終対象が $\mathrm{id}_X: X \to X$ であることの定義より直ちに成り立ち、後半は第8章定義8.12および命題8.14による。(3)は定理6.4、定理6.7(3)、および命題6.3（さらに第2章命題2.19(2)）の帰結である。$\square$

> **備考 6.12-A（数理的注意：純粋な現事実性［*Faktizität*］と文脈的事実性［*Tatsächlichkeit*］のカテゴリー峻別）**
> 命題6.12 において論理化・随伴化されるのは、あくまで「特定の前提文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ にすでに拘束されていること」としての**文脈的事実性（*Tatsächlichkeit*）**である。これに対し、いかなる特定の前提概念 $X$ にも先立ち概念圏の存立そのものを支える**純粋な現事実性（*Faktizität*）**は、圏内部の単一対象 $X$ に還元すると批判関手 $\mathcal{K}_X^{\exists}$ によって相対化可能となってしまうため、第2章定義2.16・命題2.17〜2.19の無規定な大域起点 $W = \mathbf{1}_{\mathrm{Cat}}$（および公理0.1の基底サイト選択という体系外部の所与：第12章定理12.4(1)）として区別される。
>

> **備考 6.12-B（フッサール的志向性とハイデガー的事実性との対応）**
> 命題6.12 の双対構造は、現象学におけるフッサール的「志向性」とハイデガー的「事実性」を、意識や現存在といった特定領域の存在論的媒体から切り離し、概念圏 $\mathbf{Con}$ の枠組みの中で対比・対応づけるものである：
> 1. **フッサール的志向性との対応**：ノエシス–ノエマ相関は規定射・解釈関手と米田関係網 $y(A)$ へ、本質直観（本質の先取り）は諸近似 $\{D_\alpha\}$ を収束錐たらしめる境界対象 $\hat{p} \in \partial\mathcal{S}_{X,0}$ の構造的先在性へ、そして充実へ向かう当為性は「先取りされた境界対象 $\hat{p}$」と「有限提示的な内部近似 $D_\alpha$」の非可縮な間隙（非コンパクト性および随伴単位 $\eta_p$ の剰余）へと対応づけられる。
> 2. **ハイデガー的事実性の二分との対応**：アガンベン（Agamben 1999）がハイデガー読解において際立たせた *Faktizität*（存在そのものの現事実性）と *Tatsächlichkeit*（既成的・文脈的な事象的事実性）の区別に対応し、前者を体系外部の起点 $W$ として区別しつつ、後者を局所終対象 $1_{\mathcal{E}_X}$ とコモナド $T_X$ として定式化している。
> 3. **双対的整理**：これにより、概念とは外延的境界で閉じた静的な実体ではなく、「文脈 $X$ の事実的拘束（$T_X, 1_{\mathcal{E}_X}$）」を条件として開かれ、その有限性ゆえに未達にとどまる「境界上の純粋本質（$\Box_X, \partial\mathcal{S}_{X,0}$）」へと接近し続ける志向的運動（かつ文脈内での代表対象性と境界での志向性の双対的統一）として定式化される。なお、形式的な非一致（乖離）に対して「なぜ前提を疑い批判するのか」という規範的動機自体は本論の原理的規範（$P_3$）に属し、一般概念論はその形式的規準（カノン）を与える（第12章備考12.4-D）。

---

<a id="toc-heading-46"></a>
## 6.6 形式的閉包対象における不動点同値性と理論更新軌道の非周期性

### 命題 6.13（概念概念の非自己指数性と形式的閉包対象における関手的不動点同値性）
第 0 章の基礎公理（$\mathbf{Con}_\infty$ と累積的単価宇宙階層 $\{\mathcal{U}_i\}$）のもとで、直積コモナド $T_X = (-) \times X$ および指数モナド $\Box_X = (-)^X$ の自己適用に関して以下の 2 つが成立する：
1. **総体 $\mathbf{C}_i$ における交差特異点の非存在**：概念概念 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$ においては Lawvere 不動点定理の対偶により $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ であり（第 7 章補題 7.17）、全関数空間との同値による無制限な交差特異点は成立しない。
2. **関手的不動点同値性**：一方、非自明な関手的作用 $\Psi_A : \mathcal{U}_i \to \mathcal{U}_i$（反射的モダリティ $\tau_{\le 0}$・左完全モダリティ $L_j$・あるいは冪等な文脈作用素など）に対しては、同値パス $p_A : \Psi_A(A) \xrightarrow{\sim} A$ が $\Psi_A$-代数構造と整合する**関手的不動点同値対象**（第 7 章定義 7.9(2)・命題 7.10）が非自明に実在し、さらに有限自己規定的図式のホモトピー極限 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha : \mathcal{U}_i$ へもその不動点同値性が遺伝する（第 7 章定理 7.19）。

**証明**：(1) は第 7 章補題 7.17 より、(2) は第 7 章命題 7.10 および定理 7.19 より直ちに従う。$\square$

### 定義 6.14（理論空間 $\mathbf{Th}_{\mathrm{arith}}$ 上の自己反省更新軌道 $\mathrm{Orb}(\mathbb{T}_0)$）
第0章定義0.9で定めた有限提示算術的理論の圏 $\mathbf{Th}_{\mathrm{arith}}$ と、第9章定義9.9で定義される1段階自己反省拡張関手（哲学関手）
$$\mathrm{Philo}_0 \;:\; \mathbf{Th}_{\mathrm{arith}} \longrightarrow \mathbf{Th}_{\mathrm{arith}}, \qquad \mathbb{T} \longmapsto \mathrm{Philo}_0(\mathbb{T}) \;:=\; \mathbb{T} + \mathrm{Con}(\mathbb{T})$$
（および正準忘却射 $\pi_{\mathbb{T}}: \mathrm{Philo}_0(\mathbb{T}) \to \mathbb{T}$）に対し、初期理論 $\mathbb{T}_0 \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ の反復更新列を
$$\mathbb{T}^{(0)} := \mathbb{T}_0, \qquad \mathbb{T}^{(n+1)} := \mathrm{Philo}_0\left(\mathbb{T}^{(n)}\right) = \mathbb{T}^{(n)} + \mathrm{Con}\left(\mathbb{T}^{(n)}\right) \quad (n < \omega)$$
と定め、その対象族 $\mathrm{Orb}(\mathbb{T}_0) := \{\mathbb{T}^{(n)} \mid n \in \mathbb{N}\} \subset \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ を初期理論 $\mathbb{T}_0$ の**反省更新軌道（Reflective Update Orbit）**と定義する。

### 定理 6.15（理論更新軌道 $\mathrm{Orb}(\mathbb{T}_0)$ の非周期性・不動点非到達性と境界隔離）
任意の初期理論 $\mathbb{T}_0 \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ が生成する反省更新軌道 $\mathrm{Orb}(\mathbb{T}_0) = \{\mathbb{T}^{(n)}\}_{n \in \mathbb{N}}$ に対し、以下の3つの動的性質が成立する：

1. **単調強化と非定常性（1ステップ非同値性）**：
   すべての $n \in \mathbb{N}$ に対して $\mathbb{T}^{(n+1)} \vdash \mathbb{T}^{(n)}$ であるが、逆の演繹 $\mathbb{T}^{(n)} \vdash \mathbb{T}^{(n+1)}$ は成立せず、両者は $\mathbf{Th}_{\mathrm{arith}}$ における同型（演繹的同値）にならない：
   $$\mathbb{T}^{(n+1)} \;\not\simeq\; \mathbb{T}^{(n)} \qquad (\forall n \in \mathbb{N})$$
2. **大域的非周期性（Non-periodicity / 閉路の非存在）**：
   任意の異なる段階 $m < n$（$m, n \in \mathbb{N}$）に対して、$\mathbb{T}^{(n)}$ は $\mathbb{T}^{(m)}$ の無矛盾性命題 $\mathrm{Con}(\mathbb{T}^{(m)})$ を定理として証明するが、$\mathbb{T}^{(m)}$ は $\mathrm{Con}(\mathbb{T}^{(m)})$ を証明できない。したがって、軌道が過去の段階に回帰することはない：
   $$m < n \;\Longrightarrow\; \mathbb{T}^{(m)} \;\not\simeq\; \mathbb{T}^{(n)}$$
3. **極限境界 $\mathrm{Verity} \in \partial\mathbf{Th}$ との非交差性（有限段階での未達性）**：
   軌道全体の定数Pro埋め込み像 $i_{\mathrm{Th}}(\mathrm{Orb}(\mathbb{T}_0)) \subset \mathrm{EssIm}(i_{\mathrm{Th}})$ は、Pro-圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ の境界クラス $\partial\mathbf{Th} = \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$ に属する終余代数 $\mathrm{Verity} = \mathbb{T}_\infty$ と交わらない：
   $$i_{\mathrm{Th}}\left(\mathrm{Orb}(\mathbb{T}_0)\right) \;\cap\; \{\mathrm{Verity}\} \;=\; \emptyset$$

**証明**：
(1)第0章定義0.9および第9章定義9.8より、初期理論 $\mathbb{T}^{(0)} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は標準モデル $\mathbb{N}$ で健全（$\mathbb{N} \models \mathbb{T}^{(0)}$；したがって $\Sigma^0_1$-健全かつ無矛盾）であり、真な $\Pi^0_1$ 文 $\mathrm{Con}(\mathbb{T}^{(n)})$ の付加は標準モデル $\mathbb{N}$ での健全性（および $\Sigma^0_1$-健全性）を帰納的に保存する（$\mathbb{N} \models \mathbb{T}^{(n)} \implies \mathbb{N} \models \mathrm{Con}(\mathbb{T}^{(n)}) \implies \mathbb{N} \models \mathbb{T}^{(n+1)}$）。よって各 $\mathbb{T}^{(n)} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は無矛盾かつ有限提示された算術的理論であるため、Gödelの第2不完全性定理により $\mathbb{T}^{(n)} \not\vdash \mathrm{Con}(\mathbb{T}^{(n)})$ である。一方、$\mathbb{T}^{(n+1)} = \mathbb{T}^{(n)} + \mathrm{Con}(\mathbb{T}^{(n)})$ は公理として $\mathrm{Con}(\mathbb{T}^{(n)})$ を証明するため、第0章定義0.9の $\mathbf{Th}_{\mathrm{arith}}$ における射の定義より $\mathbb{T}^{(n)} \to \mathbb{T}^{(n+1)}$ は存在せず、$\mathbb{T}^{(n+1)} \not\simeq \mathbb{T}^{(n)}$ が従う。
(2)$m < n$ のとき、$m + 1 \le n$ より $\mathbb{T}^{(n)}$ は $\mathbb{T}^{(m+1)}$ の拡張であり、したがって $\mathbb{T}^{(n)} \vdash \mathrm{Con}(\mathbb{T}^{(m)})$ が成立する。一方 $\mathbb{T}^{(m)} \not\vdash \mathrm{Con}(\mathbb{T}^{(m)})$ であるから、$\mathbb{T}^{(m)} \not\simeq \mathbb{T}^{(n)}$ である。
(3)第9章定理9.12により $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th} = \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$ であり、一方すべての $n \in \mathbb{N}$ について $i_{\mathrm{Th}}(\mathbb{T}^{(n)}) \in \mathrm{EssIm}(i_{\mathrm{Th}})$ であるから、両者の共通部分は空集合である。$\square$

> **備考 6.15-B（非周期的更新軌道と合目的的批判）**
> 1. **非周期的・非定常軌道としての理論更新**：定理6.15は、理論の批判的更新列 $\mathbb{T}^{(0)} \to \mathbb{T}^{(1)} \to \mathbb{T}^{(2)} \to \cdots$ が、過去の段階に回帰する周期的閉路（$m < n$ で $\mathbb{T}^{(m)} \simeq \mathbb{T}^{(n)}$）を持たず、かつ有限ステップで極限理論 $\mathrm{Verity}$ に一致して停止すること（$\mathbb{T}^{(N)} \simeq \mathrm{Verity}$）もないことを証明している。各段階 $n$ は、前段階の無矛盾性 $\mathrm{Con}(\mathbb{T}^{(n-1)})$ を公理として対象化・付加しながら、有限提示理論の空間内部を非周期的に単調強化され続ける。
> 2. **前提忘却から合目的的批判への拡張**：終対象への忘却関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ は特定の方向性を持たない基底忘却操作であるが、命題6.3（相対的批判 $\Sigma_f: \mathbf{Con}/X \to \mathbf{Con}/Y$ と価値述語制限 $i_{\mathrm{val}}^*$）および本節の理論更新構造と結合されるとき、批判は「上位の価値・目的文脈 $Y$ に沿った前提の相対化と再構築」として定式化される。すなわち、理論の更新ステップ $\mathbb{T}^{(n)} \mapsto \mathbb{T}^{(n+1)}$ が、上位文脈モデル対 $(Y, M_Y)$ の局所特殊化前順序 $\mathbb{T}^{(n+1)} \le_{(Y, M_Y)} \mathbb{T}^{(n)}$（第5章命題5.13）およびメゾ領域局所ゲージにおける更新コスト $c_Y(\mathbb{T}^{(n)}) > 0$（第4章命題4.11）によって規定されるとき、旧前提 $X$ は廃棄されるのではなく、高次文脈 $Y$ における局所構造（$f: X \to Y$）として包摂・止揚（Aufheben）される。

---

<a id="toc-heading-47"></a>
# 第7章：概念概念・批判概念 $k$・自己規定性と境界未達性の峻別

第0章の基礎公理（公理 0.1）によって措定された単一の非退化な $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ と累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$（$\mathcal{U}_i : \mathcal{U}_{i+1}$）のもとでは、外部の計算論的モデルや領域理論を追加導入することなく、概念の総体・概念性・批判作用・および自己規定性のすべてが $\mathbf{Con}_\infty$ の内部構造として統一的に定式化される。

本章では、(1) 個別概念 $X : \mathcal{U}_i$、「概念」という概念 $\mathbf{C}_i := \mathcal{U}_i$、および「概念性」という概念 $\mathbf{EssCon}_i$ の定義と非退化実在・水平閉包性（第7.1節）、(2) 文脈付き概念空間 $\mathbf{Ctx}_i$ 上の批判述語 $\mathrm{IsCrit}_i$ による批判概念 $k_i$ の構成と階層整合的自己批判定理（第7.2節）、(3) 非自明な述語的規定と関手的作用に基づく形式的閉包条件（述語的自己充足性・関手的不動点同値性）、概念概念 $\mathbf{C}_i$ への相互規定、および否定不可能性・批判吸収性・規定射程による正当性の4類型と批判手続き（第7.3節）、(4) Lawvere の対偶による $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ の証明、有限自己規定的図式の極限対象 $k_{\mathrm{lim}}$ への構造遺伝、および $\mathbf{C}_i$・$k_i$・$k_{\mathrm{lim}}$ の3者関係（第7.4節）、ならびに (5) 宇宙内部の自己規定・批判構造の実在性と外部 Pro-境界対象 $\mathrm{Verity}$ の未達性の峻別（第7.5節）を示す。

---

<a id="toc-heading-48"></a>
## 7.1 個別概念・「概念」という概念 $\mathbf{C}_i$・「概念性」という概念 $\mathbf{EssCon}_i$

### 定義 7.1（個別概念・概念概念・概念性構造）
基礎公理（公理 0.1）のもとで、任意の宇宙階層 $i \in \mathbb{N}$ に対し、以下の 3 者を定義する：

1. **個別概念**：第 $i$ 宇宙の対象 $X : \mathcal{U}_i$。概念間の規定関係は $\mathbf{Con}_\infty$ の射 $f : X \to Y$ で与えられる。
2. **「概念」という概念（Concept of Concept）**：第 $i$ 宇宙そのものを第 $i+1$ 宇宙の対象として対象化した単価対象分類子
   $$\mathbf{C}_i \;:=\; \mathcal{U}_i \;:\; \mathcal{U}_{i+1}.$$
3. **概念性構造 $\mathrm{Str}_{\mathrm{Con}}(X)$ と「概念性」という概念 $\mathbf{EssCon}_i$**：
   対象 $X : \mathcal{U}_i$ に対し、**概念性構造** $\mathrm{Str}_{\mathrm{Con}}(X) : \mathcal{U}_{i+1}$ を以下の 3 データの依存和型として定義する：
   * **(St1) 規定プロファイル対**：外延的規定プロファイル $y_X := \lambda Y.\,(Y \to X) : [\mathcal{U}_i, \mathcal{U}_i]$ および内包的規定プロファイル $z_X := \lambda Z.\,(X \to Z) : [\mathcal{U}_i, \mathcal{U}_i]$。
   * **(St2) 非孤立性**：同値射（単価性のもとで恒等射へ輸送される射）および定数射（終対象 $\mathbf{1}$ を経由して因子化する射、すなわち $\mathrm{isConst}(f) := \|\Sigma_{c : B}\Pi_{a : A}(f(a) =_B c)\|_{-1}$ を満たす射 $f : A \to B$）のいずれでもない非自明な射に関与していることを表す内部命題
     $$\mathrm{NonTrivRel}_i(X) \;:=\; \left\|\,\Sigma_{Y : \mathcal{U}_i}\Sigma_{f : Y \to X}\, \mathrm{NonTriv}(f) \;+\; \Sigma_{Z : \mathcal{U}_i}\Sigma_{g : X \to Z}\, \mathrm{NonTriv}(g)\,\right\|_{-1} \;:\; \Omega$$
     （ここで $\mathrm{NonTriv}(f) := \neg\mathrm{isEquiv}(f) \land \neg\mathrm{isConst}(f) : \Omega$）。
   * **(St3) 述語的展開可能性**：第 7.3 節（定義 7.8(1)）の意味における非自明な識別述語 $\Phi_X : [\mathcal{U}_i, \Omega]$ であって $\Phi_X(X) = \top$ を満たすもの（$X$ 自身が属する識別述語）の指定（データ）。

   関数空間 $[\mathcal{U}_i, \mathcal{U}_i]$ および $[\mathcal{U}_i, \Omega]$ はともに $\mathcal{U}_{i+1}$ に属し、公理 0.1 の命題サイズ縮小により $\Omega : \mathcal{U}_0 \hookrightarrow \mathcal{U}_{i+1}$ であるため、$\mathrm{Str}_{\mathrm{Con}}(X) : \mathcal{U}_{i+1}$ が成立する。これらを束ねた依存和型
   $$\mathbf{EssCon}_i \;:=\; \Sigma_{X : \mathcal{U}_i}\; \mathrm{Str}_{\mathrm{Con}}(X) \;:\; \mathcal{U}_{i+1}$$
   を第 $i$ 階層の**「概念性」という概念**と定義する。

### 命題 7.2（概念論的差異・非退化実在・個別概念の本質の水平閉包性）
任意の階層 $i \in \mathbb{N}$ において、以下が成立する：

1. **概念概念と概念性の差異**：第 1 射影による忘却射 $\mathrm{pr}_1 : \mathbf{EssCon}_i \to \mathbf{C}_i$ は一般には同値ではない。
2. **非退化実在（$\mathbf{EssCon}_i \not\simeq \mathbf{0}$）**：$\mathbf{EssCon}_i$ は空ではなく、少なくとも 1 つの大域要素を持つ。
3. **個別概念の本質の水平閉包性**：任意の個別概念 $X : \mathcal{U}_i$ に対し、その外延的本質 $\Omega^{\Omega^X}$ および任意の部分構造型 $\Sigma_{x : X} P(x)$（$P : X \to \mathcal{U}_i$）は、小宇宙 $\mathcal{U}_i$ の閉包性により同一階層 $\mathcal{U}_i$ に留まる。階層上昇 $\mathcal{U}_i \to \mathcal{U}_{i+1}$ が要請されるのは、宇宙総体 $\mathcal{U}_i$ そのものを対象化する場合に限られる。

**証明**：

1. 後述の (2) の対象 $X := \mathbf{1} + \mathbf{1} : \mathcal{U}_i$ に対し、2 つの非自明な識別述語 $\Phi_1(Y) := \|Y \simeq (\mathbf{1} + \mathbf{1})\|_{-1}$ および $\Phi_2(Y) := \neg\|Y \simeq \mathbf{0}\|_{-1}$ をとる。非退化性 $\mathbf{0} \not\simeq \mathbf{1}$ より $\Phi_1(X) = \Phi_2(X) = \top$ かつ $\Phi_1(\mathbf{0}) = \Phi_2(\mathbf{0}) = \bot$ であるから両者ともに (St3) を満たし、さらに $\Phi_1(\mathbf{1}) = \bot \neq \top = \Phi_2(\mathbf{1})$ より $\Phi_1 \neq \Phi_2$ である。したがって組 $\langle X, (y_X, z_X, r, \Phi_1) \rangle$ と $\langle X, (y_X, z_X, r, \Phi_2) \rangle$ は $\mathrm{pr}_1$ による像がともに $X$ でありながら $\mathbf{EssCon}_i$ 内で非同値となる。ゆえに $\mathrm{pr}_1$ は同値ではない。
2. $X := \mathbf{1} + \mathbf{1} : \mathcal{U}_i$ および $Z := X + \mathbf{1} = (\mathbf{1} + \mathbf{1}) + \mathbf{1} : \mathcal{U}_i$ とおき、余積の左入射 $g := \mathrm{inl} : X \to Z$ を考える。$\mathbf{Con}_\infty$ の非退化性（$\mathbf{0} \not\simeq \mathbf{1}$）と余積の互いに素性により、$g$ の $\mathrm{inr}(\ast) : Z$ 上のホモトピーファイバーは $\mathbf{0}$ に同値であるため、もし $g$ が同値射であれば $\mathbf{0} \simeq \mathbf{1}$ が導かれて矛盾する（よって $\neg\mathrm{isEquiv}(g)$）。また $g$ が定数射であると仮定すると、ある $c : Z$ に対し $g(\mathrm{inl}_X(\ast)) =_Z c =_Z g(\mathrm{inr}_X(\ast))$ が成り立つが、余積入射 $g = \mathrm{inl}$ は埋め込み（モノ射）であるため $\mathrm{inl}_X(\ast) =_X \mathrm{inr}_X(\ast)$ が導かれ、$\mathbf{1} + \mathbf{1}$ の互いに素性（$\mathbf{0} \not\simeq \mathbf{1}$）に矛盾する（よって $\neg\mathrm{isConst}(g)$）。したがって $g : X \to Z$ は $\mathrm{NonTriv}(g)$ を満たし、(St2) の証人を与える。さらに識別述語 $\Phi_1(Y) := \|Y \simeq (\mathbf{1} + \mathbf{1})\|_{-1} : \Omega$ は $\Phi_1(\mathbf{1} + \mathbf{1}) = \top$ であり、$\mathbf{0} \simeq \mathbf{1} + \mathbf{1}$ と仮定すると $\mathbf{1} \to \mathbf{0}$ が得られ非退化性に矛盾するため $\Phi_1(\mathbf{0}) = \bot$ となる。ゆえに $\Phi_1$ は非自明であり (St3) を満たす。したがって $\langle \mathbf{1} + \mathbf{1}, (y_X, z_X, |g|, \Phi_1) \rangle : \mathbf{EssCon}_i$ が実在し、$\mathbf{EssCon}_i \not\simeq \mathbf{0}$ である。
3. 基礎公理（公理 0.1）により各宇宙 $\mathcal{U}_i$ は $\Sigma$-型・$\Pi$-型（特に指数型）および命題分類子 $\Omega : \mathcal{U}_0 \hookrightarrow \mathcal{U}_i$ に関して閉じている。よって $X : \mathcal{U}_i$ に対して $\Omega^X : \mathcal{U}_i$、$\Omega^{\Omega^X} : \mathcal{U}_i$、および $\Sigma_{x:X} P(x) : \mathcal{U}_i$ が成立する。$\square$

> **備考 7.2-A（サイズ階層と典型多相性）**
> 累積的単価宇宙階層 $\mathcal{U}_0 \hookrightarrow \mathcal{U}_1 \hookrightarrow \cdots$ は、すべての概念を単一サイズに収容するのではなく、総体 $\mathcal{U}_i$ の対象化に際して型レベルを 1 段上昇させることで Russell–Girard 型パラドックスを回避する（第 10 章）。数理的証明においては常に階層添字 $i \in \mathbb{N}$ を明示するが、哲学的叙述においては典型多相性（Typical Ambiguity）のもとで添字を省略し得る。
>

> **備考 7.2-B（概念の脱実体化・静動の対等ペアリングと構造的資格の区別）**
> 本節で「概念」という概念の総体 $\mathbf{C}_i := \mathcal{U}_i$（外延的総体）と「概念性」の型 $\mathbf{EssCon}_i := \Sigma_{X : \mathcal{U}_i}\mathrm{Str}_{\mathrm{Con}}(X)$（構造的資格を伴う対の型）を区別するのは、概念概念を特権化するためではなく、単なる宇宙 $\mathcal{U}_i$ の要素であることと、規定構造 $\mathrm{Str}_{\mathrm{Con}}(X)$ を備えることとを型として明確に区別するためである。また $\mathrm{Str}_{\mathrm{Con}}(X)$ の (St1)（規定プロファイル対 $(y_X, z_X)$）は、概念が孤立した実体ではなく関係性の網目の結節点として成立することを表すと同時に、静的な受容極（$y_X : Y \mapsto (Y \to X)$：外延的被規定性）と動的な作用極（$z_X : Z \mapsto (X \to Z)$：内包的規定性）が概念成立の基礎条件において最初から対等の双対ペアとして内蔵されていることを示している。

---

<a id="toc-heading-49"></a>
## 7.2 文脈付き概念空間 $\mathbf{Ctx}_i$・批判概念 $k_i$・階層整合的自己批判

局所デカルト閉圏においては基本随伴トリプル $\Sigma_{!_X} \dashv !_X^* \dashv \Pi_{!_X}$ が任意の対象 $X$ に自動存在するため、批判作用は文脈付き概念空間上の自己写像に対する実質的な条件として定義する。

### 定義 7.3（文脈付き概念空間 $\mathbf{Ctx}_i$）
任意の階層 $i \in \mathbb{N}$ に対し、第 $i$ 階層の**文脈付き概念空間**を次の依存和型として定義する：
$$\mathbf{Ctx}_i \;:=\; \Sigma_{A : \mathcal{U}_i}\Sigma_{X : \mathcal{U}_i}\; (A \to X) \;:\; \mathcal{U}_{i+1}.$$
各要素 $(A \xrightarrow{p} X) : \mathbf{Ctx}_i$ に対し、$\mathrm{dom}(p) := A$ を台対象、$\mathrm{ctx}(p) := X$ を文脈、$\mathbf{1}_{/X} := (X \xrightarrow{\mathrm{id}_X} X) : \mathbf{Ctx}_i$ を文脈 $X$ における局所終対象と呼ぶ。

### 定義 7.4（批判述語 $\mathrm{IsCrit}_i(F)$ と批判概念 $k_i$）
写像 $F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]$ に対し、以下の 3 条件（型）を定める：

1. **(Cr1) 台対象の保存**：
   $$\mathrm{(Cr1)}(F) \;:=\; \prod_{(A \xrightarrow{p} X) : \mathbf{Ctx}_i} \bigl(\mathrm{dom}(F(p)) \simeq A\bigr).$$
2. **(Cr2) 基底変換による因子化**：
   $$\mathrm{(Cr2)}(F) \;:=\; \prod_{X : \mathcal{U}_i} \sum_{X' : \mathcal{U}_i} \sum_{u_X : X \to X'} \prod_{A : \mathcal{U}_i} \prod_{p : A \to X} \mathrm{Id}_{\mathbf{Ctx}_i}\!\left(F(A \xrightarrow{p} X),\; (A \xrightarrow{u_X \circ p} X')\right)$$
   すなわち、各 $X : \mathcal{U}_i$ に対し新文脈 $X' : \mathcal{U}_i$ と基底変換射 $u_X : X \to X'$ の組 $(X', u_X)$ が存在し、任意の $(A \xrightarrow{p} X) : \mathbf{Ctx}_i$ に対し $F$ が依存和関手 $\Sigma_{u_X}$ として作用すること。
3. **(Cr3) 局所終対象の非保存性**：
   $$\mathrm{(Cr3)}(F) \;:=\; \sum_{X : \mathcal{U}_i} \Bigl((X \not\simeq \mathbf{1}) \times \bigl(F(\mathbf{1}_{/X}) \neq_{\mathbf{Ctx}_i} \mathbf{1}_{/\mathrm{ctx}(F(\mathbf{1}_{/X}))}\bigr)\Bigr)$$
   すなわち、少なくとも 1 つの非自明な文脈 $X : \mathcal{U}_i$（$X \not\simeq \mathbf{1}$）に対し、$F(\mathbf{1}_{/X})$ が像文脈 $\mathrm{ctx}(F(\mathbf{1}_{/X}))$ の局所終対象と一致しないこと（(Cr2) のもとで、これは対応する基底変換射 $u_X : X \to X'$ が同値でないことと同値である）。

全体を $(-1)$-切断した内部命題 $\mathrm{IsCrit}_i(F) := \|\mathrm{(Cr1)}(F) \times \mathrm{(Cr2)}(F) \times \mathrm{(Cr3)}(F)\|_{-1} : \Omega$ により、第 $i$ 階層の**批判概念 $k_i$**（典型多相性のもとで単に **$k$**）を次で定義する：
$$k_i \;:=\; \mathrm{Crit}_i \;:=\; \Sigma_{F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]}\; \mathrm{IsCrit}_i(F) \;:\; \mathcal{U}_{i+1}.$$
なお、合成に関する閉包（モノイド構造）を扱う代数的文脈では、(Cr1) と (Cr2) のみを課した広義の批判モノイド $\mathrm{CritMon}_i := \Sigma_{F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]} \|\mathrm{(Cr1)}(F) \times \mathrm{(Cr2)}(F)\|_{-1}$ を併置し、$k_i \rightarrowtail \mathrm{CritMon}_i$ をその部分空間とする。

> **備考 7.4-A（サイズ整合性と $\mathrm{CritMon}_i$ の構造的特徴づけ）**
> (Cr1)〜(Cr3) は $\mathbf{Ctx}_i : \mathcal{U}_{i+1}$ および $\mathcal{U}_i : \mathcal{U}_{i+1}$ にわたる量化を含むため、切断前の型は $\mathcal{U}_{i+1}$ に属するが、公理 0.1 の命題サイズ縮小（空間値層 $(\infty, 1)$-トポスにおける任意の $(-1)$-切断対象の $\Omega : \mathcal{U}_0$ による分類）により、$(-1)$-切断後の内部命題 $\mathrm{IsCrit}_i(F)$ は $\Omega : \mathcal{U}_0 \hookrightarrow \mathcal{U}_{i+1}$ に収まり、したがって $k_i := \Sigma_{F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]} \mathrm{IsCrit}_i(F) : \mathcal{U}_{i+1}$ は階層上昇を起こさず well-typed である。また、(Cr2) が成り立つとき各 $X : \mathcal{U}_i$ に対する $(X', u_X)$ は $F(\mathbf{1}_{/X}) = (X \xrightarrow{u_X} X')$ として復元されるため（かつ (Cr2) は (Cr1) を含意する）、広義の批判モノイド $\mathrm{CritMon}_i$ の各元は基底変換の選択族 $\prod_{X : \mathcal{U}_i} \Sigma_{X' : \mathcal{U}_i} (X \to X')$ に沿う依存和 $\Sigma_{u_X}$ として特徴づけられ、$[\mathbf{Ctx}_i, \mathbf{Ctx}_i]$ の中から批判作用のみを弁別する部分空間をなす。
>

### 定理 7.5（批判概念 $k_i$ の非退化実在定理）
任意の階層 $i \in \mathbb{N}$ において、批判概念 $k_i$ は少なくとも 2 つの互いに非同値な大域要素を持ち、$k_i \not\simeq \mathbf{0}$ かつ $k_i \not\simeq \mathbf{1}$ である。

**証明**：
以下の 2 つの写像 $\mathcal{K}_i^\exists, \mathcal{K}_i^+ : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]$ を定義する：

* **完全脱文脈化写像**：$\mathcal{K}_i^\exists(A \xrightarrow{p} X) := (A \xrightarrow{!_A} \mathbf{1})$（各 $X$ に対し $X' = \mathbf{1},\; u_X = !_X : X \to \mathbf{1}$）。
* **余積拡張批判写像**：$\mathcal{K}_i^+(A \xrightarrow{p} X) := (A \xrightarrow{\mathrm{inl}_X \circ p} X + \mathbf{1})$（各 $X$ に対し $X' = X + \mathbf{1},\; u_X = \mathrm{inl}_X : X \to X + \mathbf{1}$）。

両者は構成より (Cr1) および (Cr2) を満たす。(Cr3) については、$X := \mathbf{1} + \mathbf{1} : \mathcal{U}_i$（非退化性と余積の互いに素性より $X \not\simeq \mathbf{1}$）をとると：

* $\mathcal{K}_i^\exists(\mathbf{1}_{/X}) = (X \xrightarrow{!_X} \mathbf{1})$ は台対象が $X \not\simeq \mathbf{1}$ であるため $\mathbf{1}_{/\mathbf{1}} = (\mathbf{1} \xrightarrow{\mathrm{id}_{\mathbf{1}}} \mathbf{1})$ と非同値である。
* $\mathcal{K}_i^+(\mathbf{1}_{/X}) = (X \xrightarrow{\mathrm{inl}_X} X + \mathbf{1})$ は、余積の互いに素性により $\mathrm{inr}_X$ 上のファイバーが $\mathbf{0}$ であって $\mathrm{inl}_X$ が同値ではないため、$\mathbf{1}_{/(X + \mathbf{1})}$ と非同値である。

よって $\mathrm{IsCrit}_i(\mathcal{K}_i^\exists)$ および $\mathrm{IsCrit}_i(\mathcal{K}_i^+)$ が成立し、$\ulcorner \mathcal{K}_i^\exists \urcorner, \ulcorner \mathcal{K}_i^+ \urcorner : k_i$ が定まる。さらに $\mathbf{1}_{/\mathbf{1}}$ における像の文脈成分を比較すると、$\mathrm{ctx}(\mathcal{K}_i^\exists(\mathbf{1}_{/\mathbf{1}})) = \mathbf{1} \not\simeq \mathbf{1} + \mathbf{1} = \mathrm{ctx}(\mathcal{K}_i^+(\mathbf{1}_{/\mathbf{1}}))$ であるから $\ulcorner \mathcal{K}_i^\exists \urcorner \not\simeq \ulcorner \mathcal{K}_i^+ \urcorner$ となる。ゆえに $k_i \not\simeq \mathbf{0}$ かつ $k_i \not\simeq \mathbf{1}$ である。$\square$

### 定義 7.6（階層整合的批判作用族 $\mathbf{K}$）
累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ が誘導する正準埋め込みを $\tilde{j}_i : \mathbf{Ctx}_i \hookrightarrow \mathbf{Ctx}_{i+1}$ とおく。写像族 $\mathbf{K} = \{\mathcal{K}_i : \mathbf{Ctx}_i \to \mathbf{Ctx}_i\}_{i \in \mathbb{N}}$ が**階層整合的批判作用族**であるとは、すべての $i \in \mathbb{N}$ について以下を満たすことをいう：

* **(Coh1)** $\mathrm{IsCrit}_i(\mathcal{K}_i)$ が成立する（すなわち $\ulcorner \mathcal{K}_i \urcorner : k_i$）。
* **(Coh2)** $\mathcal{K}_{i+1} \circ \tilde{j}_i \simeq \tilde{j}_i \circ \mathcal{K}_i : \mathbf{Ctx}_i \to \mathbf{Ctx}_{i+1}$。

### 定理 7.7（階層整合的自己批判の非自明な成立）

1. 完全脱文脈化族 $\mathbf{K}^\exists = \{\mathcal{K}_i^\exists\}_{i \in \mathbb{N}}$ および余積拡張批判族 $\mathbf{K}^+ = \{\mathcal{K}_i^+\}_{i \in \mathbb{N}}$ は、いずれも階層整合的批判作用族をなす。
2. 任意の $i \in \mathbb{N}$ に対し、批判概念 $k_i : \mathcal{U}_{i+1}$ に対する局所終対象 $\mathbf{1}_{/k_i} := (k_i \xrightarrow{\mathrm{id}_{k_i}} k_i) : \mathbf{Ctx}_{i+1}$ に $\mathcal{K}_{i+1}^\exists$ を適用すると、
   $$\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \;=\; (k_i \xrightarrow{\,!_{k_i}\,} \mathbf{1}) \;\neq_{\mathbf{Ctx}_{i+1}}\; \mathbf{1}_{/\mathbf{1}}$$
   が成立し、かつ $\mathrm{dom}\!\left(\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i})\right) \simeq k_i$ が保存される。

**証明**：

1. 基礎公理（公理 0.1）より累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ は終対象 $\mathbf{1}$ および有限余積 $+$ を保存する。よって任意の $(A \xrightarrow{p} X) : \mathbf{Ctx}_i$ に対し $\mathcal{K}_{i+1}^\exists(\tilde{j}_i(p)) \simeq (j_i(A) \xrightarrow{!} \mathbf{1}) \simeq \tilde{j}_i(\mathcal{K}_i^\exists(p))$ および $\mathcal{K}_{i+1}^+(\tilde{j}_i(p)) \simeq (j_i(A) \xrightarrow{\mathrm{inl} \circ j_i(p)} j_i(X) + \mathbf{1}) \simeq \tilde{j}_i(\mathcal{K}_i^+(p))$ が成立し、(Coh2) を満たす。(Coh1) は定理 7.5 による。
2. 定理 7.5 より $k_i \not\simeq \mathbf{1}$ であるから、$(k_i \xrightarrow{!_{k_i}} \mathbf{1})$ の台対象 $k_i$ は $\mathbf{1}_{/\mathbf{1}}$ の台対象 $\mathbf{1}$ と非同値である。また (Cr1) より $\mathrm{dom}(\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i})) \simeq k_i$ である。$\square$

> **備考 7.7-A（基本随伴トリプルとの接続）**
> 定義 7.4 の (Cr2) により、批判概念 $k_i$ の任意の大域要素 $\ulcorner F \urcorner : k_i$ を各文脈 $X : \mathcal{U}_i$ 上のスライス繊維 $(\mathbf{Con}_\infty)_{/X}$ へ制限した成分は、第 6 章の相対的外延的批判関手 $\mathcal{K}_{u_X}^\exists = \Sigma_{u_X} : (\mathbf{Con}_\infty)_{/X} \to (\mathbf{Con}_\infty)_{/X'}$（特に $X' = \mathbf{1}$ のとき $\mathcal{K}_X^\exists = \Sigma_{!_X}$）と一致する（大域から局所への制限）。逆に、単価宇宙 $\mathcal{U}_i$ の直観主義内部論理では等号 $X \simeq X_0$ が決定可能でないため、個別の射 $f : X_0 \to Y_0$ のみから場合分けで $k_i$ の大域要素を構成することはできず、全宇宙一様構成（定理 7.5 の $\mathcal{K}_i^\exists, \mathcal{K}_i^+$）またはホモトピー余ファイバーによる余積拡張（定理 7.20(3)(b)）を要する。なお、恒等写像 $\mathrm{id}_{\mathbf{Ctx}_i}$ は (Cr3) により $k_i$ から除外されるが、広義の批判モノイド $\mathrm{CritMon}_i$ において単位元として位置づけられる。
>

> **備考 7.7-B（前提の脱絶対化と自己批判の構造的帰結）**
> 条件 (Cr1) は「批判が対象そのものを破壊・すり替えず、その前提のみを問い直すこと」を、(Cr2) は「前提文脈を別の地平へと相対化すること」を、(Cr3) は「自明視されていた前提（局所終対象 $\mathbf{1}_{/X}$）の局所終対象性を保存せず相対化すること」を表現している。定理 7.7 の自己批判は、「批判すべきである」という外部の規範的格率を前提とせず、批判概念 $k_i$ 自身の内部構造のみから帰結する。すなわち、批判作用を $k_i : \mathcal{U}_{i+1}$ として対象化すると、定理 7.5（$k_i \not\simeq \mathbf{1}$）により $k_i$ 自身が非自明な前提性を帯び、$\mathbf{Ctx}_{i+1}$ 内に局所終対象 $\mathbf{1}_{/k_i}$ が形成される。これに対し階層整合的批判作用族の上位成分 $\mathcal{K}_{i+1}^\exists$ が作用し、台対象 $k_i$ を保存しつつ局所終対象性のみを剥奪する（$\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \not\simeq \mathbf{1}_{/\mathbf{1}}$）。この構造は、理論階層における哲学関手 $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$（第9章定理9.12）と並行する非完結性の表現となっている。ただし、この累積的宇宙階層の上昇は自己言及的矛盾を回避するための型論的規律であり、実体的な存在論的階層（上位の超絶的実在など）を主張するものではない。

---

<a id="toc-heading-50"></a>
## 7.3 形式的閉包条件・規定射程の4類型と「概念」概念への相互規定

### 定義 7.8（非自明な述語的規定と関手的作用）
任意の階層 $i \in \mathbb{N}$ に対し、以下を定義する：

1. **述語的規定（Predicative Determination）**：対象 $A : \mathcal{U}_i$ と述語 $\Phi_A : \mathcal{U}_i \to \Omega$ の対 $(A, \Phi_A)$ であって、**識別非自明性**
   $$\neg\bigl(\forall X : \mathcal{U}_i.\; \Phi_A(X) = \top\bigr) \;\land\; \neg\bigl(\forall X : \mathcal{U}_i.\; \Phi_A(X) = \bot\bigr)$$
   を満たすもの。
2. **関手的作用（Functorial Action）**：対象 $A : \mathcal{U}_i$ と、$\mathcal{U}_i$-小性を保つ $(\infty, 1)$-自己関手 $\Psi_A : \mathcal{U}_i \to \mathcal{U}_i$（単なる型の写像ではなく、射および高次ホモトピーにも関手的に作用する内部自己関手）の対 $(A, \Psi_A)$ であって、**変換非自明性**
   $$\neg\bigl(\forall X : \mathcal{U}_i.\; \Psi_A(X) \simeq X\bigr)$$
   を満たすもの。

### 定義 7.9（形式的閉包条件：述語的自己充足性と関手的不動点同値性）

1. **述語的自己充足性（Predicative Self-Satisfaction）**：
   非自明な述語的規定 $(A, \Phi_A)$ が自己適用 $\Phi_A(A) = \top$ を満たすこと（すなわち $A$ 自身が外延 $E(\Phi_A) := \Sigma_{X : \mathcal{U}_i} \Phi_A(X) : \mathcal{U}_{i+1}$ の要素 $\langle A, p_A \rangle$ として出現すること）。
2. **関手的不動点同値性（Functorial Fixed-Point Equivalence）**：
   非自明な関手的作用 $(A, \Psi_A)$ が、以下の 2 条件を満たすこと：
   * **(SD1) 同値パスの存在**：同値射 $p_A : \Psi_A(A) \xrightarrow{\sim} A$ が存在すること。
   * **(SD2) 代数構造の整合性**：同値 $p_A$ が $\Psi_A$-代数 $(A, p_A)$ の構造を与え、$\Psi_A$ の関手性のもとで反復作用 $p_A^{(2)} := p_A \circ \Psi_A(p_A) : \Psi_A(\Psi_A(A)) \xrightarrow{\sim} A$ が同値として誘導されること（特に $\Psi_A$ が反射関手またはモナド $(\Psi_A, \eta, \mu)$ である場合には、代数則 $p_A \circ \eta_A \simeq \mathrm{id}_A$ および $p_A \circ \mu_A \simeq p_A \circ \Psi_A(p_A)$ を満たすこと）。

### 命題 7.10（形式的閉包条件を満たす対象の非自明な実在と相互関係）
単価宇宙 $\mathcal{U}_i$ において、述語的自己充足性および関手的不動点同値性を満たす非自明な対象が実在する（以下、非自明な $1$-型の証人 $B : \mathcal{U}_i$ として、$i \ge 1$ では単価性から直ちに得られる $\mathrm{B}\mathbb{Z}_2 := \Sigma_{X : \mathcal{U}_0} \|X \simeq (\mathbf{1} + \mathbf{1})\|_{-1} : \mathcal{U}_1 \hookrightarrow \mathcal{U}_i$ をとり、$i = 0$ では $\mathcal{U}_0$ が有限ホモトピー押し出しで閉じるもとで［第10章命題 10.6 の標準モデル等］円 $S^1 := \mathbf{1} \sqcup_{\mathbf{1}+\mathbf{1}}^{\mathbb{L}} \mathbf{1} : \mathcal{U}_0$［第3章命題 3.3 より $\pi_1^{\mathrm{int}}(S^1, b) \cong \Delta_0(\mathbb{Z}) \not\cong \mathbf{1}$］をとる）：

1. **述語的自己充足性の実例**：上記の非自明な $1$-型 $B : \mathcal{U}_i$（$\mathrm{isSet}(B) = \bot$）を含む宇宙 $\mathcal{U}_i$ において、公理 0.1 の $0$-型対象 $A := \Omega : \mathcal{U}_0 \hookrightarrow \mathcal{U}_i$ と識別述語 $\Phi_\Omega(X) := \mathrm{isSet}(X) : \mathcal{U}_i \to \Omega$ は、$\Phi_\Omega(\Omega) = \top$ かつ $\Phi_\Omega(B) = \bot$ を満たすため、非自明な述語的自己充足性を満たす。
2. **関手的不動点同値性の実例**：
   * $0$-切断反射関手 $\Psi(X) := \tau_{\le 0}(X) : \mathcal{U}_i \to \mathcal{U}_i$ は、上記の非自明な $1$-型 $B : \mathcal{U}_i$ に対して $\Psi(B) \simeq \mathbf{1} \not\simeq B$ ゆえ変換非自明性を満たす一方、任意の $0$-型対象 $A : \mathcal{U}_i$（たとえば $A = \Omega$ や $A = \mathbf{1} + \mathbf{1}$）に対しては反射単位 $\eta_A : A \xrightarrow{\sim} \tau_{\le 0}(A)$ の逆射 $p_A := \eta_A^{-1} : \tau_{\le 0}(A) \xrightarrow{\sim} A$ がモナド代数則を満たし、$(A, \tau_{\le 0}, p_A)$ は非自明な関手的不動点同値性を満たす。
   * また、$\mathbf{Con}_\infty$ 上の非自明な左完全モダリティ（Lawvere–Tierney 位相 $j$ に伴う層化反射関手 $L_j$、特に非古典的トポスにおける二重否定モダリティ $L_{\neg\neg}$）に対しても、任意の $L_j$-層対象 $A$ は $(A, L_j, \eta_A^{-1})$ として非自明な関手的不動点同値性を満たし、かつ $L_j$ は有限極限を保存する。
3. **関手的不動点同値性から述語的自己充足性への誘導**：対象 $(A, \Psi_A, p_A)$ が関手的不動点同値性を満たし、かつ変換非自明性の具体的な証人 $B : \mathcal{U}_i$（$\neg(\Psi_A(B) \simeq B)$）を伴うとき、命題切断述語 $\Phi_A(X) := \|\Psi_A(X) \simeq X\|_{-1} : \mathcal{U}_i \to \Omega$ は $\Phi_A(A) = \top$ および $\Phi_A(B) = \bot$ を満たし、$(A, \Phi_A)$ は述語的自己充足性を満たす（逆は一般には成立しない）。$\square$

### 命題 7.11（形式的閉包対象による「概念」概念 $\mathbf{C}_i$ への相互規定）
累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ により、定義 7.9 の形式的閉包条件を満たす第 $i$ 階層の対象 $A : \mathcal{U}_i$ は第 $i+1$ 宇宙において概念概念 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$ と同一階層に配置され、以下の双方向関係に入る：

1. **総体への包摂**：構造射 $a : \mathbf{1} \to \mathbf{C}_i$ により、対象 $A$ 自身が $\mathbf{C}_i$ の要素として包摂される。
2. **総体に対する作用・規定**：述語的規定 $(A, \Phi_A)$ の識別述語 $\Phi_A : \mathbf{C}_i \to \Omega$ は $\mathbf{C}_i$ そのものを直接分類し、また関手的作用が宇宙多相的な関手族 $\{\Psi_{A, k} : \mathcal{U}_k \to \mathcal{U}_k\}_{k \in \mathbb{N}}$（$\tau_{\le 0}$ や $L_j$ など）として与えられるとき、上位成分の適用 $\Psi_{A,\,i+1}(\mathbf{C}_i)$ が $\mathbf{C}_i$ そのものに対する規定作用を与える。$\square$

> **備考 7.11-A（自明化の排除と型整合性）**
> 定義 7.8 の識別非自明性および変換非自明性を課すことにより、定数真述語 $\lambda X.\,\top$ や恒等関手 $\mathrm{id}_{\mathcal{U}_i}$ による「あらゆる対象が自明に自己充足・不動点となる」崩壊が排除される。また、命題 7.11 の双方向関係は $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ による階層整合を介して成立するため、自己所属の背理を生じない。なお、定義 7.9 の 2 条件は作用形式（モード）による形式的閉包条件であり、以下の定義 7.13 で規定射程と批判吸収性に基づく概念類型から切り離して位置づける。
>

> **備考 7.11-B（形式的閉包条件と階層的相互規定）**
> 定義 7.8 の 2 モードは、対象の集合を境界づける述語的規定 $\Phi_A$ と、宇宙上の対象を変換する関手的作用 $\Psi_A$ に対応する。定義 7.9 の形式的閉包条件（述語的自己充足性 $\Phi_A(A) = \top$ および関手的不動点同値性 $p_A : \Psi_A(A) \xrightarrow{\sim} A$）は、自らの作用のもとで不動点同値性を持つ構造であり、フィヒテ的な「事行（Tathandlung）」における自己還帰的構造と緩やかな構造的類比を持つ。また命題 7.11 は、形式的閉包対象 $A : \mathcal{U}_i$ が累積埋め込み $j_i$ を介して総体 $\mathbf{C}_i : \mathcal{U}_{i+1}$ の一要素でありながら、識別述語 $\Phi_A : \mathbf{C}_i \to \Omega$（および宇宙多相的関手 $\Psi_{A, i+1}$）を通じて総体 $\mathbf{C}_i$ 自体を分類・変換する役割をも担うことを、階層整合的に定式化している。

### 命題 7.12（単価宇宙における自己同型群 $\mathrm{Aut}(A)$・分類空間 $B\mathrm{Aut}(A)$ と不動点同値空間の構造）
基礎公理（公理 0.1）の単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ において、任意の対象 $A : \mathcal{U}_i$ に対し以下が成立する：

1. **ループ空間同値と分類空間**：
   単価性公理 $(A =_{\mathcal{U}_i} B) \simeq (A \simeq B)$ を $B = A$ に適用することで、宇宙 $\mathcal{U}_i$ における点 $A$ のループ空間は $A$ の自己同型群（自己同値空間）と同値となり、$A$ の連結成分として分類空間 $B\mathrm{Aut}(A) : \mathcal{U}_{i+1}$ が定まる：
   $$\Omega(\mathcal{U}_i, A) \;:=\; (A =_{\mathcal{U}_i} A) \;\simeq\; \mathrm{Aut}(A) \;:=\; (A \simeq A), \qquad B\mathrm{Aut}(A) \;:=\; \Sigma_{X : \mathcal{U}_i}\, \|A \simeq X\|_{-1}$$
2. **一般の関手的不動点同値空間の $\mathrm{Aut}(A)$-トルソル性**：
   非自明な関手的作用 $(A, \Psi_A)$ が少なくとも 1 つの同値射 $p_A : \Psi_A(A) \xrightarrow{\sim} A$（定義 7.9(2)(SD1)）を持つとき、同値空間 $\mathrm{Equiv}(\Psi_A(A), A)$ は後合成作用 $(g, q) \mapsto g \circ q$ に関して $\mathrm{Aut}(A)$ 上の主等質空間（トルソル）をなし、$p_A$ を基点とする同値 $\mathrm{Equiv}(\Psi_A(A), A) \xrightarrow{\sim} \mathrm{Aut}(A),\; q \mapsto q \circ p_A^{-1}$ が成立する。
3. **非退化宇宙の切断次数の非有界性**：
   $\mathbf{0} \not\simeq \mathbf{1}$ より対象 $\mathbf{2} := \mathbf{1} + \mathbf{1} : \mathcal{U}_0$ は非自明な自己同型群 $\mathrm{Aut}(\mathbf{2}) \simeq \mathbb{Z}/2\mathbb{Z}$ を持ち、よって $\mathcal{U}_0$ は $0$-型ではなく少なくとも $1$-型である。さらに各階層で $B\mathrm{Aut}$ の反復構成が可能であるため（Kraus–Sattler 2015）、累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ を備えた $\mathbf{Con}_\infty$ において $\mathcal{U}_n$ は $n$-型に収まらない。

**証明**：
(1) は公理 0.1 の単価性公理を $B = A$ に適用し、連結成分を命題切断 $\|A \simeq X\|_{-1}$ で切り出すことにより直ちに従う（HoTT Book §2.10, §7.6）。(2) は、任意の同値射 $p_A : \Psi_A(A) \xrightarrow{\sim} A$ による前合成 $(-) \circ p_A^{-1} : \mathrm{Equiv}(\Psi_A(A), A) \to \mathrm{Equiv}(A, A) = \mathrm{Aut}(A)$ が逆写像 $(-) \circ p_A$ を持つ同値となることによる。(3) の第 1 文は $\mathbf{0} \not\simeq \mathbf{1}$ により $\mathbf{2} = \mathbf{1} + \mathbf{1}$ の交換写像 $\mathrm{swap} : \mathbf{2} \xrightarrow{\sim} \mathbf{2}$ が $\mathrm{id}_{\mathbf{2}}$ と非同値となることから $\Omega(\mathcal{U}_0, \mathbf{2}) \simeq \mathrm{Aut}(\mathbf{2}) \simeq \mathbb{Z}/2\mathbb{Z} \not\simeq \mathbf{1}$ が得られ、$\mathcal{U}_0$ が $0$-型でないことが従う。一般の $\mathcal{U}_n$ が $n$-型でないことは、単価宇宙階層における非自明な高次型の帰納的構成（Kraus–Sattler 2015）による。$\square$

> **備考 7.12-A（数理的限界：モナド代数則による一意化・対象依存性・極限核への準同型の向き）**
> 1. **反射的モナドにおける一意化**：命題 7.12(2) のトルソル性は (SD1) の同値空間 $\mathrm{Equiv}(\Psi_A(A), A)$ 全体に関する性質である。$\Psi_A$ が反射的モナド（$\tau_{\le 0}$ や $L_j$ 等）であり、(SD2) のモナド代数則 $p_A \circ \eta_A \simeq \mathrm{id}_A$ を併せて課す場合、同値 $\eta_A : A \xrightarrow{\sim} \Psi_A(A)$ に対し $p_A \simeq \eta_A^{-1}$ がホモトピー一意に強制され、モナド代数としての構造空間は可縮（一点）になる。
> 2. **対象依存性**：$\mathrm{Aut}(A)$ が非自明であることは対象 $A$ の構造に依存し、終対象 $\mathbf{1}$ や任意の $(-1)$-型に対しては $\mathrm{Aut}(A) \simeq \mathbf{1}$ となる。
> 3. **極限核 $k_{\mathrm{lim}}$ における対称性の向き**：第 7.4 節の極限核 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha$ については、図式 $\mathcal{A} : I \to \mathcal{U}_i$ の自然自己同値群 $\mathrm{Aut}_{\mathrm{Fun}(I, \mathcal{U}_i)}(\mathcal{A})$ から $\mathrm{Aut}(k_{\mathrm{lim}})$ への正準準同型が極限の関手性により誘導される。逆に、任意の $\sigma \in \mathrm{Aut}(k_{\mathrm{lim}})$ が各成分の $\mathrm{Aut}(A_\alpha)$ へ降下するとは限らない（例えば $A_1 = A_2 = \mathbf{2}$ の直積 $k_{\mathrm{lim}} = \mathbf{2} \times \mathbf{2}$ では $\mathrm{Aut}(k_{\mathrm{lim}}) \simeq S_4$ であり、射影を保存する図式自己同値群 $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ より真に大きい）。
>

> **備考 7.12-B（概念の内部対称性 $\mathrm{Aut}(A)$ と高次トポス選択の必然性）**
> 命題 7.12(1) は、単価宇宙において概念 $A$ の自己同一性（$A =_{\mathcal{U}_i} A$）が単一の静止点にとどまらず、構造を保存する内部変換・言い換えの対称性群 $\mathrm{Aut}(A)$ を内包することに対応する。一般の関手的作用のもとでは自己還帰同値 $p_A : \Psi_A(A) \xrightarrow{\sim} A$ の選び方にもこの対称性群が作用し（命題 7.12(2)）、一方で反射的モナドのような厳格な正規化則のもとでは一意に定まる（備考 7.12-A(1)）。さらに命題 7.12(3) は、累積的単価宇宙階層を要請する限りいかなる有限の $n$-トポスでも切断次数が収まらないことを示しており、表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ が標的空間として $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ を選択する数理的根拠を与えている。

### 定義 7.13（否定不可能性・レベル $i$ 批判吸収性・規定射程による4類型）
基礎公理（公理 0.1）のもとで、任意の階層 $i \in \mathbb{N}$ に対し、前提文脈 $X : \mathcal{U}_i$ を固定したスライス $(\mathbf{Con}_\infty)_{/X}$ 内の命題補元としての**内部否定** $\neg_X(\varphi) := (\varphi \Rightarrow \bot_X)$（$\varphi : X \to \Omega$）と、前提文脈 $X$ 自体を解体・相対化する**批判作用**（定義 7.4 の批判概念 $k_i : \mathcal{U}_{i+1}$ および外延的批判関手 $\mathcal{K}_X^\exists := \Sigma_{!_X}$）を区別し、以下の 4 つの構造条件を定める：

1. **対象レベル否定可能性（否定的外延の非空性）**：
   識別非自明な述語的規定 $(A, \Phi_A)$ に対し、否定述語 $\Phi_{\neg A}(Y) := \neg\Phi_A(Y) : \mathcal{U}_i \to \Omega$ の外延を $E(\Phi_{\neg A}) := \Sigma_{Y : \mathcal{U}_i}\neg\Phi_A(Y) : \mathcal{U}_{i+1}$ とおく。$E(\Phi_{\neg A}) \not\simeq \mathbf{0}$（すなわち $\neg\Phi_A(B)$ を満たす反事例 $B : \mathcal{U}_i$ が存在すること）を**対象レベル否定可能性**という。
2. **スライス内否定不可能性**：
   非自明な前提基底 $X_A : \mathcal{U}_i$（$X_A \not\simeq \mathbf{1}$）上のスライス $(\mathbf{Con}_\infty)_{/X_A}$ における対象 $\pi_A : \widetilde{A} \to X_A$（特に局所終対象 $\mathbf{1}_{/X_A}$ やスライス内閉包対象）について、その $(-1)$-切断像として定まる局所命題 $\varphi_A : X_A \to \Omega, \; \varphi_A(x) := \|\mathrm{fib}_{\pi_A}(x)\|_{-1}$ が $\varphi_A = \top_{X_A}$（すなわち有効全射であり、ゆえに $\neg_{X_A}\varphi_A = \bot_{X_A}$）を満たすこと。
3. **レベル $i$ 批判吸収性（レベル $i$ 批判不可能性）**：
   識別非自明な対象レベル述語 $\Phi_A : \mathcal{U}_i \to \Omega$ に加え、第 $i$ 階層の作用空間上の吸収述語 $\widetilde{\Phi}_A : [\mathbf{Ctx}_i, \mathbf{Ctx}_i] \to \Omega$（その外延を $E_{\mathrm{act}}(\widetilde{\Phi}_A) := \Sigma_{F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]}\widetilde{\Phi}_A(F) : \mathcal{U}_{i+1}$ とおく）を備え、第 $i$ 階層の批判概念 $k_i : \mathcal{U}_{i+1}$ から $E_{\mathrm{act}}(\widetilde{\Phi}_A)$ への**モノ射（$(-1)$-切断射／埋め込み）である批判吸収射**
   $$\kappa_A \;:\; k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$$
   （典型的には $\forall F : [\mathbf{Ctx}_i, \mathbf{Ctx}_i].\; \mathrm{IsCrit}_i(F) \to \widetilde{\Phi}_A(F)$ が誘導する部分型包含）が存在すること。このとき $k_i$ 全体が区別を保ったまま $E_{\mathrm{act}}(\widetilde{\Phi}_A)$ 上の文脈付き対象 $(k_i \xrightarrow{\kappa_A} E_{\mathrm{act}}(\widetilde{\Phi}_A)) : \mathbf{Ctx}_{i+1}$ として回収される（注：$\kappa_A$ をモノ射とすることで定数射による自明化を排除し、かつ終域を同階層 $\mathcal{U}_{i+1}$ の $E_{\mathrm{act}}(\widetilde{\Phi}_A)$ に配置することで Cantor 制約による空類型化を回避する。実際 $\widetilde{\Phi}_A := \mathrm{IsCrit}_i$ をとれば非空性が保証される）。
4. **全域的規定性（宇宙多相的閉包）**：
   対象 $A : \mathcal{U}_i$ が、すべての階層 $m \in \mathbb{N}$ 上で変換非自明に作用する宇宙多相的自己関手族 $\{\Psi_{A, m} : \mathcal{U}_m \to \mathcal{U}_m\}_{m \in \mathbb{N}}$（各 $X : \mathcal{U}_m$ に構造射 $X \to \Psi_{A, m}(X)$ 等を伴う反射的モダリティ等）に関して関手的不動点同値 $p_A : \Psi_{A, i}(A) \xrightarrow{\sim} A$（定義 7.9(2)）を備え、$\mathbf{C}_i : \mathcal{U}_{i+1}$ および $k_i : \mathcal{U}_{i+1}$ を含む全対象へ $\Psi_{A, i+1}$ として全域的に作用すること。

上記 (1)〜(4) の否定不可能性・批判吸収性・規定射程の組合せに応じて、概念対象を以下の **4 類型** に分類する：

* **類型 1（非自己規定的概念／経験的・条件付き正当性）**：非自明な外部文脈 $X \not\simeq \mathbf{1}$ 上の対象 $(A \xrightarrow{p} X) : \mathbf{Ctx}_i$ であって、スライス内否定不可能性も批判吸収射 $\kappa_A$ も持たず、対象レベル否定 $\neg_X$ および前提解体 $\mathcal{K}_X^\exists$ の双方に開かれているもの。
* **類型 2（批判規定的概念／免疫化的正当性）**：識別非自明な述語的規定 $(A, \Phi_A)$ が対象レベル否定可能性（$E(\Phi_{\neg A}) \not\simeq \mathbf{0}$）を保持しつつ、作用空間上の吸収述語 $\widetilde{\Phi}_A : [\mathbf{Ctx}_i, \mathbf{Ctx}_i] \to \Omega$ とモノ射であるレベル $i$ 批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$ を備え、全域的規定性を持たないもの。
* **類型 3（領域限定的自己規定的概念／公理的・領域閉包的正当性）**：非自明な前提基底 $X_A \not\simeq \mathbf{1}$ 上のスライス $(\mathbf{Con}_\infty)_{/X_A}$ 内で閉包しスライス内否定不可能性を満たすが、批判吸収射 $\kappa_A$ および全域的規定性を持たないもの。
* **類型 4（全規定的自己規定的概念／構造的自己定立正当性）**：形式的閉包条件（定義 7.9）と全域的規定性（上記 (4)）を備え、累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ を介して概念総体 $\mathbf{C}_i$ および批判概念 $k_i$ の双方に全域的に作用するもの。

### 命題 7.14（類型 2［批判規定的概念］のレベル $i$ 批判吸収性と $\mathrm{IsCrit}_i$ からの排除）
任意の類型 2 の対象 $(A, \Phi_A, \widetilde{\Phi}_A, \kappa_A)$ に対し、以下が成立する：

1. **レベル $i$ 批判の忠実回収**：任意のレベル $i$ 批判作用 $F : k_i$ はモノ射 $\kappa_A$ により $\kappa_A(F) = \langle G_F, q_F \rangle : E_{\mathrm{act}}(\widetilde{\Phi}_A)$ へ単射的に写像され、$\widetilde{\Phi}_A(G_F) = \top$ が成立する。すなわち、レベル $i$ の批判空間 $k_i$ 全体が定数射に退化することなく $E_{\mathrm{act}}(\widetilde{\Phi}_A)$ 上の文脈付き対象 $(k_i \xrightarrow{\kappa_A} E_{\mathrm{act}}(\widetilde{\Phi}_A)) : \mathbf{Ctx}_{i+1}$ へと吸収される。
2. **定数吸収作用の $\mathrm{IsCrit}_i$ からの排除**：非自明な固定文脈 $X_A : \mathcal{U}_i$（$X_A \not\simeq \mathbf{1}$）に対し、すべての文脈付き対象 $(B \xrightarrow{p} X) : \mathbf{Ctx}_i$ を $X_A$ の局所終対象へ強制回収する定数吸収写像 $F_{X_A} : [\mathbf{Ctx}_i, \mathbf{Ctx}_i],\; F_{X_A}(B \xrightarrow{p} X) := \mathbf{1}_{/X_A} = (X_A \xrightarrow{\mathrm{id}_{X_A}} X_A)$ は、定義 7.4 の条件 (Cr1)・(Cr2)・(Cr3) のすべてを満たさず、$\neg\mathrm{IsCrit}_i(F_{X_A})$ が成立する（したがって批判概念 $k_i$ に属さない）。

**証明**：

1. 定義 7.13(3) よりモノ射 $\kappa_A : k_i \rightarrowtail \Sigma_{G : [\mathbf{Ctx}_i, \mathbf{Ctx}_i]}\widetilde{\Phi}_A(G)$ が与えられるため、任意の $F : k_i$ に対し $\mathrm{pr}_2(\kappa_A(F)) : \widetilde{\Phi}_A(\mathrm{pr}_1(\kappa_A(F)))$ が成立し、対 $(k_i \xrightarrow{\kappa_A} E_{\mathrm{act}}(\widetilde{\Phi}_A))$ は $\mathbf{Ctx}_{i+1}$ の要素をなす。
2. $X_A \not\simeq \mathbf{1}$ より、$(\mathbf{1} \xrightarrow{\mathrm{id}_{\mathbf{1}}} \mathbf{1}) : \mathbf{Ctx}_i$ に対して $\mathrm{dom}(F_{X_A}(\mathbf{1}_{/\mathbf{1}})) = X_A \not\simeq \mathbf{1}$ となるため (Cr1) および (Cr2) に反する。さらに、任意の $X : \mathcal{U}_i$ に対し $F_{X_A}(\mathbf{1}_{/X}) = \mathbf{1}_{/X_A} = \mathbf{1}_{/\mathrm{ctx}(F_{X_A}(\mathbf{1}_{/X}))}$ が成立するため、局所終対象が非保存となる文脈 $X \not\simeq \mathbf{1}$ が存在せず (Cr3) にも反する。ゆえに $\neg\mathrm{IsCrit}_i(F_{X_A})$ である。$\square$

### 命題 7.15（類型 2 に対する3段階メタ批判手続き：閉鎖回路の露出と階層上昇による脱絶対化）
任意の類型 2 の対象 $(A, \Phi_A, \widetilde{\Phi}_A, \kappa_A)$（識別非自明な $\Phi_A : \mathcal{U}_i \to \Omega$、否定的外延の証人 $\langle B, r_B \rangle : E(\Phi_{\neg A})$、およびモノ射である批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$）に対し、以下の 3 段階が成立する：

1. **反照的帰属分岐**：$A$ 自身への評価 $\Phi_A(A) : \Omega$ に対し、直観主義内部論理において $\neg\neg(\Phi_A(A) \lor \neg\Phi_A(A))$ が成り立つ。$\Phi_A(A) = \top$ であれば $A$ 自身が外延 $E(\Phi_A)$ へ包摂され、$\neg\Phi_A(A)$ であれば $A \in E(\Phi_{\neg A})$ として $A$ を例外扱いする境界条件が露出する。
2. **否定的外延からの整合性制約**：証人 $\langle B, r_B \rangle : E(\Phi_{\neg A})$（$\neg\Phi_A(B)$）が存在するため、吸収条件を $B$ へ拡張して $\Phi_A(B) = \top$ を課せば $\bot$ が導かれ、また全対象 $Y : \mathcal{U}_i$ へ $\Phi_A(Y) = \top$ を課せば定義 7.8(1) の識別非自明性に矛盾する。したがって $E(\Phi_{\neg A})$ は $E(\Phi_A)$ の内部に回収されない。
3. **宇宙階層上昇による脱絶対化**：批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$ が定める第 $i+1$ 階層の文脈付き対象 $(k_i \xrightarrow{\kappa_A} E_{\mathrm{act}}(\widetilde{\Phi}_A)) : \mathbf{Ctx}_{i+1}$ および $\mathbf{1}_{/E_{\mathrm{act}}(\widetilde{\Phi}_A)} : \mathbf{Ctx}_{i+1}$ に、第 $i+1$ 階層の完全脱文脈化写像 $\mathcal{K}_{i+1}^\exists : [\mathbf{Ctx}_{i+1}, \mathbf{Ctx}_{i+1}]$（定理 7.7）を適用すると、
   $$\mathcal{K}_{i+1}^\exists(k_i \xrightarrow{\kappa_A} E_{\mathrm{act}}(\widetilde{\Phi}_A)) \;=\; (k_i \xrightarrow{\,!_{k_i}\,} \mathbf{1}), \qquad \mathcal{K}_{i+1}^\exists(\mathbf{1}_{/E_{\mathrm{act}}(\widetilde{\Phi}_A)}) \;=\; (E_{\mathrm{act}}(\widetilde{\Phi}_A) \xrightarrow{\,!_{E_{\mathrm{act}}(\widetilde{\Phi}_A)}\,} \mathbf{1})$$
   が成立する。ここで $k_i \not\simeq \mathbf{1}$（定理 7.5）かつ $\kappa_A$ はモノ射ゆえ $E_{\mathrm{act}}(\widetilde{\Phi}_A) \not\simeq \mathbf{1}$ が自動的に従い、$\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/E_{\mathrm{act}}(\widetilde{\Phi}_A)}) \neq_{\mathbf{Ctx}_{i+1}} \mathbf{1}_{/\mathbf{1}}$ となって吸収外延 $E_{\mathrm{act}}(\widetilde{\Phi}_A)$ の局所終対象性が剥奪される。また $\kappa_A$ の始域は $k_i : \mathcal{U}_{i+1}$ であるため、上位階層の批判要素 $\ulcorner \mathcal{K}_{i+1}^\exists \urcorner : k_{i+1} : \mathcal{U}_{i+2}$ は $\kappa_A$ の定義域に属さない。

**証明**：
(1) は直観主義命題論理の恒真式 $\neg\neg(P \lor \neg P)$ による。(2) は仮定 $r_B : \neg\Phi_A(B)$ および定義 7.8(1) から直ちに従う。(3) は定理 7.5・定理 7.7 の $\mathcal{K}_{i+1}^\exists$ の定義より $\mathcal{K}_{i+1}^\exists(D \xrightarrow{q} W) = (D \xrightarrow{!_D} \mathbf{1})$ である。もし $E_{\mathrm{act}}(\widetilde{\Phi}_A) \simeq \mathbf{1}$ ならば、モノ射 $\kappa_A : k_i \rightarrowtail \mathbf{1}$ より $k_i$ は $(-1)$-切断型となり、少なくとも 2 つの非同値要素 $\ulcorner \mathcal{K}_i^\exists \urcorner \not\simeq \ulcorner \mathcal{K}_i^+ \urcorner$ を持つ定理 7.5 に反する。ゆえに $E_{\mathrm{act}}(\widetilde{\Phi}_A) \not\simeq \mathbf{1}$ であり、台対象の非同値性から $(E_{\mathrm{act}}(\widetilde{\Phi}_A) \xrightarrow{!} \mathbf{1}) \neq_{\mathbf{Ctx}_{i+1}} \mathbf{1}_{/\mathbf{1}}$ が従う。型階層の分離は公理 0.1 の累積的単価宇宙階層 $\{\mathcal{U}_i\}$ による。$\square$

### 命題 7.16（類型 3［領域限定的自己規定的概念］に対する前提解体と仮言的必然性への還元）
任意の類型 3 の対象 $\pi_A : \widetilde{A} \to X_A$（非自明な前提基底 $X_A : \mathcal{U}_i$, $X_A \not\simeq \mathbf{1}$ 上のスライス $(\mathbf{Con}_\infty)_{/X_A}$ においてスライス内否定不可能性を満たす対象）に対し、以下が成立する：

1. **前提解体関手による脱絶対化**：外延的批判関手 $\mathcal{K}_{X_A}^\exists := \Sigma_{!_{X_A}} : (\mathbf{Con}_\infty)_{/X_A} \to \mathbf{Con}_\infty$ を適用すると、
   $$\mathcal{K}_{X_A}^\exists(\mathbf{1}_{/X_A}) \;\simeq\; X_A \;\not\simeq\; \mathbf{1}, \qquad \mathcal{K}_{X_A}^\exists(\pi_A) \;\simeq\; \widetilde{A} \;\simeq\; \Sigma_{x : X_A}\mathrm{fib}_{\pi_A}(x)$$
   が成立し、スライス $(\mathbf{Con}_\infty)_{/X_A}$ の局所終対象 $\mathbf{1}_{/X_A}$ の文脈非依存性（大域的終対象性）が相対化される。
2. **仮言的必然性への抽出**：スライス内での大域切断 $s : \mathbf{1}_{/X_A} \to \pi_A$（すなわち切断空間 $\Gamma_{X_A}(\pi_A) \simeq \Pi_{x:X_A}\mathrm{fib}_{\pi_A}(x)$ の要素）は、忘却関手 $\Sigma_{!_{X_A}}$ を介して全体宇宙 $\mathbf{Con}_\infty$ における基底 $X_A$ を前件とする条件付き射 $s : X_A \to \widetilde{A}$（$\pi_A \circ s \simeq \mathrm{id}_{X_A}$ を満たす）へと対応づけられる。
3. **代替基底との対照**：$X_A \not\simeq X'_A$ を満たす別の前提基底 $X'_A : \mathcal{U}_i$（たとえば第 3 章命題 3.10 の Cantor 制約と命題 7.2(3) より常に $X'_A := \Omega^{X_A} : \mathcal{U}_i$ が $X'_A \not\simeq X_A$ を満たす）が存在し、スライス $(\mathbf{Con}_\infty)_{/X_A}$ 内の閉包構造は $X_A$ 選択の仮言的帰結として相対化される。

**証明**：
(1) は定理 0.2(1) の基本随伴 $\Sigma_{!_{X_A}} \dashv !_{X_A}^*$ および $X_A \not\simeq \mathbf{1}$ より直ちに従う。(2) はスライス $(\mathbf{Con}_\infty)_{/X_A}$ における射空間 $\mathrm{Map}_{(\mathbf{Con}_\infty)_{/X_A}}(\mathbf{1}_{/X_A}, \pi_A)$ が、忘却関手 $\Sigma_{!_{X_A}}$ の誘導する後合成写像 $(\pi_A)_* : \mathrm{Map}_{\mathbf{Con}_\infty}(X_A, \widetilde{A}) \to \mathrm{Map}_{\mathbf{Con}_\infty}(X_A, X_A)$ の $\mathrm{id}_{X_A}$ 上のホモトピーファイバー（切断空間 $\Gamma_{X_A}(\pi_A) \simeq \Pi_{x:X_A}\mathrm{fib}_{\pi_A}(x)$）に同値であることから直ちに従う。(3) は命題 7.2(3) より $\Omega^{X_A} : \mathcal{U}_i$ であり、第 3 章命題 3.10（Cantor 制約）により全射 $X_A \twoheadrightarrow \Omega^{X_A}$ が存在しないため $X_A \not\simeq \Omega^{X_A}$ が常に成立することによる。$\square$

### 表 7.1：規定射程と正当性の4類型総括比較

| 類型 | 概念クラス | 形式的構造 | 対象レベル否定不可能性（$\neg$） | レベル $i$ 批判吸収性（$\kappa_A$）または全域作用（$\Psi_{A, i+1}$） | 批判手続きと帰結 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **類型 1** | 非自己規定的概念<br>（経験的・条件付き正当性） | 外部文脈 $X \not\simeq \mathbf{1}$ 上の対象 $(A \xrightarrow{p} X) : \mathbf{Ctx}_i$ | ×（否定可能） | ×（批判可能） | 内部否定 $\neg_X$ および $\mathcal{K}_X^\exists$ による前提相対化 |
| **類型 2** | 批判規定的概念<br>（免疫化的正当性） | 識別非自明な $(A, \Phi_A)$（$E(\Phi_{\neg A}) \not\simeq \mathbf{0}$）＋モノ射である批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$ | ×（否定可能：$E(\Phi_{\neg A}) \not\simeq \mathbf{0}$） | ○（$\kappa_A$ によりレベル $i$ で $k_i$ を忠実回収） | 3段階メタ批判手続き（命題 7.15）による階層上昇 $\mathcal{K}_{i+1}^\exists$ での脱絶対化 |
| **類型 3** | 領域限定的自己規定的概念<br>（公理的・領域閉包的正当性） | 非自明基底 $X_A \not\simeq \mathbf{1}$ 上のスライス $(\mathbf{Con}_\infty)_{/X_A}$ での閉包 | ○（スライス $(\mathbf{Con}_\infty)_{/X_A}$ 内で否定不可能） | ×（批判可能） | 前提解体関手 $\mathcal{K}_{X_A}^\exists$（命題 7.16）による仮言的必然性への還元 |
| **類型 4** | 全規定的自己規定的概念<br>（構造的自己定立正当性） | 形式的閉包（定義 7.9）＋宇宙多相的全域的規定性 $\{\Psi_{A, m}\}$ | ○（全域的規定構造を前提化） | △（$\kappa_A$ ではなく全域作用 $\Psi_{A, i+1}$ が $\mathbf{C}_i, k_i$ へ作用） | 宇宙内部の極限核 $k_{\mathrm{lim}}$（定理 7.19）を構成するが、$\mathcal{K}_i^\exists, \mathcal{K}_{i+1}^\exists$ による脱絶対化と Pro-境界対象 $\mathrm{Verity}$ の未達性（命題 7.22）の制約下に留まる |

> **備考 7.16-A（(Cr3) の不可欠性および類型 4 の構造的限界）**
> 1. 定義 7.4 の条件 (Cr3)（局所終対象の非保存性）は、恒等写像 $\mathrm{id}_{\mathbf{Ctx}_i}$ および命題 7.14(2) の定数吸収写像 $F_{X_A}$ を批判概念 $k_i$ から排除するために不可欠である。また (Cr3) は類型 4 の対象や極限核 $k_{\mathrm{lim}}$・批判概念 $k_i$ とも整合し、定理 7.7(2) および定理 7.20(2) が示す通り $\mathcal{K}_i^\exists(\mathbf{1}_{/k_{\mathrm{lim}}}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ および $\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が成立する。
> 2. 類型 4（全規定的自己規定的概念）の対象およびその極限核 $k_{\mathrm{lim}}$ は、単価宇宙階層 $\{\mathcal{U}_i\}$ の内部に実在する構造であって、上位階層からの批判作用 $\mathcal{K}_{i+1}^\exists$ に常に晒されるとともに、外部の Pro-完備化境界対象 $\mathrm{Verity} \in \partial\mathbf{Th}$ とは分離される（命題 7.22）。したがって、類型 4 の構造的閉包性は $\mathbf{Con}_\infty$ 内部の形式的性質にとどまり、文脈非依存の固定的な実体性を意味しない。
>

> **備考 7.16-B（正当性の 4 類型・哲学概念 $\mathbf{Ph}_i$・個別文脈的正当化 $\to_X$ との相違およびカノン的留保）**
> 1. **正当性の 4 類型とカノン的留保**：定義 7.13〜命題 7.16 の 4 類型は、対象レベルの否定とメタレベルの前提解体（批判）の分離に基づき、経験的・仮説演繹的な条件付き正当性（類型 1）、向けられた批判を自己の述語へ回収する反自己反定立的な免疫化構造（類型 2：批判規定的概念）、特定の公理系や根本規範の内部で閉じる領域限定的自己規定（類型 3）、および概念総体 $\mathbf{C}_i$ の成立条件に全域的に作用する自己定立構造（類型 4：全規定的自己規定的概念）を切り分ける。哲学そのものを対象化した概念（概念論的呼称として哲学概念 $\mathbf{Ph}_i$）も、批判を引き受けつつ自己批判に晒され続ける構造として類型 4 に位置づけられる。ただし備考 7.16-A(2) が示す通り、類型 4 に属する諸概念（「存在」「認識」「言語」「論理」等）が理論構成の核となることは $\mathbf{Con}_\infty$ 内部の概念論的・構造的性質に基づくにとどまり、存在論的転回・認識論的転回・言語論的転回のようにそれらを無条件の絶対的実体として特権化することを正当化するものではない。
> 2. **個別文脈での正当化（$\to_X$）、最広文脈（$1_{\mathbf{Con}}$ / $W = \mathbf{1}_{\mathrm{Cat}}$）、および哲学における正当性の相違**：個別諸学や日常推論における文脈 $X$ 内の正当化射 $A \to_X B$（第 2 章定義 2.6）は、自明化された局所終対象 $\mathbf{1}_{/X}$ を土台として有限に完了し得る（切断 $s: \mathbf{1}_{/X} \to_X A$ の獲得）条件付き・相対的な導出（類型 1・類型 3）であり、前提 $X$ の選択に応じて複数並立し得る。一方、外延的批判関手 $\mathcal{K}_X^\exists$ により最広の空文脈 $1_{\mathbf{Con}}$ へ移行すると前提は $X \not\simeq 1_{\mathbf{Con}}$ へと相対化され、また無規定な所与としての起点 $W = \mathbf{1}_{\mathrm{Cat}}$（第 2 章命題 2.17–2.18）は単一の理論や正当化規則を強制しない。これに対し、**哲学における正当性**は、個別諸学の局所的妥当性とは一線を画し、終余代数 $\mathrm{Verity} \in \partial\mathbf{Th}$ の普遍的一意性（第 9 章定理 9.11）への志向のもとで大域的・一意必然的な妥当性を要請する。ただし、その一意必然性は特定の第一原理や類型 4 の自己規定的概念を実体的に絶対化する力ではなく、(i) $\mathcal{K}_X^\exists$ による前提そのものの脱絶対化・相対化、(ii) 類型 4 の形式的閉包からすら実体的絶対性を剥奪し上位階層の批判作用 $\mathcal{K}_{i+1}^\exists$ に開き続ける階層整合的自己批判（定理 7.7）、および (iii) 第 9 章の哲学関手 $\mathrm{Philo}$ の反復による到達不能な極限理念 $\mathrm{Verity}$ への非完結的漸近運動、という 3 重の批判的必然性として作動する（その極限的帰結については第 12 章系 12.5・備考 12.5-B を参照）。
> 3. **パースの「無限の記号過程」と「ヘルメス的漂流（過剰解釈）」の構造的分離**：表面上いずれも記号・解釈項の無限連鎖として現れるパース（Peirce 1931–1958）の無限の記号過程（Unlimited Semiosis）と、エーコ（Eco 1990, 1992）が陰謀論的・過剰解釈的思考として批判した「ヘルメス的漂流（Hermetic Drift）」は、本体系の類型分離によって厳密に区別される。
>    * **パース的記号過程（文脈整合的・可謬的探索）**：特定主題文脈 $X$ 上のスライス整合性および実質的非両立性（$H \times_X E \cong 0_X$）に基づく反証・改訂（第 11 章定理 11.4 の DEL/AGM 更新）に服しつつ、理論更新軌道 $\mathrm{Orb}(\mathbb{T}_0)$（第 6 章定理 6.15・第 9 章定理 9.12）として極限へ開かれ、実践的には解釈共同体における相互承認の最大不動点である共通知識終余代数 $\mathrm{CK}_{\mathcal{I}}(A) = \nu F_A^{\mathrm{CK}}$（第 11 章定理 11.5）および局所文脈内の条件付き正当化（切断の獲得）として一時的に定着し得る構造に対応する。なお、記号の外部から「こうではない」と抵抗するパースの**動的対象（Dynamic Object）**はトポス内部の単一対象ではなく、(i) 公理 0.1 の非退化性 $\mathbf{0} \not\simeq \mathbf{1}$ と実質的非両立性、(ii) 体系外部に保存される無規定起点 $W = \mathbf{1}_{\mathrm{Cat}}$（第 2 章定義 2.16・第 6 章備考 6.12-A）、および (iii) 対角線制約・不可能性境界（第 3 章命題 3.10・第 10 章定理 10.1・第 12 章系 12.5）という 3 契機に分節して対応づけられる。
>    * **ヘルメス的漂流（過剰解釈の 2 つの数理的病理）と命題 7.15 による解体**：これに対しヘルメス的漂流は、(a) 文脈スライス制約を破棄して任意の表層的類似連鎖（$d(A, B) < \infty$）を左随伴 $(\tau_{<\infty})_*$（第 4 章命題 4.2・備考 4.2-B）のように無差別に到達可能な前順序関係へ潰す（対称的類似度のもとでは同値類へ潰す）非関連的横滑り（実質的非両立性の崩壊）と、(b) 向けられた批判・反証をすべて自己の内部述語（「隠蔽の証拠」）へ回収する**類型 2（批判規定的概念／免疫化的正当性：定義 7.13(3)・命題 7.14）**の閉鎖的固定化（極限的には $\mathrm{IsCrit}_i$ から排除される定数吸収写像 $F_{X_A}$［命題 7.14(2)］への退化）の複合として診断される。類型 4 に位置づく哲学概念 $\mathbf{Ph}_i$ が上位階層の批判作用 $\mathcal{K}_{i+1}^\exists$ に開かれているのとは対照的に、ヘルメス的漂流はレベル $i$ 批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$ の閉鎖回路に閉じこもる。命題 7.15 の **3 段階メタ批判手続き**（反照的帰属分岐・否定的外延 $E(\Phi_{\neg A})$ からの整合性制約・上位階層 $\mathcal{K}_{i+1}^\exists$ による脱絶対化）は、この閉鎖的免疫化回路を階層上昇によって外部から解体する形式的手続きを与える。

---

<a id="toc-heading-51"></a>
## 7.4 自己規定的対象族の極限 $k_{\mathrm{lim}}$ と批判概念 $k_i$ の3者関係

### 補題 7.17（Lawvere の対偶による概念概念の非自己指数性）
任意の階層 $i \in \mathbb{N}$ において、概念概念 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$ から全自己作用空間 $[\mathbf{C}_i, \mathbf{C}_i] : \mathcal{U}_{i+1}$ への点全射は存在しない。特に、
$$\mathbf{C}_i \;\not\simeq\; [\mathbf{C}_i, \mathbf{C}_i]$$
が成立する。

**証明**：
否定自己写像 $N : \mathcal{U}_i \to \mathcal{U}_i,\; N(X) := (X \to \mathbf{0})$ を考える。$N$ が不動点を持つ、すなわちある $A : \mathcal{U}_i$ に対して同値 $e : A \xrightarrow{\sim} (A \to \mathbf{0})$ が存在すると仮定する。このとき対角射 $f : A \to \mathbf{0}$ を $f(a) := e(a)(a)$ と定義すると、$a_0 := e^{-1}(f) : A$ に対して $f(a_0) : \mathbf{0}$ が得られ、大域要素 $\mathbf{1} \to \mathbf{0}$ の存在から非退化性 $\mathbf{0} \not\simeq \mathbf{1}$ に矛盾する。よって $N$ は不動点を持たない。一方、点全射 $s : \mathbf{C}_i \twoheadrightarrow [\mathbf{C}_i, \mathbf{C}_i]$ が存在すれば、Lawvere 不動点定理（対角射 $d(X) := s(X)(X)$ に対し $N \circ d$ の表現元 $A_0 : \mathbf{C}_i$ が命題的に存在し、$d(A_0) \simeq N(d(A_0))$ を与える）により $\mathbf{0}$ の有居が導かれ矛盾する。ゆえに点全射は存在せず、$\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ である。$\square$

> **備考 7.17-A（型分離の原則と双対ペアリング構造）**
> 補題 7.17 の非同値性 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ は、線形代数において追加の内積構造を仮定しない限りベクトル空間 $V$（静的な点の空間）と双対空間 $V^*$（動的な線形汎関数の空間）が正準同型にならない（$V \not\cong V^*$）まま評価ペアリング $\langle \varphi, v \rangle := \varphi(v)$ を介して双対関係をなす構造と同型の**型分離の原則**を、$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の宇宙階層上で与えている。すなわち、対象総体 $\mathbf{C}_i$ と作用空間 $[\mathbf{C}_i, \mathbf{C}_i]$ を単一の型へ癒着させるのではなく、異なる型として分離した上で評価射 $\mathrm{ev}$ および規定プロファイル対 $(y_X, z_X)$（定義 7.1(3)(St1)）による双対ペアリングとして保持することが、矛盾を排しつつ静性（対象・受容）と動性（作用・規定）の緊張関係を維持するための数理的基盤となる（横断的総括は第 12 章命題 12.3 を参照）。

> **備考 7.17-B（無型自己適用 $V \cong V^V$ の回避と累積的宇宙階層による型分離）**
> 補題 7.17 の非自己指数性 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ は、自己言及的構造を単一平面上の無型自己適用（自己指数同型 $V \cong V^V$）によって収容する路線を採らず、対象総体 $\mathbf{C}_i$ と作用空間 $[\mathbf{C}_i, \mathbf{C}_i]$ の型分離および累積的単価宇宙階層 $\{\mathcal{U}_i\}$（公理 0.1）によって処理するという本体系の設計分岐を明示している。これにより、個別概念 $X : \mathcal{U}_i$ の外延的本質 $\Omega^{\Omega^X}$ の水平閉包性（第3章定理3.12）と、総体対象化・批判概念 $k_i : \mathcal{U}_{i+1}$ の垂直階層分離および階層整合的自己批判（定理7.7(2)）が、外部の特殊な計算論的装置を導入することなく単一のトポス $\mathbf{Con}_\infty$ 内部で無矛盾に両立する（第10章定理10.4・第12章備考12.3-A）。

### 定義 7.18（有限自己規定的図式）
有限圏（あるいは $\kappa_i^{\mathrm{univ}}$-小圏）$I$ を添字圏とする図式 $\mathcal{A} : I \to \mathcal{U}_i$（$\alpha \mapsto A_\alpha$、射 $u : \alpha \to \beta$ に $f_u : A_\alpha \to A_\beta$）が、共通の非自明な $\mathcal{U}_i$-小性保存 $(\infty, 1)$-自己関手 $\Psi : \mathcal{U}_i \to \mathcal{U}_i$ に関する**自己規定的図式**であるとは、$\mathcal{A}$ が $\Psi$-代数の $(\infty, 1)$-圏への図式 $\widetilde{\mathcal{A}} \in \mathrm{Fun}(I, \mathrm{Alg}_\Psi(\mathcal{U}_i))$ へ持ち上げられており、各頂点 $\alpha \in I$ の構造射 $p_\alpha : \Psi(A_\alpha) \xrightarrow{\sim} A_\alpha$ が同値射であることをいう（1-射レベルではすべての遷移射 $f_u : A_\alpha \to A_\beta$ が $\Psi$-代数準同型 $f_u \circ p_\alpha \simeq p_\beta \circ \Psi(f_u)$ となる；なお $\Psi$ が反射的モダリティ $L_j, \tau_{\le 0}$ 等である場合、$\Psi$-不動点であることは充満部分圏をなす性質であるため、任意の図式に対して高次整合性を含む持ち上げが自動的に定まる）。

### 定理 7.19（極限対象 $k_{\mathrm{lim}}$ への関手的不動点同値性の遺伝）
$\mathcal{A} : I \to \mathcal{U}_i$ を、有限極限（あるいは $\kappa_i^{\mathrm{univ}}$-小極限）を保存する非自明な $\mathcal{U}_i$-小性保存 $(\infty, 1)$-自己関手 $\Psi : \mathcal{U}_i \to \mathcal{U}_i$（例：命題 7.10(2) の左完全モダリティ $L_j$；なお $\Psi = \tau_{\le 0}$ の場合は離散図式すなわち有限積に制限される）に関する自己規定的図式（すなわち $\mathrm{Fun}(I, \mathrm{Alg}_\Psi(\mathcal{U}_i))$ への持ち上げ $\widetilde{\mathcal{A}}$ を備える図式；反射的モダリティ $L_j, \tau_{\le 0}$ 等では自動的に整合する）とする。このとき、$\mathcal{U}_i$ の極限閉包性によりホモトピー極限
$$k_{\mathrm{lim}} \;:=\; \varprojlim_{\alpha \in I} A_\alpha \;:\; \mathcal{U}_i$$
および正準射影族 $\pi_\alpha : k_{\mathrm{lim}} \to A_\alpha$（$\alpha \in I$）が $\mathcal{U}_i$ の内部に存在し、以下が成立する：

1. $\Psi$ の極限保存同値 $\theta : \Psi(k_{\mathrm{lim}}) \xrightarrow{\sim} \varprojlim_{\alpha \in I} \Psi(A_\alpha)$ と自然同値 $\{p_\alpha\}_{\alpha \in I}$ の極限との合成
   $$p_{\mathrm{lim}} \;:=\; \left(\varprojlim_{\alpha \in I} p_\alpha\right) \circ \theta \;:\; \Psi(k_{\mathrm{lim}}) \xrightarrow{\;\sim\;} k_{\mathrm{lim}}$$
   により、$(k_{\mathrm{lim}}, \Psi, p_{\mathrm{lim}})$ 自身が関手的不動点同値性（定義 7.9(2)）を満たす。
2. すべての正準射影 $\pi_\alpha : k_{\mathrm{lim}} \to A_\alpha$ は $\Psi$-代数準同型（$\pi_\alpha \circ p_{\mathrm{lim}} \simeq p_\alpha \circ \Psi(\pi_\alpha)$）である。

**証明**：
$\mathcal{U}_i$ は小極限に関して閉じているため $k_{\mathrm{lim}} : \mathcal{U}_i$ が存在する。図式 $\mathcal{A}$ は $\mathrm{Fun}(I, \mathrm{Alg}_\Psi(\mathcal{U}_i))$ へ持ち上げられているため、構造同値族 $\{p_\alpha : \Psi(A_\alpha) \xrightarrow{\sim} A_\alpha\}_{\alpha \in I}$ は $\mathrm{Fun}(I, \mathcal{U}_i)$ における自然同値 $\Psi \circ \mathcal{A} \xrightarrow{\sim} \mathcal{A}$ をなし、極限関手の関手性より同値 $\varprojlim_\alpha p_\alpha : \varprojlim_\alpha \Psi(A_\alpha) \xrightarrow{\sim} \varprojlim_\alpha A_\alpha = k_{\mathrm{lim}}$ が誘導される。$\Psi$ の極限保存同値 $\theta$ との合成 $p_{\mathrm{lim}}$ は同値射であり、極限の普遍性と各頂点での整合性から (SD1)(SD2) および $\pi_\alpha \circ p_{\mathrm{lim}} \simeq p_\alpha \circ \Psi(\pi_\alpha)$ が直ちに従う。$\square$

### 定理 7.20（概念概念 $\mathbf{C}_i$・批判概念 $k_i$・極限核 $k_{\mathrm{lim}}$ の3者関係）
任意の階層 $i \in \mathbb{N}$ および定理 7.19 の自己規定的図式 $\mathcal{A} : I \to \mathcal{U}_i$ に対し、概念概念 $\mathbf{C}_i : \mathcal{U}_{i+1}$、批判概念 $k_i : \mathcal{U}_{i+1}$、および極限対象 $k_{\mathrm{lim}} : \mathcal{U}_i$ の間に以下の関係が成立する：

1. **非自己指数性**：補題 7.17 より $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ である。
2. **批判概念 $k_i$ による $k_{\mathrm{lim}}$ への評価作用**：$k_i : \mathcal{U}_{i+1}$ と $k_{\mathrm{lim}} : \mathcal{U}_i$ は異なる型構成（作用空間と極限対象）に属し、無条件には同値とならない。評価作用 $\mathrm{act}_i : k_i \times \mathbf{Ctx}_i \to \mathbf{Ctx}_i$ において $\mathcal{K}_i^\exists(\mathbf{1}_{/k_{\mathrm{lim}}}) = (k_{\mathrm{lim}} \xrightarrow{!} \mathbf{1})$ が成立し、$k_{\mathrm{lim}} \not\simeq \mathbf{1}$ である限り $k_{\mathrm{lim}}$ の局所終対象性もまた脱絶対化される。
3. **非退化な自己規定的図式の正準射影が誘導する相対的・大域的批判作用**：図式 $\mathcal{A}$ が**個別性保存（非退化性）**——少なくとも 1 つの頂点 $\alpha \in I$ について $k_{\mathrm{lim}} \not\simeq A_\alpha$——を満たすとき、正準射影 $\pi_\alpha : k_{\mathrm{lim}} \to A_\alpha$ について以下が成立する：
   * **(a) 相対的批判関手の非自明性**：$\pi_\alpha$ に沿う相対的外延的批判関手 $\mathcal{K}_{\pi_\alpha}^\exists := \Sigma_{\pi_\alpha} : (\mathbf{Con}_\infty)_{/k_{\mathrm{lim}}} \to (\mathbf{Con}_\infty)_{/A_\alpha}$ は、$\mathcal{K}_{\pi_\alpha}^\exists(\mathbf{1}_{/k_{\mathrm{lim}}}) = (k_{\mathrm{lim}} \xrightarrow{\pi_\alpha} A_\alpha) \not\simeq \mathbf{1}_{/A_\alpha}$ を満たす。
   * **(b) 大域的批判要素の誘導**：公理 0.1 の有限ホモトピー余極限閉包性により $\pi_\alpha$ のホモトピー余ファイバー（写像錐）$C_{\pi_\alpha} := A_\alpha \sqcup_{k_{\mathrm{lim}}} \mathbf{1} : \mathcal{U}_i$ が存在し、正準点 $\mathbf{1} \to C_{\pi_\alpha}$ を持つため $C_{\pi_\alpha} \not\simeq \mathbf{0}$ である。したがって余積拡張写像 $\mathcal{K}_{\pi_\alpha}^+(A \xrightarrow{p} X) := (A \xrightarrow{\mathrm{inl}_X \circ p} X + C_{\pi_\alpha})$ は (Cr1)〜(Cr3) を満たし、大域要素 $\ulcorner \mathcal{K}_{\pi_\alpha}^+ \urcorner : k_i$ を構成的に誘導する（なお、$\pi_\alpha$ が同値射のときは $C_{\pi_\alpha} \simeq \mathbf{1}$ へ退化し、$\mathcal{K}_{\pi_\alpha}^+$ は定理 7.5 の $\mathcal{K}_i^+$ へ帰着する）。

**証明**：
(1) は補題 7.17、(2) は定理 7.5 および評価作用の定義による。(3)(a) は、仮に $(k_{\mathrm{lim}} \xrightarrow{\pi_\alpha} A_\alpha) \simeq (A_\alpha \xrightarrow{\mathrm{id}_{A_\alpha}} A_\alpha)$ ならば台対象の同値 $k_{\mathrm{lim}} \simeq A_\alpha$ が導かれて個別性保存の仮定に矛盾することから従う。(3)(b) は、$C_{\pi_\alpha}$ が正準点を持つため任意の $X : \mathcal{U}_i$ について余積の互いに素性より $\mathrm{inl}_X : X \to X + C_{\pi_\alpha}$ が同値にならず、定理 7.5 と同様にして $\mathrm{IsCrit}_i(\mathcal{K}_{\pi_\alpha}^+)$ が成立することから従う。$\square$

> **備考 7.20-A（決定可能等号を仮定しない構成的誘導）**
> 定理 7.20(3)(b) において、宇宙 $\mathcal{U}_i$ 上の等号の決定可能性（$X \simeq k_{\mathrm{lim}}$ による場合分け）を仮定せず、ホモトピー余ファイバー $C_{\pi_\alpha}$ を用いた余積拡張によって大域要素 $\ulcorner \mathcal{K}_{\pi_\alpha}^+ \urcorner : k_i$ を構成したことにより、本定理は $\mathbf{Con}_\infty$ の直観主義的・ホモトピー型理論的内部論理において構成的に成立する。
>

> **備考 7.20-B（極限核と批判作用の非同一視的連関）**
> 定理 7.20 は、任意の自己規定的図式 $\mathcal{A} : I \to \mathcal{U}_i$ の極限核 $k_{\mathrm{lim}} : \mathcal{U}_i$ と、批判作用の空間 $k_i : \mathcal{U}_{i+1}$ とを同一視せず、その型構造上の差異を保ったまま関連づける。極限核 $k_{\mathrm{lim}}$ それ自体も評価作用 $\mathrm{act}_i$ によって相対化され得る一方で、図式内の個別対象 $A_\alpha$ との非同値性（$k_{\mathrm{lim}} \not\simeq A_\alpha$）が、$k_{\mathrm{lim}}$ から各対象 $A_\alpha$ へ向かう非自明な批判作用を誘導する条件となっている。

### 系 7.21（自己規定的対象の非実体性と基底変換的翻訳還元）
定理 7.19 および定理 7.20 の非退化な自己規定的図式 $\mathcal{A} : I \to \mathcal{U}_i$（極限核 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha : \mathcal{U}_i$ が少なくとも 1 つの頂点 $\alpha \in I$ で $k_{\mathrm{lim}} \not\simeq A_\alpha$ を満たす）と、任意の非自明頂点 $A_{\alpha_0} : \mathcal{U}_i$（$A_{\alpha_0} \not\simeq \mathbf{1}$）に対し、以下が成立する：

1. **宇宙総体との非同値性**：累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ に対し $j_i(A_{\alpha_0}) \not\simeq \mathbf{C}_i$ が成立する。
2. **無批判基盤化の不可能性**：上位階層の完全脱文脈化写像 $\mathcal{K}_{i+1}^\exists$ のもとで $\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/j_i(A_{\alpha_0})}) = (j_i(A_{\alpha_0}) \xrightarrow{!} \mathbf{1}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が成立する。
3. **同型縮退の否定と基底変換的翻訳**：個別性保存によりすべての正準射影 $\pi_\alpha : k_{\mathrm{lim}} \to A_\alpha$ が同時に同値となって $k_{\mathrm{lim}} \simeq A_{\alpha_0}$ へ縮退することはなく、互いに非同値な頂点を含む図式において正準射影 $\pi_{\alpha_0} : k_{\mathrm{lim}} \to A_{\alpha_0}$ が誘導するのは存在的同型還元ではなく、基本随伴トリプル
   $$\Sigma_{\pi_{\alpha_0}} \;\dashv\; \pi_{\alpha_0}^* \;\dashv\; \Pi_{\pi_{\alpha_0}} \;:\; (\mathbf{Con}_\infty)_{/k_{\mathrm{lim}}} \;\rightleftarrows\; (\mathbf{Con}_\infty)_{/A_{\alpha_0}}$$
   による文脈間の基底変換（および類型 4 の宇宙多相的自己関手 $\Psi_{A_{\alpha_0}, i}$ による射影的作用）である。

**証明**：
(1) 仮に $j_i(A_{\alpha_0}) \simeq \mathbf{C}_i = \mathcal{U}_i$ ならば、$A_{\alpha_0} : \mathcal{U}_i$ および公理 0.1 の普遍族引き戻し整合条件により $\mathcal{U}_i$ 自身が $\mathcal{U}_i$-小となり、第10章定理 10.4(2) の Girard パラドックスから非退化性 $\mathbf{0} \not\simeq \mathbf{1}$ に矛盾する。(2) 仮定 $A_{\alpha_0} \not\simeq \mathbf{1}$ と $j_i$ の終対象保存（公理 0.1）により $j_i(A_{\alpha_0}) \not\simeq \mathbf{1}$ となるため、定理 7.5・第6章定理 6.4 より $\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/j_i(A_{\alpha_0})}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が従う。(3) 仮定の個別性保存より同値でない正準射影 $\pi_\alpha$ が存在し、基本随伴トリプルの存在は第0章定理 0.2(1) による。$\square$

> **備考 7.21-B（「哲学的転回」の譬喩と文脈的翻訳還元）**
> 系 7.21 が示す通り、類型 4 に属する自己規定的概念 $A_{\alpha_0}$（存在・認識・言語・論理等）は、概念総体 $\mathbf{C}_i$ そのものと同一視されず（$j_i(A_{\alpha_0}) \not\simeq \mathbf{C}_i$）、上位階層の批判作用 $\mathcal{K}_{i+1}^\exists$ による脱絶対化を免れず、また他の自己規定的概念群を単一対象へ同型還元することもない。したがって、哲学史上で存在論的転回・認識論的転回・言語論的転回といった譬喩で呼ばれる「哲学的転回」は、唯一の絶対的実体（第一原理）への到達ではなく、多中心的な自己規定的概念のネットワークにおいて、他の自己規定的概念の文脈から特定の自己規定的概念 $A_{\alpha_0}$ の文脈へと基底変換的に翻訳（還元）した操作として位置づけられる。

---

<a id="toc-heading-52"></a>
## 7.5 宇宙内部の自己規定・批判構造と Pro-境界対象 $\mathrm{Verity}$ の峻別

### 命題 7.22（宇宙内部の自己規定・批判構造の実在性と Pro-境界対象 $\mathrm{Verity}$ の未達性の峻別）
第 0 章の基礎公理（公理 0.1）による単価宇宙階層 $\{\mathcal{U}_i\}$ 内部の構造と、第 9 章の算術的理論の Pro 圏 $\mathbf{Th}_\infty := \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$ における哲学関手 $\mathrm{Philo}$ の終余代数 $\mathrm{Verity} := \mathbb{T}_\infty = \varprojlim_{n < \omega} i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$（第 9 章定理 9.11）の間には、以下の構造的対比が成立する：

1. **宇宙内部の自己規定・批判構造の実在性**：形式的閉包・自己規定的対象 $(A, \Phi_A / \Psi_A)$、有限自己規定的図式の極限核 $k_{\mathrm{lim}} : \mathcal{U}_i$、および階層整合的批判作用族 $\mathbf{K}$ を伴う批判概念 $k_i : \mathcal{U}_{i+1}$ は、基礎公理（$\mathbf{Con}_\infty$ と $\{\mathcal{U}_i\}$）のもとで宇宙内部の対象および大域要素として実在する（定理 7.5、定理 7.7、命題 7.10、定理 7.19）。
2. **Pro-境界対象 $\mathrm{Verity}$ の有限提示理論圏からの外部性と未達性**：これに対し、$\mathrm{Verity} = \mathbb{T}_\infty$ は有限提示算術的理論の小圏 $\mathbf{Th}_{\mathrm{arith}}$ の内部には存在せず、第 9 章定理 9.12 により定数 Pro 埋め込み $i_{\mathrm{Th}} : \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty$ の本質的像の補クラス（極限境界）
   $$\mathrm{Verity} \;\in\; \partial\mathbf{Th} \;=\; \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$$
   に属する（任意の $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対して $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$）。

**証明**：
(1) は定理 7.5・定理 7.7・命題 7.10・定理 7.19 による。(2) は第 9 章定理 9.11 および定理 9.12 において証明される。$\square$

> **備考 7.22-A（構成領域の分離と相互非還元性）**
> スライス圏 $\mathbf{Con}/X$ の局所終対象 $\mathbf{1}_{/X} = (\mathrm{id}_X : X \to X)$（第 6 章定理 6.4）、$0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$ の部分対象分類子 $\Omega$（公理 0.1・第 5 章定理 5.10）、単価宇宙階層 $\{\mathcal{U}_i\}$ 内部の自己規定・批判構造 $(A, \Phi_A/\Psi_A), k_i, k_{\mathrm{lim}}$（本章）、および算術的理論の Pro-完備化における極限境界対象 $\mathrm{Verity} \in \partial\mathbf{Th}$（第 9 章定理 9.11–9.12）は、それぞれ異なる圏論的構成領域に属する別個の対象であり、互いに還元不可能である。
>

> **備考 7.22-B（宇宙内実在性と境界未達性の峻別および「真理」の語の多義的用法の分離）**
> 命題 7.22 および備考 7.22-A が示す通り、特定文脈内での自明な妥当性を担う局所終対象 $\mathbf{1}_{/X}$、外延的・構成的な命題判定を分類する部分対象分類子 $\Omega$、宇宙内部に実在する自己規定・批判構造 $(A, \Phi_A/\Psi_A), k_i, k_{\mathrm{lim}}$、および有限提示理論の外部（Pro-境界）に位置しカント的統制理念に類比される終余代数 $\mathrm{Verity} \in \partial\mathbf{Th}$ は、それぞれ異なる圏論的構成領域に属し、互いに還元不可能な別個の対象である。伝統的哲学においてはこれらがいずれも「真理」という同一の語で呼ばれることが少なくないが、第 12 章備考 12.5-B(3) における「哲学」の 7 用法の整理と同様、単一の類概念の下に束ねるのではなく異種の対象として切り分ける必要がある。特に、宇宙内部で実在する自己規定・批判構造と、外部境界上の未達対象 $\mathrm{Verity}$ とを峻別することにより、自己批判の成立と Tarski 型パラドックスの回避が両立する。

---

<a id="toc-heading-53"></a>
# 第8章：分類トポス・理論空間の位相幾何学と非アーベルコホモロジー障害

本章では、第2章で導入した内部理論 $\mathbb{T}$ と局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ の関係を、Grothendieck–Makkai–Reyesの分類トポス（Classifying Topos）$\mathcal{E}[\mathbb{T}]$ とDiaconescuの定理によって大域幾何学的に定式化し（第8.1節〜第8.2節）、さらに異なる幾何学的理論間の幾何学的射の全射–埋込み分解・論理保存範囲および 2-引き戻しによる理論統合を整理する（命題8.6）。さらに、有限提示理論の空間上に文脈的解釈位相 $\tau_{\mathbf{Th}}$ を導入し、**閉包関係 $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$（$\mathbb{T}_1 \vdash \mathbb{T}_2$ のとき）と大域的非 $T_1$ 性**を証明し（第8.3節定理8.8）、局所世界モデルの貼り合わせ障害を**アーベル群層バンド $L$ を備えたGiraud Gerbeの2次存在障害 $\check{H}^2(\mathcal{U}, L)$** と**自己同型群層トルソルの1次同型障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$** の2段階に分離して定式化する（第8.4節命題8.10）。最後に、意味領域のPro/Ind完備化境界対象（限界概念）と文脈限定・ジェネリック拡大の構造的差異を定式化する（第8.5節定義8.12〜命題8.14）。

---

<a id="toc-heading-54"></a>
## 8.1 幾何論理・構文サイトと分類トポス $\mathcal{E}[\mathbb{T}]$

### 定義 8.1（幾何論理・$\lambda$-幾何断片と幾何学的理論 $\mathbb{T}$：Makkai–Reyes 1977; Johnstone 2002, D1.1）
多ソート1階言語 $\mathcal{L}$ において、原子論理式から有限連言（$\top, \land$）、任意の小集合上の選言（$\bigvee_{i \in I}$）、および存在量化（$\exists x$）のみを用いて構成される論理式を**幾何論理式（Geometric Formula）**と呼び、自由変数文脈 $\vec{x}$ における形 $\varphi(\vec{x}) \vdash_{\vec{x}} \psi(\vec{x})$ の公理の小集合として与えられる理論 $\mathbb{T}$ を**幾何学的理論（Geometric Theory）**と呼ぶ。正則基数 $\lambda$ に対し、選言の添字集合の濃度を $|I| < \lambda$ に制限した論理式および理論をそれぞれ **$\lambda$-幾何論理式（$\lambda$-Geometric Formula）**・**$\lambda$-幾何学的理論**と呼ぶ（任意の幾何学的理論 $\mathbb{T}$ に対し、そのシグネチャ・公理集合および公理中に現れる選言添字集合のサイズを上から抑える正則基数 $\lambda$ をとれば、$\mathbb{T}$ は $\lambda$-幾何断片に属する）。特に、無限選言を用いず有限選言（$\bot, \lor$）のみを用いる断片（すなわち $\omega$-幾何学的理論）を**コヒーレント理論（Coherent Theory）**と呼び、公理の集合が有限である理論を**有限提示理論（Finitely Presented Theory）**と呼んで両者を区別する（有限シグネチャかつ有限公理集合のコヒーレント理論を有限提示コヒーレント理論と呼ぶ）。

### 定義 8.2（構文圏 $\mathcal{C}_{\mathbb{T}}$ と構文Grothendieck位相 $J_{\mathbb{T}}$）
幾何学的理論 $\mathbb{T}$ に対し、$\mathbb{T}$ のシグネチャ・公理集合および公理中の選言サイズから定まる十分大きな正則基数 $\lambda$（基準宇宙 $\mathbb{V}_{\kappa_{\mathrm{site}}}$ に属する）を固定し、$\lambda$-幾何論理式の構文的同値類 $[\vec{x}.\, \varphi]$ を対象とし、$\mathbb{T}$-証明可能な機能的関係 $[\vec{x}, \vec{y}.\, \theta]: [\vec{x}.\, \varphi] \to [\vec{y}.\, \psi]$ を射とする圏を $\mathbb{T}$ の（$\lambda$-）**構文圏（Syntactic Category）** $\mathcal{C}_{\mathbb{T}}$ と定義する。選言サイズの上限 $\lambda$ を課した $\lambda$-幾何断片で形成することにより、$\mathcal{C}_{\mathbb{T}}$ の対象・射の集合は $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小となり、$\mathcal{C}_{\mathbb{T}}$ の小圏性が保証される。$\mathcal{C}_{\mathbb{T}}$ はすべての有限極限（デカルト構造）、引き戻しに関して安定な部分対象の $\lambda$-小合併（$\lambda$-small unions of subobjects）、および正則エピ–モノ（像）分解を持ち、$\mathbb{T}$ で証明可能な $\lambda$-小被覆族（$\bigvee_{i \in I} \exists \vec{z}_i.\, \theta_i \vdash_{\vec{x}} \varphi, \; |I| < \lambda$）によって定まるGrothendieck位相 $J_{\mathbb{T}}$ を備える。組 $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ を $\mathbb{T}$ の**構文サイト（Syntactic Site）**と呼ぶ（なお、十分大きな $\lambda$ の選択によらず層トポス $\mathrm{Sh}(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ は圏同値を除いて一意に定まる：Johnstone 2002, D1.4・D3.1）。

### 事実 8.3（分類トポス $\mathcal{E}[\mathbb{T}]$ の存在と普遍性定理：Hakim 1972; Makkai–Reyes 1977）
任意の幾何学的理論 $\mathbb{T}$ に対し、その構文サイト $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ 上の層の圏として定義されるGrothendieckトポス
$$\mathcal{E}[\mathbb{T}] \;:=\; \mathrm{Sh}(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$$
および米田埋め込みと層化の合成による標準解釈 $U_{\mathbb{T}}: \mathcal{C}_{\mathbb{T}} \to \mathcal{E}[\mathbb{T}]$（$\mathcal{E}[\mathbb{T}]$ 内の**普遍モデル / Universal Model**）は、$\mathbb{T}$ の**分類トポス（Classifying Topos）**をなす。すなわち、任意のGrothendieckトポス $\mathcal{F}$（特に文脈スライス・トポス $\mathbf{Con}/X$）に対し、$\mathcal{F}$ から $\mathcal{E}[\mathbb{T}]$ への幾何学的射（Geometric Morphism：$f^* \dashv f_*$ で逆像 $f^*$ が有限極限を保存する随伴対）の圏 $\mathrm{Geom}(\mathcal{F}, \mathcal{E}[\mathbb{T}])$ と、$\mathcal{F}$ 内の $\mathbb{T}$-モデルの圏 $\mathrm{Mod}(\mathbb{T}, \mathcal{F})$ の間に、普遍モデル $U_{\mathbb{T}}$ の引き戻しによる**自然圏同値**が成立する：
$$\mathrm{Geom}\left(\mathcal{F}, \, \mathcal{E}[\mathbb{T}]\right) \;\xrightarrow{\;\simeq\;}\; \mathrm{Mod}\left(\mathbb{T}, \, \mathcal{F}\right), \qquad \left(f: \mathcal{F} \to \mathcal{E}[\mathbb{T}]\right) \longmapsto f^*\left(U_{\mathbb{T}}\right)$$

> **備考 8.3-B（「観察可能な論理」としての幾何論理と構文的モデル構成）**
> 1. **有限的観察可能性の論理**：分類トポスの理論において、一般の一階述語論理（含意 $\Rightarrow$ や全称量化 $\forall$ を無制限に含む論理）ではなく「幾何論理（有限連言 $\land$・任意選言 $\bigvee$・存在量化 $\exists$）」が基底とされることには、認識論的な解釈が与えられている。ヴィッカーズ（S. Vickers）が定式化した通り、「AかつBが観察された（有限連言）」「いずれかの事例が観察された（選言）」「ある実例が見出された（存在量化）」という言明は有限の検証手続きによって肯定的に確証（verify）可能であるのに対し、全称量化や否定は有限の観察のみでは直接確証されない。すなわち幾何論理とは、文脈の変換（幾何学的射の逆像関手 $f^*$）に対して充足関係が保存される（第5章事実5.15）肯定的観察の論理である。
> 2. **構文からのモデル空間の構成**：事実8.3の分類トポス $\mathcal{E}[\mathbb{T}]$ の構成では、理論から独立した「可能世界の集合」を外部に先在させるのではなく、理論 $\mathbb{T}$ の構文的推論体系（構文サイト $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$）から直接、任意のトポス $\mathcal{F}$ における $\mathbb{T}$-モデルを幾何学的射の引き戻しとして分類する普遍トポス $\mathcal{E}[\mathbb{T}]$ が構成される。この手法は、命題論理におけるリンデンバウム＝タルスキ代数やストーン双対（構文から位相空間を構成する双対性）を幾何論理の述語体系へと高次化した構文的分類空間の構成として位置づけられる。

---

<a id="toc-heading-55"></a>
## 8.2 Diaconescuの定理と局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ の引き戻し復元

### 事実 8.4（Diaconescuの定理：Diaconescu 1975a; Mac Lane–Moerdijk 1992, Theorem VII.7.2）
小圏 $\mathcal{D}$ と任意のGrothendieckトポス $\mathcal{F}$（例えば $\mathbf{Con}/X$）に対し、$\mathcal{F}$ から前層トポス $\widehat{\mathcal{D}} = [\mathcal{D}^{\mathrm{op}}, \mathbf{Set}]$（これは $\mathcal{D}$ 上の平坦関手の理論 $\mathbb{T}_{\mathrm{flat}}(\mathcal{D})$ の分類トポスである）への幾何学的射の圏と、$\mathcal{D}$ から $\mathcal{F}$ への**平坦関手（Flat Functor / 左 Kan 拡張 $\mathrm{Lan}_y F$ が有限極限を保存する関手［内部フィルター図式］）**の圏 $\mathrm{Flat}(\mathcal{D}, \mathcal{F})$ の間には、以下の自然圏同値が成立する：
$$\mathrm{Geom}\left(\mathcal{F}, \, [\mathcal{D}^{\mathrm{op}}, \mathbf{Set}]\right) \;\xrightarrow{\;\simeq\;}\; \mathrm{Flat}(\mathcal{D}, \mathcal{F})$$

### 定理 8.5（分類トポスの普遍モデル $U_{\mathbb{T}}$ の引き戻しによる局所世界表現の幾何学的復元）
第2章定義2.10・定義2.11で導入した理論 $\mathbb{T}$ と文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ における局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$（およびモデル圏 $\mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X)$）は、分類トポス $\mathcal{E}[\mathbb{T}]$ を用いることで以下の通り幾何学的に整理される：

1. **個別世界表現の引き戻し復元**：
   文脈 $X$ 上の任意の具体的世界モデル $M \in \mathrm{Ob}(\mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X))$ に対し、事実8.3により同型を除き一意に対応する幾何学的射 $f_M: \mathbf{Con}/X \to \mathcal{E}[\mathbb{T}]$ が存在し、$M$ は分類トポス $\mathcal{E}[\mathbb{T}]$ 内の普遍モデル（世界概念の原型）$U_{\mathbb{T}}$ を逆像関手 $f_M^*$ で文脈 $X$ へ引き戻した像として同型を除き一意に復元される：
   $$M \;\cong\; f_M^*\left(U_{\mathbb{T}}\right) \;\in\; \mathrm{Ob}\left(\mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X)\right)$$
2. **文脈遷移 $g: Y \to X$ との整合性（自然的引き戻し）**：
   規定射 $g: Y \to X$ が誘導するスライス間のエタール幾何学的射 $\mathbf{g}: \mathbf{Con}/Y \to \mathbf{Con}/X$（逆像は引き戻し $g^*$、順像は依存積 $\Pi_g$、さらに左随伴 $\Sigma_g$ を持つ）に対し、合成幾何学的射 $f_M \circ \mathbf{g}: \mathbf{Con}/Y \to \mathcal{E}[\mathbb{T}]$ が分類する $Y$ 上の局所世界モデルは、$M$ の引き戻しに一致する：
   $$(f_M \circ \mathbf{g})^*\left(U_{\mathbb{T}}\right) \;\cong\; g^*\left(f_M^*(U_{\mathbb{T}})\right) \;\cong\; g^*(M)$$
3. **森田同値（Morita Equivalence）**：
   2つの理論 $\mathbb{T}_1, \mathbb{T}_2$ が任意の文脈スライス $\mathbf{Con}/X$（および任意のGrothendieckトポス $\mathcal{F}$）において圏同値なモデル圏 $\mathrm{Mod}(\mathbb{T}_1, \mathcal{F}) \simeq \mathrm{Mod}(\mathbb{T}_2, \mathcal{F})$ を生み出すための必要十分条件は、それらの分類トポスが圏同値になることである：
   $$\mathbb{T}_1 \;\simeq_{\mathrm{Morita}}\; \mathbb{T}_2 \;\Longleftrightarrow\; \mathcal{E}[\mathbb{T}_1] \;\simeq\; \mathcal{E}[\mathbb{T}_2]$$

**証明**：(1)は事実8.3において $\mathcal{F} = \mathbf{Con}/X$ と置いた直接の帰結である。(2)幾何学的射の合成 $(f_M \circ \mathbf{g})^* \cong g^* \circ f_M^*$ と第5章事実5.15（幾何論理の引き戻し不変性）より従う。(3)2-圏 $\mathbf{GTop}$ における2-米田の補題により、すべての $\mathcal{F}$ に対して $\mathrm{Geom}(\mathcal{F}, \mathcal{E}[\mathbb{T}_1]) \simeq \mathrm{Geom}(\mathcal{F}, \mathcal{E}[\mathbb{T}_2])$ が自然に成立することと $\mathcal{E}[\mathbb{T}_1] \simeq \mathcal{E}[\mathbb{T}_2]$ は同値である。$\square$

> **備考 8.5-B（普遍モデル $U_{\mathbb{T}}$ としての世界概念のイデアと局所引き戻し）**
> Diaconescuの定理（事実8.4・定理8.5）が示すように、分類トポス $\mathcal{E}[\mathbb{T}]$ 上の普遍モデル $U_{\mathbb{T}}$ は、特定の個別文脈に依存しない理論 $\mathbb{T}$ のモデルの原型として位置づけられる。個別の文脈 $X$ における世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$ は、局所文脈トポス $\mathbf{Con}/X$ から分類トポスへの幾何学的射 $f_M: \mathbf{Con}/X \to \mathcal{E}[\mathbb{T}]$ の逆像関手による普遍モデルの引き戻し $M = f_M^*(U_{\mathbb{T}})$ として一意に得られる。これは普遍的概念と文脈的具現化の関係を、トポス間の幾何学的射と引き戻しとして定式化する一例とみなすことができる。

### 命題 8.6（分類トポス間の幾何学的射の分解・論理保存範囲および2-引き戻しによる理論統合：Johnstone 2002, A4.2, B3.3, C3.1; Caramello 2018）
2つの幾何学的理論 $\mathbb{T}_1, \mathbb{T}_2$ およびそれらの分類トポス $\mathcal{E}[\mathbb{T}_1] = \mathrm{Sh}(\mathcal{C}_{\mathbb{T}_1}, J_{\mathbb{T}_1}),\; \mathcal{E}[\mathbb{T}_2] = \mathrm{Sh}(\mathcal{C}_{\mathbb{T}_2}, J_{\mathbb{T}_2})$ の間の幾何学的射 $f = (f^* \dashv f_*) : \mathcal{E}[\mathbb{T}_2] \to \mathcal{E}[\mathbb{T}_1]$ に関して、以下が成立する：

1. **全射–埋込み分解と特殊クラス**：
   任意の幾何学的射 $f : \mathcal{E}[\mathbb{T}_2] \to \mathcal{E}[\mathbb{T}_1]$ は、同値を除き一意に、**幾何学的全射（Surjection）** $s : \mathcal{E}[\mathbb{T}_2] \twoheadrightarrow \mathcal{I}$（逆像 $s^*$ が忠実、同値には随伴単位 $\eta : \mathrm{Id}_{\mathcal{I}} \rightarrowtail s_* s^*$ の各成分がモノ射）と**幾何学的埋込み（Embedding）** $e : \mathcal{I} \hookrightarrow \mathcal{E}[\mathbb{T}_1]$（順像 $e_*$ が充満忠実、同値には随伴余単位 $\varepsilon : e^* e_* \xrightarrow{\sim} \mathrm{Id}_{\mathcal{I}}$ が自然同型）の合成 $f \simeq e \circ s$ に分解される。特に、$f$ が埋込みであるとき $\mathcal{E}[\mathbb{T}_2]$ は $\mathcal{E}[\mathbb{T}_1]$ の部分トポス（$\mathbb{T}_1$ に幾何公理を追加した商理論の分類トポス）を与え、$f$ が全射かつ埋込みであるときに限りトポス同値（定理8.5(3)の森田同値）となる。
2. **被覆保存条件と論理演算の保存・非保存**：
   構文圏間の有限極限保存関手 $u : \mathcal{C}_{\mathbb{T}_1} \to \mathcal{C}_{\mathbb{T}_2}$ が幾何学的射 $\mathcal{E}[\mathbb{T}_2] \to \mathcal{E}[\mathbb{T}_1]$ を誘導するための必要十分条件は、$u$ が $J_{\mathbb{T}_1}$-被覆を $J_{\mathbb{T}_2}$-被覆へ送ること（被覆保存性／連続性）である。誘導された逆像関手 $f^*$ は幾何論理演算（$\top, \bot, \land, \bigvee, \exists, =$）を保存する（第5章事実5.15）一方、一般には含意 $\Rightarrow$・全称量化 $\forall$・否定 $\neg$ および部分対象分類子 $\Omega$ を保存しない。
3. **コスパンと2-引き戻しによる理論統合**：
   共通の基底幾何理論 $\mathbb{T}_0$ からの2つの理論拡張が誘導する分類トポス間のコスパン $\mathcal{E}[\mathbb{T}_1] \xrightarrow{p_1} \mathcal{E}[\mathbb{T}_0] \xleftarrow{p_2} \mathcal{E}[\mathbb{T}_2]$（分類トポス構成は理論の公理拡張に対して反変）に対し、Grothendieckトポスの2-圏 $\mathbf{GTop}$ における2-引き戻し（双極限）
   $$\mathcal{E}[\mathbb{T}_1] \times_{\mathcal{E}[\mathbb{T}_0]} \mathcal{E}[\mathbb{T}_2]$$
   が存在し、$\mathbb{T}_0$ 上で $\mathbb{T}_1$ と $\mathbb{T}_2$ の公理を同時に課した統合理論 $\mathbb{T}_1 \sqcup_{\mathbb{T}_0} \mathbb{T}_2$ の分類トポスを与える。両理論が矛盾してモデルを持たない場合、この2-引き戻しは自明な退化トポス $\mathrm{Sh}(\emptyset)$ に同値となる。

**証明**：(1) は Johnstone (2002, Lemma A4.2.6, Theorem A4.2.10) および部分トポスと商理論の対応（Caramello 2018, Theorem 3.2.5）による。(2) の被覆保存条件は Mac Lane–Moerdijk (1992, Corollary VII.10.4) および Johnstone (2002, Corollary C2.3.4) に、高階論理演算の非保存は Johnstone (2002, C3.1) による。(3) は Grothendieckトポスの2-圏における2-引き戻しの存在（Johnstone 2002, Theorem B3.3.12）と、任意のトポス $\mathcal{F}$ に対する自然圏同値 $\mathrm{Geom}(\mathcal{F}, \mathcal{E}[\mathbb{T}_1] \times_{\mathcal{E}[\mathbb{T}_0]} \mathcal{E}[\mathbb{T}_2]) \simeq \mathrm{Mod}(\mathbb{T}_1, \mathcal{F}) \times_{\mathrm{Mod}(\mathbb{T}_0, \mathcal{F})} \mathrm{Mod}(\mathbb{T}_2, \mathcal{F}) \simeq \mathrm{Mod}(\mathbb{T}_1 \sqcup_{\mathbb{T}_0} \mathbb{T}_2, \mathcal{F})$ による。$\square$

> **備考 8.6-A（数理構造の性質と限界：幾何学的射の不在と開・論理的射の条件）**
> 1. 任意の2つの分類トポス $\mathcal{E}[\mathbb{T}_1], \mathcal{E}[\mathbb{T}_2]$ の間に幾何学的射が存在するとは限らない（$\mathrm{Geom}(\mathcal{E}[\mathbb{T}_2], \mathcal{E}[\mathbb{T}_1]) = \varnothing$ となり得る）。例えば、$\mathcal{E}[\mathbb{T}_2]$ 内に $\mathbb{T}_1$-モデルが存在しない場合、事実8.3より直接の幾何学的射は存在しない。
> 2. 逆像関手 $f^*$ が含意 $\Rightarrow$・全称量化 $\forall$・否定 $\neg$ を保存するのは $f$ が**開幾何学的射（Open Geometric Morphism）**である場合（Johnstone 2002, C3.1.12）に限られ、さらに部分対象分類子 $\Omega$ まで保存するのは $f^*$ が論理的関手である特殊な場合（局所同相／エタール幾何学的射など）に限られる。
> 3. 命題8.6(3) は構文側での理論の押し出し $\mathbb{T}_1 \sqcup_{\mathbb{T}_0} \mathbb{T}_2$ が分類トポス側では反変的に**2-引き戻し** $\mathcal{E}[\mathbb{T}_1] \times_{\mathcal{E}[\mathbb{T}_0]} \mathcal{E}[\mathbb{T}_2]$ に対応することを示しており、共変の押し出しと混同してはならない。
>

> **備考 8.6-B（枠組み間の翻訳・共約不可能性の構造診断と内在的批判との階層差）**
> 1. **内在的批判（第6章）と枠組み転換（第8章）の階層差**：第6章の基本随伴 $\mathcal{K}_X^\exists \dashv F_X$ が単一のトポス（固定されたサイト）の内部で特定前提 $X$ への拘束を解く「内在的批判」に対応するのに対し、命題8.6の分類トポス間の幾何学的射 $f = (f^* \dashv f_*) : \mathcal{E}[\mathbb{T}_2] \to \mathcal{E}[\mathbb{T}_1]$ は、異なる公理系や構文サイト $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ そのものの間の翻訳・転換を扱う。
> 2. **翻訳可能性と共約不可能性の段階的分類**：命題8.6により、異なる理論枠組み間の関係は「翻訳可能か共約不可能か」という2値ではなく、(i) トポス同値（構文は異なってもモデル圏が一致する森田同値）、(ii) 幾何学的埋込み（$\mathbb{T}_2$ が $\mathbb{T}_1$ に追加公理を課した商理論として部分トポスをなす場合）、(iii) 幾何学的全射（$f^*$ の忠実性による差異保存的翻訳）、(iv) 幾何学的射の不在、という段階的構造として整理される。さらに共約不可能性の要因も、随伴の単位・余単位の非同型性（往復翻訳での情報変質）、構文位相 $J$ の被覆保存性の破れ（正当化規準の食い違い）、および幾何論理（$\land, \bigvee, \exists, =$）は保存されても高階・Heyting演算（$\Rightarrow, \forall, \neg, \Omega$）が一般には保存されないこと（観察語彙を共有しつつ反証や必然性の論理が噛み合わない現象）へと分解される。
> 3. **2-引き戻しによる調停と実質的選択の分離**：直接の幾何学的射が存在しない場合でも、共通の基底理論 $\mathbb{T}_0$ へのコスパンの2-引き戻し $\mathcal{E}[\mathbb{T}_1] \times_{\mathcal{E}[\mathbb{T}_0]} \mathcal{E}[\mathbb{T}_2]$ によって統合理論の成立可否（両立不能な場合は退化トポス $\mathrm{Sh}(\emptyset)$）が判定される。他方、両立不能な2つの枠組みのうちどちらを現実の理論として採用すべきかという判断自体は概念一般の形式法則には属さず、領域固有の実質的・実践的選択に委ねられる（第12章備考12.4-C）。
> 4. **テクストの「解釈（*Intentio Operis*）」と「使用（Use）」の保存強度階層（エーコ＝ローティ論争との対照）**：内部整合性を持つ記号体系としてのテクストを構文サイト・理論 $\mathbb{T}$（構文圏 $\mathcal{C}_{\mathbb{T}}$）、読者の受容空間を意味領域 $\mathcal{S}$（または上位目的文脈 $Y$ 上のスライス圏 $\mathbf{Con}/Y$）とするとき、エーコ（Eco 1992）が擁護した**テクストの解釈（*Intentio Operis*）**は、作者の心理的意図ではなく、$\mathcal{C}_{\mathbb{T}}$ の被規定射・有限極限・$J_{\mathbb{T}}$-被覆（とくに空被覆による文脈内非両立性 $A \times_X B \cong 0$ すなわち $\varphi \land \psi \vdash_{\mathbb{T}} \bot$）を保存する**構造保存関手（モデル）$M : \mathcal{C}_{\mathbb{T}} \to \mathcal{S}$**（定理8.5 の普遍モデル $U_{\mathbb{T}}$ の引き戻し $f_M^*(U_{\mathbb{T}})$）の構成に対応する。他方、ローティ（Rorty 1992）が強調した道具的な**テクストの使用（Use）**は、$\mathcal{C}_{\mathbb{T}}$ の構造保存性を要求せず、その台対象や部分断片のみを読者の目的文脈 $Y$ へ組み替える**非構造保存写像**、あるいは元の文脈 $X_{\mathbb{T}}$ を上位目的 $Y$ の一手段として再編成する合目的的基底変換 $\Sigma_f : \mathbf{Con}/X_{\mathbb{T}} \to \mathbf{Con}/Y$（第6章命題6.3；左随伴として余極限は保存する一方、一般には有限極限や元の文脈内の非両立性を保存しない）に対応する。数理的には両者は単純な二元論ではなく、上記(2)の段階的分類と連続した「どの構造（積・引き戻し・被覆・Heyting演算等）までを保存するか」という**保存強度のスペクトラム**をなす。一方で、構造保存条件（とりわけ非両立性の保存）を全面放棄してすべてを無制約な「使用」へ還元すれば、$\mathbb{T}$ の内部構造に基づいて誤読を反証する間主観的規準（原理 $P_3$ のテクスト水準での作動条件）が消滅する。したがってエーコの防衛線（「テクストは何でも言わせることはできないが、何が言えないかを示すことはできる」）は、形而上学的本質主義ではなく、反証可能性を担保する最小限の構造保存条件として整理される。

---

<a id="toc-heading-56"></a>
## 8.3 理論空間上の文脈的解釈位相 $\tau_{\mathbf{Th}}$ と大域的非 $T_1$ 性

### 定義 8.7（理論空間上の文脈的解釈位相 $\tau_{\mathbf{Th}}$）
有限提示算術的理論の小圏 $\mathbf{Th}_{\mathrm{arith}}$（またはシグネチャ［言語］$\Sigma$ を固定した有限提示幾何理論の小集合 $\mathbf{Th}_{\mathrm{fin}}(\Sigma)$）の対象集合 $\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ 上に、第5章定義5.12で定めたすべての文脈モデル対 $(X, M_X)$（$X \in \mathrm{Ob}(\mathbf{Con})$、$M_X$ は $\mathbf{Con}/X$ 内の一般には非標準を含む内部 $\mathrm{HA}$-モデル構造）および非空部分対象 $U \in \mathrm{Sub}(X) \setminus \{0_X\}$ にわたる文脈的開近傍基
$$O_{(X, M_X, U)} \;:=\; \left\{ \mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}) \;\middle|\; U \Vdash [\![\mathbb{T}]\!]_{M_X}(i_U) \right\} \;=\; \left\{ \mathbb{T} \;\middle|\; U \le [\![\mathbb{T}]\!]_{M_X} \text{ in } \mathrm{Sub}(X) \right\}$$
を準開基（Subbasis）として生成される位相を $\tau_{\mathbf{Th}}$ と記し、位相空間 $(\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}), \tau_{\mathbf{Th}})$ を理論空間の**文脈的解釈位相空間（Contextual Interpretation Topological Space）**と定義する（ここで $\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は小集合であるため、文脈モデル対 $(X, M_X, U)$ 全体が真の類であっても、準開基族 $\{O_{(X, M_X, U)}\} \subseteq \mathcal{P}(\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}))$ は小集合に収まる。なお、標準自然数対象 $N_X = F_X(\Delta(\mathbb{N}))$ のみに制限すると全 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ で $[\![\mathbb{T}]\!]_{N_X} = 1_X$ となり位相が密着位相へ退化するため、非標準内部 $\mathrm{HA}$-モデル $M_X$ を含む全モデル対にわたることが本質的である）。

### 定理 8.8（文脈的解釈位相 $\tau_{\mathbf{Th}}$ における閉包関係 $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$ と大域的非 $T_1$ 性）
位相空間 $(\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}), \tau_{\mathbf{Th}})$ において、以下の位相幾何学的性質が成立する：

1. **演繹順序 $\mathbb{T}_1 \vdash \mathbb{T}_2$ と特殊化前順序・閉包関係の対応**：
   2つの理論 $\mathbb{T}_1, \mathbb{T}_2 \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ について、$\mathbb{T}_1$ が $\mathbb{T}_2$ の真の演繹的拡張である（$\mathbb{T}_1 \vdash \mathbb{T}_2$ かつ $\mathbb{T}_2 \not\vdash \mathbb{T}_1$、例えば $\mathbb{T}_2 = \mathbb{T}, \, \mathbb{T}_1 = \mathrm{Philo}_0(\mathbb{T}) = \mathbb{T} + \mathrm{Con}(\mathbb{T})$）とする。このとき、任意の文脈モデル対 $(X, M_X)$ において充足部分対象の包含関係 $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ が成立するため、$\tau_{\mathbf{Th}}$ の任意の開集合 $O \in \tau_{\mathbf{Th}}$ に対して
   $$\mathbb{T}_1 \in O \;\Longrightarrow\; \mathbb{T}_2 \in O$$
   が成立する。したがって、位相空間における閉包の定義（$x \in \overline{\{y\}} \iff x$ のすべての開近傍 $O \ni x$ が $y \in O$ を満たす）により、**より強い（特殊な）理論 $\mathbb{T}_1$ は、より弱い（一般的な）理論 $\mathbb{T}_2$ の1点集合の閉包に属する**：
   $$\mathbb{T}_1 \;\in\; \overline{\{\mathbb{T}_2\}}$$
2. **大域的 $T_1$ 分離公理（およびHausdorff $T_2$ 公理）の不成立**：
   上記(1)において $\mathbb{T}_1 \not\simeq \mathbb{T}_2$ であるから、1点集合 $\{\mathbb{T}_2\}$ は閉集合ではない（$\{\mathbb{T}_2\} \subsetneq \overline{\{\mathbb{T}_2\}}$）。したがって、理論空間 $(\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}}), \tau_{\mathbf{Th}})$ は **$T_1$ 分離公理を満たさず**（ゆえにHausdorff空間でも距離化可能空間でもなく）、異なる理論の階層が閉包を介して重なり合うAlexandrov的・Sierpiński的な非対称位相構造を持つ。
3. **局所比較可能性と大域的全順序の非存在**：
   個別の局所文脈モデル対 $(X, M_X, U)$ を固定すれば第5章命題5.13の局所特殊化前順序 $\le_{(X, M_X)}$ によって理論間の条件付き被覆度を比較できる。一方、互いに独立な算術的閉文の対 $\sigma_1, \sigma_2$（$\mathbf{Th}_{\mathrm{arith}}$ 上ではいずれも標準モデル $\mathbb{N}$ で真なるもの、例えば第2章命題2.18型の互いに独立な Rosser 拡張や無矛盾性文）に対し、非退化な Grothendieck トポス $\mathbf{Con}$ は外部の古典的非標準 $\mathrm{PA}$-モデル（したがって $\mathrm{HA}$-モデル）$M_1 \models \mathrm{PA} + \sigma_1 + \neg\sigma_2$ および $M_2 \models \mathrm{PA} + \neg\sigma_1 + \sigma_2$ の定数層埋め込み $\Delta(M_1), \Delta(M_2)$ を文脈モデル対 $(1, \Delta(M_1)), (1, \Delta(M_2))$ として常に含むため、大域空間全体では互いに比較不能な理論対（$[\![\mathbb{T}_A]\!]_{\Delta(M_1)} > [\![\mathbb{T}_B]\!]_{\Delta(M_1)}$ かつ $[\![\mathbb{T}_A]\!]_{\Delta(M_2)} < [\![\mathbb{T}_B]\!]_{\Delta(M_2)}$）が実際に存在し、すべての局所特殊化前順序と整合する単一の大域的線形順序は存在しない。

**証明**：
(1)準開基の任意の元 $O_{(X, M_X, U)}$ について、$\mathbb{T}_1 \in O_{(X, M_X, U)} \iff U \le [\![\mathbb{T}_1]\!]_{M_X}$ であり、$\mathbb{T}_1 \vdash \mathbb{T}_2$ より $[\![\mathbb{T}_1]\!]_{M_X} \le [\![\mathbb{T}_2]\!]_{M_X}$ であるから、順序の推移律により $U \le [\![\mathbb{T}_2]\!]_{M_X} \iff \mathbb{T}_2 \in O_{(X, M_X, U)}$ が成立する。任意の開集合 $O \in \tau_{\mathbf{Th}}$ は準開基の元の有限交叉の和集合であるため、$\mathbb{T}_1 \in O \implies \mathbb{T}_2 \in O$ がすべての開集合 $O$ で成立する。閉包の定義 $\overline{S} = \{x \mid \forall O \in \tau_{\mathbf{Th}}, \, (x \in O \implies O \cap S \neq \emptyset)\}$ において $S = \{\mathbb{T}_2\}, \, x = \mathbb{T}_1$ と置けば、直ちに $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$ が得られる。
(2)$T_1$ 空間の必要十分条件はすべての1点集合 $\{y\}$ が閉集合（$\overline{\{y\}} = \{y\}$）であることであるが、$\mathbb{T}_2 = \mathrm{HA}, \, \mathbb{T}_1 = \mathrm{HA} + \mathrm{Con}(\mathrm{HA})$ をとれば定理6.15(1)より $\mathbb{T}_1 \not\simeq \mathbb{T}_2$ かつ $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$ となるため、$\overline{\{\mathbb{T}_2\}} \neq \{\mathbb{T}_2\}$ となり $T_1$ 公理は成立しない（なお $\mathbb{T}_2 \notin \overline{\{\mathbb{T}_1\}}$ を示す開近傍も、$\mathrm{PA} + \neg\mathrm{Con}(\mathrm{HA})$ の古典的非標準モデル $M_0$ に対する定数層文脈対 $(1, \Delta(M_0))$ により $O_{(1, \Delta(M_0), 1)}$ として具体的に構成される）。
(3)互いに独立な $\mathbb{N}$-真の算術的閉文 $\sigma_1, \sigma_2$ に対し、$\mathbb{T}_A := (\mathrm{HA}, \{\sigma_1\}), \; \mathbb{T}_B := (\mathrm{HA}, \{\sigma_2\}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ と置く。一階古典論理の完全性定理より $M_1 \models \mathrm{PA} + \sigma_1 + \neg\sigma_2$ および $M_2 \models \mathrm{PA} + \neg\sigma_1 + \sigma_2$ を満たす古典モデルが存在し、定数層関手 $\Delta: \mathbf{Set} \to \mathbf{Con}$ は有限極限・余積・一階論理の解釈を保存するため（非退化性 $0 \not\cong 1$ より $\Delta(1) \not\cong 0$）、文脈モデル対 $(1, \Delta(M_1))$ において $[\![\mathbb{T}_A]\!]_{\Delta(M_1)} = 1 > 0 = [\![\mathbb{T}_B]\!]_{\Delta(M_1)}$ となる。ゆえに開近傍 $O_{(1, \Delta(M_1), 1)}$ は $\mathbb{T}_A \in O_{(1, \Delta(M_1), 1)}$ かつ $\mathbb{T}_B \notin O_{(1, \Delta(M_1), 1)}$ を満たし、$\mathbb{T}_A \notin \overline{\{\mathbb{T}_B\}}$ が従う。同様に $(1, \Delta(M_2))$ より $O_{(1, \Delta(M_2), 1)}$ を通じて $\mathbb{T}_B \notin \overline{\{\mathbb{T}_A\}}$ が従う。よって $\mathbb{T}_A$ と $\mathbb{T}_B$ は $\tau_{\mathbf{Th}}$ の特殊化前順序に関して互いに比較不能であり、すべての局所特殊化前順序と整合する大域的線形順序は存在しない。$\square$

> **備考 8.8-B（大域的非比較可能性と局所的比較可能性の両立）**
> 定理8.8が示すように、文脈的解釈位相 $\tau_{\mathbf{Th}}$ は大域的には $T_1$ 分離公理を満たさず（非ハウスドルフ・非対称）、異なる文脈 $X_1, X_2$ の間では開近傍の包含関係が逆転し得るため、すべての文脈と整合する単一の大域的線形順序は存在しない（これは科学哲学におけるクーンの「共約不可能性」が問題とする文脈間比較の困難と外的な類比を持つが、ここでは同一の算術言語上のモデル文脈による非比較可能性として純粋に位相的に定式化されている）。一方、特定の文脈 $(X, U)$ を共有する開近傍の内部においては、局所特殊化前順序 $\le_X$ によって理論間の比較が可能である。このように、局所的比較可能性と大域的な非 $T_1$ 性が同一の位相空間上で両立する構造を与える。

---

<a id="toc-heading-57"></a>
## 8.4 大域的貼り合わせの非アーベルコホモロジー障害：$\check{H}^2$（Gerbe）と $\check{H}^1$（トルソル）の2段階分離

### 定義 8.9（被覆上の局所モデル族・アーベル群層バンド $L$ を備えたGerbeと基準モデルトルソル）
トポス $\mathbf{Con}$ の対象 $X$ の有効エピ被覆 $\mathcal{U} = \{u_i: U_i \to X\}_{i \in I}$（$\coprod_{i \in I} U_i \twoheadrightarrow X$）と幾何学的理論 $\mathbb{T}$ に対し、各 $U \to X$ 上のモデルとその間の同型射のみからなる亜群（Groupoid）のファイバー圏 $\mathcal{G}_{\mathbb{T}}(U) := \mathrm{Mod}_{\mathrm{iso}}(\mathbb{T}, \mathbf{Con}/U)$（これは $\mathbf{Con}/X$ 上の亜群スタック［Stack in Groupoids］をなす）を考える。このスタックにおける大域対象（Gerbeの**中立化切断 / Neutralizing Section**）とは、文脈 $X$ 全体の上の大域モデル $M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ である。

1. **アーベル群層バンド $L$（Abelian Band）を備えたGiraud Gerbe**：
   亜群スタック $\mathcal{G}_{\mathbb{T}}$ が $X$ 上の**アーベル群層バンド $L$ を備えたGerbe（Abelian Banded Gerbe）**であるとは、$X$ 上のアーベル群層 $L \in \mathrm{Ab}(\mathbf{Con}/X)$ が固定され、以下の条件を満たすことをいう：(i) 被覆 $\mathcal{U}$ 上で局所的に非空（各 $i \in I$ で局所モデル $M_i \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(U_i))$ が存在する）、(ii) 任意の2つの局所モデルが局所的に互いに同型である、かつ (iii) 各局所モデル $M_i$ に対して群層同型 $\iota_i: \underline{\mathrm{Aut}}(M_i) \xrightarrow{\sim} L|_{U_i}$ が与えられ、任意の局所遷移同型 $g: M_j|_V \xrightarrow{\sim} M_i|_V$（$V \to U_{ij}$）および共役写像 $\mathrm{Ad}(g): \underline{\mathrm{Aut}}(M_j)|_V \xrightarrow{\sim} \underline{\mathrm{Aut}}(M_i)|_V$（$\phi \mapsto g \circ \phi \circ g^{-1}$）に対して共役整合性（Band Coherence）
   $$\iota_i|_V \circ \mathrm{Ad}(g) \;=\; \iota_j|_V$$
   が成立すること（すなわち $L$ が局所モデルの自己同型群層と共役不変に整合する**アーベル群層バンド［Abelian Band］**を与えること）。
   （※注：第1段階の2次コホモロジー障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ を定義する対象は一貫してこのアーベル群層バンド $L$ を備えたGerbeであり、一般の非可換自己同型群層トルソルは下記(2)の第2段階の1次コホモロジーにおいてのみ扱われる。）
2. **基準モデル $M_0$ に対する自己同型群層トルソル（主等質空間）**：
   もし $X$ 上に大域的な基準モデル（中立化切断）$M_0 \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ が少なくとも1つ存在するならば（中立Gerbe / Neutral Gerbe）、$M_0$ の内部自己同型群層（一般には非可換群層）を
   $$\mathcal{A}\mathit{ut}(M_0) \;:=\; \underline{\mathrm{Aut}}_{\mathbb{T}}(M_0) \;\in\; \mathrm{Grp}(\mathbf{Con}/X)$$
   と定義する。このとき、局所的に $M_0$ と同型な任意の他の大域モデル $M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ に対し、同型射の層 $\mathcal{I}\mathit{som}(M_0, M)$ は $\mathcal{A}\mathit{ut}(M_0)$ の右作用に関して局所自明な**$\mathcal{A}\mathit{ut}(M_0)$-トルソル（Torsor / 主束）**をなす。

### 命題 8.10（大域モデル存在の2次コホモロジー障害 $H^2(X, L)$ と大域同型還元の1次コホモロジー障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$：Giraud 1971）
文脈 $X$ 上に理論 $\mathbb{T}$ の局所モデル族を与えるGerbe $\mathcal{G}_{\mathbb{T}}$ が考えられているとき、大域モデル（中立化切断）$M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ の存在と大域同型類への分類は、以下の2段階のコホモロジー障害によって特徴づけられる：

1. **【第1段階：大域モデルの存在障害】アーベル群層バンド $L$ に対する2次コホモロジー類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$**：
   $\mathcal{G}_{\mathbb{T}}$ をアーベル群層バンド $L \in \mathrm{Ab}(\mathbf{Con}/X)$ を備えたGerbeとする。
   * **(A) Giraud分類定理による大域モデル存在の特徴づけ**：
     アーベル群層バンド $L$ 上のGerbeの同値類全体は2次層コホモロジー群 $H^2(X, L)$ によって分類され、$\mathcal{G}_{\mathbb{T}}$ には一意な2次障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ が対応する。このとき、**当該のGerbe $\mathcal{G}_{\mathbb{T}}$ に属する大域モデル（中立化切断）$M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ が存在するための必要十分条件は、この2次障害類が零元（自明類）に消滅することである**：
     $$\mathrm{Ob}\left(\mathcal{G}_{\mathbb{T}}(X)\right) \neq \emptyset \;\Longleftrightarrow\; \mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \;=\; 0 \;\in\; H^2(X, L)$$
     したがって、$\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \neq 0$ であるとき、各局所文脈上では整合的なモデルが存在するにもかかわらず、大域的な貼り合わせ障害によって**当該Gerbeに属する大域モデル $M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ は存在しない**。
   * **(B) 強Leray被覆のもとでのČech 2-コサイクル表示 $\check{H}^2(\mathcal{U}, L)$**：
     被覆 $\mathcal{U} = \{U_i \to X\}_{i \in I}$ において、(i) 各 $U_i$ 上に局所モデル $M_i \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(U_i))$ が存在し、(ii) 各2重交差 $U_{ij} = U_i \times_X U_j$ 全体の上で**全域的遷移同型** $g_{ij}: M_j|_{U_{ij}} \xrightarrow{\sim} M_i|_{U_{ij}}$ が存在し、(iii) バンド同一視 $\iota_i: \underline{\mathrm{Aut}}(M_i) \xrightarrow{\sim} L|_{U_i}$ が共役整合性 $\iota_i \circ \mathrm{Ad}(g_{ij}) = \iota_j$ を満たし、さらに (iv) $\mathcal{U}$ が $L$ に関する**強Leray被覆条件** $H^q(U_{i_0 \cdots i_p}, L) = 0$（すべての $q \ge 1, \, p \ge 0$）を満たすとする。このとき、3重交差 $U_{ijk} = U_i \times_X U_j \times_X U_k$ 上での合成のズレ
     $$\kappa_{ijk} \;:=\; \iota_i\left( g_{ij} \circ g_{jk} \circ g_{ik}^{-1} \right) \;\in\; L(U_{ijk})$$
     はアーベル群層 $L$ に係数を持つ2次Čechコサイクルをなし、標準同型 $\check{H}^2(\mathcal{U}, L) \xrightarrow{\sim} H^2(X, L)$ のもとでそのコホモロジー類 $[\kappa_{ijk}] \in \check{H}^2(\mathcal{U}, L)$ が障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}})$ を与える。
2. **【第2段階：基準モデルへの同型還元障害（捻じれ形式）】1次非アーベルコホモロジー集合 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$**：
   ここで第1段階のアーベルバンド仮定を外し、一般の亜群スタック $\mathcal{G}_{\mathbb{T}}$ において大域的な基準モデル $M_0 \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ が存在する（すなわち $M_0$ に局所同型なモデルがなす中立 Gerbe $\mathcal{G}_{\mathbb{T}}^{[M_0]}$ を考える；なお第1段階のアーベルバンド $L$ を備えた Gerbe が $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) = 0$ で中立化した場合には $\mathcal{A}\mathit{ut}(M_0) \cong L$ が可換となり、$\check{H}^1(\mathcal{U}, L)$ は $H^1(X, L)$ の部分アーベル群をなし、Leray 被覆（$H^1(U_i, L) = 0$）のもとまたは全被覆の帰納極限 $\varinjlim_{\mathcal{U}} \check{H}^1(\mathcal{U}, L)$ において $H^1(X, L)$ に一致する）とする。このとき、被覆 $\mathcal{U}$ 上で局所的に $M_0$ と同型（$M|_{U_i} \cong M_0|_{U_i}$）なすべての大域モデル $M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ の大域同型類（$M_0$ の**捻じれ形式 / Twisted Forms**）の集合は、基点付き1次非アーベルČechコホモロジー集合（一般には非可換な自己同型群層 $\mathcal{A}\mathit{ut}(M_0)$ のトルソル同型類集合）と一対一に対応する：
   $$\mathrm{Twist}_{\mathcal{U}}(M_0) \;\xrightarrow{\;\sim\;}\; \check{H}^1\left(\mathcal{U}, \, \mathcal{A}\mathit{ut}(M_0)\right)$$
   ここで大域モデル $M$（局所同型 $\phi_i: M|_{U_i} \xrightarrow{\sim} M_0|_{U_i}$）には1次コサイクル $c_{ij} := \phi_i \circ \phi_j^{-1} \in \mathcal{A}\mathit{ut}(M_0)(U_{ij})$（3重交差上でコサイクル条件 $c_{ij} c_{jk} = c_{ik}$ を満たす）が対応し、**$M$ が大域的にも基準モデル $M_0$ と同型になるための必要十分条件は、その1次コホモロジー類が自明な基点 $[1]$ に一致することである**：
   $$M \;\cong\; M_0 \text{ in } \mathcal{G}_{\mathbb{T}}(X) \;\Longleftrightarrow\; [c_{ij}] \;=\; [1] \;\in\; \check{H}^1\left(\mathcal{U}, \, \mathcal{A}\mathit{ut}(M_0)\right)$$
   したがって、$\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0)) \neq \{[1]\}$ であるとき、大域モデル自体は複数存在するが、局所的には同型である（$M|_{U_i} \cong M_0|_{U_i}$）にもかかわらず、大域的なトポロジーの捻じれによって**単一の基準モデル $M_0$ へと一意に同型還元できない複数の非同型な大域モデル（捻じれ形式）が並立する**。

**証明**：(1)(A)はアーベル群層バンド $L$ を備えたGerbeのGiraud分類定理（Giraud 1971, Chapitre IV; Brylinski 1993, Theorem 5.2.8）による。すなわち、大域対象（中立化切断）$M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ の存在は $\mathcal{G}_{\mathbb{T}}$ が自明Gerbe $\mathrm{Tors}(L)$ とバンド同値であることと同値であり、それは分類類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ が $0$ であることと同値である。(1)(B)の仮定のもとでは、共役整合性 $\iota_i \circ \mathrm{Ad}(g_{ij}) = \iota_j$ と $L$ のアーベル性により、4重交差 $U_{ijkl}$ 上で $\kappa_{ijk} \cdot \kappa_{ikl} = \kappa_{ijl} \cdot \kappa_{jkl}$（加法表記では $(\delta \kappa)_{ijkl} = 0$）が成立して $\kappa_{ijk}$ は $L$-値2-コサイクルとなり、強Leray条件 $H^q(U_{i_0\cdots i_p}, L) = 0$ ($q \ge 1$) によって誘導されるČech-導来関手スペクトル系列の退化により $\check{H}^2(\mathcal{U}, L) \xrightarrow{\sim} H^2(X, L)$ が成立する。(2)の単射性および基点条件は、1-コサイクル $c_{ij} = \phi_i \phi_j^{-1}$ がコバウンダリ $c_{ij} = \psi_i^{-1} \psi_j$ となることと、修正された局所同型 $\psi_i \phi_i: M|_{U_i} \xrightarrow{\sim} M_0|_{U_i}$ が交差上で一致して大域同型 $\Phi: M \xrightarrow{\sim} M_0$ に貼り合わされることが同値であることから従う。また全射性は、任意の1-コサイクル $(c_{ij})$ が定める $M_0|_{U_i}$ 上の降下データ（$c_{ij}: M_0|_{U_{ij}} \xrightarrow{\sim} M_0|_{U_{ij}}$）が、$\mathcal{G}_{\mathbb{T}}$ の亜群スタック性（有効降下）により $X$ 上の大域モデル $M \in \mathrm{Ob}(\mathcal{G}_{\mathbb{T}}(X))$ へと貼り合わされることから従う（Giraud 1971, Chapitre III）。$\square$

> **備考 8.10-A（幾何学的具体例：向き付け可能な多様体上のスピン構造における $H^2$ と $H^1$）**
> 命題8.10の2段階構造の典型的な幾何学的実例は、**向き付け可能な $n$ 次元リーマン多様体 $M$（第1 Stiefel–Whitney類 $w_1(TM) = 0$）上のスピン構造（Spin Structure）**である。回転群の2重被覆中心拡大 $1 \to \mathbb{Z}_2 \to \mathrm{Spin}(n) \to \mathrm{SO}(n) \to 1$ に対し、局所座標近傍 $U_i$ 上では常に局所スピン束が存在し互いに同型である（アーベルバンド $L = \underline{\mathbb{Z}_2}$ を持つスピンGerbe）。
> 1. **第1段階（$H^2$ 存在障害）**：これらを貼り合わせて多様体 $M$ 全体の大域的スピン束を構成できるための必要十分条件は、2次障害類である**第2 Stiefel–Whitney類 $w_2(TM) \in H^2(M, \mathbb{Z}_2)$ が $0$ であること**である（$w_2(TM) \neq 0$ ならば大域スピン構造は存在しない）。
> 2. **第2段階（$H^1$ 同型分類）**：$w_2(TM) = 0$ が満たされて基準スピン構造 $P_0$ が存在するとき、大域的に非同型なスピン構造（捻じれ形式）の同型類全体は **1次コホモロジー群 $H^1(M, \mathbb{Z}_2)$ 上のトルソル**として分類される（$H^1(M, \mathbb{Z}_2) \neq 0$ ならば、局所的にはすべて自明でありながら大域的に同型還元できない複数のスピン構造が存在する）。

> **備考 8.10-B（大域的統合における $\check{H}^2$ 存在障害と $\check{H}^1$ 多元主義の解釈）**
> 命題8.10の2段階の非アーベルコホモロジー障害は、局所的な理論モデルの大域的統合における2種類の障害に対応する：
> 1. **第2次障害 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \neq 0 \in H^2(X, L)$（強Leray被覆下で $\check{H}^2(\mathcal{U}, L) \neq 0$：大域モデルの存在障害）**：各個別文脈 $U_i$ において局所的に妥当な理論モデル $M_i$ が構築され、2者間の交差 $U_{ij}$ で遷移同型が存在したとしても、3重交差 $U_{ijk}$ で整合性のズレ（2-コサイクル障害）が消滅しない場合、当該 Gerbe $\mathcal{G}_{\mathbb{T}}$ に属する単一の大域モデルは存在しない。
> 2. **第1次障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0)) \neq \{[1]\}$（大域モデルの多元的捻じれ）**：仮に大域モデルが存在したとしても（$\mathrm{obs}_2 = 0$）、大域モデルが一意に定まるわけではなく、非自明な自己同型トルソルの分だけ異なる大域モデル（同型でない解釈の族）が並立する。これは局所的には同型な構造であっても、文脈間の貼り合わせの位相的捻じれに応じて複数の非同型な大域モデルが併存し得ることを示している。
> なお、具体的な対象領域においてこれらの障害類（$\mathrm{obs}_2 \in H^2(X, L)$ や $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$）が消滅するか否かは基底サイトや対象領域の実質的条件に依存し、純粋な公理系のみからは決定されない。

### 系 8.11（様相的層化関手 $\mathbf{a}_j$ の非忠実性と Lawvere–Tierney 位相選択の非一意性）
非退化な 1-トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$（第0章定理 0.2(2)）および任意の文脈 $X \in \mathrm{Ob}(\mathbf{Con}_{\mathrm{geom}})$ のスライス・トポス $\mathbf{Con}/X$ 上において、追加の Lawvere–Tierney 位相 $j : \Omega_X \to \Omega_X$ に対する層化反射関手 $\mathbf{a}_j : \mathbf{Con}/X \to \mathrm{Sh}_j(\mathbf{Con}/X)$（$\mathbf{a}_j \dashv i_j$：第2章定義 2.6(4)）について以下が成立する：

1. **非自明な層化関手 $\mathbf{a}_j$ の非忠実性**：$j$-稠密であり同型でない部分対象 $m : U \rightarrowtail V$ が存在するとき、$\mathbf{a}_j(m)$ は同型射となるため、$U$ への制限で一致する相異なる 2 射 $f, g : V \to_X B$（$f \neq g$ かつ $f \circ m = g \circ m$）は $\mathbf{a}_j(f) = \mathbf{a}_j(g)$ へと同一視される。特に $\mathbf{a}_j$ は忠実ではない。
2. **Lawvere–Tierney 位相選択の非一意性**：非退化性 $0 \not\cong 1$ により $\mathbf{Con}_{\mathrm{geom}}$ 上には少なくとも恒等位相 $\mathrm{id}_\Omega$ と退化位相 $j_\top(\varphi) := \top$ が互いに異なり、さらに非ブール的文脈（第5章定理 5.10）においては二重否定位相 $j_{\neg\neg}$ もこれら2つと異なる位相として並立する。加えて、真の中間開部分対象 $0 < U < 1$ に対する開位相 $j_U(\varphi) := (U \Rightarrow \varphi)$（第5章命題 5.9）は常に $j_U \notin \{\mathrm{id}_\Omega, j_\top\}$ であり、$U$ が最小の $\neg\neg$-稠密部分対象でない場合（例えば $\neg U > 0$ を満たす場合）には $j_U \neq j_{\neg\neg}$ も成立する。したがって、採用される追加位相 $j$ は基礎公理（公理 0.1）のみからは一意に決定されない。

**証明**：
(1) 層化関手 $\mathbf{a}_j$ はすべての $j$-稠密モノ射 $m : U \rightarrowtail V$ を同型射へ写す（Johnstone 2002, A4.4）。ゆえに $f \circ m = g \circ m$ から $\mathbf{a}_j(f) \circ \mathbf{a}_j(m) = \mathbf{a}_j(g) \circ \mathbf{a}_j(m)$ となり、$\mathbf{a}_j(m)$ の可逆性より $\mathbf{a}_j(f) = \mathbf{a}_j(g)$ が従う。実際、$m : U \rightarrowtail V$ の特性射 $\chi_m : V \to \Omega_X$ と定数射 $\top_V : V \to \Omega_X$ は、$m$ が非同型ゆえ $\chi_m \neq \top_V$ でありながら $\chi_m \circ m = \top_U = \top_V \circ m$ を満たすため $\mathbf{a}_j(\chi_m) = \mathbf{a}_j(\top_V)$ となり、$\mathbf{a}_j$ は忠実ではない。(2) 非退化性より $\bot \neq \top : 1 \to \Omega$ ゆえ $\mathrm{id}_\Omega(\bot) = \bot \neq \top = j_\top(\bot)$ である。非ブール的文脈では $j_{\neg\neg} \neq \mathrm{id}_\Omega$ かつ $j_{\neg\neg}(\bot) = \bot \neq \top = j_\top(\bot)$ により $\mathrm{id}_\Omega, j_{\neg\neg}, j_\top$ が互いに異なる。さらに $0 < U < 1$ に対し $j_U(U) = 1 > U$ かつ $j_U(0) = \neg U < 1$（$U \neq 0$ より）ゆえ $j_U \notin \{\mathrm{id}_\Omega, j_\top\}$ であり、$\neg U > 0$ ならば $j_U(0) = \neg U \neq 0 = j_{\neg\neg}(0)$ より $j_U \neq j_{\neg\neg}$ が従う（なお Sierpiński トポス $[\mathbf{2}, \mathbf{Set}]$ のように唯一の真の中間部分対象 $U$ が最小の $\neg\neg$-稠密部分対象となるときは $j_U = j_{\neg\neg}$ が一致し得る）。$\square$

> **備考 8.11-B（複数文脈間の貼付障害に対する 2 つの論理学的手続き）**
> 命題 8.10 の大域的貼付障害と系 8.11 を併せると、複数文脈間で大域的な無損失統合が成立しない状況における論理学的手続きは、(1) 追加の Lawvere–Tierney 位相 $j$ を文脈条件に応じて選択し、非忠実な層化関手 $\mathbf{a}_j$ を介して局所的差異を同一視した様相的正当化（第 2 章定義 2.6(4)）を構成するか、(2) 外延的批判関手 $\mathcal{K}_X^\exists$ および哲学関手 $\mathrm{Philo}_0$ によって既存の文脈前提・理論自体を相対化し、別の文脈・上位理論へ更新するか、の 2 通りに整理される。

---

### 表 8.1：理論空間の3領域比較表

| 構造領域 | 数学的定式化 | 位相・コホモロジー的性質 | 認識論的・哲学的意味 |
| :--- | :--- | :--- | :--- |
| **ミクロ領域（局所構造）** | 局所特殊化前順序 $\le_{(X, U)}$（第5章命題5.13） | 反射的・推移的前順序（完備Heyting代数 $\mathrm{Sub}(X)$ 上の包含） | 特定の文脈 $X$ と決定領域 $U$ 内における理論の局所的・条件付き比較可能性（局所的合理性） |
| **メゾ領域（大域位相）** | 文脈的解釈位相 $\tau_{\mathbf{Th}}$（定義8.7、定理8.8） | 非 $T_1$ 性（閉包関係 $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$）、非対称・非Hausdorff | 大域的線形順序の非存在と文脈間比較の制限（大域的非比較可能性） |
| **マクロ領域（貼り合わせ障害）** | 非アーベルコホモロジー $\check{H}^2(\mathcal{U}, L)$ と $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$（命題8.10） | 2次障害類による大域モデル存在判定、1次トルソルによる捻じれ形式分類 | 局所的整合理論の大域的統一可能性（$\check{H}^2$）および統一世界像の解釈学的多元性（$\check{H}^1$） |

---

<a id="toc-heading-58"></a>
## 8.5 意味領域の完備化境界対象（限界概念）とジェネリック拡大の区別

第2章定義2.12で分離した解釈付き理論 $\mathcal{T} = (\mathbb{T}, \mathcal{S}, M)$ において、概念 $c \in \mathrm{Ob}(\mathbb{T})$ が意味領域の内部対象として実現される場合と、完備化の外部境界対象（限界概念）として実現される場合を一般定式化し、さらに後者（形式的完備化）を文脈限定・ジェネリック拡大（強制法的な局所内部対象化）から区別する。

### 定義 8.12（内部実現と $\mathbb{V}_\kappa$-Pro/Ind 完備化境界対象［限界概念］）
Grothendieck宇宙 $\mathbb{V}_\kappa$ に属する小意味領域（例えば有限提示対象がなす小充満部分圏や小理論圏）$\mathcal{S}_0$ に対し、その $\mathbb{V}_\kappa$-小余フィルター極限による自由完備化 $\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ および $\mathbb{V}_\kappa$-小フィルター余極限による自由余完備化 $\mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ への定数図式としての正準充満忠実埋め込みをそれぞれ $i_{\mathrm{Pro}}: \mathcal{S}_0 \hookrightarrow \mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$、$i_{\mathrm{Ind}}: \mathcal{S}_0 \hookrightarrow \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ とおく（Artin–Mazur 1969; Kashiwara–Schapira 2006, Chapter 6）。このとき、本質的像の補クラスとして2種の**完備化境界クラス**を定義する：
$$\partial_{\mathrm{Pro}}\mathcal{S}_0 \;:=\; \mathrm{Ob}\big(\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)\big) \setminus \mathrm{EssIm}(i_{\mathrm{Pro}}), \qquad \partial_{\mathrm{Ind}}\mathcal{S}_0 \;:=\; \mathrm{Ob}\big(\mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)\big) \setminus \mathrm{EssIm}(i_{\mathrm{Ind}})$$
（注：第0章定義0.9・第9章定義9.8における算術的理論圏の無限遠境界 $\partial\mathbf{Th} = \partial_{\mathrm{Pro}}\mathbf{Th}_{\mathrm{arith}}$ はこの一般定義の特殊例である。）

理論 $\mathbb{T}$ の概念 $c \in \mathrm{Ob}(\mathbb{T})$ について、その実現様式を以下の2通りに区別する：

1. **内部実現（Internal Realization）**：解釈 $M: \mathbb{T} \to \mathcal{S}_0$ のもとで $C := M(c) \in \mathrm{Ob}(\mathcal{S}_0)$ として確定し、米田埋め込み $y_{\mathcal{S}_0}(C) = \mathrm{Hom}_{\mathcal{S}_0}(-, C)$ が表現可能関手をなす様式。
2. **境界実現（Boundary Realization / 限界概念［Limit Concept］）**：$\widehat{\mathcal{S}}_0 \in \{\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0), \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)\}$ への拡張解釈 $\widehat{M}: \mathbb{T} \to \widehat{\mathcal{S}}_0$ のもとで像 $\hat{C} := \widehat{M}(c)$ が境界クラス $\partial\mathcal{S}_0$（$\partial_{\mathrm{Pro}}\mathcal{S}_0$ または $\partial_{\mathrm{Ind}}\mathcal{S}_0$）に属する様式。任意の境界対象 $\hat{C} \in \partial\mathcal{S}_0$ は定義より以下の3条件を満たす：
   * **(L1) 圏外性**：$\hat{C} \notin \mathrm{EssIm}(i)$（$\mathcal{S}_0$ 内のいかなる対象とも同型にならない）。
   * **(L2) 全体参照性**：$\hat{C}$ は $\mathcal{S}_0$ 内の（余）フィルター図式 $\{D_\alpha\}_{\alpha \in I}$ による表現可能関手の（余）極限として、$\mathcal{S}_0$ 全体との関係 $\mathrm{Hom}_{\mathbf{Pro}}(\hat{C}, i_{\mathrm{Pro}}(-)) \cong \varinjlim_\alpha \mathrm{Hom}_{\mathcal{S}_0}(D_\alpha, -)$（または $\mathrm{Hom}_{\mathbf{Ind}}(i_{\mathrm{Ind}}(-), \hat{C}) \cong \varinjlim_\alpha \mathrm{Hom}_{\mathcal{S}_0}(-, D_\alpha)$）によってのみ規定される。
   * **(L3) 非定常性（有限非構成性）**：表現図式 $\{D_\alpha\}_{\alpha \in I}$ は定常（essentially constant）ではなく、$\mathcal{S}_0$ 内部の有限操作によって単一の対象へ収束しない。

### 命題 8.13（完備化境界への極限化 $\partial\mathcal{S}_0$ と文脈限定・ジェネリック拡大 $F_X$ の構造的峻別）
小意味領域の形式的完備化 $\mathcal{S}_0 \hookrightarrow \widehat{\mathcal{S}}_0$ における境界対象 $\hat{C} \in \partial\mathcal{S}_0$ の構成と、トポス $\mathbf{Con}$ における文脈限定 $F_X = {!_X}^*: \mathbf{Con} \to \mathbf{Con}/X$ および分類トポスからの幾何学的射引き戻し $f_M^*(U_{\mathbb{T}})$（トポス論的ジェネリック拡大・強制法の構造：Tierney 1972; Mac Lane–Moerdijk 1992, Chapter VI）との間には、以下の3つの構造的差異と関係が成立する：

1. **形式的完備化の普遍的一意性（仮説的分岐の不在）**：
   埋め込み $i_{\mathrm{Pro}}: \mathcal{S}_0 \hookrightarrow \mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$（および $i_{\mathrm{Ind}}: \mathcal{S}_0 \hookrightarrow \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$）は、小余フィルター極限（小フィルター余極限）を持つ圏への普遍性により圏同値を除いて一意に決定される。したがって境界対象 $\hat{C} = \varprojlim_\alpha i_{\mathrm{Pro}}(D_\alpha)$（または $\varinjlim_\alpha i_{\mathrm{Ind}}(D_\alpha)$）の定立は元の圏 $\mathcal{S}_0$ の内部図式のみに依拠し、外部からの新たな仮説的前提の選択による分岐を含まない。
2. **文脈限定・ジェネリック拡大による局所内部対象化と非一意分岐**：
   新たな前提対象 $X \in \mathrm{Ob}(\mathbf{Con})$（あるいは強制条件のサイト上の被覆・幾何学的射 $f_M: \mathbf{Con}/X \to \mathcal{E}[\mathbb{T}]$）を導入すると、解釈 $M_X = f_M^*(U_{\mathbb{T}})$ のもとで概念 $c \in \mathrm{Ob}(\mathbb{T})$ は拡大後のスライス・トポス $\mathbf{Con}/X$ の**内部対象** $(p_C: C_X \to X) \in \mathrm{Ob}(\mathbf{Con}/X)$ として一時的に確定する（定理8.5）。しかしこの内部対象化は導入された前提 $X$ および幾何学的射 $f_M$ の選択に依存し、互いに非同値な前提やモデルへと分岐し得る（第2章命題2.18(2)・本節命題8.10）。
3. **外延的批判関手 $\mathcal{K}_X^{\exists}$ とスライスモナド $\mathbb{M}_{!_X}$ による脱文脈化・再相対化**：
   文脈 $X \not\cong 1_{\mathbf{Con}}$（特に部分終対象でない非自明文脈）における局所内部対象 $(p_C: C_X \to X)$ に外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ を適用すると、終対象非保存性 $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$（第6章定理6.4）およびスライスモナド $\mathbb{M}_{!_X} = F_X \circ \mathcal{K}_X^{\exists}$ の単位 $\eta_{\mathrm{id}_X} = \Delta_X \notin \mathrm{Iso}$（第6章定理6.7(3)）により、局所宇宙で自明化されていた前提 $X$ が大域圏の一対象へと露出し、局所内部対象 $C_X$ は前提 $X$ に依存する一近似へと再び相対化される。

**証明**：(1)は $\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ および $\mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ の自由（余）完備化としての普遍性（Kashiwara–Schapira 2006, Theorem 6.1.8）による。(2)は定理8.5(1)の自然圏同値 $\mathrm{Geom}(\mathbf{Con}/X, \mathcal{E}[\mathbb{T}]) \simeq \mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X)$ および第2章命題2.18(2)・命題8.10による。(3)は第6章定理6.4および定理6.7(3)の直接の帰結である。$\square$

### 表 8.2：完備化境界への極限化（$\partial\mathcal{S}_0$）と文脈限定・ジェネリック拡大（$\mathbf{Con}/X$）の構造比較

| 比較軸 | 完備化境界への極限化（$\partial_{\mathrm{Pro}}\mathcal{S}_0 / \partial_{\mathrm{Ind}}\mathcal{S}_0$） | 文脈限定・ジェネリック拡大（$F_X: \mathbf{Con} \to \mathbf{Con}/X$ / $f_M^*(U_{\mathbb{T}})$） |
| :--- | :--- | :--- |
| **空間の操作** | 元の領域 $\mathcal{S}_0$ に外部前提を足さず、内部図式の形式的（余）極限として境界 $\partial\mathcal{S}_0$ を付加する。 | 新たな前提 $X$（強制条件・幾何学的射 $f_M$）を導入し、スライス・トポス $\mathbf{Con}/X$ へ宇宙を基底変換する。 |
| **対象の位置づけ** | $\mathcal{S}_0$ 内部では未実現の境界対象（限界概念：L1–L3）。 | 拡大後のスライス圏 $\mathbf{Con}/X$ の**内部対象** $M_X(c) = (C_X \to X)$ として局所的に確定する。 |
| **分岐の有無** | 普遍性により一意（仮説的分岐を含まない）。 | 前提 $X$・幾何学的射 $f_M$ の選択に応じて非同値なモデル・宇宙へ分岐する。 |
| **批判による挙動** | 有限提示理論からの非到達性として保持される（第9章定理9.12）。 | 外延的批判関手 $\mathcal{K}_X^{\exists}$ により前提 $X$ が露出し、局所近似へと再相対化される（第6章定理6.4・6.7(3)）。 |

> **備考 8.13-A（数理的注意：境界対象に対する局所計量ゲージの独立性）**
> 境界対象 $\hat{C} \in \partial\mathcal{S}_0$ は圏論的（Pro/Ind 完備化）に定式化されており、$\mathcal{S}_0$ の対象 $X$ から $\hat{C}$ への距離勾配 $d(X, \hat{C}) \in \bar{\mathbb{R}}_+$ は第4章命題4.11（1ステップ反省更新コストゲージ $c_X(\mathbb{T})$）と同様に、追加の局所 $\bar{\mathbb{R}}_+$-豊穣化ゲージを付与して初めて定義される認識論的量である。基礎トポス構造のみから実数距離が自動演繹されるわけではない点に注意されたい（第12章備考12.2-A）。
>

> **備考 8.13-B（限界概念の存在論的ステータスと往復循環）**
> 定義8.12と命題8.13は、境界対象（限界概念）に対して、意味領域の内部対象として存在するとみなす立場とも、内部に存在しない以上対象として扱えないとする立場とも異なる位置づけを与える。限界概念 $\hat{C} \in \partial\mathcal{S}_0$ は、特定領域 $\mathcal{S}_0$ の内部には属さない一方で、完備化 $\widehat{\mathcal{S}}_0$ 上では $\mathcal{S}_0$ 全体との関係によって規定される対象（極限 $\mathbf{Pro}$ または余極限 $\mathbf{Ind}$）として機能する。この枠組みでは、前提 $X$ を導入して概念を局所的に内部対象化する「文脈限定・ジェネリック拡大（$F_X$）」と、その前提を露出させる「脱文脈化・批判（$\mathcal{K}_X^{\exists}$）」、さらに上位文脈 $Y$ への「合目的的再文脈化（$\mathcal{R}_{X \to Y} = F_Y \circ \mathcal{K}_X^{\exists}$）」の往復として概念の更新を記述できる。

### 命題 8.14（完備化境界対象 $\hat{C} \in \partial\mathcal{S}_0$ の稠密性・非コンパクト性・大域切断障害と $\varprojlim^1$ 障害）
Grothendieck宇宙 $\mathbb{V}_\kappa$ に属する小意味領域 $\mathcal{S}_0$（特にスライス・トポス $\mathcal{E}_X = \mathbf{Con}/X$ の有限提示対象・小生成元充満部分圏 $\mathcal{S}_{X,0} \hookrightarrow \mathcal{E}_X$）およびその完備化境界クラス $\partial_{\mathrm{Ind}}\mathcal{S}_0, \, \partial_{\mathrm{Pro}}\mathcal{S}_0$（定義8.12）に対し、以下の4つの数学的性質が成立する：

1. **圏論的稠密性／余稠密性による計量非依存の無限接近可能性**：
   定数埋め込み $i_{\mathrm{Ind}}: \mathcal{S}_0 \hookrightarrow \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ は**稠密関手（Dense Functor）**であり（すなわち任意の $\hat{C} \in \mathrm{Ob}(\mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0))$ はコンマ圏 $(i_{\mathrm{Ind}} \downarrow \hat{C})$ に沿う標準フィルター余極限として一意に復元される）、双対に $i_{\mathrm{Pro}}: \mathcal{S}_0 \hookrightarrow \mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ は**余稠密関手（Codense Functor）**である。したがって、Lawvere計量空間（$\bar{\mathbb{R}}_+$-豊穣化ゲージ）を導入せずに、境界対象 $\hat{C} \in \partial\mathcal{S}_0$ の $\mathrm{EssIm}(i)$ による近似可能性が圏論的に定式化される。さらにスライス・トポス $\mathcal{E}_X = \mathbf{Con}/X$ の内部論理においては、任意の命題 $\varphi: X \to \Omega$ の決定領域 $\mathrm{Dec}(\varphi) = [\![\varphi \lor \neg\varphi]\!]$ が二重否定位相 $j_{\neg\neg}$ に関して稠密（$\neg\neg\mathrm{Dec}(\varphi) = 1_{\mathcal{E}_X}$：第5章定理5.10）となる。
2. **冪等完備性のもとでの非コンパクト性／非余コンパクト性（有限因子分解の不能性）**：
   $\mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ の対象 $K$ が**コンパクト対象（Compact / Finitely Presentable Object）**である（すなわち $\mathrm{Hom}_{\mathbf{Ind}}(K, -)$ がすべての $\mathbb{V}_\kappa$-小フィルター余極限を保存する）ための必要十分条件は、$K$ が本質的像 $\mathrm{EssIm}(i_{\mathrm{Ind}})$ のある対象のレトラクトであることである。特に小圏 $\mathcal{S}_0$ が**冪等完備（Idempotent Complete / Karoubi 完備）**であるとき、コンパクト対象の全体はちょうど $\mathrm{EssIm}(i_{\mathrm{Ind}})$ に一致し、したがって任意の境界対象 $\hat{C} \in \partial_{\mathrm{Ind}}\mathcal{S}_0$ は**非コンパクト対象**である（すなわち恒等射 $\mathrm{id}_{\hat{C}}: \hat{C} \to \varinjlim_{\alpha \in I} i_{\mathrm{Ind}}(D_\alpha)$ はいかなる有限段階 $i_{\mathrm{Ind}}(D_\alpha)$ も経由して因子分解しない）。双対に、$\mathcal{S}_0$ が冪等完備のとき、任意の $\hat{C} \in \partial_{\mathrm{Pro}}\mathcal{S}_0$ は $\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ において**非余コンパクト対象**である。
3. **射影境界における大域切断の非存在（Mittag-Leffler 条件の破れ・層エピ射の非保存）**：
   スライス・トポス $\mathcal{E}_X = \mathbf{Con}/X$ 内の逆系 $\{D_\alpha\}_{\alpha \in I}$ について、各段階 $D_\alpha$ が非空な大域切断 $\Gamma_X(D_\alpha) := \mathrm{Hom}_{\mathcal{E}_X}(1_{\mathcal{E}_X}, D_\alpha) \neq \emptyset$ を持っていても、極限の大域切断 $\Gamma_X(\varprojlim_\alpha D_\alpha) \cong \varprojlim_\alpha \Gamma_X(D_\alpha)$ は空集合 $\emptyset$ となり得る。具体的には、(i) 可算逆系 $\{D_n\}_{n \in \omega^{\mathrm{op}}}$ において $\Gamma_X(r_n): \Gamma_X(D_{n+1}) \to \Gamma_X(D_n)$ が Mittag-Leffler 条件を満たさない場合（例：包含逆系 $D_n = \{k \in \mathbb{N} \mid k \ge n\}$）、(ii) トポス $\mathcal{E}_X$ 内の遷移射 $r_n: D_{n+1} \twoheadrightarrow D_n$ が層としてはエピ射（局所全射）であっても大域切断関手 $\Gamma_X$ がエピ射を保存しない場合、または (iii) 添字圏 $I$ が非可算余フィルター圏の場合（各遷移写像が全射でも逆極限が空となり得る：Waterhouse 1972）にこの現象が生じる。（注：可算逆系 $\omega^{\mathrm{op}}$ において集合写像 $\Gamma_X(r_n)$ 自体がすべて全射かつ $\Gamma_X(D_0) \neq \emptyset$ である場合には、従属選択公理 DC のもとで $\varprojlim_n \Gamma_X(D_n) \neq \emptyset$ となるため、層エピ射と大域全射の区別が不可欠である。）
4. **高次トポス $\mathbf{Con}_\infty/X$ における Milnor 完全列と $\varprojlim^1$ 障害**：
   高次スライス・トポス $\mathbf{Con}_\infty/X$ における基点付き対象と基点を保つ遷移射の可算逆鎖 $\{D_n\}_{n \in \omega^{\mathrm{op}}}$ に対し、大域切断空間の塔 $\{\Gamma_X(D_n)\}_{n \in \omega^{\mathrm{op}}}$（$\mathbf{Spc}_*$ の塔）のホモトピー極限には、基点付き集合の Milnor 完全列（Bousfield–Kan 1972, IX.3.1）
   $$* \longrightarrow \varprojlim_{n}{}^1 \pi_1\!\left(\Gamma_X(D_n)\right) \longrightarrow \pi_0\!\left(\operatorname{holim}_{n} \Gamma_X(D_n)\right) \longrightarrow \varprojlim_{n} \pi_0\!\left(\Gamma_X(D_n)\right) \longrightarrow *$$
   が成立する（ここで一般の非可換基本群の塔に対して $\varprojlim_n{}^1 \pi_1(\Gamma_X(D_n))$ は群ではなく基点付き集合であり、$\pi_0(\operatorname{holim}_n \Gamma_X(D_n)) \to \varprojlim_n \pi_0(\Gamma_X(D_n))$ の基点成分上のファイバーを記述する）。したがって、各近似段階の基本群の逆系 $\{\pi_1(\Gamma_X(D_n))\}$ が非自明な $\varprojlim^1$ 導来極限を持つとき、高次境界対象 $\operatorname{holim}_n D_n$ の連結成分構造は $0$-切断の集合論的極限 $\varprojlim_n \pi_0(\Gamma_X(D_n))$ へと還元されず、$\varprojlim^1$ 障害としてのホモトピー的剰余を保持する。

**証明**：
(1) 任意の $\hat{C} = \varinjlim_{\alpha \in I} i_{\mathrm{Ind}}(D_\alpha) \in \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0)$ に対し、表現可能関手 $\mathrm{Hom}_{\mathbf{Ind}}(i_{\mathrm{Ind}}(-), \hat{C}) \cong \varinjlim_\alpha y_{\mathcal{S}_0}(D_\alpha)$ が $\hat{C}$ の標準フィルター余極限表示を復元すること（Kashiwara–Schapira 2006, Proposition 6.1.9・Theorem 6.4.5）より $i_{\mathrm{Ind}}$ は稠密であり、双対 $\mathbf{Pro}_{\mathbb{V}_\kappa}(\mathcal{S}_0) \simeq \mathbf{Ind}_{\mathbb{V}_\kappa}(\mathcal{S}_0^{\mathrm{op}})^{\mathrm{op}}$ により $i_{\mathrm{Pro}}$ は余稠密である。
(2) $K = \varinjlim_{\alpha \in I} i_{\mathrm{Ind}}(D_\alpha)$ がコンパクトであれば、$\mathrm{id}_K \in \mathrm{Hom}_{\mathbf{Ind}}(K, \varinjlim_\alpha i_{\mathrm{Ind}}(D_\alpha)) \cong \varinjlim_\alpha \mathrm{Hom}_{\mathbf{Ind}}(K, i_{\mathrm{Ind}}(D_\alpha))$ よりある $\alpha_0 \in I$ と射 $s: K \to i_{\mathrm{Ind}}(D_{\alpha_0})$ が存在して $\iota_{\alpha_0} \circ s = \mathrm{id}_K$ となり、$K$ は $i_{\mathrm{Ind}}(D_{\alpha_0})$ のレトラクトである。逆に $i_{\mathrm{Ind}}(A)$ のレトラクトはコンパクト対象である（Kashiwara–Schapira 2006, Proposition 6.4.4）。$\mathcal{S}_0$ が冪等完備ならば $\mathrm{EssIm}(i_{\mathrm{Ind}})$ はレトラクトに関して閉じているため、境界対象 $\hat{C} \notin \mathrm{EssIm}(i_{\mathrm{Ind}})$ はコンパクトたり得ない。$\mathbf{Pro}$ 側も双対により従う。
(3) $\Gamma_X = \mathrm{Hom}_{\mathcal{E}_X}(1_{\mathcal{E}_X}, -)$ は右随伴ゆえすべての小極限を保存し $\Gamma_X(\varprojlim_\alpha D_\alpha) \cong \varprojlim_\alpha \Gamma_X(D_\alpha)$ を満たす。(i) $D_n = \Delta_0(\{k \in \mathbb{N} \mid k \ge n\})$ で $\bigcap_{n} \{k \ge n\} = \emptyset$、(ii) 例えば空間 $S^1$ 上の局所定数層や非自明コホモロジーを持つ短完全列から誘導される層エピ射では $\Gamma_X$ が全射性を保存しない、(iii) は Waterhouse (1972) の定理による。
(4) $\Gamma_X: \mathbf{Con}_\infty/X \to \mathbf{Spc}$ は右随伴ゆえホモトピー極限を保存し $\Gamma_X(\operatorname{holim}_n D_n) \simeq \operatorname{holim}_n \Gamma_X(D_n)$ を満たす。$\mathbf{Spc}_*$ における基点付きファイブレーション塔に対する Milnor 完全列（Bousfield–Kan 1972, Chapter IX, §3.1; Goerss–Jardine 1999, Proposition VI.2.15）を適用すれば主張が直ちに従う。$\square$

> **備考 8.14-A（用語注記：$\mathbf{Ind}$ / $\mathbf{Pro}$ の略称とフィルター／余フィルターの順序論的反転）**
> 記号 $\mathbf{Ind}$ は *Inductive*（帰納的：順系の余極限 $\varinjlim$）、$\mathbf{Pro}$ は *Projective*（射影的：逆系の極限 $\varprojlim$）に由来する（Grothendieck SGA 4）。半順序集合 $(P, \le)$ を「$x \le y \iff x \to y$」と圏視するとき、$\mathbf{Ind}$ の添字となる圏論の**フィルター圏**（任意の 2 元の上に共通元 $x \to z \leftarrow y$ を持つ）は順序論の**順序イデアル（上方有向集合）**に対応し、$\mathbf{Pro}$ の添字となる圏論の**余フィルター圏**（任意の 2 元の下に共通元 $x \leftarrow z \to y$ を持つ）は順序論の**フィルター（下方有向集合）**に対応する。名称が反転する標準慣習に注意されたい。

---

<a id="toc-heading-59"></a>
# 第9章：単価高次トポス・哲学関手 $\mathrm{Philo}$ と終余代数 $\mathrm{Verity}$

本章では、第0章の基礎公理（公理 0.1）で設定された高次ホモトピー概念トポス $\mathbf{Con}_\infty$ の内部構造（単価宇宙階層 $\{\mathcal{U}_\alpha\}$、$0$-切断部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$ とホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$ の区別、$(\infty, 1)$-トポス間の幾何学的射における $n$-切断可換性と対象分類器の変換、反射的様相・安定直交分解系および開閉様相の断裂四角形、ならびに単体的HoTTのRezk型による有向ホム型 $\mathrm{hom}_A(x, y)$）を定式化する（第9.1節・第9.2節）。その上で、$\mathrm{HA}$ に標準モデルで真なる有限追加公理集合 $A_{\mathbb{T}}$ を付加した有限拡張提示の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$（厳密終対象 $1_{\mathrm{Th}} := (\mathrm{HA}, \varnothing)$）上の1段階自己反省拡張関手（哲学関手）$\mathrm{Philo}_0(\mathbb{T}) := (\mathrm{HA}, A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\})$ と正準忘却自然変換 $\pi: \mathrm{Philo}_0 \Rightarrow \mathrm{Id}$ を定義し（定義9.8・定義9.9）、Pro-圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ へのPro-延長 $\mathrm{Philo} := \mathbf{Pro}(\mathrm{Philo}_0)$ の余フィルター付き逆極限保存性（補題9.10）、反復射の整合性による終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ の構成と普遍性（定理9.11）、Gödelの第2不完全性定理の4つの適用仮定を明示した余代数射非存在と極限境界配置 $\mathrm{Verity} \in \partial\mathbf{Th}$（定理9.12および単価宇宙表現を分離した条件付き系9.13）、ならびに非標準モデルを基点とする1段階反省乖離空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$（命題9.14）を証明する。

---

<a id="toc-heading-60"></a>
## 9.1 単価高次トポス $\mathbf{Con}_\infty$ と $0$-切断部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$・ホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$ の峻別

### 定義 9.1（高次概念トポス $\mathbf{Con}_\infty$ における同一性型・切断階層・単価公理）
局所デカルト閉 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の内部言語であるホモトピー型理論（Homotopy Type Theory; HoTT：Voevodsky 2010; Cisinski 2014; Shulman 2019）において、以下の基本構造を定義する：

1. **マルティン＝レーフ同一性型（パス空間）$\mathrm{Id}_A(x, y)$**：
   任意の型（対象）$A \in \mathcal{U}_\alpha$ と要素 $x, y: A$ に対し、$x$ から $y$ への道（Path / 同値性の証明項）がなす型を $\mathrm{Id}_A(x, y)$（または $x =_A y$）と記す。反射律により定数パス $\mathrm{refl}_x: \mathrm{Id}_A(x, x)$ が存在する。
2. **$n$-切断階層（Truncation Hierarchy）**：
   整数 $n \ge -2$ に対し、型 $A$ が **$n$-切断型（$n$-type / $n$-truncated object）**であるとは、以下のように帰納的に定義されることをいう：
   * $A$ が **$(-2)$-切断型（可縮型 / Contractible Type）**であるとは、$\mathrm{isContr}(A) := \sum_{c: A} \prod_{x: A} \mathrm{Id}_A(c, x)$ が有居であること（$A \simeq \mathbf{1}$）。
   * $A$ が **$(n+1)$-切断型**であるとは、任意の $x, y: A$ に対してパス空間 $\mathrm{Id}_A(x, y)$ が $n$-切断型であること。
   特に、**$(-1)$-切断型**は高々1つの要素しか持たない**命題（Mere Proposition）**であり、**$0$-切断型**はすべてのパス空間 $\mathrm{Id}_A(x, y)$ が命題となる**集合（h-Set / 離散的1-対象）**である。
3. **Voevodskyの単価公理（Univalence Axiom）**：
   累積的宇宙階層 $\{\mathcal{U}_i\}_{i < \omega}$ の各宇宙 $\mathcal{U}_i$ において、任意の型 $A, B: \mathcal{U}_i$ に対し、同一性パスをホモトピー同値射 $\mathrm{Eq}(A, B)$ へ写す正準写像 $\mathrm{idtoequiv}_{A, B}: \mathrm{Id}_{\mathcal{U}_i}(A, B) \to \mathrm{Eq}(A, B)$ はそれ自身ホモトピー同値である：
   $$\mathrm{Id}_{\mathcal{U}_i}(A, B) \;\xrightarrow{\;\simeq\;}\; (A \simeq B)$$

### 命題 9.2（$0$-切断部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$ とホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$ の区別：Lurie 2009, 5.5.6, 6.4.1）
$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ から導かれる2つの1-圏、すなわち **$0$-切断対象の充満部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$** と **ホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$** は、以下の通り異なる圏論的性質を持ち、区別される：

1. **$0$-切断充満部分圏 $\tau_{\le 0}\mathbf{Con}_\infty \simeq \mathbf{Con}_{\mathrm{geom}}$（Grothendieck 1-トポス）**：
   $\mathbf{Con}_\infty$ の対象のうち $0$-切断対象（高次ホモトピー群 $\pi_k(X) = 0 \text{ for } k \ge 1$ を満たす離散対象）のみからなる充満部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$ は、包含関手 $i_0: \tau_{\le 0}\mathbf{Con}_\infty \hookrightarrow \mathbf{Con}_\infty$ に対する左随伴として $0$-切断反射関手 $\tau_{\le 0}: \mathbf{Con}_\infty \to \tau_{\le 0}\mathbf{Con}_\infty$（$\tau_{\le 0} \dashv i_0$、これは有限積を保存する：第0章定理0.2(2)）を備え、Grothendieck 1-トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$ をなす。第1章〜第6章および第8章で展開した1-トポスの構造はすべてこの $\tau_{\le 0}\mathbf{Con}_\infty$ の内部に位置づけられる。
2. **ホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$（非トポス）**：
   一方、$\mathbf{Con}_\infty$ の**すべての高次対象**をそのまま対象として残し、射の空間の連結成分集合 $\mathrm{Hom}_{\mathrm{h}\mathbf{Con}_\infty}(X, Y) := \pi_0\mathrm{Map}_{\mathbf{Con}_\infty}(X, Y)$ をホム集合として定めた1-圏（ホモトピー圏）$\mathrm{h}\mathbf{Con}_\infty$ は、一般には引き戻しやコイコライザーを持たず、トポスにはならない（ただし、$X, Y \in \mathrm{Ob}(\tau_{\le 0}\mathbf{Con}_\infty)$ に制限した充満部分圏においては $\mathrm{Map}_{\mathbf{Con}_\infty}(X, Y)$ 自身が $0$-切断されるため、$\tau_{\le 0}\mathbf{Con}_\infty$ は $\mathrm{h}\mathbf{Con}_\infty$ の充満部分圏として埋め込まれる）。

**証明**：Lurie (2009)『Higher Topos Theory』Proposition 5.5.6.18 および §6.4.5（Proposition 6.4.5.7 / Remark 6.4.5.10）による。$\square$

> **備考 9.2-A（数理的注意：依存型理論のコヒーレンス解消——CwF・局所宇宙構成および単体前層モデルと立方体集合モデルの対比）**
> 1. **スライス圏の正当化射とコヒーレンス問題**：局所デカルト閉な概念トポス $\mathbf{Con}_{\mathrm{geom}}$（および $(\infty, 1)$-トポス $\mathbf{Con}_\infty$）のスライス圏 $\mathbf{Con}/X$ における基本随伴トリプル $\Sigma_{p_A} \dashv p_A^* \dashv \Pi_{p_A}$（第2章事実 2.3）は、依存型理論（MLTT / HoTT）の $\Sigma$ 型・代入・$\Pi$ 型と対応し、文脈依存的正当化射 $h: p_A \to_X p_B$（第2章定義 2.6）は拡張文脈上の項 $X, x:A \vdash h(x): B$（すなわち $h \in \mathrm{Tm}(X.A, B[p_A])$）に対応する。ただし圏論的引き戻しは同型（高次では弱同値）までしか一意でないため、型理論が要求する厳密代入則 $A[\mathrm{id}_X] = A,\; A[\sigma \circ \tau] = (A[\sigma])[\tau]$ との間にコヒーレンス問題が生じる。
> 2. **1-圏における厳密化（CwF と局所宇宙構成）**：1-トポス $\mathbf{Con}_{\mathrm{geom}}$ においては、Dybjer の **Category with Families（CwF）** $(\mathcal{C}, \mathrm{Ty}, \mathrm{Tm})$ 上で基底圏の引き戻し選択（splitting）を固定した上で、文脈 $X$ 上の型 $A \in \mathrm{Ty}(X)$ を普遍テンプレート射 $u_A: E_A \to V_A$ と分類射 $\chi_A: X \to V_A$ の 4 つ組 $(V_A, E_A, u_A, \chi_A)$ として定義する Lumsdaine–Warren（2015）の**局所宇宙構成（Local Universe Construction）**により、代入が分類射の厳密合成 $\chi_A \circ \sigma$ へ帰着され、コヒーレンス問題が解消される。
> 3. **$(\infty, 1)$-トポスにおける厳密化（単体前層モデルと立方体集合モデルの対比）**：公理 0.1 の $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ における無限次コヒーレンス問題は、目的に応じて以下の 2 つの相補的モデルにより解消される：
>    * **単体前層 Cisinski モデル構造＋累積的普遍宇宙表示（外在的・モデル論的厳密化）**：任意の Grothendieck $(\infty, 1)$-トポスは、単体前層圏 $\mathbf{sPSh}(\mathcal{C})$ 上の局所化 Cisinski モデル構造という厳密 1-圏上の Quillen モデル圏 $\mathcal{M}$ で表示され、Kapulkin–Lumsdaine（2021）および Shulman（2019）により、公理 0.1 の累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ に対応する普遍 Kan ファイブレーションの累積列 $\pi_i: \tilde{U}_i \to U_i$ が構成される（第10章命題 10.6）。型を分類射 $\chi_A: X \to U_i$ と定義することで、射の合成 $\chi_A \circ \sigma$ の厳密結合律とファイブレーションの引き戻し安定性が同時に保証される。
>    * **立方体集合モデル（CCHM：内在的・計算論的厳密化）**：単体前層モデルが古典集合論と選択公理に依拠し一価性を非構成的公理にとどめるのに対し、立方体前層圏 $\mathbf{PSh}(\square)$ に基づく立方体型理論モデル（Cohen–Coquand–Huber–Mörtberg 2018）は、区間対象 $\mathbb{I}$ と次元変数 $i: \mathbb{I}$ を構文に内在化し、パス型 $\mathrm{Path}_A(a_0, a_1)$ の端点評価を定義的等号とするとともに、引き戻しと厳密可換な合成構造（Kan filling）および Glue 型により一価性を計算可能な定理として導出し、規格性（Canonicity）を保証する。前者が公理 0.1 の一般的なモデル論的無矛盾性基盤を与え、後者が Cubical Agda 等での計算的実装・形式検証の基盤を与える。
>

> **備考 9.2-B（同一性パス空間と内包的証明区別・論証空間の可縮性および普遍宇宙と文脈指示の分離）**
> 単価高次トポス $\mathbf{Con}_\infty$ において、対象 $A$ の項 $x, y : A$ の間の同一性型 $\mathrm{Id}_A(x, y)$ は、2値的真理値（$0$ または $1$）ではなく、それ自身が幾何学的構造を持つ「同一性パスの空間」である。2つの項が同一視される（$x =_A y$ が有居である）場合であっても、そこへ至る同定・証明の経路（パス $p \in \mathrm{Id}_A(x, y)$）は複数存在し得、高次ホモトピー群 $\pi_k(\mathrm{Id}_A(x, y))$ は外延的同定だけでは潰されない「同定経路の差異」を保持する（この「同一の指示的同定に対する多様な経路」という構造は、第11章の様相内包とは異なる次元において、フレーゲ的な「意義（Sinn）」の差異と緩やかな類比を持つ）。様相論の観点からは、任意の別導出が一意な変形パスによって縮約される可縮なファイバー（$(-2)$-切断）が一意的な論証的帰着に対応するのに対し、複数の連結成分 $\pi_0$ や非自明なループ $\pi_1 \neq 0$ を持つ証明空間は、事実的媒介や経路選択に依存する論証の多様性を表現する。また備考 9.2-A の CwF・局所宇宙構成および普遍ファイブレーション列による厳密化は、概念の普遍的構造テンプレート（$u_A / \pi_i$）と特定文脈 $X$ からの分類・指示の働き（$\chi_A: X \to U_i$）とを分離し、文脈移行に伴う代入を射の合成としてコヒーレンス誤差なく定式化する構造的意義を持つ。

### 命題 9.3（$(\infty, 1)$-トポス間の幾何学的射における写像空間・$n$-切断可換性および対象分類器の変換：Lurie 2009, 5.5.6, 6.1.6, 6.3.1）
2つの $(\infty, 1)$-トポス $\mathcal{E}_1, \mathcal{E}_2$ の間の幾何学的射 $f = (f^* \dashv f_*) : \mathcal{E}_2 \to \mathcal{E}_1$（左随伴 $f^* : \mathcal{E}_1 \to \mathcal{E}_2$ が有限極限および任意の小余極限を保存する随伴対）に関して、1-トポスの幾何学的射（第8章命題8.6）と比較して以下の3つの高次構造が成立する：

1. **幾何学的射の $(\infty, 1)$-圏 $\mathrm{Fun}^*(\mathcal{E}_1, \mathcal{E}_2)$**：
   $\mathcal{E}_1$ から $\mathcal{E}_2$ への有限極限保存左随伴関手（幾何学的射の逆像成分）の全体 $\mathrm{Fun}^*(\mathcal{E}_1, \mathcal{E}_2)$ は $(\infty, 1)$-圏をなし、その最大亜群コアは幾何学的射の写像空間 $\mathrm{Map}_{\mathbf{RTop}_\infty}(\mathcal{E}_2, \mathcal{E}_1)$ を与える。2つの逆像関手 $f_1^*, f_2^* \in \mathrm{Fun}^*(\mathcal{E}_1, \mathcal{E}_2)$ の間の同値自体が空間 $\mathrm{Map}_{\mathrm{Fun}^*(\mathcal{E}_1, \mathcal{E}_2)}^{\simeq}(f_1^*, f_2^*)$ をなし、高次ホモトピー群を保持し得る。
2. **Postnikov 塔（$n$-切断）との可換性**：
   すべての整数 $n \ge -2$ に対し、逆像関手 $f^* : \mathcal{E}_1 \to \mathcal{E}_2$ は $n$-切断反射関手 $\tau_{\le n}$ と自然に可換である：
   $$f^* \circ \tau_{\le n} \;\simeq\; \tau_{\le n} \circ f^* \;:\; \mathcal{E}_1 \longrightarrow \mathcal{E}_2$$
   したがって、任意の対象 $X \in \mathcal{E}_1, \, Y \in \mathcal{E}_2$ と比較射 $g : f^*(X) \to Y$ に対し、Postnikov 塔 $X \to \cdots \to \tau_{\le 1} X \to \tau_{\le 0} X \to \tau_{\le -1} X$ に沿った各次元の誘導射 $\tau_{\le n}(g) : f^*(\tau_{\le n} X) \simeq \tau_{\le n}(f^* X) \to \tau_{\le n}(Y)$ が定まり、$n = -1$（命題切断）や $n = 0$（集合切断）で同値であっても $n \ge 1$ で非同値となる現象が次元ごとに分離される。
3. **対象分類器（単価宇宙）の変換**：
   $\mathcal{E}_1$ における $\kappa$-小射の対象分類器（単価宇宙）$\mathcal{U}_{1, \kappa}$ 上の普遍族を $f^*$ で引き戻した族は、十分大きな正則基数 $\lambda \ge \kappa$ に対する $\mathcal{E}_2$ の対象分類器 $\mathcal{U}_{2, \lambda}$ への正準分類射
   $$\chi_f \;:\; f^*\!\left(\mathcal{U}_{1, \kappa}\right) \longrightarrow \mathcal{U}_{2, \lambda}$$
   を誘導する。一般には $\chi_f$ は同値射でもモノ射（$(-1)$-切断射）でもなく、$\chi_f$ のホモトピーファイバーおよび像の補構造が、$\mathcal{E}_1$ の型宇宙から $\mathcal{E}_2$ の型宇宙への変換における対象同定の縮退と未分類対象の存在を測る。

**証明**：(1) は Lurie (2009, Definition 6.3.1.1・6.3.1.5・§6.3.1) による。(2) は左完全左随伴関手が $n$-切断および $n$-連結射を保存すること（Lurie 2009, Proposition 5.5.6.28）による。(3) は $(\infty, 1)$-トポスにおける十分大きな正則基数に対する対象分類器の存在（Lurie 2009, Theorem 6.1.6.8）および、有限極限保存左随伴 $f^*$ が相対 $\kappa$-コンパクト射をある十分大きな $\lambda \ge \kappa$ に対する相対 $\lambda$-コンパクト射へ送るため、普遍族の引き戻しが $\mathcal{U}_{2, \lambda}$ によって分類されることによる。$\square$

> **備考 9.3-A（数理構造の性質と限界：宇宙サイズ上昇と Postnikov 収束条件）**
> 1. 命題9.3(3) において、$f^*$ は相対 $\kappa$-コンパクト射の基数上限 $\kappa$ を一般には保存しないため、像の分類には $\lambda \ge \kappa$ のサイズ調整が必要となる。
> 2. 命題9.3(2) において、すべての $n \ge -2$ で $\tau_{\le n}(g)$ が同値であること（$\infty$-連結性）から $g : f^*(X) \to Y$ 自体の同値が従うのは、$\mathcal{E}_2$ が**ハイパー完備（Hypercomplete）**である場合（Lurie 2009, §6.5.2）に限られる。一般の $(\infty, 1)$-トポスでは、Postnikov 塔の極限による復元にはハイパー完備性（または対象が $n$-切断されていること）という追加条件を要する。
>

> **備考 9.3-B（高次翻訳における経路空間・単価同一性および切断次元ごとの共約性）**
> 命題9.3は、第8章命題8.6で扱った1-トポス間の幾何学的射を単価 $(\infty, 1)$-トポスへ拡張した際に生じる構造的差異を示している。第1に、幾何学的射の全体が $(\infty, 1)$-圏 $\mathrm{Fun}^*(\mathcal{E}_1, \mathcal{E}_2)$ をなすため、異なる翻訳間の同値性自体が複数の経路（高次射）を持ち得、翻訳の多義性が空間として保持される。第2に、単価公理（定義9.1(3)）のもとで構造的同値 $f^*(X) \simeq Y$ が同一性パスに対応するため、複数の翻訳同値の自由度は自己同型群のループとして表現される。第3に、$f^*$ がすべての $n$-切断と可換であるため、Postnikov 塔に沿って「命題レベル（$\tau_{\le -1}$）や外延レベル（$\tau_{\le 0}$）では一致しているにもかかわらず、証明経路や対称性の構造（$\tau_{\le n}, \, n \ge 1$）において断絶が生じる」という段階的な共約性の診断が可能となる。さらに分類射 $\chi_f : f^*(\mathcal{U}_{1, \kappa}) \to \mathcal{U}_{2, \lambda}$ は、個別の概念だけでなく型宇宙そのものの変換における区別の縮退や未分類領域の存在を対象レベルで可視化する。

### 定義 9.4（高次トポス $\mathbf{Con}_\infty$ における反射的様相・安定直交分解系および開閉様相：Rijke–Shulman–Spitters 2020）
単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の各宇宙 $\mathcal{U}_i$（$i < \omega$）上において、自己写像 $\bigcirc : \mathcal{U}_i \to \mathcal{U}_i$ と自然変換（単位射）$\eta_X : X \to \bigcirc X$ の組が**高次様相（Modality）**であるとは、$\eta_Y$ がホモトピー同値となる対象（**$\bigcirc$-様相的対象**）の充満部分宇宙 $\mathcal{U}_{i, \bigcirc} \hookrightarrow \mathcal{U}_i$ に関して以下の2条件を満たすことをいう：

1. **普遍的反射性（冪等モナド性）**：任意の $X : \mathcal{U}_i$ と任意の $Y : \mathcal{U}_{i, \bigcirc}$ に対し、前合成写像 $(-) \circ \eta_X : \mathrm{Map}(\bigcirc X, Y) \xrightarrow{\simeq} \mathrm{Map}(X, Y)$ がホモトピー同値であること（帰結として $\eta_{\bigcirc X}, \bigcirc(\eta_X) : \bigcirc X \xrightarrow{\simeq} \bigcirc\bigcirc X$ となる）。
2. **$\Sigma$-閉包（ファイバー安定性）**：底空間 $B : \mathcal{U}_i$ とその上の型家族 $E : B \to \mathcal{U}_i$ について、$B \in \mathcal{U}_{i, \bigcirc}$ かつすべての $b : B$ で $E(b) \in \mathcal{U}_{i, \bigcirc}$ ならば、依存和 $\Sigma_{b : B} E(b) \in \mathcal{U}_{i, \bigcirc}$ であること。

このとき、射 $f : A \to B$ のすべてのホモトピーファイバー $F = \mathrm{fib}_b(f)$ が $\bigcirc F \simeq \mathbf{1}$ を満たすとき $f$ を**$\bigcirc$-接続的射（$\bigcirc$-connected map）**、すべてのファイバー $F$ が $\mathcal{U}_{i, \bigcirc}$ に属するとき $f$ を**$\bigcirc$-様相的射（$\bigcirc$-modal map）**と定義する。特に公理 0.1 の $\mathbf{Con}_\infty$ において、以下は代表的な高次様相を与える：

* **$n$-切断様相** $\tau_{\le n} = \|-\|_n$（$n \ge -2$：定義 9.1(2)・命題 9.3(2)）および**層化様相** $\mathbf{a}_J$（左完全様相 / lex modality）。
* **高次開様相（Open Modality）**：$(-1)$-切断命題 $P : \mathcal{U}_i$ に対し $\bigcirc_P(X) := (P \to X) = X^P$（左完全様相であり、$\mathcal{U}_{i, \bigcirc_P}$ はスライス $(\infty, 1)$-トポス $\mathbf{Con}_\infty / P$ の宇宙に対応する）。
* **高次閉様相（Closed Modality）**：$(-1)$-切断命題 $P : \mathcal{U}_i$ に対し ${\Large\bullet}_P(X) := X * P := X \amalg_{X \times P} P$（ホモトピー押し出しによるジョイン；一般には左完全ではない）。

### 命題 9.5（安定直交分解同値・様相の交わりおよび高次開閉様相の断裂四角形：Rijke–Shulman–Spitters 2020）
単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の各宇宙 $\mathcal{U}_i$（$i < \omega$）上において、以下が成立する：

1. **安定直交分解系との同値性**：$\mathcal{U}_i$ 上の高次様相 $(\bigcirc, \eta)$ を与えることは、引き戻しに関して安定な直交分解系 $(\mathcal{L}_\bigcirc, \mathcal{R}_\bigcirc)$（任意の射 $f : A \to B$ が $\bigcirc$-接続的射 $e \in \mathcal{L}_\bigcirc$ と $\bigcirc$-様相的射 $m \in \mathcal{R}_\bigcirc$ の合成 $A \xrightarrow{e} I \xrightarrow{m} B$ へホモトピー一意に分解される構造）を与えることと同値である。
2. **複数様相の交わり**：2つのアクセス可能様相 $\bigcirc_1, \bigcirc_2$ に対し、共通の様相的対象の充満部分宇宙 $\mathcal{U}_{i, \bigcirc_1} \cap \mathcal{U}_{i, \bigcirc_2}$ は再び $\Sigma$-閉な反射的部分宇宙をなし、その反射子として交わり様相 $\bigcirc_1 \wedge \bigcirc_2$ が定まる。
3. **高次開閉様相の断裂四角形（Fracture Square）**：任意の $(-1)$-切断命題 $P$ と型 $X : \mathcal{U}_i$ に対し、単位射から誘導される可換図式はホモトピー引き戻し（断裂四角形）をなす：
   $$X \;\simeq\; \bigcirc_P(X) \;\times_{{\Large\bullet}_P(\bigcirc_P(X))}\; {\Large\bullet}_P(X)$$
   特に $0$-切断層 $\tau_{\le 0}\mathbf{Con}_\infty \simeq \mathbf{Con}_{\mathrm{geom}}$ の真理値対象 $\Omega$（$(-1)$-切断型）へ制限すると、$\bigcirc_P$ は第5章命題 5.9(1) の開 Lawvere–Tierney 位相 $j_P(\varphi) = (P \Rightarrow \varphi)$ に、${\Large\bullet}_P$ は閉位相 $j^P(\varphi) = (\varphi \lor P)$ にそれぞれ一致する。

**証明**：(1) は Rijke–Shulman–Spitters (2020, Theorem 1.34) による。(2) は各 $\mathcal{U}_{i, \bigcirc_k}$ が $\Sigma$-閉ゆえその交わりも $\Sigma$-閉であり、アクセス可能様相（局所化）の合併生成元による局所化として反射子 $\bigcirc_1 \wedge \bigcirc_2$ が構成されることによる（同論文 §3.3）。(3) は開様相の左完全性・閉様相の構成および断裂四角形の定理（同論文 Theorem 3.1・§3.4）による。$(-1)$-切断型 $\varphi$ への制限では $(P \to \varphi) \simeq (P \Rightarrow \varphi)$ かつ $\|\varphi * P\|_{-1} \simeq (\varphi \lor P)$ となるため、1-トポスの開・閉 Lawvere–Tierney 位相と一致する。$\square$

> **備考 9.5-A（数理構造の性質と限界：様相の合成・1-トポス随伴様相との極性分離・追加様相の公理的階層）**
> 1. **様相の合成の非自明性**：命題9.5(2) の交わり $\bigcirc_1 \wedge \bigcirc_2$ とは異なり、2つの様相の単純な合成 $\bigcirc_1 \circ \bigcirc_2$ は一般には冪等モナドとならず、$\Sigma$-閉包も自動的には保存されない。
> 2. **1-トポス基本随伴様相との極性の対応**：第5章定義 5.1・命題 5.9 および第6章定理 6.7 の通り、単一射 $f : X \to Y$ に伴う随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ が $\mathbf{Con}/Y$ 上に誘導する $\mathcal{C}_f = \Sigma_f f^*$（特に $T_X = (-)\times X$）は**コモナド**、$\mathcal{M}_f = \Pi_f f^*$（特に $\Box_X = (-)^X$）は**モナド**であり、事実性（$\Box_R(P) \le P$）を満たす S4 開核コモナド $\Box_R = \forall_{p_1} p_2^*$ は反射的・推移的関係 $R \rightarrowtail W \times W$ に由来する別構造である。高次開様相 $\bigcirc_P(X) = X^P$ は、$(-1)$-切断対象 $P$ に対するモナド $\Box_P = \mathcal{M}_{!_P}$ の高次トポス版に対応する。
> 3. **様相の公理的3階層（基礎公理・サイト仕様パラメータ・局所ゲージ）**：本体系に現れる様相は、公理的地位に応じて次の3階層に区分される：(i) **第1級（基礎公理から自動演繹）**——基本随伴様相 $\mathcal{C}_f, \mathcal{M}_f$、批判随伴 $\mathcal{K}_X^\exists \dashv F_X \dashv \mathcal{K}_X^\forall$、$n$-切断 $\tau_{\le n}$、層化 $\mathbf{a}_J$、開閉様相 $(\bigcirc_P, {\Large\bullet}_P)$、二重否定位相 $j_{\neg\neg}$；(ii) **第2級（追加の幾何学的・計算論的サイト仕様）**——凝集3連様相 $\int \dashv \flat \dashv \sharp$（外部の凝集4連随伴 $\Pi_0 \dashv \Delta_0 \dashv \Gamma \dashv \nabla$ の内部様相表現：第4章備考4.6-A・第6章備考6.6-A）、平坦コモナド $\flat$ を用いた二重文脈クリスプ型理論（$\Gamma_{\mathrm{ess}} \;\|\; \Delta_{\mathrm{fact}} \vdash p : P$：Shulman 2018）、および単体的 Rezk 構造（第9.2節）；(iii) **第3級（局所観測ゲージ）**——$\bar{\mathbb{R}}_+$-計量近傍（第4章）および Giry 確率モナド（第11章）。基礎公理（公理 0.1）のみの内部言語には第2級のクリスプ構造 $\flat$ は自動的には備わらない。
>

> **備考 9.5-B（高次様相の概念論的解釈：直交分解・開閉様相と断裂四角形・複数様相の共存）**
> 定義9.4および命題9.5は、1-トポスの真理値 $\Omega$ 上の局所作用素（第5章）を、「概念」という概念 $\mathbf{C}_i = \mathcal{U}_i$ そのものの上の幾何学的様相演算子へ拡張する枠組みを与える。
> 1. **直交分解による揺らぎと規定の分離、および $\Sigma$-閉包による文脈積層整合性**：安定直交分解系 $(\mathcal{L}_\bigcirc, \mathcal{R}_\bigcirc)$ は、任意の規定射 $f : A \to B$ を「様相基準 $\bigcirc$ のもとで差異が一点に縮約される表層的・偶然的揺らぎ（$\bigcirc$-接続的射）」と「基準のもとで不変に保たれる構造的規定（$\bigcirc$-様相的射）」へと一意に分離する。また $\Sigma$-閉包条件は、基準 $\bigcirc$ のもとで純粋な文脈 $B$ の上に純粋な概念家族 $E(b)$ を積層した複合概念 $\Sigma_{b:B} E(b)$ が、同じ基準のもとで純粋性を保つという文脈構成の推移的整合性に対応する。
> 2. **高次開閉様相と断裂四角形による「文脈への没入」と「括弧入れ（エポケー）」の統合**：$(-1)$-切断命題 $P$ に対する開様相 $\bigcirc_P(X) = X^P$ は、前提 $P$ を引き受けてスライス $\mathbf{Con}_\infty/P$ の内部（内部必然の領域）へ視野を限定する操作に対応する。これに対し閉様相 ${\Large\bullet}_P(X) = X * P$ は、前提 $P$ が成り立つ領域を一点へ押し潰して無化する現象学的エポケー（括弧入れ）に対応する。直観主義的高次トポスでは両者は排他的な直和には分解されず、重複境界 ${\Large\bullet}_P(\bigcirc_P(X))$ 上での引き戻し（断裂四角形 $X \simeq \bigcirc_P(X) \times_{{\Large\bullet}_P(\bigcirc_P(X))} {\Large\bullet}_P(X)$）として元の概念 $X$ を再構成する。
> 3. **複数様相の共存**：単一の宇宙 $\mathbf{Con}_\infty$ 上に観測解像度（$n$-切断 $\tau_{\le n}$）、大域的整合性（層化 $\mathbf{a}_J$）、文脈開閉（$\bigcirc_P, {\Large\bullet}_P$）などの複数様相を同時に載せ、共通の様相的対象を切り出す交わり $\bigcirc_1 \wedge \bigcirc_2$ を構成できる。これにより、外部の到達可能性フレームを都度付加する代わりに、宇宙内部の様相の束として多層的な概念分析が整理される。

---

<a id="toc-heading-61"></a>
## 9.2 単体的HoTTのRezk型による有向ホム型 $\mathrm{hom}_A(x, y)$ の構成

### 定義 9.6（単体的対象・Segal条件・Rezk完備性と有向ホム型 $\mathrm{hom}_A(x, y)$：Riehl–Shulman 2017）
公理 0.1 の $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 上の単体的対象の圏 $\mathrm{Fun}(\Delta^{\mathrm{op}}, \mathbf{Con}_\infty)$ における単体的対象 $A_\bullet : \Delta^{\mathrm{op}} \to \mathbf{Con}_\infty$（各 $[n] \in \Delta$ に $n$-単体対象 $A_n \in \mathbf{Con}_\infty$ を対応させる反変図式）を考える。1-単体（有向1-射）の対象 $A_1$ と0-単体（対象）の対象 $A_0$ の間の始点・終点射影 $\langle d_1, d_0 \rangle: A_1 \to A_0 \times A_0$ に沿った各点 $(x, y) : 1 \to A_0 \times A_0$ 上のホモトピーファイバーを、$A_\bullet$ における $x$ から $y$ への**有向ホム対象（Directed Hom-Object / 有向ホム型）**と定義する：
$$\mathrm{hom}_A(x, y) \;:=\; \mathrm{fib}_{(x, y)}\left( \langle d_1, d_0 \rangle: A_1 \longrightarrow A_0 \times A_0 \right)$$
単体的対象 $A_\bullet \in \mathrm{Fun}(\Delta^{\mathrm{op}}, \mathbf{Con}_\infty)$ が以下の2条件を満たすとき、$A_\bullet$ を $\mathbf{Con}_\infty$ における**完備Segal対象（Complete Segal Object / Rezk対象 / 内部 $(\infty, 1)$-圏）**と呼ぶ：

1. **Segal条件（有向合成の一意性）**：任意の $n \ge 2$ に対し、スパイン包含 $\Delta^1 \amalg_{\Delta^0} \Delta^1 \amalg_{\Delta^0} \cdots \amalg_{\Delta^0} \Delta^1 \hookrightarrow \Delta^n$ が誘導する制限射 $A_n \xrightarrow{\simeq} A_1 \times_{A_0} \cdots \times_{A_0} A_1$ が $\mathbf{Con}_\infty$ において同値であること（これにより有向ホム対象のホモトピー的合成写像 $\circ: \mathrm{hom}_A(y, z) \times \mathrm{hom}_A(x, y) \to \mathrm{hom}_A(x, z)$ が結合律を満たして一意に定まる）。
2. **Rezk完備性（局所単価性）**：$A_\bullet$ 内の可逆な有向射（同型射）がなす部分対象 $\mathrm{iso}_A(x, y) \hookrightarrow \mathrm{hom}_A(x, y)$ が、対象空間 $A_0$ の対称なマルティン＝レーフ同一性パス空間と正準に同値であること（同値には、退化射 $s_0 : A_0 \to A_{\mathrm{eq}} \hookrightarrow A_1$ が同値であること）：
   $$\mathrm{Id}_{A_0}(x, y) \;\xrightarrow{\;\simeq\;}\; \mathrm{iso}_A(x, y) \;\hookrightarrow\; \mathrm{hom}_A(x, y)$$

（※注：上記の構成は公理 0.1 の $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 上で外部的な単体的対象の圏 $\mathrm{Fun}(\Delta^{\mathrm{op}}, \mathbf{Con}_\infty)$ 内に直接定義される。一方、この完備Segal対象を内部型理論の言語で構文的に記述するには、単価HoTTに加えて厳密な単体的図形層（shape layer：$\Delta^n$）と拡張型（extension types）の公理を要する Riehl–Shulman（2017）の単体的HoTTを用いる必要があり、その内部言語では $A_n$ が $A^{\Delta^n}$（特に $A_0 \simeq A^{\Delta^0}, \, A_1 \simeq A^{\Delta^1}$）として表記され、完備Segal対象は **Rezk型（Rezk Type）**に対応する。）

### 命題 9.7（有向規定空間 $\mathrm{hom}_A(x, y)$ の非対称性と対称コア $\mathrm{Id}_A(x, y)$ の分離）
任意のRezk型（内部高次概念圏）$A$ とその対象 $x, y: A_0$ に対し、有向ホム型 $\mathrm{hom}_A(x, y)$ は一般に対称ではなく（$\mathrm{hom}_A(x, y) \not\simeq \mathrm{hom}_A(y, x)$）、一方、双方向の可逆な翻訳が成立する対称コア（Core $\infty$-Groupoid）の部分においてのみ単価な同一性パス空間 $\mathrm{Id}_{A_0}(x, y) \simeq \mathrm{iso}_A(x, y)$ と一致する。

**証明**：定義9.6のRezk完備性条件そのもの、および順序圏 $\Delta^1 = \{0 \to 1\}$ において $\mathrm{hom}_{\Delta^1}(0, 1) \simeq \mathbf{1}$ であるが $\mathrm{hom}_{\Delta^1}(1, 0) \simeq \mathbf{0}$ となることから直ちに従う。$\square$

> **備考 9.7-B（Rezk型の有向ホム型と概念規定の不可逆性）**
> 単体的HoTTにおけるRezk型の有向ホム型 $\mathrm{hom}_A(x, y)$ は、対称な同一性パス空間 $\mathrm{Id}_{A_0}(x, y)$ とは異なり、一般に不可逆な方向性を持つ規定射の空間を表現する。「$x$ が $y$ を規定する（$x \to y$）」という関係は一般に有向であり、逆向きの規定（$y \to x$）を自動的には伴わない。Rezk完備性（局所単価性）は、この非対称な規定構造のうち「双方向に可逆な同型規定 $\mathrm{iso}_A(x, y)$」のみが対称な同一性パス $\mathrm{Id}_{A_0}(x, y)$ に一致することを保証する。これにより、可逆な同一性（対称コア）と一般の有向規定（有向ホム型）が単価高次枠組みの中で併せて扱われる。

---

<a id="toc-heading-62"></a>
## 9.3 算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$・1段階哲学関手 $\mathrm{Philo}_0$ とPro-延長 $\mathrm{Philo}$ の極限保存性

### 定義 9.8（算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ と $\mathbb{V}_{\kappa_{\mathrm{site}}}$-Pro完備化 $\mathbf{Th}_\infty$）
基準の外部Grothendieck宇宙を $\mathcal{U}_0^{\mathrm{ext}} := \mathbb{V}_{\kappa_{\mathrm{site}}}$（$\omega \in \mathbb{V}_{\kappa_{\mathrm{site}}}$、第0章の $\mathcal{U}_0$ に対応）と固定し、以下の $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小前順序圏および埋め込み関手を定義する：

1. **有限拡張提示算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$（構文表示の固定）**：
   Gödel番号付けおよび無矛盾性文 $\mathrm{Con}(\mathbb{T})$ を一意に確定するため、対象を森田同値類ではなく**特定の有限追加公理集合の提示**として定義する。すなわち、固定された算術的言語 $\mathcal{L}_{\mathrm{arith}}$ 上で、Heyting算術 $\mathrm{HA}$ に標準自然数モデル $\mathbb{N}$ で真なる有限個の閉文からなる追加公理集合 $A_{\mathbb{T}} \subset \mathrm{Sent}(\mathcal{L}_{\mathrm{arith}})$（$\mathbb{N} \models A_{\mathbb{T}}$）を付加した有限拡張提示理論 $\mathbb{T} := (\mathrm{HA}, A_{\mathbb{T}})$ 全体がなす集合を $\mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ とする（$\mathrm{HA}$ の標準モデル健全性と $\mathbb{N} \models A_{\mathbb{T}}$ により、すべての対象 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は標準モデル $\mathbb{N}$ に関して健全、特に無矛盾かつ $\Sigma^0_1$-健全である）。なお、一階直観主義理論 $\mathbb{T}$ は全称量化 $\forall$・含意 $\to$ を含むためそのままでは第8章定義8.1の幾何学的理論ではないが、各一階論理式に新述語記号を導入する **Morley化（Morleyization：Johnstone 2002, D1.5.13）**による幾何学的理論化 $\mathbb{T}^{\mathrm{M}}$ を経由して分類トポス $\mathcal{E}[\mathbb{T}^{\mathrm{M}}]$（以下文脈上明らかな場合は略記して $\mathcal{E}[\mathbb{T}]$）を構成するとき、Morita同値 $\mathcal{E}[\mathbb{T}_1^{\mathrm{M}}] \simeq \mathcal{E}[\mathbb{T}_2^{\mathrm{M}}]$ は対象集合上の外部同値関係として区別する。
2. **前順序射の向きと厳密終対象 $1_{\mathrm{Th}} := (\mathrm{HA}, \varnothing)$**：
   2つの理論 $\mathbb{T}_1 = (\mathrm{HA}, A_{\mathbb{T}_1}), \, \mathbb{T}_2 = (\mathrm{HA}, A_{\mathbb{T}_2}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ の間の射集合を、直観主義演繹関係 $\mathbb{T}_1 \vdash \bigwedge A_{\mathbb{T}_2}$（すなわちすべての $\psi \in A_{\mathbb{T}_2}$ に対して $\mathbb{T}_1 \vdash \psi$ が成立すること）によって定める：
   $$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}_1, \mathbb{T}_2) \;:=\; \begin{cases} \{*\} & (\mathbb{T}_1 \vdash \bigwedge A_{\mathbb{T}_2} \text{ のとき}) \\ \varnothing & (\text{それ以外のとき}) \end{cases}$$
   これにより $\mathbf{Th}_{\mathrm{arith}}$ は **$\mathbb{V}_{\kappa_{\mathrm{site}}}$-小前順序圏（Preorder Category）**（任意の2対象間の射は高々1つ）となる（この射 $\mathbb{T}_1 \to \mathbb{T}_2$ は、逆向きの一階構文圏の標準包含解釈 $\mathcal{C}_{\mathbb{T}_2} \to \mathcal{C}_{\mathbb{T}_1}$、および Morley化を経由した分類トポス間の幾何学的射 $\mathcal{E}[\mathbb{T}_1^{\mathrm{M}}] \to \mathcal{E}[\mathbb{T}_2^{\mathrm{M}}]$ の向きに対応する）。空集合 $\varnothing$ に対しては任意の $\mathbb{T}$ で $\mathbb{T} \vdash \bigwedge \varnothing$ が自明に成立するため、**$1_{\mathrm{Th}} := (\mathrm{HA}, \varnothing)$ は $\mathbf{Th}_{\mathrm{arith}}$ の厳密な終対象**となる（一意射 $!_{\mathbb{T}}: \mathbb{T} \to 1_{\mathrm{Th}}$）。
3. **$\mathbb{V}_{\kappa_{\mathrm{site}}}$-Pro完備化圏 $\mathbf{Th}_\infty$ と定数Pro対象への埋め込み $i_{\mathrm{Th}}$**：
   $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ の $\mathbb{V}_{\kappa_{\mathrm{site}}}$-Pro完備化圏（すべての $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余フィルター付き逆系図式 $\{\mathbb{T}_i\}_{i \in I}$ を対象とし、$\mathrm{Hom}_{\mathbf{Th}_\infty}(\{\mathbb{T}_i\}_{i \in I}, \{\mathbb{S}_j\}_{j \in J}) := \varprojlim_{j \in J} \varinjlim_{i \in I} \mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}_i, \mathbb{S}_j)$ を射集合とする圏：Grothendieck SGA 4, Exposé I; Artin–Mazur 1969）を
   $$\mathbf{Th}_\infty \;:=\; \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$$
   と定義し、各理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ を1点添字圏上の定数Pro-対象として送る**定数Pro対象への正準充満忠実埋め込み**を $i_{\mathrm{Th}}: \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty$ と記す。

### 定義 9.9（1段階自己反省拡張関手［哲学関手］$\mathrm{Philo}_0: \mathbf{Th}_{\mathrm{arith}} \to \mathbf{Th}_{\mathrm{arith}}$ と正準忘却自然変換 $\pi$）
前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ 上の自己関手 $\mathrm{Philo}_0$ および自然変換 $\pi: \mathrm{Philo}_0 \Rightarrow \mathrm{Id}_{\mathbf{Th}_{\mathrm{arith}}}$ を以下の通り構文論的に定義する：

1. **対象への作用（Gödel無矛盾性命題の有限反省付加）**：
   任意の理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対し、同一の固定された原始再帰的証明コード体系に基づく $\mathbb{T}$ の標準的証明述語を $\mathrm{Prov}_{\mathbb{T}}(p, \ulcorner \varphi \urcorner)$ とし、無矛盾性文を $\mathrm{Con}(\mathbb{T}) := \neg \exists p \in N.\, \mathrm{Prov}_{\mathbb{T}}(p, \ulcorner \bot \urcorner)$ と置く。これを追加公理集合に付加した有限拡張提示理論を
   $$\mathrm{Philo}_0(\mathbb{T}) \;:=\; \left(\mathrm{HA}, \; A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\}\right)$$
   と定義する。$\mathbb{N} \models A_{\mathbb{T}}$ と $\mathrm{HA}$ の健全性により $\mathbb{T}$ は無矛盾であるため $\mathbb{N} \models \mathrm{Con}(\mathbb{T})$ が成立し、よって $\mathbb{N} \models A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\}$ すなわち $\mathrm{Philo}_0(\mathbb{T}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ が保証される。
2. **演繹定理の算術化と可証性条件 D1・D2 による関手性**：
   $\mathbf{Th}_{\mathrm{arith}}$ において射 $\mathbb{T}_1 \to \mathbb{T}_2$ が存在する（すなわち $\mathbb{T}_1 \vdash \bigwedge A_{\mathbb{T}_2}$ である）とする。このとき演繹定理の算術化と $\mathrm{HA}$ の形式化された Hilbert–Bernays–Löb 可証性条件 **D1**（$\mathbb{T}_1 \vdash \varphi \implies \mathrm{HA} \vdash \mathrm{Pr}_{\mathbb{T}_1}(\ulcorner \varphi \urcorner)$）および **D2**（$\mathrm{HA} \vdash \mathrm{Pr}_{\mathbb{T}_1}(\ulcorner \varphi \to \psi \urcorner) \to (\mathrm{Pr}_{\mathbb{T}_1}(\ulcorner \varphi \urcorner) \to \mathrm{Pr}_{\mathbb{T}_1}(\ulcorner \psi \urcorner))$）により、$\mathbb{T}_2$ の有限追加公理 $\bigwedge A_{\mathbb{T}_2}$ の各証明は $\mathbb{T}_1$ で再現可能であるため $\mathrm{HA} \vdash \mathrm{Pr}_{\mathbb{T}_2}(\ulcorner \bot \urcorner) \to \mathrm{Pr}_{\mathbb{T}_1}(\ulcorner \bot \urcorner)$ が成立し、その対偶として $\mathrm{HA} \vdash \mathrm{Con}(\mathbb{T}_1) \to \mathrm{Con}(\mathbb{T}_2)$ が得られる。したがって $\mathrm{Philo}_0(\mathbb{T}_1) \vdash \bigwedge (A_{\mathbb{T}_2} \cup \{\mathrm{Con}(\mathbb{T}_2)\})$ が成立し、一意的な射 $\mathrm{Philo}_0(\mathbb{T}_1) \to \mathrm{Philo}_0(\mathbb{T}_2)$ が誘導される。$\mathbf{Th}_{\mathrm{arith}}$ は前順序圏であるため、恒等射と合成の保存則は自動的に成立する。
3. **正準忘却自然変換 $\pi: \mathrm{Philo}_0 \Rightarrow \mathrm{Id}_{\mathbf{Th}_{\mathrm{arith}}}$**：
   各 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}})$ に対し $A_{\mathbb{T}} \subseteq A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\}$ より $\mathrm{Philo}_0(\mathbb{T}) \vdash \bigwedge A_{\mathbb{T}}$ が成り立つため、一意な忘却射 $\pi_{\mathbb{T}}: \mathrm{Philo}_0(\mathbb{T}) \to \mathbb{T}$ が定まり、前順序圏の一意性により自然性可換図式が成立する。

### 補題 9.10（Pro圏の余フィルター極限完備性と関手延長 $\mathrm{Philo} \simeq \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathrm{Philo}_0)$ の余フィルター極限保存性）
定義9.8の Pro-完備化圏 $\mathbf{Th}_\infty := \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$ において以下が成立する：

1. **$\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余フィルター極限完備性**：SGA 4, Exposé I, §8.10.15 により、$\mathbf{Th}_\infty$ はすべての $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余フィルター極限（特に可算 $\omega^{\mathrm{op}}$-逆鎖の極限）を持つ。
2. **延長関手 $\mathrm{Philo}$ の存在と余フィルター極限保存性**：SGA 4, Exposé I, Proposition 8.8.3 の双対（Pro完備化の普遍性）を $F := i_{\mathrm{Th}} \circ \mathrm{Philo}_0: \mathbf{Th}_{\mathrm{arith}} \to \mathbf{Th}_\infty$ に適用することで、$i_{\mathrm{Th}} \circ \mathrm{Philo}_0 \simeq \mathrm{Philo} \circ i_{\mathrm{Th}}$ を満たし、すべての $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余フィルター極限（特に $\omega^{\mathrm{op}}$-逆鎖の極限）を保存する自己関手
   $$\mathrm{Philo} \;:=\; \widehat{F} \;\simeq\; \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathrm{Philo}_0) \;:\; \mathbf{Th}_\infty \longrightarrow \mathbf{Th}_\infty$$
   が自然同値を除いて一意に得られる：
   $$\mathrm{Philo}\left( \varprojlim_{n < \omega} \mathbb{X}_n \right) \;\xrightarrow{\;\simeq\;}\; \varprojlim_{n < \omega} \mathrm{Philo}(\mathbb{X}_n)$$
また $\mathbf{Th}_{\mathrm{arith}}$ が前順序圏であるため、終対象 $1_{\mathrm{Th}} = (\mathrm{HA}, \varnothing)$ 上の忘却射列 $p_n := \pi_{\mathrm{Philo}_0^n(1_{\mathrm{Th}})}: \mathrm{Philo}_0^{n+1}(1_{\mathrm{Th}}) \to \mathrm{Philo}_0^n(1_{\mathrm{Th}})$ に対して射の一意性から $\pi_{\mathrm{Philo}_0^n(1_{\mathrm{Th}})} = p_n = \mathrm{Philo}_0^n(!_{\mathrm{Philo}_0(1_{\mathrm{Th}})})$ が成立する。

**証明**：(1) は Grothendieck–Verdier (SGA 4, Exposé I, §8.10.15) より、(2) は同 Exposé I, Proposition 8.8.3 の双対（および Artin–Mazur 1969, Appendix）を $F := i_{\mathrm{Th}} \circ \mathrm{Philo}_0$ に適用することにより直接得られる。また $\mathrm{Philo}_0^{n+1}(1_{\mathrm{Th}}) \to \mathrm{Philo}_0^n(1_{\mathrm{Th}})$ のホム集合は前順序圏において高々1元であるため、$\pi_{\mathrm{Philo}_0^n(1_{\mathrm{Th}})}$ と $\mathrm{Philo}_0^n(!_{\mathrm{Philo}_0(1_{\mathrm{Th}})})$ は一致する。$\square$

> **備考 9.9-B（自己反省としての哲学関手 $\mathrm{Philo}_0 / \mathrm{Philo}$ と反復的拡張）**
> 哲学における「批判を通じた新たな理論の提示（自己反省）」を、定義9.9は「理論 $\mathbb{T}$ の内部における推論の前提である『体系 $\mathbb{T}$ の無矛盾性 $\mathrm{Con}(\mathbb{T})$』を明示的な公理として付加し、一段階上位の理論 $\mathrm{Philo}_0(\mathbb{T})$ を構成する操作」として構文論的に定式化している。Gödelの第2不完全性定理により、無矛盾な算術的理論 $\mathbb{T}$ の無矛盾性 $\mathrm{Con}(\mathbb{T})$ は $\mathbb{T}$ の内部では証明不可能であり、それを公理として付加した体系は元の $\mathbb{T}$ と同値ではない新しい理論 $\mathrm{Philo}_0(\mathbb{T})$ となる。補題9.10におけるPro-圏 $\mathbf{Th}_\infty$ への延長 $\mathrm{Philo}$ は、この無矛盾性の反省的付加が有限段階で完結せず（定理9.11–9.12）、新カント派やフッサールが「無限の課題（*unendliche Aufgabe*）」と呼んだように、有限の理論体系が自己の前提を段階的に拡張し続ける反復過程およびそのPro-極限構造として定式化されることを示している。

---

<a id="toc-heading-63"></a>
## 9.4 終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ の構成・余代数射の非存在（未達性）と1段階空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0)$

### 定理 9.11（反省逆鎖と終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ の構成および普遍性の直接証明）
終対象 $1_{\mathrm{Th}} = (\mathrm{HA}, \varnothing)$（Pro-圏における終対象 $1_{\mathbf{Th}_\infty} := i_{\mathrm{Th}}(1_{\mathrm{Th}})$）に対し、補題9.10の忘却射 $p_n = \pi_{\mathrm{Philo}_0^n(1_{\mathrm{Th}})} = \mathrm{Philo}_0^n(!_{\mathrm{Philo}_0(1_{\mathrm{Th}})})$ による $\omega^{\mathrm{op}}$-逆鎖
$$1_{\mathrm{Th}} \;\xleftarrow{\;p_0\;}\; \mathrm{Philo}_0(1_{\mathrm{Th}}) \;\xleftarrow{\;p_1\;}\; \mathrm{Philo}_0^2(1_{\mathrm{Th}}) \;\xleftarrow{\;p_2\;}\; \cdots \;\xleftarrow{\;p_{n-1}\;}\; \mathrm{Philo}_0^n(1_{\mathrm{Th}}) \;\xleftarrow{\quad}\; \cdots$$
のPro-圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ における極限対象（Pro-対象としての逆鎖表示 $\mathbb{T}_\infty = \{\mathrm{Philo}_0^n(1_{\mathrm{Th}})\}_{n<\omega}$、標準射影 $\mathrm{pr}_n: \mathbb{T}_\infty \to i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$）を
$$\mathrm{Verity} \;:=\; \mathbb{T}_\infty \;:=\; \varprojlim_{n < \omega} i_{\mathrm{Th}}\left(\mathrm{Philo}_0^n(1_{\mathrm{Th}})\right) \;\in\; \mathrm{Ob}(\mathbf{Th}_\infty)$$
と定める。このとき、$\mathbb{T}_\infty$ は自己関手 $\mathrm{Philo}: \mathbf{Th}_\infty \to \mathbf{Th}_\infty$ の**終余代数（Terminal Coalgebra）**をなし、構造射 $\omega_{\mathrm{Ver}}: \mathbb{T}_\infty \xrightarrow{\simeq} \mathrm{Philo}(\mathbb{T}_\infty)$ は同型射となる。

**証明**：

1. **構造同型 $\omega_{\mathrm{Ver}}$ とその逆射 $v = \omega_{\mathrm{Ver}}^{-1}$ の構成**：
   補題9.10の $\omega^{\mathrm{op}}$-逆極限保存性により、射影成分 $\mathrm{pr}_n^{\mathrm{Philo}} := \mathrm{Philo}(\mathrm{pr}_n): \mathrm{Philo}(\mathbb{T}_\infty) \to \mathrm{Philo}(i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))) \simeq i_{\mathrm{Th}}(\mathrm{Philo}_0^{n+1}(1_{\mathrm{Th}}))$ は $\mathrm{Philo}(\mathbb{T}_\infty)$ を極限錐とする。ここで $\bar{p}_n := i_{\mathrm{Th}}(p_n): i_{\mathrm{Th}}(\mathrm{Philo}_0^{n+1}(1_{\mathrm{Th}})) \to i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ と置けば、極限 $\mathbb{T}_\infty$ の普遍性により、各 $n$ で射影成分
   $$\mathrm{pr}_n \circ v \;:=\; \bar{p}_n \circ \mathrm{pr}_n^{\mathrm{Philo}} \;:\; \mathrm{Philo}(\mathbb{T}_\infty) \longrightarrow i_{\mathrm{Th}}\left(\mathrm{Philo}_0^n(1_{\mathrm{Th}})\right)$$
   を満たす一意な射 $v: \mathrm{Philo}(\mathbb{T}_\infty) \to \mathbb{T}_\infty$ が定まる。これはシフト逆鎖極限の極限交換同型であるため、逆射 $\omega_{\mathrm{Ver}} := v^{-1}: \mathbb{T}_\infty \xrightarrow{\simeq} \mathrm{Philo}(\mathbb{T}_\infty)$ を持つ同型射である。
2. **終余代数の普遍性の直接検証**：
   任意の $\mathrm{Philo}$-余代数 $(\mathbb{X}, \beta: \mathbb{X} \to \mathrm{Philo}(\mathbb{X}))$ をとる。終対象 $1_{\mathbf{Th}_\infty}$ への一意射 $u_0 := {!_{\mathbb{X}}}: \mathbb{X} \to 1_{\mathbf{Th}_\infty}$ を基点とし、帰納的に
   $$u_{n+1} \;:=\; \mathrm{Philo}(u_n) \circ \beta \;:\; \mathbb{X} \longrightarrow \mathrm{Philo}\left(i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))\right) \;\simeq\; i_{\mathrm{Th}}\left(\mathrm{Philo}_0^{n+1}(1_{\mathrm{Th}})\right)$$
   と定義する。このとき、補題9.10の $p_n = \mathrm{Philo}_0^n(!_{\mathrm{Philo}_0(1_{\mathrm{Th}})})$ および $1_{\mathbf{Th}_\infty}$ の終対象性（$\bar{p}_0 \circ u_1 = u_0$）から帰納的に整合性
   $$\bar{p}_n \circ u_{n+1} \;=\; \bar{p}_n \circ \mathrm{Philo}(u_n) \circ \beta \;=\; \mathrm{Philo}(\bar{p}_{n-1} \circ u_n) \circ \beta \;=\; \mathrm{Philo}(u_{n-1}) \circ \beta \;=\; u_n$$
   がすべての $n \ge 0$ で成立する。極限 $\mathbb{T}_\infty$ の普遍性により、すべての $n$ で $\mathrm{pr}_n \circ u = u_n$ を満たす一意な射 $u: \mathbb{X} \to \mathbb{T}_\infty$ が定まり、各 $n$ で $\mathrm{pr}_n \circ v \circ \mathrm{Philo}(u) \circ \beta = \bar{p}_n \circ \mathrm{Philo}(\mathrm{pr}_n \circ u) \circ \beta = \bar{p}_n \circ \mathrm{Philo}(u_n) \circ \beta = \bar{p}_n \circ u_{n+1} = u_n = \mathrm{pr}_n \circ u$ となるため $v \circ \mathrm{Philo}(u) \circ \beta = u$ すなわち $\omega_{\mathrm{Ver}} \circ u = \mathrm{Philo}(u) \circ \beta$（余代数準同型性）が成立する。逆に任意の余代数射 $u': (\mathbb{X}, \beta) \to (\mathbb{T}_\infty, \omega_{\mathrm{Ver}})$ に対しても、帰納法により $\mathrm{pr}_n \circ u' = u_n$ が強制されるため一意性も示される。$\square$

### 定理 9.12（Gödelの第2不完全性定理の適用仮定と余代数射非存在・真理 $\mathrm{Verity}$ の未達性）
任意の理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ は、Gödelの第2不完全性定理の適用に必要な以下の**4つの仮定**をすべて満たす：

* **（仮定①：原始再帰的公理化可能性）**：$\mathrm{HA}$ に有限個の閉文 $A_{\mathbb{T}}$ を付加した $\mathbb{T}$ の公理集合は原始再帰的であり、証明関係 $\mathrm{Prov}_{\mathbb{T}}(p, \ulcorner \varphi \urcorner)$ は原始再帰的述語として表現される。
* **（仮定②：$\mathrm{HA}$ の包含）**：$\mathbb{T}$ は Heyting 算術 $\mathrm{HA}$（したがって Robinson 算術 $\mathrm{Q}$ の基本公理および帰納法図式）を含む。
* **（仮定③：標準モデル健全性による無矛盾性）**：$\mathbb{N} \models A_{\mathbb{T}}$ と $\mathrm{HA}$ の標準モデル健全性により $\mathbb{T}$ は無矛盾である（$\mathbb{T} \not\vdash \bot$）。
* **（仮定④：同一証明コード体系と $\Sigma^0_1$-完全性による D1〜D3 の充足）**：すべての $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ が同一の標準的 Gödel 番号付け・証明コード体系を共有し、$\mathrm{HA}$ における形式化された $\Sigma^0_1$-完全性により Hilbert–Bernays–Löb の可証性条件 **D1・D2・D3**（特に $\mathrm{HA} \vdash \mathrm{Pr}_{\mathbb{T}}(\ulcorner \varphi \urcorner) \to \mathrm{Pr}_{\mathbb{T}}(\ulcorner \mathrm{Pr}_{\mathbb{T}}(\ulcorner \varphi \urcorner) \urcorner)$）が成立する。

この4仮定のもとで、以下の2つの不可能性・未達性定理が成立する：

1. **余代数構造射 $\alpha: \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ の非存在と非不動点性**：
   Gödelの第2不完全性定理により $\mathbb{T} \not\vdash \mathrm{Con}(\mathbb{T})$ であるため、定義9.8(2)の意味における**余代数構造射 $\alpha: \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ は存在しない**：
   $$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}\left(\mathbb{T}, \, \mathrm{Philo}_0(\mathbb{T})\right) \;=\; \varnothing \qquad \left(\text{特に } \mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}\right)$$
2. **極限境界配置（$\mathrm{Verity} \in \partial\mathbf{Th}$）と定数Pro像との非同型性**：
   いかなる有限拡張提示理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ の定数Pro像 $i_{\mathrm{Th}}(\mathbb{T})$ も、終余代数 $\mathrm{Verity} = \mathbb{T}_\infty$ と同型にならず、極限境界クラス $\partial\mathbf{Th} = \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$ に属する：
   $$\mathrm{Iso}_{\mathbf{Th}_\infty}\left( i_{\mathrm{Th}}(\mathbb{T}), \, \mathbb{T}_\infty \right) \;=\; \varnothing \qquad \left(\text{すなわち } \mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}\right)$$

**証明**：

1. 仮定①〜④のもとで Gödel の第2不完全性定理（および Löb の定理）が適用され、$\mathbb{T} \not\vdash \mathrm{Con}(\mathbb{T})$ が成立する。定義9.8(2)および定義9.9(1)により、射 $\alpha: \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T}) = (\mathrm{HA}, A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\})$ が存在するための必要十分条件は $\mathbb{T} \vdash \bigwedge(A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\})$ 特に $\mathbb{T} \vdash \mathrm{Con}(\mathbb{T})$ であることだから、$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$（したがって $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$）が直ちに従う。
2. もしある $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対して同型射 $h: i_{\mathrm{Th}}(\mathbb{T}) \xrightarrow{\sim} \mathbb{T}_\infty$ が $\mathbf{Th}_\infty$ 内に存在したと仮定すると、定理9.11の構造同型 $\omega_{\mathrm{Ver}}: \mathbb{T}_\infty \xrightarrow{\sim} \mathrm{Philo}(\mathbb{T}_\infty)$ による**構造移送**
   $$\tilde{\alpha} \;:=\; \mathrm{Philo}(h)^{-1} \circ \omega_{\mathrm{Ver}} \circ h \;:\; i_{\mathrm{Th}}(\mathbb{T}) \xrightarrow{\;\sim\;} \mathrm{Philo}\left(i_{\mathrm{Th}}(\mathbb{T})\right) \;\simeq\; i_{\mathrm{Th}}\left(\mathrm{Philo}_0(\mathbb{T})\right)$$
   が構成される。定数Pro埋め込み $i_{\mathrm{Th}}: \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty$ の充満性から、$\tilde{\alpha}$ に対応する射 $\alpha: \mathbb{T} \xrightarrow{\sim} \mathrm{Philo}_0(\mathbb{T})$ が $\mathbf{Th}_{\mathrm{arith}}$ 内に存在することになり、(1)に矛盾する。ゆえに $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathbb{T}_\infty) = \varnothing$ である。$\square$

### 系 9.13（条件付き帰結：単価高次宇宙への内部化のもとでの同一性パス空間の空性）
もし $\mathbb{V}_{\kappa_0^{\mathrm{univ}}}$-小圏 $\mathbf{Th}_\infty$ の対象クラスが第9.1節の単価宇宙 $\mathcal{U}_1$ 内の型として**最大亜群コア上で充満忠実に（すなわち同型射を保存かつ反射して $\mathrm{Iso}_{\mathbf{Th}_\infty}(X, Y) \simeq (\llbracket X \rrbracket \simeq \llbracket Y \rrbracket)$ を満たすように）**内部化され、かつ $\mathcal{U}_1$ が定義9.1(3)の単価性公理 $\mathrm{Id}_{\mathcal{U}_1}(A, B) \simeq (A \simeq B)$ を満たすならば、定理9.12(2)（$\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$）より、任意の $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対して同一性型は空型とホモトピー同値になる：
$$\mathrm{Id}_{\mathcal{U}_1}\left( \llbracket i_{\mathrm{Th}}(\mathbb{T}) \rrbracket, \, \llbracket \mathrm{Verity} \rrbracket \right) \;\simeq\; \mathbf{0}$$
（注：この系は $\mathbf{Th}_\infty$ の最大亜群コアにおける保守的・充満忠実な内部化を仮定した条件付き帰結であり、定理9.12の本体は前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ とその Pro-圏 $\mathbf{Th}_\infty$ のみから無条件に成立する。）

### 命題 9.14（反省段階のモデル持ち上げ障害とホモトピーファイバーの空性）
定義9.8・定理9.12の前提（無矛盾かつ原始再帰的に公理化された $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}})$、標準的証明述語 $\mathrm{Pr}_{\mathbb{T}}(y)$ の証明関係原始再帰性・証明コード連結の原始再帰性・$\mathrm{HA}$ における $\Sigma^0_1$ 文の形式化証明可能性による HBL 条件 D1–D3 の成立、無矛盾性文 $\mathrm{Con}(\mathbb{T}) :\equiv \forall x\,(\mathrm{Prf}_{\mathbb{T}}(x, \ulcorner \bot \urcorner) \to \bot)$）のもと、$\mathbb{T}$ の古典化を $\mathbb{T}^{\mathrm{cl}} := \mathrm{PA} + A_{\mathbb{T}}$ とおき、モデル亜群間の関手 $U: \mathcal{M}' \to \mathcal{M}$ のホモトピーファイバーを $\mathrm{Fib}_{M_0}(U) := \{(N, \theta) \mid \theta: U(N) \xrightarrow{\cong} M_0\}$、特に忘却関手 $U_{\pi_{\mathbb{T}}}$ のファイバーを $\mathrm{Gap}_1(\mathbb{T}, M_0) := \mathrm{Fib}_{M_0}(U_{\pi_{\mathbb{T}}})$ と定める。

1. **直観主義Kripkeモデル亜群**：定理9.12(1)（$\mathbb{T} \nvdash_{\mathrm{HA}} \mathrm{Con}(\mathbb{T})$）とKripke完全性定理（Troelstra & van Dalen 1988, Vol. I, Ch. 2, Theorem 6.8）から $w_0 \Vdash \mathbb{T}$ かつ $w_0 \nVdash \mathrm{Con}(\mathbb{T})$ なる反例世界 $w_0$ を得て、上方閉包 $W_0 := \{w \mid w_0 \preceq w\}$ へ制限したモデル $\mathcal{K}_0 \in \mathrm{Ob}(\mathrm{Mod}_{\mathrm{Kripke}}(\mathbb{T}))$ をとると、$\mathrm{Fib}_{\mathcal{K}_0}(U_{\pi_{\mathbb{T}}}) = \varnothing$。
2. **集合値モデル亜群**：
   * **(a) $\mathrm{HA}$ 上で構文的負論理式と同値な追加公理クラス（特に初期理論 $\mathrm{HA}$ からの反復反省列 $\mathrm{Philo}_0^n(\mathrm{HA})$）**：Gödel–Gentzen 負翻訳の演繹保存性（$\mathrm{PA} + \Gamma \vdash_{\mathrm{CL}} \varphi \implies \mathrm{HA} + \Gamma^N \vdash_{\mathrm{HA}} \varphi^N$）と $\mathrm{HA}$ における等式原子の二重否定除去から $\mathbb{T}^{\mathrm{cl}} \nvdash_{\mathrm{CL}} \mathrm{Con}(\mathbb{T})$ が導かれ、古典完全性定理により $M_0 \models_{\mathbf{Set}} \mathbb{T} + \neg\mathrm{Con}(\mathbb{T})$ なる非標準モデル $M_0$ が存在して $\mathrm{Fib}_{M_0}(U_{\pi_{\mathbb{T}}}^{\mathbf{Set}}) = \varnothing$。
   * **(b) 一般の追加公理に対する古典化反省 $\mathrm{Philo}_0^{\mathrm{cl}}(\mathbb{T}) := \mathbb{T} + \mathrm{Con}(\mathbb{T}^{\mathrm{cl}})$**：$\mathbb{N} \models \mathbb{T}^{\mathrm{cl}}$ より $\mathbb{T}^{\mathrm{cl}}$ に古典的G2と完全性定理を適用し、非標準モデル $M_0 \models_{\mathbf{Set}} \mathbb{T} + \neg\mathrm{Con}(\mathbb{T}^{\mathrm{cl}})$ を得て $\mathrm{Fib}_{M_0}(U_{\pi_{\mathbb{T}}^{\mathrm{cl}}}^{\mathbf{Set}}) = \varnothing$。$\square$

> **備考 9.14-A（余代数射の非存在・空ファイバー・局所ゲージの区別）**
> 1. **忘却射と余代数射の向きの非対称性**：定義9.9(3)の忘却射 $\pi_{\mathbb{T}}: \mathrm{Philo}_0(\mathbb{T}) \to \mathbb{T}$ は常に正準に存在するが、その逆向きの余代数構造射 $\alpha: \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ は定理9.12(1)により存在しない。したがって、有限理論 $\mathbb{T}$ から終余代数 $\mathbb{T}_\infty$ への未達性は、「終余代数の普遍性によって射が伸びるが同型にならない」ことではなく、**「不完全性定理により $\mathbb{T}$ が $\mathrm{Philo}$-余代数になり得ず、余帰納法による正準余代数射 $\mathbb{T} \to \mathbb{T}_\infty$ も同型射も構成できないこと」**にある（なお、$\mathrm{HA}$ の $\Sigma^0_1$-一様反射原理等を含む有限拡張理論 $\mathbb{T}^* \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対してはすべての $n < \omega$ で $\mathbb{T}^* \vdash \mathrm{Philo}_0^n(\mathrm{HA})$ となり得るため、一般の Pro-射集合 $\mathrm{Hom}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}^*), \mathbb{T}_\infty) = \{*\} \neq \varnothing$ は空とは限らないが、この場合も $\mathbb{T}^*$ は $\mathrm{Philo}_0$-余代数ではなく $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}^*), \mathbb{T}_\infty) = \varnothing$ が保たれる：第12章備考 12.5-A(2) 参照）。
> 2. **空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$ の位置づけ**：命題9.14の $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$ は、あくまで「$\mathbb{T}$ の非標準モデル $M_0 \models \neg\mathrm{Con}(\mathbb{T})$ が反省拡張 $\mathrm{Philo}_0(\mathbb{T})$ のモデルへと持ち上がらない（$(\pi_{\mathbb{T}})_*$ が全射ではない）」という**モデル論的持ち上げ障害**を表すものであり、これ自体から第4章のメゾ領域更新コスト $c_X(\mathbb{T}) > 0$ や高次ホモトピー群の非自明性を直接演繹するものではない（$c_X(\mathbb{T}) > 0$ は定理9.12(1)の $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$ とゲージの非退化性のみから独立に導かれる）。
>

> **備考 9.14-B（意味論と構文論の非対称性・「世界–哲学–真理」構造と未達性の根拠）**
> 定理9.11、定理9.12、および命題9.14は、本体系における理論更新の極限構造を規定する。
> 1. **逆鎖極限（志向対象）としての理念的真理**：理念的真理 $\mathrm{Verity} = \mathbb{T}_\infty$ は、基底理論 $\mathrm{HA}$ への忘却射の逆鎖極限（$\mathrm{Philo}(\mathbb{T}_\infty) \simeq \mathbb{T}_\infty$：定理9.11）としてPro-圏 $\mathbf{Th}_\infty$ の内部に定義される。第2章の無規定起点 $W = \mathbf{1}_{\mathrm{Cat}}$ と併せ、世界・世界表現・理論・哲学関手・真理の関係は圧縮図式 $W \xrightarrow{I} \bar{\mathbb{W}} \rightleftarrows \mathbb{T} \circlearrowleft^{\mathrm{Philo}_0} \rightsquigarrow \mathrm{Verity}$ として整理され、$\mathrm{Verity}$ は哲学関手 $\mathrm{Philo}$ の反復が志向する到達不可能な理念（統制的極限）に対応する。
> 2. **余代数射の非存在としての未達性**：しかし同時に、有限の追加公理によって提示されるいかなる理論 $\mathbb{T} \in \mathbf{Th}_{\mathrm{arith}}$ も、第2不完全性定理により自身の無矛盾性を演繹する余代数構造射 $\alpha: \mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ を持たず（定理9.12(1)）、定数Pro像 $i_{\mathrm{Th}}(\mathbb{T})$ と極限真理 $\mathrm{Verity}$ の間には同型射が存在しない（定理9.12(2)；さらに単価宇宙 $\mathcal{U}_1$ への忠実な内部化を仮定する条件付き帰結である系9.13のもとでは、同一性パスも存在しない）。余代数理論の一般原理（余帰納法）では余代数構造射を持つ任意の対象から終余代数への一意射が誘導されるのに対し、定理9.12はまさに無矛盾な有限拡張理論 $\mathbb{T}$ が $\mathrm{Philo}_0$-余代数構造を持ち得ないこと自体を証明することで、終余代数 $\mathrm{Verity} = \mathbb{T}_\infty$ への到達不能性を確立している（備考9.14-A(1)；なお $\omega$-反映図式を含む有限拡張理論 $\mathbb{T}^*$ から通常の Pro-射自体は存在し得るが、余代数射および同型射は存在しない：第12章備考12.5-A(2)）。なお、この未達性は定義による循環的な制限ではなく、定理9.12の4仮定（原始再帰的公理化可能性・$\mathrm{HA}$ の包含・標準モデル健全性・可証性条件 D1〜D3）を満たす理論に対して Gödel の第2不完全性定理および始代数・終余代数の非同型性が強制する帰結である（文脈内の局所終対象 $\mathbf{1}_{/X}$・部分対象分類子 $\Omega$・宇宙内部の自己規定・批判構造といった内部対象の実在性とは区別される）。
> 3. **非標準モデルの排除と反復的更新**：1段階の自己反省 $\mathbb{T} \mapsto \mathrm{Philo}_0(\mathbb{T})$ は、元の理論 $\mathbb{T}$ において充足可能であった非標準モデル $M_0 \models \neg\mathrm{Con}(\mathbb{T})$ をファイバーから除外する（$\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$：命題9.14）操作であり、上位理論から下位理論への忘却射 $\pi_{\mathbb{T}}: \mathrm{Philo}_0(\mathbb{T}) \to \mathbb{T}$ のみが存在するという非対称性が、理論の自己反省的拡張が有限段階で停止しないことの数学的根拠となっている。

### 系 9.15（構文［有限提示理論］と意味［モデル・世界表現］の非同型性：構文的決定不全性と意味論的過剰性）
定義 9.8・定理 9.12 の 4 仮定および命題 9.14 のもとで、有限拡張提示算術的理論（構文側：$\mathbf{Th}_{\mathrm{arith}}$）とモデル・世界表現（意味側）の間には 1 対 1 の同値対応は成立せず、以下の 2 方向の非一意性が成立する：

1. **構文的決定不全性（単一標準モデルを共有する非同値理論の無限列）**：
   任意の $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対し、反復反省列 $\{\mathrm{Philo}_0^n(\mathbb{T})\}_{n < \omega}$ のすべての項は標準自然数モデル $\mathbb{N}$ において共通に充足される（$\mathbb{N} \models \mathrm{Philo}_0^n(\mathbb{T})$）一方、任意の $m < n$ に対して $\mathrm{Philo}_0^n(\mathbb{T}) \not\simeq \mathrm{Philo}_0^m(\mathbb{T})$ である（第6章定理 6.15 の非周期性）。
2. **意味論的過剰性（単一理論に対する非同型モデル群の並立）**：
   任意の $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対し、命題 9.14(1) により $\mathrm{Con}(\mathbb{T})$ を充足しない直観主義 Kripke モデル $\mathcal{K}_0 \in \mathrm{Ob}(\mathrm{Mod}_{\mathrm{Kripke}}(\mathbb{T}))$ が存在して標準モデル $\mathbb{N}$ と非同型であり、また $\mathrm{HA}$ 上で構文的負論理式と同値な追加公理クラス（特に $\mathrm{Philo}_0^n(\mathrm{HA})$）に対しては命題 9.14(2)(a) により非標準集合値モデル $M_0 \models_{\mathbf{Set}} \mathbb{T} + \neg\mathrm{Con}(\mathbb{T})$ が $\mathbb{N}$ と並立する。さらに一般に、Morley 化された幾何学的理論 $\mathbb{T}^{\mathrm{M}}$ の分類トポス $\mathcal{E}[\mathbb{T}^{\mathrm{M}}]$ に対し、古典的集合トポス $\mathbf{Set}$ や二重否定位相層 $\mathrm{Sh}_{\neg\neg}$ と、排中律の未決定部分対象を残す非ブール的層トポス（第5章定理 5.10）の双方に非同値なモデル（幾何学的射）が並立する。

**証明**：
(1) 定義 9.8(1) および定義 9.9(1) の帰納法により、すべての $n < \omega$ で $\mathbb{N} \models \mathrm{Philo}_0^n(\mathbb{T})$ かつ $\mathrm{Philo}_0^n(\mathbb{T}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ である。仮に $m < n$ で $\mathrm{Philo}_0^n(\mathbb{T}) \simeq \mathrm{Philo}_0^m(\mathbb{T})$ ならば、忘却射の合成 $\mathrm{Philo}_0^n(\mathbb{T}) \to \mathrm{Philo}_0^{m+1}(\mathbb{T})$ と同型の逆射との合成により余代数構造射 $\mathrm{Philo}_0^m(\mathbb{T}) \to \mathrm{Philo}_0^{m+1}(\mathbb{T})$ が構成され、定理 9.12(1) に矛盾する。(2) は命題 9.14(1)(2)、第5章定理 5.10、および第8章定理 8.5 から直ちに従う。$\square$

> **備考 9.15-B（構文的決定不全性と意味論的過剰性）**
> 系 9.15 は、構文（有限提示理論 $\mathbb{T}$）と意味（モデル・世界表現）の間に 1 対 1 の同型対応が成立しないことを双方向から整理している。第 1 に、単一の標準モデル $\mathbb{N}$ を共通に充足しながら互いに非同値な理論の無限列 $\{\mathrm{Philo}_0^n(\mathbb{T})\}$ が並立すること（構文的決定不全性）は、科学哲学におけるデュエム＝クワインの決定不全性と構造的な類比を持ち、世界表現が単一の理論を一意に決定するという見方への制約を与える。第 2 に、単一の有限提示理論に対しても非標準モデルや非ブール的層モデルが並立すること（意味論的過剰性）は、有限の構文体系がモデル空間の広がりを尽くせないことを示している。

---

<a id="toc-heading-64"></a>
# 第10章：論理的パラドックスの4類型分離・標準モデルと有効降下理論

本章では、第0章の基礎公理（公理 0.1）のもとで、自己言及および普遍性に起因する諸パラドックスが矛盾（爆発 $0 \simeq 1$）を引き起こすことなく 4 類型（Liar 型・Russell–Girard 型・Tarski 型・直観主義的非決定性と部分射の切り分け）へ分離・処理されることを証明する（第10.1節・第10.2節）。さらに、メタ理論 $\mathsf{ZFC} + \mathsf{LC}_{\mathrm{GTC}}$ における各構成圏（$\mathbf{Con}_\infty, \mathbf{Con}_{\mathrm{geom}}, \mathbf{Th}_\infty$）の標準モデルの存在と検証範囲を定式化し（第10.3節命題 10.6）、最後に基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ が誘導する**降下モナド** $\mathbb{M}_f := f^*\Sigma_f$ と**降下コモナド** $\mathbb{G}_f := f^*\Pi_f$ の向きを正準化した上で、有効エピ射に沿う 2 つの独立した有効降下圏同値（$\mathbf{Con}/Y \simeq \mathrm{Alg}(f^*\Sigma_f)$ および $\mathbf{Con}/Y \simeq \mathrm{CoAlg}(f^*\Pi_f)$）ならびに Kan 拡張による文脈調停構造を示す（第10.4節）。

---

<a id="toc-heading-65"></a>
## 10.1 命題自己言及（Liar 型）の 2 段階分離と直観主義的非決定性・部分射の切り分け

第5章定理 5.10 および第7章補題 7.17 に基づき、嘘つき型自己言及（Liar-type Self-Reference）および直観主義的非決定性の構造的境界を、外延的真理値対象 $\Omega$、部分射分類子 $\widetilde{\Omega}$、および単価高次宇宙 $\mathcal{U}_0$ のレベルにおいて分離する。

### 定理 10.1（外延的真理値対象 $\Omega$ における自己否定解の非存在と爆発の遮断）

基礎公理（公理 0.1）から導出される非退化な外延的 1-トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty$（$0 \not\cong 1$）において、以下の 2 つが成立する：

1. **非空文脈上の自己否定不動点の非存在**：
   いかなる非空な文脈対象 $U \in \mathrm{Ob}(\mathbf{Con}_{\mathrm{geom}})$（$U \not\cong 0$）上においても、論理的否定 $\neg : \Omega \to \Omega$ の不動点となる命題 $p : U \to \Omega$（$p = \neg \circ p$）は存在しない。より一般に、自己否定双条件が成立する部分対象は恒等的に始対象 $0_U$ に一致する：
   $$
   [\![p \leftrightarrow \neg p]\!] \;=\; (P \Rightarrow \neg P) \land (\neg P \Rightarrow P) \;=\; \neg P \land \neg\neg P \;=\; 0_U
   $$

2. **排中律成立部分対象の非零性**：
   任意の命題 $p : U \to \Omega$ に対し、排中律成立部分対象 $\mathrm{Dec}(p) := [\![p \lor \neg p]\!]$ は $\neg\mathrm{Dec}(p) = 0_U$ かつ $\neg\neg\mathrm{Dec}(p) = 1_U$ を満たし、非空文脈 $U \not\cong 0$ 上では常に $\mathrm{Dec}(p) \neq 0_U$ である。これにより、外延的命題論理の内部で矛盾 $P \land \neg P = 1_U$（トポスの退化 $0 \cong 1$）は生じない。

**証明**：第5章定理 5.10 による。Heyting 代数 $\mathrm{Sub}(U)$ において $(P \Rightarrow \neg P) = \neg P$ かつ $(\neg P \Rightarrow P) = \neg\neg P$ より $[\![p \leftrightarrow \neg p]\!] = \neg P \land \neg\neg P = 0_U$ である。また $\neg(P \lor \neg P) = \neg P \land \neg\neg P = 0_U$ より $\neg\neg\mathrm{Dec}(p) = 1_U$ であり、$U \not\cong 0$ のとき $0_U \neq 1_U$ ゆえ $\mathrm{Dec}(p) \neq 0_U$ となる。$\square$

### 命題 10.2（直観主義的非決定性と部分射分類子 $\widetilde{\Omega}$ の役割限定）

非退化な 1-トポス $\mathbf{Con}_{\mathrm{geom}}$ において、以下が成立する：

1. **非決定性と空決定領域の峻別**：
   $\mathbf{Con}_{\mathrm{geom}}$ が非ブールであるとき、$\mathrm{Dec}(p) \neq 1_U$（大域的排中律の不成立＝直観主義的非決定性）となる命題 $p : U \to \Omega$ が存在するが、定理 10.1(2) より非空文脈 $U \not\cong 0$ 上で $\mathrm{Dec}(p) = 0_U$ とはならない。
2. **部分射分類子 $\widetilde{\Omega}$ の役割限定**：
   任意のモノ射 $m : A \rightarrowtail U$ と部分射 $f : A \to \Omega$ に対して定義域が部分的な命題を分類する部分射分類子 $\widetilde{\Omega}$ は、未定義領域上の部分定義性を表現する標準構造であり、$p = \neg p$ のような自己否定命題を無矛盾な真（$\top$）として収容する装置ではない（部分射として $A$ 上で $f = \neg \circ f$ が成立すれば、定理 10.1(1) により定義域 $A$ 自体が始対象 $0$ に潰れる）。

**証明**：(1) は定理 10.1(2) より直接従う。(2) は部分射 $f : A \to \Omega$ に対する定理 10.1(1) の適用（$A \not\cong 0$ ならば $f = \neg \circ f$ は存在しないため、等式が成立すれば $A \cong 0$ が強制されること）による。$\square$

### 命題 10.3（単価高次トポス $\mathbf{Con}_\infty$ におけるブール否定対合の非自明 1-サイクル表現）

高次トポス $\mathbf{Con}_\infty$ の第 0 単価宇宙 $\mathcal{U}_0$ において、2 点離散型（ブール型）$\mathbf{2} = \mathbf{1} + \mathbf{1} : \mathcal{U}_0$ 上の否定対合射 $\mathrm{not} : \mathbf{2} \xrightarrow{\sim} \mathbf{2}$（$\mathrm{not}(\mathrm{inl}) = \mathrm{inr}, \, \mathrm{not}(\mathrm{inr}) = \mathrm{inl}, \, \mathrm{not} \circ \mathrm{not} \simeq \mathrm{id}_{\mathbf{2}}$）を考える。このとき：

1. **点レベルの不動点の空性**：
   型 $\mathbf{2}$ の要素レベルにおける不動点型 $\mathrm{Fix}(\mathrm{not}) := \sum_{x: \mathbf{2}} \mathrm{Id}_{\mathbf{2}}(x, \mathrm{not}(x))$ は空型 $\mathbf{0}$ とホモトピー同値である（$\mathrm{Fix}(\mathrm{not}) \simeq \mathbf{0}$）。

2. **宇宙レベルの非自明な 1-ループ（基本群の生成元）**：
   一方、単価公理 $\mathrm{ua} : (\mathbf{2} \simeq \mathbf{2}) \xrightarrow{\sim} \mathrm{Id}_{\mathcal{U}_0}(\mathbf{2}, \mathbf{2})$ を適用すると、自己同値射 $\mathrm{not} : \mathbf{2} \xrightarrow{\sim} \mathbf{2}$ は、単価宇宙 $\mathcal{U}_0$ における基点 $\mathbf{2}$ 上のループ空間 $\Omega(\mathcal{U}_0, \mathbf{2}) := \mathrm{Id}_{\mathcal{U}_0}(\mathbf{2}, \mathbf{2})$ の**定数パス $\mathrm{refl}_{\mathbf{2}}$ とはホモトピックでない非自明な 1-サイクル**
   $$
   \gamma_{\mathrm{liar}} \;:=\; \mathrm{ua}(\mathrm{not}) \;\in\; \Omega(\mathcal{U}_0, \mathbf{2}) \;\simeq\; \mathrm{Aut}(\mathbf{2}) \;\cong\; \mathbb{Z}/2\mathbb{Z}
   $$
   （$\gamma_{\mathrm{liar}} \neq \mathrm{refl}_{\mathbf{2}}, \; \gamma_{\mathrm{liar}} \cdot \gamma_{\mathrm{liar}} = \mathrm{refl}_{\mathbf{2}}$）として表現される（$\mathbf{2}$ が $0$-型であるため $\Omega(\mathcal{U}_0, \mathbf{2})$ も $0$-型となり、$\pi_1(\mathcal{U}_0, \mathbf{2}) := \|\Omega(\mathcal{U}_0, \mathbf{2})\|_0 \cong \mathbb{Z}/2\mathbb{Z}$ と正準に同一視される。なお、$\mathbf{Con}_\infty = \mathbf{Spc}$ の例では、連結成分 $\mathcal{U}_0^{(\mathbf{2})} \simeq B(\mathbb{Z}/2\mathbb{Z}) \simeq \mathbb{R}P^\infty$ が実射影無限空間に対応する）。

**証明**：
(1) 余積の互いに素性（公理 G6）により $\mathrm{Id}_{\mathbf{2}}(\mathrm{inl}, \mathrm{inr}) \simeq \mathbf{0}$ であるから $\sum_{x:\mathbf{2}} \mathrm{Id}_{\mathbf{2}}(x, \mathrm{not}(x)) \simeq \mathbf{0} + \mathbf{0} \simeq \mathbf{0}$。
(2) 単価公理により $\Omega(\mathcal{U}_0, \mathbf{2}) = \mathrm{Id}_{\mathcal{U}_0}(\mathbf{2}, \mathbf{2}) \simeq \mathrm{Eq}(\mathbf{2}, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$ であり、$\mathrm{not} \neq \mathrm{id}_{\mathbf{2}}$ が非自明な生成元 $\gamma_{\mathrm{liar}}$ に対応する（HoTT Book, Section 2.10, Chapter 8）。$\square$

> **備考 10.3-A（真理値・部分射・高次ホモトピーの分離）**
> 定理 10.1〜命題 10.3 は、嘘つき型自己言及と直観主義的未決定性の構造的境界を明確に画定する。命題（$(-1)$-切断型）の束 $\mathrm{Sub}(U)$ においては、$[\![p \leftrightarrow \neg p]\!] = 0_U$（恒等的に偽）である一方 $\mathrm{Dec}(p) \neq 0_U$ であるため、「$\mathrm{Dec}(p) = 0_U$ や部分射分類子 $\widetilde{\Omega}$ によって $p = \neg p$ を収容する」という素朴な議論は成立しない。反転対合を無矛盾に幾何学化するには、$(-1)$-切断の真理値ではなく、単価宇宙 $\mathcal{U}_0$ における $0$-型 $\mathbf{2}$ の非自明な 1-ループ $\gamma_{\mathrm{liar}} : \mathbf{2} =_{\mathcal{U}_0} \mathbf{2}$ へと次元上昇させる必要がある。
>

> **備考 10.3-B（否定対合の高次幾何化と嘘つき型パラドックスとの類比）**
> 「この文は偽である」のような自己否定の図式を、$(-1)$-切断された真理値（$\Omega$）の平面上に不動点 $p \leftrightarrow \neg p$ として配置すれば論理的不整合（$[\![p \leftrightarrow \neg p]\!] = 0_U$）に帰着する。これに対し、単価宇宙 $\mathcal{U}_0$ 上のブール型 $\mathbf{2}$ の反転対合 $\mathrm{not} : \mathbf{2} \xrightarrow{\sim} \mathbf{2}$ は、非自明な位数 $2$ の $1$-ループ $\gamma_{\mathrm{liar}} = \mathrm{ua}(\mathrm{not}) \in \pi_1(\mathcal{U}_0, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$（$\gamma_{\mathrm{liar}}^2 = \mathrm{refl}_{\mathbf{2}}$）として無矛盾に表現される。これは自己言及文そのものの構文的定式化ではないが、真偽の反転を「静的命題の等置」ではなく「高次型宇宙における自己同値ループ」として扱う幾何学的類比を与える。

---

<a id="toc-heading-66"></a>
## 10.2 基礎公理のもとでの自己言及・普遍性パラドックスの 4 類型分離

### 定理 10.4（自己言及・普遍性パラドックスの3類型分離および直観主義的非決定性の峻別［総括定理］）

第 0 章の基礎公理（公理 0.1：累積的単価宇宙階層 $\{\mathcal{U}_i\}$ を備えた非退化 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$）および第 9 章の Pro-理論圏 $\mathbf{Th}_\infty$ のもとで、自己言及と普遍性に起因する主要パラドックスの3類型（Liar / Curry / Yablo 型、Russell–Girard / Burali–Forti 型、Tarski 型）はそれぞれ以下の機構により遮断・分離され、さらに第4の論点として直観主義的非決定性との混同が峻別される：

1. **【Liar / Curry 型（命題の自己否定・自己含意不動点）の遮断と高次分離】**：
   定理 10.1 により、非退化トポスの内部論理では $\neg : \Omega \to \Omega$ は非空文脈上で不動点を持たず、$p \leftrightarrow \neg p$ を満たす命題は存在しない。同様に、否定を用いず含意のみを用いる **Curry のパラドックス**（$p \leftrightarrow (p \Rightarrow q)$）も、任意の非自明命題 $q \neq 1_U$ に対し Heyting 代数において $p = (p \Rightarrow q) \implies p \le q \implies (p \Rightarrow q) = 1_U \implies p = 1_U \implies q = 1_U$（矛盾）となるため、写像 $x \mapsto (x \Rightarrow q)$ は不動点を持たず Lawvere の対偶により全射的コード化 $A \twoheadrightarrow \Omega^A$ とともに遮断される（なお、自己ループを持たない無限降鎖を用いる **Yablo のパラドックス** $p_n \leftrightarrow \bigwedge_{k > n} \neg p_k$ も、任意の非退化 Heyting 代数 $\mathrm{Sub}(U)$ において $p_n = \bigwedge_{k > n} \neg p_k \implies p_n \le p_{n+1} \land \neg p_{n+1} = 0_U \implies 1_U = \bigwedge_{k > 0} \neg 0_U = p_0 = 0_U$ と直観主義的に直接反証されるとともに、構文的には下記の Tarski 型境界および非到達性により内部化が遮断される）。また高次宇宙 $\mathcal{U}_0$ 上では、否定対合は点ではなく非自明な 1-ループ $\gamma_{\mathrm{liar}} \in \pi_1(\mathcal{U}_0, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$ として次元上昇することで矛盾を回避する（命題 10.3）。

2. **【Russell–Girard / Burali–Forti 型（無制限内包・宇宙の自己所属・順序数サイズ爆発）の遮断】**：
   * 累積的単価宇宙階層 $\mathcal{U}_0 \rightarrowtail \mathcal{U}_1 \rightarrowtail \mathcal{U}_2 \rightarrowtail \cdots$（$\mathcal{U}_i : \mathcal{U}_{i+1}$）により、自己所属宇宙 $\mathcal{U}_i : \mathcal{U}_i$（Girard–Hurkens 型パラドックス）および全順序数の同一宇宙内収容（Burali–Forti 型パラドックス）は生じない。
   * 個別概念 $X : \mathcal{U}_i$ と述語・作用空間 $[\mathcal{U}_i, \Omega], [\mathcal{U}_i, \mathcal{U}_i] : \mathcal{U}_{i+1}$ の型分離、および第 7 章補題 7.17 の非自己指数性 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$・第 3 章命題 3.10 の Cantor 制約により、無制限内包 $\{x \mid \neg(x \in x)\}$ による爆発が回避される。

3. **【Tarski 型（全域的真理述語の自己定義不可能性）の分離】**：
   第 7 章命題 7.22 および第 9 章定理 9.11・定理 9.12 により、宇宙内部で実在する自己規定構造・批判概念 $k_i$ と、Pro-理論圏 $\mathbf{Th}_\infty := \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$ の極限境界に配置される終余代数 $\mathrm{Verity} := \mathbb{T}_\infty \in \partial\mathbf{Th}$ が分離される。いかなる有限拡張提示算術的理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対しても $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$（単価宇宙表現では系 9.13 の保守的内部化仮定のもとで $\mathrm{Id}_{\mathcal{U}_1}(\llbracket i_{\mathrm{Th}}(\mathbb{T})\rrbracket, \llbracket\mathrm{Verity}\rrbracket) \simeq \mathbf{0}$）であり、Tarski の定義不可能性定理と整合する。

4. **【付随峻別：直観主義的非決定性と部分射の切り分け】**：
   上記 1〜3 の論理的パラドックスとは異なり、命題 10.2 が示す直観主義内部論理における排中律の一般的不成立（$\mathrm{Dec}(p) \neq 1_U$）は矛盾ではなく、空決定領域（$\mathrm{Dec}(p) = 0_U$）とは厳密に区別される（$\neg\neg\mathrm{Dec}(p) = 1_U$）。部分射分類子 $\widetilde{\Omega}$ の役割も矛盾収容ではなく部分定義性の記述に限定される。

**証明**：(1) の Liar 型および高次分離は定理 10.1・命題 10.3 による。Curry 型については、任意の Heyting 代数 $\mathrm{Sub}(U)$ において $p = (p \Rightarrow q)$ ならば $p \land 1_U = p \land (p \Rightarrow q) \le q$ より $p \le q$、ゆえに $(p \Rightarrow q) = 1_U$ となり $q \ge p = 1_U$ を得るから、$q \neq 1_U$ のとき $x \mapsto (x \Rightarrow q)$ は不動点を持たず、Lawvere 不動点定理（第3章命題 3.10; Lawvere 1969b）の対偶によりコード化が遮断される。(2) は公理 0.1、第 3 章命題 3.10、第 7 章補題 7.17 による。(3) は第 7 章命題 7.22・第 9 章定理 9.11–9.12・系 9.13 による。(4) は第 5 章定理 5.10・命題 10.2 による。$\square$

### 表 10.1：自己言及・普遍性パラドックスおよび非決定性の 4 類型分離対照表

| 類型 | 古典的発火条件・混同点 | 本体系（$\mathbf{Con}_\infty$）における処理機構 | 根拠となる定理・命題 |
| :--- | :--- | :--- | :--- |
| **1. Liar 型**<br>（命題の自己否定） | 2値ブール論理における不動点 $p \leftrightarrow \neg p$ の要求 | ① $\Omega$ 上での否定不動点非存在 $[\![p \leftrightarrow \neg p]\!] = 0_U$ と Lawvere の対偶<br>② 単価宇宙 $\mathcal{U}_0$ の 1-ループ $\gamma_{\mathrm{liar}} \in \pi_1(\mathcal{U}_0, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$ | 定理 5.10, 補題 7.17, 定理 10.1, 命題 10.3 |
| **2. Russell–Girard 型**<br>（無制限内包・宇宙の自己所属） | 全べき対象同型 $A \cong \Omega^A$、自己所属宇宙 $\mathcal{U} : \mathcal{U}$ | ① 累積的単価宇宙階層 $\mathcal{U}_i : \mathcal{U}_{i+1}$（$\mathcal{U}_i \notin \mathcal{U}_i$）<br>② 個別概念 $X : \mathcal{U}_i$ と述語・作用空間 $[\mathcal{U}_i, \Omega], [\mathcal{U}_i, \mathcal{U}_i] : \mathcal{U}_{i+1}$ の型分離と $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ | 公理 0.1, 命題 3.10, 補題 7.17, 定理 10.4(2) |
| **3. Tarski 型**<br>（全域的真理述語） | 有限理論 $\mathbb{T}$ 内部での自身の完全な真理述語の自己定義 | ① 宇宙内部の批判概念 $k_i$・自己規定構造と外部極限対象 $\mathrm{Verity} = \mathbb{T}_\infty$ の分離<br>② 境界配置 $\mathrm{Verity} \in \partial\mathbf{Th}$ と $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$ | 命題 7.22, 定理 9.11, 定理 9.12, 系 9.13 |
| **4. 直観主義的非決定性と部分射** | $\mathrm{Dec}(p) \neq 1_U$ と $\mathrm{Dec}(p) = 0_U$ の混同、$\widetilde{\Omega}$ による矛盾収容の誤認 | ① $\neg\neg\mathrm{Dec}(p) = 1_U$ かつ非空文脈上で $\mathrm{Dec}(p) \neq 0_U$<br>② 部分射分類子 $\widetilde{\Omega}$ の役割を部分的定義域上の命題記述に限定 | 定理 5.10, 定理 10.1(2), 命題 10.2 |

> **備考 10.4-B（パラドックスの分離・直観主義的開放性および相対主義のパラドックスとの相違）**
> 自己言及に伴う諸問題を単一の「未決定」として一括りに扱うのではなく、論理的矛盾（Liar 型）、サイズ背理（Russell–Girard 型）、意味論的未達性（Tarski 型）、および文脈的未決定性（直観主義的非決定性）の 4 類型へ分離することで、体系の無矛盾性を保ちつつ非決定性や未達性の構造を扱うことができる。
> この 4 類型分離は、第 12 章系 12.5（哲学の不可能性定理）が示す自己不可能性と、いわゆる「相対主義のパラドックス（すべての主張は相対的であるゆえに、その主張自体も相対的となる）」との構造的相違を明確にする。相対主義のパラドックスが、普遍性への志向を放棄した上で単一平面上に全称命題を自己適用することで生じる論理的破綻（Liar 型の平坦な自己矛盾）であるのに対し、本体系における不可能性の帰結は、累積的単価宇宙階層の上昇（Russell–Girard 型分離）、Pro-理論圏の境界未達性（Tarski 型分離）、および表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ の分離を経由して無矛盾に導かれる構造的限界確定として区別される。さらに、本体系の形式構造に即して見れば、相対主義の自己論駁アポリアも以下の2つの構造的混同として整理される：(i) 文脈 $X$ 内部の局所終対象 $1_{\mathbf{Con}/X}$ を脱文脈化しても大域的終対象 $1_{\mathbf{Con}}$ が保存されるとみなす**素朴絶対主義（終対象保存の錯覚）**は、外延的批判関手 $\mathcal{K}_X^\exists$ の終対象非保存性（$\mathcal{K}_X^\exists(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$：第5章定理 5.8・第6章定理 6.4）によって否定され、(ii) 「宇宙 $\mathcal{U}_i$ 内の任意の非自明文脈 $X$ に対して $\mathcal{K}_i^\exists(\mathbf{1}_{/X}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が成立する」という**上位宇宙 $\mathcal{U}_{i+1}$ の構造命題**を単一文脈内の部分対象へ平坦化して自己適用する**素朴相対主義（型・宇宙階層の混同）**は、累積的単価宇宙階層 $\{\mathcal{U}_i\}$ の分離によって切り分けられる。

### 命題 10.5（矛盾許容論理 LP の内部理論化と包摂図式に対応する静的 2 軸の分離）

基礎公理（公理 0.1）のもとで、矛盾許容論理（Logic of Paradox; LP：Priest 1979）および包摂図式（Inclosure Schema：Priest 2002）の構造は、本体系の無矛盾な基盤論理を変更することなく、以下の 3 点において表現・分離される：

1. **LP 構造および矛盾許容理論 $\mathbb{T}_{\mathrm{LP}}$ の内部対象化（内部モデル構成）**：
   非退化な 1-トポス $\mathbf{Con}_{\mathrm{geom}}$（有限余積と自然数対象 $N$ を備える）の内部において、3 値真理値対象 $\Omega_{\mathrm{LP}} := \mathbf{1} + \mathbf{1} + \mathbf{1}$（真 $t$・偽 $f$・両立 $i$ の 3 値、Kleene 強 3 値演算、および指定値部分対象 $D_{\mathrm{LP}} := \mathbf{1} + \mathbf{1} \rightarrowtail \Omega_{\mathrm{LP}}$）、不可能世界を含む余積分解 $W = N + I$ を備えた様相フレーム $\langle W, N, R, v \rangle$、ならびに矛盾許容論理の構文体系 $\mathbb{T}_{\mathrm{LP}}$ は、基盤トポスの直観主義内部論理と射の合成（モーダス・ポネンス）を変更することなく、通常の内部構造・内部理論として無矛盾に構成される。
2. **Liar 型遮断（定理 10.1）と双Heyting境界（第5章命題 5.11）の区別**：
   $\mathrm{Sub}(X)$ におけるHeyting否定 $\neg$ の自己否定不動点の非存在（$[\![p \leftrightarrow \neg p]\!] = 0_X$：定理 10.1(1)）と、双Heyting文脈における余Heyting否定 $\sim$ が生む境界 $\partial A := A \land \sim A$ の非空性（$\partial A \neq 0_X$：第5章命題 5.11）は、$\neg A \le \sim A$ を満たす相異なる 2 種の否定演算子に属するため論理的に抵触せず両立する。
3. **包摂図式（閉包と超越）の無矛盾な展開としての静的 2 軸**：
   自己言及的全体化に伴う「閉包」と「超越」の 2 契機は、時間的遅延や外部ステップを用いることなく、以下の静的な 2 軸において階層・境界を分離することで無矛盾に成立している：
   * **軸 1（垂直の累積的宇宙階層：Russell–Girard 型）**：第 $i$ 宇宙の総体 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$ と批判概念 $k_i : \mathcal{U}_{i+1}$ が下位宇宙に属さない（超越：$\mathcal{U}_i \notin \mathcal{U}_i$、自己批判に上位作用 $\mathcal{K}_{i+1}^\exists$ を要する）一方、累積埋め込み $j_i : \mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$・階層整合性 (Coh2)・形式的閉包対象の $\mathbf{C}_i$ への相互規定（閉包：第7章定理 7.7・命題 7.11）が同時に成立する。
   * **軸 2（水平の Pro-理論圏境界：Tarski 型）**：終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ が Pro-完備化圏の内部に属し不動点同型を満たす（閉包：$\mathrm{Verity} \in \mathrm{Ob}(\mathbf{Th}_\infty)$ かつ $\mathrm{Philo}(\mathbb{T}_\infty) \simeq \mathbb{T}_\infty$）一方、有限提示理論圏の像の外部に隔離される（超越：$\mathrm{Verity} \in \partial\mathbf{Th} := \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$：第9章定理 9.11・定理 9.12）。

**証明**：
(1) トポス $\mathbf{Con}_{\mathrm{geom}}$ は有限余積・有限積および自然数対象 $N$ を持つため、有限離散対象 $\Omega_{\mathrm{LP}} = \mathbf{1} + \mathbf{1} + \mathbf{1}$ 上の任意の有限演算表（Kleene 強 3 値論理の否定・連言・選言）および可算構文対象（論理式と推論規則の帰納的定義）は $\mathbf{Con}_{\mathrm{geom}}$ 内部の対象と射として構成可能である。
(2) 定理 10.1(1) はHeyting否定 $\neg A = (A \Rightarrow 0_X)$ に関する定理であり、第5章命題 5.11 は余Heyting否定 $\sim A = (1_X \setminus A)$ に関する定理である。$\neg A \le \sim A$ のもとで $A \land \neg A = 0_X$ と $A \land \sim A \neq 0_X$ は同時に成立し得る（例：第5章備考5.11-A の $\widehat{\mathbf{2}}$ 上の部分対象 $A_0$）。
(3) 軸 1 は公理 0.1、第7章定理 7.7、および命題 7.11 より、軸 2 は第9章定理 9.11 および定理 9.12 より直ちに従う。$\square$

> **備考 10.5-A（平坦化射影と包含の非対称性）**
> 命題 10.5(3) の 2 つの静的軸において、階層差（$i$ と $i+1$）または領域差（$\mathrm{EssIm}(i_{\mathrm{Th}})$ と $\mathbf{Th}_\infty$）の区別を忘却し単一の記号 $\Omega$ へ押し潰す「平坦化射影（Flattened Projection）」を適用すると、
> $$\bigl(\mathrm{Verity} \in \mathbf{Th}_\infty\bigr) \;\land\; \bigl(\mathrm{Verity} \notin \mathrm{EssIm}(i_{\mathrm{Th}})\bigr) \;\longmapsto\; \delta(\Omega) \in \Omega \;\land\; \delta(\Omega) \notin \Omega$$
> としてプリーストの包摂図式に対応する縮約表記が得られる。ここで両体系の関係は非対称である：GTC の階層・境界構造から平坦化射影によって包摂図式に対応する表記を得ることはできるが、逆に包摂図式の単一平面だけからは、GTC が保持する高次ホモトピーの非可縮な間隙、モーダス・ポネンスを保つ射の合成、および始代数と終余代数の乖離（$\mu F_A \not\cong \nu F_A$）を復元することはできない。
>

> **備考 10.5-B（包摂図式との対比と境界アナログ）**
> 本体系の観点からは、プリースト後期の包摂図式による記述は基盤論理を置き換えるものではなく、累積的宇宙階層（軸 1）と Pro-境界 $\partial\mathbf{Th}$（軸 2）の区別を単一平面へ射影した表記（および内部理論 $\mathbb{T}_{\mathrm{LP}}$）として対比・位置づけられる。また、$\mathrm{Verity} \in \partial\mathbf{Th}$（完備化空間の極限でありつつ有限理論の内部に属さない境界点）という配置は、第5章命題 5.11 における余ハイティング境界 $\partial A = A \land \sim A$ の Pro-圏的アナログに相当する。

---

<a id="toc-heading-67"></a>
## 10.3 標準モデルの存在と統合モデルの検証範囲

### 命題 10.6（基礎公理および Pro-理論圏における標準モデルの存在）

$\mathsf{ZFC}$ に大基数存在仮定 $\mathsf{LC}_{\mathrm{GTC}}$（強到達不能基数の可算増加列 $\kappa_{\mathrm{site}} < \kappa_0^{\mathrm{univ}} < \kappa_1^{\mathrm{univ}} < \cdots$ と、$\sup_{i < \omega} \kappa_i^{\mathrm{univ}} < \lambda$ を満たす強到達不能基数 $\lambda$、および $\omega \in \mathbb{V}_{\kappa_{\mathrm{site}}}$ の存在；対応する外部 Grothendieck 宇宙階層を $\mathbb{V}_{\kappa_{\mathrm{site}}} \in \mathbb{V}_{\kappa_0^{\mathrm{univ}}} \in \cdots \in \mathbb{V}_\lambda$ とし、第 0 章・第 9 章の基準宇宙を $\mathcal{U}_0^{\mathrm{ext}} := \mathbb{V}_{\kappa_{\mathrm{site}}}$ とおく）を加えたメタ理論 $\mathsf{ZFC} + \mathsf{LC}_{\mathrm{GTC}}$ のもとで、第 0 章の基礎公理（公理 0.1）および第 9 章の Pro-理論圏は以下の無矛盾な標準モデルを持つ：

1. **単一基礎高次概念トポス $\mathbf{Con}_\infty$ の標準モデル**：
   非退化性の十分条件（少なくとも 1 つの対象 $C \in \mathrm{Ob}(\mathcal{C})$ において空篩 $\varnothing \notin J(C)$）を満たす $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小サイト $(\mathcal{C}, J)$ 上の $\mathbb{V}_\lambda$-空間値層 $(\infty, 1)$-トポス $\mathbf{Con}_\infty := \mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ は非退化（$\varnothing \not\simeq 1_{\mathbf{Con}_\infty}$）な $(\infty, 1)$-トポスをなす。Lurie (2009, Definition 6.1.6.4 & Theorem 6.1.6.8)、Kapulkin–Lumsdaine (2021)、および Shulman (2019) の高次トポスにおける単価宇宙構成により、各基数 $\kappa_i^{\mathrm{univ}} < \lambda$ に対応する相対的 $\kappa_i^{\mathrm{univ}}$-コンパクト射の分類対象 $\mathcal{U}_i$ が累積的単価宇宙階層 $\mathcal{U}_0 \rightarrowtail \mathcal{U}_1 \rightarrowtail \cdots$（普遍族の引き戻し整合条件 $\widetilde{\mathcal{U}}_i \simeq \mathcal{U}_i \times_{\mathcal{U}_{i+1}} \widetilde{\mathcal{U}}_{i+1}$ 付き）をなし、部分対象分類子 $\Omega$（各 $C \in \mathcal{C}$ に $J$-閉篩の集合を対応させる $0$-切断層；大域切断は $\Gamma(\Omega) \simeq \mathrm{Sub}_{\mathbf{Con}_\infty}(\mathbf{1})$）は $\mathcal{C} \in \mathbb{V}_{\kappa_{\mathrm{site}}}$ より $\kappa_0^{\mathrm{univ}}$-コンパクトであり $\Omega : \mathcal{U}_0$ である。

2. **外延的 1-トポス階層 $\mathbf{Con}_{\mathrm{geom}}$ の導出モデル**：
   上記 $\mathbf{Con}_\infty$ の $0$-切断反射部分圏 $\tau_{\le 0}\mathbf{Con}_\infty \simeq \mathrm{Sh}_{\mathbb{V}_\lambda}(\mathcal{C}, J)$ は非退化な Grothendieck 1-トポスをなし、第 1 章〜第 6 章・第 8 章・第 11 章の基礎舞台を与える（Mac Lane–Moerdijk 1992）。

3. **Pro-理論圏 $\mathbf{Th}_\infty$ の標準モデル**：
   $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ の Pro-完備化 $\mathbf{Th}_\infty := \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$ は、SGA 4, Exposé I, §8.10.15 によりすべての $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小余フィルター極限を持ち、Proposition 8.8.3 の双対により哲学関手 $\mathrm{Philo} := \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathrm{Philo}_0)$ が余フィルター極限を保存して終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ を構成する。

**証明**：(1) は Lurie (2009, Theorem 6.1.6.8)、Kapulkin–Lumsdaine (2021)、および Shulman (2019) による。(2) は $(\infty, 1)$-トポスの $0$-切断の標準性質（Lurie 2009, Section 6.4）による。(3) は第 9 章補題 9.10 および定理 9.11 による。$\square$

> **備考 10.6-A（単一高次トポスへの統合・CwF 厳密化と機械検証範囲）**
> 基礎公理を単一の高次トポスへ統合したことにより、概念宇宙のトポス構造は単一の標準モデル $\mathbf{Con}_\infty = \mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$（およびその $0$-切断 $\mathbf{Con}_{\mathrm{geom}}$）へ一本化された。なお、この標準モデルを厳密 1-圏上の単体前層 Cisinski モデル構造と累積的普遍ファイブレーション列 $\pi_i: \tilde{U}_i \to U_i$ として表示し型理論（CwF）の厳密代入コヒーレンスを解消する機構、および計算可能性を備える立方体集合モデル（CCHM）との対比については第 9 章備考 9.2-A を参照されたい。第 4 章の計量ゲージ $\bar{\mathbb{R}}_+$ や第 11 章の Grove 球体系・Giry モナド測度構造を含む全追加ゲージを単一の高次トポス内で統合するモデル構築は今後の数理研究課題（第 12 章第 12.5 節課題 1）であり、それらを含む体系全体の証明支援系（Lean 4 / Cubical Agda 等）上での網羅的機械検証は本論文の範囲を超える独立の形式化作業として位置づけられる。
>

> **備考 10.6-B（単一宇宙の自律性と探求の開かれ）**
> 外延的包摂（$\mathbf{Con}_{\mathrm{geom}}$）と高次の同一性・自己規定・批判構造（$\mathbf{Con}_\infty$）が単一の標準モデル上で整合的に成立しつつ、算術的理論の無限反省極限（$\mathrm{Verity} \in \partial\mathbf{Th}$）が有限把持の外部境界に留まることは、概念体系の無矛盾性と有限理論による未達性が同一のモデル上で両立することを示している。

---

<a id="toc-heading-68"></a>
## 10.4 基本随伴トリプルによる文脈間調整機構と有効降下定理（モナド・コモナドの正準化）

基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ から $\mathbf{Con}/X$ 上に誘導される**降下モナド $\mathbb{M}_f := f^*\Sigma_f$** と**降下コモナド $\mathbb{G}_f := f^*\Pi_f$** の向きを正準化し、有効エピ射 $f: X \twoheadrightarrow Y$ に沿う引き戻し関手 $f^*$ のモナド性およびコモナド性を、それぞれ独立したBeck条件に基づく圏同値として証明する。

### 定義 10.7（文脈遷移射 $f: X \to Y$ に沿う双方向比較射と降下モナド $\mathbb{M}_f$・降下コモナド $\mathbb{G}_f$）

トポス $\mathbf{Con}$ における任意の文脈遷移射 $f: X \to Y$ と、第2章事実2.3の基本随伴トリプル
$$
\Sigma_f \;\dashv\; f^* \;\dashv\; \Pi_f \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}/Y
$$
に対し、随伴の一般論（$L \dashv R$ のとき $RL$ は $L$ の定義域上のモナド、$LR$ は $L$ の余定義域上のコモナド）に従い、以下の双方向調整構造を定義する：

1. **上位文脈 $\mathbf{Con}/Y$ 上の外延・内包比較自然変換**：
   任意の上位概念 $B \in \mathrm{Ob}(\mathbf{Con}/Y)$ を $f^*$ で $X$ 上へ引き戻した後、左随伴 $\Sigma_f$ で外延的に押し出した対象 $\Sigma_f f^* B$ と、右随伴 $\Pi_f$ で内包的に大域化した対象 $\Pi_f f^* B$ の間には、$\Sigma_f \dashv f^*$ の余単位 $\varepsilon_B^{\Sigma}: \Sigma_f f^* B \to B$ と $f^* \dashv \Pi_f$ の単位 $\eta_B^{\Pi}: B \to \Pi_f f^* B$ を合成した**正準比較系列**が存在する：
   $$
   \Sigma_f f^* B \;\xrightarrow{\;\varepsilon_B^{\Sigma}\;}\; B \;\xrightarrow{\;\eta_B^{\Pi}\;}\; \Pi_f f^* B \qquad \text{in } \mathbf{Con}/Y
   $$

2. **下位文脈 $\mathbf{Con}/X$ 上の降下モナド $\mathbb{M}_f$ と降下コモナド $\mathbb{G}_f$**：
   * **降下モナド（Descent Monad）$\mathbb{M}_f$**：随伴 $\Sigma_f \dashv f^*$（左随伴 $L = \Sigma_f: \mathbf{Con}/X \to \mathbf{Con}/Y$、右随伴 $R = f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$）の合成 $RL$ として、$\mathbf{Con}/X$ 上に誘導される**モナド**
     $$
     \mathbb{M}_f \;:=\; f^* \circ \Sigma_f \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/X
     $$
     （単位は $\eta^{\mathbb{M}}: \mathrm{Id}_{\mathbf{Con}/X} \Rightarrow f^*\Sigma_f$、乗法は $\mu^{\mathbb{M}} := f^*\varepsilon^{\Sigma}\Sigma_f: f^*\Sigma_f f^*\Sigma_f \Rightarrow f^*\Sigma_f$）。そのEilenberg–Moore代数圏を $\mathrm{Alg}(\mathbb{M}_f) = \mathrm{Alg}(f^*\Sigma_f)$ と記す。
   * **降下コモナド（Descent Comonad）$\mathbb{G}_f$**：随伴 $f^* \dashv \Pi_f$（左随伴 $L' = f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$、右随伴 $R' = \Pi_f: \mathbf{Con}/X \to \mathbf{Con}/Y$）の合成 $L'R'$ として、$\mathbf{Con}/X$ 上に誘導される**コモナド**
     $$
     \mathbb{G}_f \;:=\; f^* \circ \Pi_f \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/X
     $$
     （余単位は $\varepsilon^{\mathbb{G}}: f^*\Pi_f \Rightarrow \mathrm{Id}_{\mathbf{Con}/X}$、余乗法は $\delta^{\mathbb{G}} := f^*\eta^{\Pi}\Pi_f: f^*\Pi_f \Rightarrow f^*\Pi_f f^*\Pi_f$）。そのEilenberg–Moore余代数圏を $\mathrm{CoAlg}(\mathbb{G}_f) = \mathrm{CoAlg}(f^*\Pi_f)$ と記す。

### 定理 10.8（有効エピ射に沿う引き戻し関手 $f^*$ のモナド性・コモナド性と有効降下定理：Bénabou–Roubaud 1970; Joyal–Tierney 1984）

1-トポス $\mathbf{Con} = \mathbf{Con}_{\mathrm{geom}}$ における射 $f: X \twoheadrightarrow Y$ が**有効エピ射（Effective Epimorphism / 正則エピ射）**であるとする（すなわち $f$ が自身の核対 $X \times_Y X \underset{p_2}{\overset{p_1}{\rightrightarrows}} X$ のコイコライザーであるとする）。このとき、引き戻し関手 $f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ に関して以下の3つの基本性質が成立する：

1. **引き戻し関手 $f^*$ の忠実性・保守性（Conservativity）**：
   $f: X \twoheadrightarrow Y$ が有効エピ射であるとき、$f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ は忠実（Faithful）かつ**保守的（Conservative：$\mathbf{Con}/X$ における同型射を $\mathbf{Con}/Y$ の同型射へと反映する）**であり、定義10.7(1)の余単位 $\varepsilon_B^{\Sigma}: \Sigma_f f^* B \twoheadrightarrow B$ はすべての $B$ に対して有効エピ射、単位 $\eta_B^{\Pi}: B \rightarrowtail \Pi_f f^* B$ はすべての $B$ に対してモノ射となる。

2. **モナド $\mathbb{M}_f = f^*\Sigma_f$ に関するモナド性（有効降下の代数表現）**：
   引き戻し関手 $f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ は右随伴 $\Pi_f$ を持つため**すべての小余極限を保存し**、かつ(1)により保守的である。したがって、粗いBeckのモナド性定理（Crude Monadicity Theorem）の仮定をすべて満たし、モナド比較関手
   $$
   \Phi_{\mathbb{M}} \;:\; \mathbf{Con}/Y \;\xrightarrow{\;\simeq\;}\; \mathrm{Alg}(\mathbb{M}_f) \;=\; \mathrm{Alg}\left(f^*\Sigma_f\right), \qquad B \longmapsto \left( f^*B, \; f^*\varepsilon_B^{\Sigma}: f^*\Sigma_f f^*B \to f^*B \right)
   $$
   は**圏同値**を与える。さらに、核対図式 $X \times_Y X \underset{p_2}{\overset{p_1}{\rightrightarrows}} X \xrightarrow{f} Y$ に対するBeck–Chevalley同型 $f^*\Sigma_f \cong \Sigma_{p_2} p_1^*$ により、$\mathbb{M}_f$-代数 $(A, \alpha: f^*\Sigma_f A \to A)$ を与えることは、対象 $A \in \mathrm{Ob}(\mathbf{Con}/X)$ と核対上の同型射 $\theta: p_1^* A \xrightarrow{\sim} p_2^* A$（1-コサイクル貼り合わせ条件 $p_{23}^*(\theta) \circ p_{12}^*(\theta) = p_{13}^*(\theta)$ および単位条件 $\Delta^*(\theta) = \mathrm{id}_A$ を満たす**降下データ / Descent Datum**）の組を与えることと圏同値である：
   $$
   \mathbf{Con}/Y \;\xrightarrow{\;\simeq\;}\; \mathrm{Alg}\left(f^*\Sigma_f\right) \;\xrightarrow{\;\simeq\;}\; \mathbf{Desc}(f)
   $$

3. **コモナド $\mathbb{G}_f = f^*\Pi_f$ に関するコモナド性（有効降下の余代数表現）**：
   引き戻し関手 $f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ は左随伴 $\Sigma_f$ を持つため**すべての小極限を保存し**、かつ(1)により保守的である。したがって、双対Beckのコモナド性定理（Crude Comonadicity Theorem）の仮定をすべて満たし、コモナド比較関手
   $$
   \Phi_{\mathbb{G}} \;:\; \mathbf{Con}/Y \;\xrightarrow{\;\simeq\;}\; \mathrm{CoAlg}(\mathbb{G}_f) \;=\; \mathrm{CoAlg}\left(f^*\Pi_f\right), \qquad B \longmapsto \left( f^*B, \; f^*\eta_B^{\Pi}: f^*B \to f^*\Pi_f f^*B \right)
   $$
   もまた独立に**圏同値**を与える。

**証明**：
(1) トポスにおいてすべてのエピ射は有効（正則）であり、また余極限の引き戻し普遍性（公理G6）により有効エピ射は引き戻しに関して安定である。$\mathbf{Con}/Y$ の射 $h: B_1 \to B_2$ に対し $f^*(h)$ が同型であれば、核対上の引き戻しも同型となり、有効エピ射が自身の核対のコイコライザーであることからコイコライザーの一意性により $h$ 自身が同型となる（よって $f^*$ は保守的である）。
(2) 関手 $R = f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ は左随伴 $L = \Sigma_f$ を持ち、$\mathbf{Con}/Y$ はすべてのコイコライザーを持ち、$f^*$ はすべての余極限（特に反射的コイコライザー）を保存し、かつ(1)より保守的である。したがってBeckのモナド性定理（Mac Lane 1998, Theorem VI.7.1; Johnstone 2002, B1.5）により、比較関手 $\Phi_{\mathbb{M}}: \mathbf{Con}/Y \xrightarrow{\simeq} \mathrm{Alg}(f^*\Sigma_f)$ は圏同値である。また引き戻し四角形 $f \circ p_1 = f \circ p_2$ に対するBeck–Chevalley同型 $f^*\Sigma_f A \cong \Sigma_{p_2} p_1^* A$ と随伴 $\Sigma_{p_2} \dashv p_2^*$ により、構造射 $\alpha: \Sigma_{p_2} p_1^* A \to A$ は転置射 $\theta: p_1^* A \to p_2^* A$ と一対一に対応し、モナド代数則（単位律と結合律）は降下データの単位条件とコサイクル条件に対応する（Bénabou–Roubaudの定理）。
(3) 同様に $L' = f^*: \mathbf{Con}/Y \to \mathbf{Con}/X$ は右随伴 $R' = \Pi_f$ を持ち、$\mathbf{Con}/Y$ はすべてのイコライザーを持ち、$f^*$ はすべての極限（特にイコライザー）を保存しかつ保守的であるから、双対Beckの定理（Mac Lane–Moerdijk 1992, Theorem IV.7.4）により比較関手 $\Phi_{\mathbb{G}}: \mathbf{Con}/Y \xrightarrow{\simeq} \mathrm{CoAlg}(f^*\Pi_f)$ もまた独立に圏同値を与える。$\square$

### 命題 10.9（直和被覆並置とKan拡張による異質文脈間の調停構造）

直接の包含関係を持たない2つの異なる局所文脈対象 $X_1, X_2 \in \mathrm{Ob}(\mathbf{Con})$ 上の概念（または図式）$F_1 \in [\mathcal{C}_1, \mathbf{Con}], \, F_2 \in [\mathcal{C}_2, \mathbf{Con}]$ を統合・調停する操作は、以下の2つの圏論的構成によって定式化される：

1. **余積文脈 $X_1 \amalg X_2$ 上への直和並置と広義スライス同値**：
   公理G6（余積の互いに素性と引き戻し普遍性：トポスの広義性 / Extensivity）により、2項余積 $X_1 \amalg X_2$ 上のスライス・トポスは各文脈スライス・トポスの積圏と正準に圏同値である：
   $$
   \mathbf{Con}/(X_1 \amalg X_2) \;\xrightarrow{\;\simeq\;}\; \mathbf{Con}/X_1 \times \mathbf{Con}/X_2, \qquad E \longmapsto \left( \iota_1^* E, \, \iota_2^* E \right)
   $$
   （逆関手は $(A_1 \to X_1, \, A_2 \to X_2) \mapsto (A_1 \amalg A_2 \to X_1 \amalg X_2)$）。

2. **共通上位小圏 $\mathcal{D}$ への左・右Kan拡張による調停区間の形成**：
   小圏の埋め込みスパン $\mathcal{C}_1 \xhookrightarrow{K_1} \mathcal{D} \xhookleftarrow{K_2} \mathcal{C}_2$ に沿って図式 $F_i: \mathcal{C}_i \to \mathbf{Con}$（$i=1,2$）を共通圏 $\mathcal{D}$ 上へ延長するとき、左Kan拡張の余積による**最小外延的統合（自由貼り合わせ）** $\mathrm{Lan}_{K_1} F_1 \amalg \mathrm{Lan}_{K_2} F_2$ と、右Kan拡張の積による**最大内包的統合（共通制約交差）** $\mathrm{Ran}_{K_1} F_1 \times \mathrm{Ran}_{K_2} F_2$ が第0章事実0.3により常に存在し、すべての整合的調停図式 $H: \mathcal{D} \to \mathbf{Con}$（自然変換 $F_i \Rightarrow K_i^* H$（左 Kan 拡張側）または $K_i^* H \Rightarrow F_i$（右 Kan 拡張側）、特に $K_i^* H \cong F_i$ を満たすもの）を挟み込む境界を与える。

**証明**：
(1) はGiraud公理G6から従うトポスの標準的な広義性定理（Carboni–Lack–Walters 1993; Johnstone 2002, A1.4）であり、(2) は第0章事実0.3の随伴 $\mathrm{Lan}_{K_i} \dashv K_i^* \dashv \mathrm{Ran}_{K_i}$ の普遍性から直ちに従う。$\square$

> **備考 10.9-A（降下理論とKan拡張の普遍境界）**
> 定理10.8と命題10.9は、局所的な概念・モデルをいかにして大域的・共通の地平へ統合し得るかを定式化している。被覆射 $f$ が有効エピ射であれば、降下データ（1-コサイクル貼り合わせ条件）を満たす対象は大域対象へと復元される（有効降下定理）。一方、共通の埋め込みを持つ異質圏の調停においては、単一の解が一意に定まるのではなく、自由な外延的余極限（$\mathrm{Lan}$）と制約的な内包的極限（$\mathrm{Ran}$）という2つの普遍境界に挟まれた調停区間が形成される。
>

> **備考 10.9-B（対立する文脈の調停と合意の構造）**
> 互いに異なる前提（文脈 $X_1, X_2$）に立つ2つの概念体系や主張が対立しているとき、それらを調停する手続きは命題10.9の2段階に対応する。まず第1段階として、一方の文脈に他方を直接還元するのではなく、直和文脈 $X_1 \amalg X_2$ を構成して「それぞれの主張がどの文脈に依存しているかを明示したまま並置する（トポスの広義性）」。続いて第2段階として、より広い共通の地平 $\mathcal{D}$ へ移行し、両者の事例を包含する「外延的包摂（左Kan拡張）」と、両者のいずれの文脈からも整合する「内包的合意核（右Kan拡張）」という2つの普遍的境界を与えることができる。

---

<a id="toc-heading-69"></a>
# 第11章：一般概念論の応用——圏論的意味論および形式認識論の圏論的再定式化と外部ゲージ接続

本章では、第0章の基礎公理（公理 0.1）から導出される基本随伴トリプル $\mathcal{K}_E^\exists \dashv F_E \dashv \mathcal{K}_E^\forall$（$\Sigma_{i_E} \dashv i_E^* \dashv \Pi_{i_E}$）および Lawvere–Tierney 層化機構 $\mathbf{a}_j \dashv i_j$ が、特定の認識文脈 $W \in \mathrm{Ob}(\mathbf{Con}_{\mathrm{geom}})$ 上に明示的な局所認識論ゲージ・外部構造（Boolean 化 $\mathcal{E}_{\neg\neg}$、Grove 球体系 $\mathcal{S}_K$、距離コスト $d$、または外部圏 $\mathbf{Meas}$ 上の Giry モナド $\mathcal{G}$）を接続することで、主要な形式意味論および形式認識論の体系を統一的な圏論的枠組みのもとで再定式化・モデル化できることを示す（各体系において保存される構造と、古典性・非単調性・外部測度構造のように追加仮定や外部ゲージを要する構造を明確に切り分ける）。

具体的には、(1) Lambek–Scott 圏論的意味論・Montague 内包意味論・超高ドクトリン・Brandom 推論主義意味論および現代的依存型意味論（MTT）・高次型理論意味論の圏論的モデル化（第11.1節定理11.1）、(2) 局所特殊化前順序とメゾ領域計量ゲージの2領域整合性および Maslov 脱量子化による Spohn ランキング（第11.2節命題11.2）、(3) 意味論的 Galois 接続 $\mathrm{Th} \dashv \mathrm{Mod}$ と Boolean 化トポス上の AGM 信念改訂・動的認識論理（DEL）の公開告知（第11.3節定義11.3・定理11.4）、(4) 共通知識終余代数と構成的可知性における Fitch 限界のトポスモデル（第11.3節定理11.5）、(5) Kantorovich–Rubinstein 双対上限公式、および Giry モナド上の一般化ベイズ更新・Jeffrey 更新の統合（第11.4節補題11.6・定理11.7）、ならびに (6) 基本随伴トリプル・状態遷移余代数・Grove球体系・層化・コホモロジー障害による発話行為論・談話接続詞および語用論全般の統合定式化と3階層分類（第11.5節命題11.8・命題11.9・命題11.10）を順次示す。

---

<a id="toc-heading-70"></a>
## 11.1 標準的圏論的意味論・Montague内包論理・推論主義の圏論的モデル化

### 定理 11.1（Lambek–Scott高階意味論・Montague内包意味論・Lawvereドクトリン・推論主義および現代的依存型意味論のモデル化と保存／要追加構造の分離）

外延的・幾何学的概念トポス $\mathbf{Con} = \mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$（およびそのスライス・トポス $\mathbf{Con}/W$）は、以下の5つの標準的意味論体系をその内部構造として圏論的にモデル化する（古典性・強制部分型付け等の要追加構造については備考11.1-Aを参照）：

1. **Lambek–Scott高階直観主義型理論意味論（Lambek–Scott 1986）**：
   公理1.9（G1〜G4）および公理1.1(5)により、$\mathbf{Con}$ は自然数対象 $N$ を持つ初等トポスであるため、単純型付きラムダ計算（$\mathbf{1}, \times, \Rightarrow$）および直観主義高階述語論理（$\Omega, \mathcal{P}(A) = \Omega^A, N$）の健全なCurry–Howard–Lambek内部言語モデルを与える（さらに初等トポス全体または自由構文トポスにわたれば完全性も成立する）。

2. **Montague可能世界内包意味論（Montague 1973; Gallin 1975）**：
   可能世界（文脈）の対象 $W \in \mathrm{Ob}(\mathbf{Con})$ と個体領域対象 $E \in \mathrm{Ob}(\mathbf{Con})$ を固定するとき、スライス・トポス $\mathbf{Con}/W$ の対象（または大域圏の指数対象 $A^W = \Box_W(A)$）はMontagueの2ソート内包型理論 $\mathsf{TY}_2$ の標準モデルを与える：
   * 個体概念（Individual Concept）：$E^W \in \mathrm{Ob}(\mathbf{Con})$（スライス対象 $F_W(E) = (E \times W \to W)$ の大域切断空間 $\mathcal{K}_W^{\forall} F_W(E)$）。
   * 命題内包（Proposition）：$\Omega^W \in \mathrm{Ob}(\mathbf{Con})$（部分対象束 $\mathrm{Sub}(W)$ に対応する特性射空間）。
   * 1項述語内包（Property）：$(\Omega^E)^W \cong \Omega^{E \times W} = \Omega^{\mathcal{K}_W^{\exists} F_W(E)}$。
   ここでフレージアンの「意義（Sinn / 内包）から指示対象（Bedeutung / 外延）への決定」は、特定の文脈点 $w: 1 \to W$ における評価射 $\mathrm{ev}_w: A^W \times 1 \to A$（すなわち点 $w$ に沿った引き戻し $w^*: \mathbf{Con}/W \to \mathbf{Con}$）として表現される。

3. **Lawvere超高ドクトリン意味論（Lawvere 1969a, 1970）**：
   反変部分対象関手 $\mathrm{Sub}(-): \mathbf{Con}^{\mathrm{op}} \to \mathbf{cHA}$（完備Heyting代数の圏）は、第2章事実2.3および事実2.5により、任意の射 $f: X \to Y$ に対して随伴トリプル $\exists_f \dashv f^* \dashv \forall_f$、Beck–Chevalley条件、およびFrobenius相互律 $\exists_f(P \land f^*Q) = \exists_f(P) \land Q$ を満たす標準的な**直観主義一階超高ドクトリン（First-Order Hyperdoctrine）**をなす。

4. **Brandom推論主義意味論における実質的推論と非両立性（Brandom 1994）**：
   任意の文脈 $U \in \mathrm{Ob}(\mathbf{Con})$ の部分対象束 $\mathrm{Sub}(U)$ において、順序関係 $P \le Q$（包含モノ射 $P \hookrightarrow Q$）は文脈 $U$ に相対化された「実質的推論関係（Material Inference）」を与え、第5章命題5.4の直観主義的擬補元 $\neg_U P = \max\{Q \in \mathrm{Sub}(U) \mid Q \times_U P \cong 0\}$ は「$P$ と実質的に非両立（Materially Incompatible）な最大の概念領域」を与える。

5. **現代的依存型自然言語意味論（MTT-Semantics: Luo 2012）および高次単価型理論意味論**：
   $\mathbf{Con}_{\mathrm{geom}}$ の局所デカルト閉性（第2章事実2.3：任意の規定射 $f: X \to Y$ に沿う基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$）は、共通名詞をソート（型 $X, Y$）として扱い、形容詞的修飾・文脈依存的照応・部分型強制（Coercive Subtyping）を依存和 $\Sigma_f$（ドンキー照応や存在修飾）および依存積 $\Pi_f$（全称量化）として合成する現代的型理論意味論（Modern Type Theories; MTT）の圏論的モデルを与える。さらに基礎公理（公理 0.1）の $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ および $0$-切断反射随伴 $\tau_{\le 0} \dashv i_0$（第0章定理0.2(2)）により、外延的モデル空間 $\mathbf{Con}_{\mathrm{geom}}$ の真理条件的意味論と、高次同一性パス（意義・証明経路）を保持する単価型理論的意味論が単一の概念宇宙の内部で整合的に統合される。

**証明**：(1)はLambek–Scott (1986) Part II、(2)はデカルト閉圏における指数法則 $(A^B)^C \cong A^{B \times C}$ と第6章定理6.2の $\mathcal{K}_W^{\exists} F_W(E) = E \times W, \, \mathcal{K}_W^{\forall} F_W(A) \cong A^W$（ただし一般の $\mathbf{Con}_{\mathrm{geom}}$ が与えるのは直観主義版 $\mathsf{TY}_2$ のモデルであり、古典版 $\mathsf{TY}_2$ を得るには Boolean 化 $\mathcal{E}_{\neg\neg}$ を要する）、(3)は第2章事実2.3・事実2.5、(4)は第5章命題5.4からそれぞれ直ちに従う（ただし $\mathrm{Sub}(U)$ の包含順序 $P \le Q$ は単調であり、Brandom 推論主義の非単調な実質的推論を再現するには第11.3節の Grove 球体系等の外部ゲージを要する）。(5)は局所デカルト閉圏（LCCC）と外延的マルティン＝レーフ依存型理論（$\Sigma, \Pi, \mathrm{Id}$）の Seely–Clairambault–Dybjer 圏同値により $\mathbf{Con}_{\mathrm{geom}}$ のスライス構造が MTT 意味論の型形成規則を健全に解釈すること（なお、$0$-切断対象の分類宇宙 $\mathcal{U}_i^{\le 0}$ は $\mathbf{Con}_\infty$ において $1$-切断対象［$\tau_{\le 1}\mathbf{Con}_\infty$ 所属］であり、MTT の厳密な宇宙階層は 1-トポス $\mathbf{Con}_{\mathrm{geom}}$ 内部の Grothendieck 宇宙［Hofmann–Streicher 型］または単体前層モデルの厳密ファイブレーション［第9章備考9.2-A］として表現される）、および第0章定理0.2(2)の $0$-切断反射随伴 $\tau_{\le 0} \dashv i_0$ により $\mathbf{Con}_\infty$ の高次型意味論が $\mathbf{Con}_{\mathrm{geom}}$ の外延的意味論と整合的に接続されることから従う。$\square$

> **備考 11.1-A（Curry–Howard–Lambekと高階言語）**
> トポス $\mathbf{Con}$ が初等トポスであることにより、高階直観主義論理の健全性・完全性が内部言語レベルで成立する。ただし、この内部論理は一般に非ブール的（直観主義的）であり、排中律 $P \lor \neg P = 1$ や選択公理は大域的には保証されない。外部的な古典論理の推論を無条件に内部言語へ持ち込むことは避ける必要がある。
>

> **備考 11.1-B（フレーゲ的意義・指示、推論主義、および対応説と整合説の等価性）**
> フレーゲの「意義から指示への決定」は、特定の評価点 $w: 1 \to W$ に沿う引き戻し $w^*$ という関手的操作に対応する。さらにブランダムの推論主義における「推論関係（包含）と非両立性（擬補元）による概念の規定」は、トポスの局所部分対象束 $\mathrm{Sub}(U)$ がなすHeyting代数構造によって表現される。ここで初等トポスの基本同型 $\mathrm{Sub}(U) \cong \mathrm{Hom}_{\mathbf{Con}}(U, \Omega)$ および内部言語の健全性（および初等トポス全体にわたる完全性：定理11.1(1)）により、特定の文脈 $U$ 上で命題に真理値を割り当てる外延的充足（対応説的側面）と、$\mathrm{Sub}(U)$ 内の推論的包含・両立不可能性および被覆上の貼り合わせ整合性（推論主義・整合説的側面）とは、同一の構造の両面として一対一に対応する。

---

<a id="toc-heading-71"></a>
## 11.2 マクロ領域の局所特殊化前順序とメゾ領域ゲージ（Maslov脱量子化とSpohnランキング）

### 命題 11.2（マクロ領域の局所特殊化前順序とメゾ領域確率・トロピカル情報ゲージの階層的整合性）

認識文脈対象 $W \in \mathrm{Ob}(\mathbf{Con})$ とその証拠部分対象 $i_E: E \rightarrowtail W$ が誘導するスライス随伴トリプル
$$
\mathcal{K}_E^{\exists} := \Sigma_{i_E} \;\dashv\; F_E := i_E^* \;\dashv\; \mathcal{K}_E^{\forall} := \Pi_{i_E} \;:\; \mathbf{Con}/E \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}/W
$$
のもとで、定性的認識論（順序・位相）と定量的認識論（確率・情報量・ランキング）は以下の3階層で整合的に接続される：

1. **マクロ領域（文脈的解釈位相と局所特殊化前順序）**：
   第5章命題5.13および第8章定義8.7により、実数計量を仮定せずに、証拠族 $\mathcal{U}_W \subseteq \mathrm{Sub}(W)$ 上のKripke–Joyal強制関係のみから局所特殊化前順序 $\mathbb{T}_1 \le_W \mathbb{T}_2 \iff [\![\mathbb{T}_1]\!]_W \le [\![\mathbb{T}_2]\!]_W$ が位相的に定まる。

2. **メゾ領域（確率測度上の情報量とLawvere計量ゲージ）**：
   可測構造を備えた世界空間 $(W, \Sigma_W)$ 上の確率測度空間 $\mathcal{G}(W)$ において、Kullback–Leibler情報量 $D_{\mathrm{KL}}(Q \parallel P) \in [0, \infty]$（非対称有向乖離度）および1-Wasserstein距離 $W_1(Q, P) \in [0, \infty]$（対称距離）は、第4章命題4.9・定義4.10の意味における文脈 $W$ 上のメゾ領域局所評価ゲージを与える。

3. **トロピカル極限（Maslov脱量子化によるSpohn不信度ランキング関数の導出：Spohn 1988; Litvinov 2007）**：
   正実数確率半環 $(\mathbb{R}_{\ge 0}, +, \times, 0, 1)$ 上の微小パラメータ $\varepsilon > 0$ を伴う対数変換 $\Phi_\varepsilon(p) := -\varepsilon \ln p \in [0, \infty]$ は、$\varepsilon \downarrow 0$ の**Maslov脱量子化極限（熱帯極限 / Tropical Limit）**
   $$
   \lim_{\varepsilon \downarrow 0} \left( -\varepsilon \ln\left( e^{-a/\varepsilon} + e^{-b/\varepsilon} \right) \right) \;=\; \min(a, b), \qquad \Phi_\varepsilon(p \cdot q) \;=\; \Phi_\varepsilon(p) + \Phi_\varepsilon(q)
   $$
   によって、加法 $+$ を $\min$（定義4.1の $\bar{\mathbb{R}}_+$ における余積 $\inf$）、乗法 $\times$ を $+$（$\bar{\mathbb{R}}_+$ のモノイダル積 $\otimes$）へと連続的に変形し、Lawvereのトロピカル半環 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge, +, 0)$ を導出する。このとき、一般の $A, B$ に対する確率測度の単調性・劣加法性 $\max(P(A), P(B)) \le P(A \cup B) \le P(A) + P(B)$ とベイズ条件付け $P(A \mid E) = P(A \cap E) / P(E)$ は、トロピカル極限において**Spohnの不信度ランキング関数（Ordinal Conditional Function）$\kappa: \mathrm{Sub}(W) \to [0, \infty]$** の公理系
   $$
   \kappa(1_W) = 0, \qquad \kappa(0_W) = \infty, \qquad \kappa(A \cup B) = \min\left(\kappa(A), \, \kappa(B)\right)
   $$
   および**Spohnの条件付きランキング更新則**
   $$
   \kappa(A \mid E) \;=\; \kappa(A \cap E) - \kappa(E) \qquad (\kappa(E) < \infty)
   $$
   へと移行する。さらに、$\kappa$ の等位面 $U_\alpha := \{w \in W \mid \kappa(\{w\}) \le \alpha\}$ は入れ子球体系をなし、$\kappa$ の値域が整列（または有限）であるとき定理11.4の条件 (S4)（最小整合球の存在）を満たすGroveの球体系を生成する。

**証明**：
(1)(2)は第4章・第5章・第8章の定義による。
(3) 任意の $a, b \in [0, \infty)$ に対し、$m := \min(a, b)$ と置くと $e^{-m/\varepsilon} \le e^{-a/\varepsilon} + e^{-b/\varepsilon} \le 2 e^{-m/\varepsilon}$ であるから、両辺に $-\varepsilon \ln$ を施して $m - \varepsilon \ln 2 \le -\varepsilon \ln(e^{-a/\varepsilon} + e^{-b/\varepsilon}) \le m$ となり、$\varepsilon \downarrow 0$ で $\min(a, b)$ に一様収束する。これを確率測度 $P_\varepsilon(A) \sim e^{-\kappa(A)/\varepsilon}$ に適用すれば、一般の $A, B$ に対するはさみうち $\max(P_\varepsilon(A), P_\varepsilon(B)) \le P_\varepsilon(A \cup B) \le P_\varepsilon(A) + P_\varepsilon(B)$ から $\kappa(A \cup B) = \min(\kappa(A), \kappa(B))$ が、また商 $P_\varepsilon(A \cap E)/P_\varepsilon(E)$ から差 $\kappa(A \cap E) - \kappa(E)$ が導出される。$\square$

> **備考 11.2-A（脱量子化極限における可逆性と情報縮約）**
> Maslov脱量子化（$\varepsilon \downarrow 0$）は、微細な確率の揺らぎ（量）を非可逆的に縮約し、整列的な順序構造・不信度ランキング（質）を抽出する漸近解析である。この極限移行により、確率論の代数構造はLawvereの豊穣化基底 $\bar{\mathbb{R}}_+$ の加法モノイダル閉構造へと幾何学的に一致する。
>

> **備考 11.2-B（確率から信念ランキングへの概念論的転移）**
> 人間や認識主体の概念的確信度は、連続的な確率値として保持されるというよりも、「どの命題がより疑わしいか／受け入れがたいか」という離散的・階層的な信念順位（ランキング）として運用されることが多い。命題11.2(3)のMaslov脱量子化は、定量的確率と定性的信念序列が別個の構造ではなく、極限操作によって接続されることを示している。

---

<a id="toc-heading-72"></a>
## 11.3 意味論的Galois接続・AGM信念改訂・DEL公開告知・共通知識とFitchパラドックスの回避

(1) 構文的信念集合と意味論的モデル部分対象の間のGalois接続 $\mathrm{Th} \dashv \mathrm{Mod}$ とBoolean化トポス $\mathcal{E}_{\neg\neg}$ 上のブール部分代数性（B2）・強完全性仮定（B3）を明記し、(2) 証拠包含 $i_E: E \rightarrowtail W$ が誘導する**証拠制限コモナド $\mathcal{C}_E = \Sigma_{i_E} i_E^*$** と**証拠含意モナド $\mathcal{M}_E = \Pi_{i_E} i_E^*$** を用い、(3) 外部パラメータとして与えられるGroveの球体系（最小整合球存在条件）のもとでAGM改訂公準 K\*1〜K\*8 を証明し、(4) Fitchの可知性パラドックスの直観主義的回避と共変関手トポス $[\mathbf{3}, \mathbf{Set}]$ の $\mathrm{Sub}(1)$ 上の反例モデルを提示する。

### 定義 11.3（意味論的Galois接続 $\mathrm{Th} \dashv \mathrm{Mod}$ と証拠制限コモナド $\mathcal{C}_E$・証拠含意モナド $\mathcal{M}_E$）

命題言語 $\mathcal{L}$ の論理式集合（理論・信念集合のべき集合束、包含順序 $\subseteq$）を $\mathcal{P}(\mathcal{L})$ とし、認識文脈対象 $W \in \mathrm{Ob}(\mathbf{Con})$ の部分対象束（完備Heyting代数）を $\mathrm{Sub}(W)$ とする。各命題 $\varphi \in \mathcal{L}$ に対する $W$ 上の解釈 $[\![\varphi]\!]_W \in \mathrm{Sub}(W)$ が与えられているとき：

1. **意味論的Galois接続（$\mathrm{Th} \dashv \mathrm{Mod}$）**：
   **妥当理論関手** $\mathrm{Th}: \mathrm{Sub}(W) \to \mathcal{P}(\mathcal{L})^{\mathrm{op}}$ と**モデル部分対象関手** $\mathrm{Mod}: \mathcal{P}(\mathcal{L})^{\mathrm{op}} \to \mathrm{Sub}(W)$ を
   $$
   \mathrm{Th}(K) \;:=\; \left\{ \varphi \in \mathcal{L} \;\middle|\; K \le [\![\varphi]\!]_W \right\} \;\in\; \mathcal{P}(\mathcal{L}), \qquad \mathrm{Mod}(T) \;:=\; \bigwedge_{\varphi \in T} [\![\varphi]\!]_W \;\in\; \mathrm{Sub}(W)
   $$
   と定義すると、任意の $K \in \mathrm{Sub}(W)$ と $T \in \mathcal{P}(\mathcal{L})$ に対して以下の随伴関係（Galois接続 $\mathrm{Th} \dashv \mathrm{Mod}$）が成立する：
   $$
   \mathrm{Th}(K) \;\supseteq\; T \quad\text{in } \mathcal{P}(\mathcal{L})^{\mathrm{op}} \;\Longleftrightarrow\; K \;\le\; \mathrm{Mod}(T) \quad\text{in } \mathrm{Sub}(W)
   $$
   （すなわち $T \subseteq \mathrm{Th}(K) \iff K \le \mathrm{Mod}(T)$。なお、これは第4章系 4.5 における豊穣極性随伴 $I^\uparrow \dashv I^\downarrow$ を部分対象束 $\mathrm{Sub}(W)$ と論理式集合 $\mathcal{L}$ の間の充足関係 $K \le [\![\varphi]\!]_W$ へ特殊化した事例に他ならない。）常に $T \subseteq \mathrm{Cn}(T) \subseteq \mathrm{Th}(\mathrm{Mod}(T))$ および $K \le \mathrm{Mod}(\mathrm{Th}(K))$ が成立する。特に、解釈 $[\![-]\!]_W$ が論理体系の演繹閉包作用素 $\mathrm{Cn}$ に関して**意味論的に健全かつ完全（Semantically Sound and Complete）**であり、かつ $K$ が命題定義可能（またはStone双対空間の閉開部分対象）であるとき、Galois閉包は演繹閉包と一致する：
   $$
   \mathrm{Th}(\mathrm{Mod}(T)) \;=\; \mathrm{Cn}(T), \qquad \mathrm{Mod}(\mathrm{Th}(K)) \;=\; K
   $$

2. **証拠部分対象 $i_E: E \rightarrowtail W$ が誘導するコモナド $\mathcal{C}_E$ とモナド $\mathcal{M}_E$**：
   証拠命題 $e \in \mathcal{L}$ が定める部分対象 $i_E: E := [\![e]\!]_W \rightarrowtail W$ に沿った随伴トリプル $\mathcal{K}_E^{\exists} = \Sigma_{i_E} \dashv F_E = i_E^* \dashv \mathcal{K}_E^{\forall} = \Pi_{i_E}: \mathbf{Con}/E \rightleftarrows \mathbf{Con}/W$（第5章定義5.1(1)）は、$\mathrm{Sub}(W)$ 上に以下の対を誘導する：
   * **証拠制限コモナド（閉核作用素 / 信念拡大作用素）$\mathcal{C}_E$**：
     $$
     \mathcal{C}_E(K) \;:=\; \exists_{i_E}\left(i_E^*(K)\right) \;=\; K \land E \;\le\; K \qquad (K \in \mathrm{Sub}(W))
     $$
   * **証拠含意モナド（開Lawvere–Tierney閉包作用素 / 公開告知様相）$\mathcal{M}_E$**：
     $$
     \mathcal{M}_E(P) \;:=\; \forall_{i_E}\left(i_E^*(P)\right) \;=\; j_E^{\mathrm{open}}(P) \;=\; (E \Rightarrow P) \;\ge\; P \qquad (P \in \mathrm{Sub}(W))
     $$
   これらは任意の $K, P \in \mathrm{Sub}(W)$ に対して随伴関係 $\mathcal{C}_E \dashv \mathcal{M}_E$（すなわち $K \land E \le P \iff K \le (E \Rightarrow P)$）を満たす。

### 定理 11.4（DEL公開告知の開部分トポス層化とGrove球体系に基づくAGM信念改訂公準 K\*1〜K\*8 の証明）

定義11.3の設定のもとで、動的認識論理（DEL）の公開告知とAGM信念改訂理論（Alchourrón–Gärdenfors–Makinson 1985; Grove 1988）は以下の通り圏論的に統合・証明される：

1. **DEL公開告知作用素 $[!e]$ と開Lawvere–Tierney層化の一致（任意のHeytingトポス）**：
   証拠 $E = [\![e]\!]_W \rightarrowtail W$ の公開告知（Public Announcement）によって世界空間を $W$ から $E$ へと制限する操作は、開Lawvere–Tierney位相 $j_E^{\mathrm{open}} = \mathcal{M}_E = (E \Rightarrow -)$ による開部分トポスへの層化関手 $F_E = i_E^*: \mathbf{Con}/W \to \mathrm{Sh}_{j_E^{\mathrm{open}}}(\mathbf{Con}/W) \simeq \mathbf{Con}/E$ に一致する。特に、認識様相 $K_i$ を含まない静的（非様相）論理式 $\varphi$ に対し、元の空間 $\mathrm{Sub}(W)$ 上へ引き戻された公開告知論理式 $[\![[!e]\varphi]\!]_W$ は、証拠含意モナド $\mathcal{M}_E$ と証拠制限コモナド $\mathcal{C}_E$ によって以下の双対表現を持つ：
   $$
   [\![[!e]\varphi]\!]_W \;=\; \mathcal{M}_E([\![\varphi]\!]_W) \;=\; (E \Rightarrow [\![\varphi]\!]_W), \qquad K \;\le\; \mathcal{M}_E([\![\varphi]\!]_W) \;\Longleftrightarrow\; \mathcal{C}_E(K) = K \land E \;\le\; [\![\varphi]\!]_W \;\Longleftrightarrow\; \varphi \;\in\; \mathrm{Th}\left(\mathcal{C}_E(\mathrm{Mod}(T))\right)
   $$
   一方、認識様相 $K_i$ を含む一般の DEL 論理式（例えばムーア文 $e := p \land \neg K_i p$ では $[!e]e$ が偽となる）に対しては、認識到達可能性関係 $R_i \rightarrowtail W \times W$ の制限 $R_i|_E := (i_E \times i_E)^*(R_i) \rightarrowtail E \times E$ がスライス $\mathbf{Con}/E$ 上に定める制限様相 $K_i|_E$ を経由し、Plaza の還元公理に対応する再帰式
   $$
   [\![[!e]K_i\psi]\!]_W \;=\; \forall_{i_E}\!\left(K_i|_E\left(i_E^*[\![[!e]\psi]\!]_W\right)\right) \;=\; \left(E \Rightarrow K_i([\![[!e]\psi]\!]_W)\right)
   $$
   によって厳密に解釈される。特に、静的命題言語における意味論的完全性 $\mathrm{Th}(\mathrm{Mod}(T')) = \mathrm{Cn}(T')$ のもとで、証拠制限コモナド $\mathcal{C}_E$ は構文的な**AGM信念拡大（Expansion）** $T + e := \mathrm{Cn}(T \cup \{e\})$ を実現する：
   $$
   \mathrm{Th}\left(\mathcal{C}_E(\mathrm{Mod}(T))\right) \;=\; \mathrm{Th}\left(\mathrm{Mod}(T) \land [\![e]\!]_W\right) \;=\; \mathrm{Th}\left(\mathrm{Mod}(T \cup \{e\})\right) \;=\; \mathrm{Cn}(T \cup \{e\}) \;=\; T + e
   $$

2. **Boolean化トポス $\mathcal{E}_{\neg\neg}$ 上のブール部分代数性（B2）・強完全性仮定（B3）とGrove球体系によるAGM信念改訂 $T * e$（K\*1〜K\*8）**：
   二重否定位相 $j_{\neg\neg}$ によるBoolean化トポス $\mathcal{E}_{\neg\neg} := \mathrm{Sh}_{j_{\neg\neg}}(\mathbf{Con}/W)$ の部分対象束 $\mathcal{B}_W := \mathrm{Sub}_{\mathcal{E}_{\neg\neg}}(1)$ を考える。以下の仮定 (B1)〜(B3) が満たされているとする：
   * **(B1：整合的解釈)**：各命題 $\varphi \in \mathcal{L}$ の解釈 $[\![\varphi]\!]_W \in \mathcal{B}_W$ が与えられ、演繹閉包 $\mathrm{Cn}$ に関して健全（$\varphi \in \mathrm{Cn}(T) \implies \mathrm{Mod}(T) \le [\![\varphi]\!]_W$）である。
   * **(B2：Boolean化トポス $\mathcal{E}_{\neg\neg}$ 上のブール部分代数性)**：$\mathcal{B}_W = \mathrm{Sub}_{\mathcal{E}_{\neg\neg}}(1)$ は完備ブール代数をなし、解釈写像 $[\![-]\!]_W: \mathcal{L} \to \mathcal{B}_W$ は論理結合子（$\land, \lor, \neg, \to$）をブール演算へ写す（古典論理の任意の無矛盾理論に対しブール値モデルを与える）。
   * **(B3：強完全性仮定)**：任意の理論 $T \subseteq \mathcal{L}$ に対して $\mathrm{Th}(\mathrm{Mod}(T)) = \mathrm{Cn}(T)$ が成立し、特に $e$ が無矛盾（$\neg e \notin \mathrm{Cn}(\emptyset)$）ならば $[\![e]\!]_W > 0_W$ である（例えば $\mathcal{B}_W$ が $\mathcal{L}$ のLindenbaum–Tarskiブール代数のStone完備化・完備ブール代数埋め込みを与える場合）。
   現在の信念集合 $T = \mathrm{Cn}(T)$（モデル核 $K := \mathrm{Mod}(T) \in \mathcal{B}_W$）に対し、**外部パラメータ（追加構造データ）**として、以下の5条件（**Groveの球体系公理**：Grove 1988）を満たす $\mathcal{B}_W$ の入れ子部分対象族 $\mathcal{S}_K = \{U_\alpha\}_{\alpha \in \Lambda}$（$(\Lambda, \le)$ は最小元 $0 \in \Lambda$ を持つ全順序添字集合）が与えられているとする：
   * **(S0：Galois閉性 / 定義可能性)**：任意の $\alpha \in \Lambda$ に対し、$\mathrm{Mod}(\mathrm{Th}(U_\alpha)) = U_\alpha$（Grove 1988 における Stone 空間上の閉集合条件に対応）。
   * **(S1：中心核)**：最小球は現在の信念モデル核に一致する：$U_0 = K$（ただし $K = 0_W$ のときは $U_0$ を最小非空球とする）。
   * **(S2：入れ子単調性)**：$\alpha \le \beta \implies U_\alpha \le U_\beta$ in $\mathcal{B}_W$。
   * **(S3：全域被覆性)**：$\bigvee_{\alpha \in \Lambda} U_\alpha = 1_W$。
   * **(S4：最小整合球存在条件 / Well-foundedness)**：任意の非空な証拠 $E = [\![e]\!]_W > 0_W$（すなわち $\neg e \notin \mathrm{Cn}(\emptyset)$）に対し、$\mathcal{C}_E(U_\alpha) = U_\alpha \land E > 0_W$ を満たす最小の添字 $\alpha_{\min}(E) := \min\{\alpha \in \Lambda \mid U_\alpha \land E > 0_W\} \in \Lambda$ が存在する。

   このとき、証拠 $e \in \mathcal{L}$（$E = [\![e]\!]_W$）による意味論的改訂作用素 $K *_S E \in \mathcal{B}_W$ および構文的**AGM信念改訂作用素 $T * e \subseteq \mathcal{L}$** を、最小整合球 $U_{\alpha_{\min}(E)}$ に対する**証拠制限コモナド $\mathcal{C}_E$ の適用**として次式で定義する：
   $$
   K *_S E \;:=\; \begin{cases} \mathcal{C}_E\left(U_{\alpha_{\min}(E)}\right) = U_{\alpha_{\min}(E)} \land E & (E > 0_W \text{ のとき}) \\ 0_W & (E = 0_W \text{ のとき}) \end{cases}, \qquad T * e \;:=\; \mathrm{Th}\left(K *_S [\![e]\!]_W\right)
   $$
   すると、$T * e$ はAGM信念改訂の**全8公準（K\*1〜K\*8）**をすべて満たす：
   * **(K\*1：閉包性)**：$T * e = \mathrm{Cn}(T * e)$。
   * **(K\*2：成功性 / Success)**：$e \in T * e$。
   * **(K\*3：包含性 / Subexpansion)**：$T * e \subseteq T + e$。
   * **(K\*4：空改訂保存性 / Vacuity)**：$\neg e \notin T$ ならば $T + e \subseteq T * e$（よって $T * e = T + e$）。
   * **(K\*5：整合性 / Consistency)**：$e$ が論理的に無矛盾（$[\![e]\!]_W > 0_W$）ならば $T * e$ も無矛盾（$T * e \neq \mathcal{L}$）。
   * **(K\*6：外延性 / Extensionality)**：$\vdash e_1 \leftrightarrow e_2$ ならば $T * e_1 = T * e_2$。
   * **(K\*7：超拡大性 / Superexpansion)**：$T * (e_1 \land e_2) \subseteq (T * e_1) + e_2$。
   * **(K\*8：準拡大性 / Subexpansion for Conjunction)**：$\neg e_2 \notin T * e_1$ ならば $(T * e_1) + e_2 \subseteq T * (e_1 \land e_2)$。

**証明**：
(1) 静的論理式に対する $\mathcal{M}_E(P) = (E \Rightarrow P)$ は命題5.9(1)および定義11.3(1)(2)から従う。認識様相 $K_i\psi$ に対する Plaza 還元公式については、$Q := [\![[!e]\psi]\!]_W = \forall_{i_E}([\![\psi]\!]_E)$ が $j_E^{\mathrm{open}}$-閉（すなわち $(E \Rightarrow Q) = Q$）であることを用いれば、内部論理において $\bigl(w \in E \Rightarrow \forall v \in W.\, ((v \in E \land w R_i v) \Rightarrow v \in Q)\bigr) \Leftrightarrow \bigl(w \in E \Rightarrow \forall v \in W.\, (w R_i v \Rightarrow (v \in E \Rightarrow v \in Q))\bigr) \Leftrightarrow \bigl(w \in E \Rightarrow \forall v \in W.\, (w R_i v \Rightarrow v \in Q)\bigr) = (E \Rightarrow K_i(Q))$ となり、任意の Heyting トポスで直観主義的に成立する。
(2) 各公準 K\*1〜K\*8 を順番に検証する（ここで $E = [\![e]\!]_W, \, E_1 = [\![e_1]\!]_W, \, E_2 = [\![e_2]\!]_W \in \mathcal{B}_W$ と置く）：

* **K\*1**：任意の $X \in \mathcal{B}_W$ に対して $\mathrm{Th}(X)$ は演繹に関して閉じているため $\mathrm{Cn}(T * e) = T * e$。
* **K\*2**：$E > 0_W$ のとき $K *_S E = U_{\alpha_{\min}(E)} \land E \le E = [\![e]\!]_W$ であり、$E = 0_W$ のとき $0_W \le E$ であるから、定義11.3(1)より常に $e \in \mathrm{Th}(K *_S E) = T * e$。
* **K\*3・K\*4**：$\neg e \notin T \iff K \not\le \neg E \iff K \land E > 0_W$（ブール代数 $\mathcal{B}_W$ の性質による）。
  もし $K \land E > 0_W$（$\neg e \notin T$）ならば、(S1) $U_0 = K$ より最小整合添字は $\alpha_{\min}(E) = 0$ となり、$K *_S E = U_0 \land E = K \land E = \mathcal{C}_E(K)$ となる。したがって(1)より $T * e = \mathrm{Th}(K \land E) = T + e$ となり K\*3 と K\*4 が同時に成立する。一方 $K \land E = 0_W$（$\neg e \in T$）ならば $T + e = \mathcal{L}$ であるから自明に $T * e \subseteq \mathcal{L} = T + e$（K\*3）が成立する。
* **K\*5**：$e$ が無矛盾ならば完全性より $E = [\![e]\!]_W > 0_W$ であり、(S4)より $K *_S E = U_{\alpha_{\min}(E)} \land E > 0_W$ となるため、$\bot \notin \mathrm{Th}(K *_S E) = T * e$。
* **K\*6**：$\vdash e_1 \leftrightarrow e_2$ ならば $E_1 = [\![e_1]\!]_W = [\![e_2]\!]_W = E_2$ であり、$K *_S E_1$ は $E_1$ のみに依存するため $T * e_1 = T * e_2$。
* **K\*7・K\*8**：まず (S0) により任意の $E_1 = [\![e_1]\!]_W$ に対して $K *_S E_1$ は Galois 閉である。実際、$E_1 > 0_W$ のとき $K *_S E_1 = U_{\alpha_1} \land E_1 = \mathrm{Mod}(\mathrm{Th}(U_{\alpha_1})) \land \mathrm{Mod}(\{e_1\}) = \mathrm{Mod}(\mathrm{Th}(U_{\alpha_1}) \cup \{e_1\})$、また $E_1 = 0_W$ のとき $K *_S 0_W = 0_W = \mathrm{Mod}(\mathcal{L})$ であるため、Galois 接続の恒等式 $\mathrm{Mod} \circ \mathrm{Th} \circ \mathrm{Mod} = \mathrm{Mod}$ により
  $$
  \mathrm{Mod}(T * e_1) \;=\; \mathrm{Mod}\left(\mathrm{Th}(K *_S E_1)\right) \;=\; K *_S E_1
  $$
  が成立し、(1) より $(T * e_1) + e_2 = \mathrm{Th}(\mathrm{Mod}(T * e_1) \land E_2) = \mathrm{Th}((K *_S E_1) \land E_2)$ となる。
  $E_1 \land E_2 = 0_W$ のとき、$(K *_S E_1) \land E_2 \le E_1 \land E_2 = 0_W$ より $(T * e_1) + e_2 = \mathrm{Th}(0_W) = \mathcal{L}$ となり K\*7 は自明に成立する（K\*8 の前提 $\neg e_2 \notin T * e_1$ も不成立）。次に $E_1 \land E_2 > 0_W$ とし、$\alpha_1 := \alpha_{\min}(E_1), \, \alpha_{12} := \alpha_{\min}(E_1 \land E_2)$ と置く。$U_{\alpha_{12}} \land E_1 \ge U_{\alpha_{12}} \land E_1 \land E_2 > 0_W$ であるから、$\alpha_1$ の最小性より $\alpha_1 \le \alpha_{12}$ すなわち(S2)より $U_{\alpha_1} \le U_{\alpha_{12}}$ である。
  よって $(K *_S E_1) \land E_2 = U_{\alpha_1} \land E_1 \land E_2 \le U_{\alpha_{12}} \land E_1 \land E_2 = K *_S (E_1 \land E_2)$ が成立する。反変関手 $\mathrm{Th}$ を適用すると包含が逆転し、
  $$
  T * (e_1 \land e_2) \;=\; \mathrm{Th}\left(K *_S (E_1 \land E_2)\right) \;\subseteq\; \mathrm{Th}\left((K *_S E_1) \land E_2\right) \;=\; (T * e_1) + e_2
  $$
  となり **K\*7** が成立する。さらに K\*8 の仮定 $\neg e_2 \notin T * e_1$ が成り立つとき、$\mathrm{Mod}(T * e_1) = K *_S E_1$ およびブール代数 $\mathcal{B}_W$ の性質より $(K *_S E_1) \land E_2 = U_{\alpha_1} \land (E_1 \land E_2) > 0_W$ であるから、$\alpha_{12}$ の最小性より $\alpha_{12} \le \alpha_1$ となり、反対称律から $\alpha_1 = \alpha_{12}$ すなわち $U_{\alpha_1} = U_{\alpha_{12}}$ となる。ゆえに $(K *_S E_1) \land E_2 = K *_S (E_1 \land E_2)$ となり、両辺に $\mathrm{Th}$ を適用して $(T * e_1) + e_2 = T * (e_1 \land e_2)$（**K\*8**）が成立する。$\square$

### 定理 11.5（共通知識の終余代数表現と直観主義的Fitch可知性パラドックスの回避および $[\mathbf{3}, \mathbf{Set}]$ 反例モデル）

文脈対象 $W \in \mathrm{Ob}(\mathbf{Con})$ の部分対象束（完備Heyting代数）$\mathrm{Sub}(W)$ 上の認識様相作用素に関して、以下の2つの定理が成立する：

1. **共通知識（Common Knowledge）の終余代数表示**：
   有限または無限のエージェント集合 $\mathcal{I}$ の各認識作用素 $K_i: \mathrm{Sub}(W) \to \mathrm{Sub}(W)$（第5章命題5.9(2)のS4開核コモナド）が小下限（任意の交わり $\bigwedge$）を保存するとき、全員知識作用素を $E_{\mathcal{I}}(X) := \bigwedge_{i \in \mathcal{I}} K_i(X)$ と置く。任意の命題 $A \in \mathrm{Sub}(W)$ に対し、半順序集合圏 $\mathrm{Sub}(W)$ 上の単調自己関手
   $$
   F_A^{\mathrm{CK}}(X) \;:=\; A \land \bigwedge_{i \in \mathcal{I}} K_i(X) \;=\; A \land E_{\mathcal{I}}(X) \;:\; \mathrm{Sub}(W) \longrightarrow \mathrm{Sub}(W)
   $$
   はすべての**非空な族の下限**（特に $\omega^{\mathrm{op}}$-逆鎖）を保存するため、終対象 $1_W$ からの $\omega^{\mathrm{op}}$-逆鎖極限（Knaster–Tarski最大不動点）として終余代数（最大不動点）が一意に与えられる：
   $$
   \mathrm{CK}_{\mathcal{I}}(A) \;=\; \nu F_A^{\mathrm{CK}} \;=\; \bigwedge_{n < \omega} \left(F_A^{\mathrm{CK}}\right)^n(1_W) \;=\; \bigwedge_{n = 0}^{\infty} E_{\mathcal{I}}^n(A)
   $$

2. **内部二重否定的可知性原理と全知性の分離（$[\mathbf{3}, \mathbf{Set}]$ 反例モデル）**：
   事実性（T公理：$K(Q) \le Q$）と連言保存性（$K(P \land Q) = K(P) \land K(Q)$）を満たす認識作用素 $K: \mathrm{Sub}(W) \to \mathrm{Sub}(W)$ に対し：
   * **(a) 未知の真理の不可知性**：任意の命題 $P \in \mathrm{Sub}(W)$ に対し、$Q := P \land \neg K(P)$ は事実性 $K(\neg K(P)) \le \neg K(P)$ より
     $$
     K(Q) \;=\; K(P) \land K(\neg K(P)) \;\le\; K(P) \land \neg K(P) \;=\; 0_W
     $$
     となるため $K(Q) = 0_W$ である。
   * **(b) 内部二重否定的可知性原理からの帰結**：内部二重否定的可知性 $Q \le \neg\neg K(Q)$（すべての $Q \in \mathrm{Sub}(W)$ に対して成立）を仮定すると、上記(a)の $K(Q) = 0_W$ から $P \land \neg K(P) = Q \le \neg\neg 0_W = 0_W$、すなわち完備Heyting代数の随伴性により
     $$
     P \;\le\; \left(\neg K(P) \Rightarrow 0_W\right) \;=\; \neg\neg K(P)
     $$
     が導かれる（Williamson 1988）。
   * **(c) 全知性 $P \le K(P)$ の不成立と $[\mathbf{3}, \mathbf{Set}]$ 反例モデル**：非ブールトポス $[\mathbf{3}, \mathbf{Set}]$ の4元鎖 $\mathrm{Sub}(1) = \{0 < U_2 < U_1 < 1\}$（ここで $U_2 = \{t_2\}, \, U_1 = \{t_1, t_2\}, \, 1 = \{t_0, t_1, t_2\}$）上の正規S4作用素
     $$K(1) = 1, \qquad K(U_1) = K(U_2) = U_2, \qquad K(0) = 0$$
     を考えると、$K$ は事実性・連言保存性（および $K(1)=1$・冪等性 $K(K(X))=K(X)$）をすべて満たし、かつ全命題 $Q \in \mathrm{Sub}(1)$ が $Q \le \neg\neg K(Q)$ を満たす（$Q = 0$ なら $0 \le 0$、$Q > 0$ なら $K(Q) \ge U_2 > 0$ より $\neg\neg K(Q) = 1 \ge Q$）一方で、$K(U_1) = U_2 < U_1$ となるため全知性 $P \le K(P)$ は成立しない。$\square$

> **備考 11.5-A（Stone空間性と二重否定稠密性）**
> 定理11.4(2)のAGM改訂の成立には、ブール代数への縮約（二重否定位相 $j_{\neg\neg}$）と、外部パラメータとしてのGrove球体系 $\mathcal{S}_K$ の最小整合球存在条件（整礎性）が必要である。一方、定理11.5のFitchパラドックスの回避は、トポスのHeyting内部論理における二重否定の真理値乖離（$\neg\neg K(P) > K(P)$）によって得られる。
>

> **備考 11.5-B（信念の動的改訂と可知性の直観主義的調和）**
> 古典論理のもとで「すべての真理が知り得るならば、すべての真理は既に知られている」という帰結（Fitchのパラドックス）が導かれるのは、古典論理における二重否定除去（排中律）に依拠しているためである。構成的トポスにおいて内部二重否定的可知性は「反証が不可能である（$\neg\neg K(P)$）」ことを意味するにとどまり、既に検証が完了していること（$K(P)$）を強制しない。したがって、未検証の真理の存在と二重否定的可知性は矛盾なく両立する。

---

<a id="toc-heading-73"></a>
## 11.4 $\bar{\mathbb{R}}_+$-豊穣Isbell有限値成分とKantorovich–Rubinstein双対、およびGiryモナドとKL情報射影によるベイズ・Jeffrey更新

(1) 一般の $\bar{\mathbb{R}}_+$-豊穣Isbell包絡（$\varphi(x) + \psi(y) \ge d_X(x, y)$）とKantorovich–Rubinstein双対を直接には同一視せず、Isbell有限値成分の基点正規化像が 1-Lipschitz 関数空間の下に有界な部分集合をなし $W_1$ の下界を与える関係として独立補題に定式化する（補題11.6）。また (2) Giryモナドの舞台を標準ボレル空間の圏 $\mathbf{Meas}$ に固定し、絶対連続性の継承（$Q \ll P$ かつ $Q(E)=1 \implies Q \ll P_E$）と可算可測分割の仮定のもとでベイズ更新およびJeffrey更新を証明する（定理11.7）。

### 補題 11.6（$\bar{\mathbb{R}}_+$-豊穣Isbell双対性とKantorovich–Rubinstein双対の1-Lipschitz関数空間を介した関係）

1. **一般のLawvere距離空間におけるIsbell共役対と差分制約**：
   $(W, d)$ におけるIsbell共役対 $(\varphi, \psi)$（$\varphi, \psi: W \to [0, \infty]$）は第4章命題4.4の優加法制約 $\varphi(x) + \psi(y) \ge d(x, y)$ を満たす。$\varphi, \psi$ がともに有限値 $[0, \infty)$ をとる場合に限り、実数値関数対 $u(x) := -\varphi(x), \, v(y) := \psi(y)$ により差分制約
   $$v(y) - u(x) \;\ge\; d(x, y) \qquad (\forall x, y \in W)$$
   が得られる（拡張非負実数値の場合は元の優加法制約 $\varphi(x) + \psi(y) \ge d(x, y)$ をそのまま保持する）。

2. **対称Polish距離空間におけるIsbell有限値成分とKR双対**：
   非空対称Polish距離空間 $(W, d)$（有限値距離、基点 $x_0 \in W$）と有限1次モーメントを持つボレル確率測度空間 $\mathcal{P}_1(W) := \{\mu \in \mathcal{P}(W) \mid \int_W d(w, x_0)\, d\mu(w) < \infty\}$ に対し：
   * **(a)** Isbell不動点 $(\varphi, \psi) \in \mathrm{Ob}(\mathcal{I}(W))$ は $\varphi = \mathrm{Spec}(\psi), \, \psi = \mathcal{O}(\varphi)$ を満たす。有限値第1成分の空間 $\mathcal{I}_{\mathrm{fin}}(W)$ の任意の元 $\varphi(x) = \sup_{y \in W} \max(0, d(x, y) - \psi(y))$ は非負1-Lipschitz関数であり、$\mathcal{I}_{\mathrm{fin}}(W) \subseteq \mathrm{Lip}_1(W, [0, \infty))$ をなす。
   * **(b)** 基点正規化写像 $\Theta_{x_0}: \mathcal{I}_{\mathrm{fin}}(W) \to \mathrm{Lip}_{1, x_0}(W, \mathbb{R}), \, \Theta_{x_0}(\varphi)(x) := \varphi(x) - \varphi(x_0)$（ここで $\mathrm{Lip}_{1, x_0}(W, \mathbb{R}) := \{f: W \to \mathbb{R} \mid \forall x, y.\, |f(x) - f(y)| \le d(x, y) \land f(x_0) = 0\}$）の像 $\Theta_{x_0}(\mathcal{I}_{\mathrm{fin}}(W))$ は下に有界な基点正規化1-Lipschitz関数の部分集合である。非有界空間では $f(x) := -d(x, x_0) \in \mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ が下に非有界ゆえ $\Theta_{x_0}$ は一般に全射ではない。
   * **(c)** 任意の確率測度対 $P, Q \in \mathcal{P}_1(W)$ に対し、Kantorovich–Rubinstein 双対定理（Villani, *Optimal Transport: Old and New*, 2009, Theorem 5.10 & Particular Case 5.16）および包含 $\Theta_{x_0}(\mathcal{I}_{\mathrm{fin}}(W)) \subseteq \mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ により
     $$W_1(P, Q) \;=\; \sup_{f \in \mathrm{Lip}_{1, x_0}(W, \mathbb{R})} \left(\int_W f\, dP - \int_W f\, dQ\right) \;\ge\; \sup_{\varphi \in \mathcal{I}_{\mathrm{fin}}(W)} \left(\int_W \Theta_{x_0}(\varphi)\, dP - \int_W \Theta_{x_0}(\varphi)\, dQ\right)$$
     が成立し、Isbell有限値成分の像に制限した上限は $W_1(P, Q)$ の下界を与える（一般には全ポテンシャル空間を覆わないため等号は保証されない）。

**証明**：
(1) $\varphi, \psi$ が有限値 $[0, \infty)$ をとるとき、$\varphi(x) + \psi(y) \ge d(x, y)$ の両辺から $\varphi(x)$ を移項すれば $v(y) - u(x) = \psi(y) + \varphi(x) \ge d(x, y)$ が直ちに従う（無限大値を許す場合は $\infty - \infty$ を避けるため優加法制約のままとする）。
(2) **(a)** 各 $y \in W$ に対して $x \mapsto \max(0, d(x, y) - \psi(y))$ は非負1-Lipschitz関数であり、点ごとの上限も有限値である限り非負1-Lipschitz性を保つため $\mathcal{I}_{\mathrm{fin}}(W) \subseteq \mathrm{Lip}_1(W, [0, \infty))$。**(b)** 任意の $\varphi \in \mathcal{I}_{\mathrm{fin}}(W)$ に対し $\varphi \ge 0$ より $\Theta_{x_0}(\varphi)(x) = \varphi(x) - \varphi(x_0) \ge -\varphi(x_0)$（下に有界）であり、$| \Theta_{x_0}(\varphi)(x) - \Theta_{x_0}(\varphi)(y) | = |\varphi(x) - \varphi(y)| \le d(x, y)$ かつ $\Theta_{x_0}(\varphi)(x_0) = 0$。一方、非有界空間では $f(x) := -d(x, x_0) \in \mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ が下に非有界ゆえ像に含まれない。**(c)** $f \in \mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ は $|f(x)| \le d(x, x_0)$ より $P, Q \in \mathcal{P}_1(W)$ に対して $L^1$ 可積分であり、Villani (2009, Theorem 5.10 & Particular Case 5.16) による等式 $W_1(P, Q) = \sup_{f \in \mathrm{Lip}_{1, x_0}(W, \mathbb{R})} (\int_W f\, dP - \int_W f\, dQ)$ と包含 $\Theta_{x_0}(\mathcal{I}_{\mathrm{fin}}(W)) \subseteq \mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ から目的の不等式が従う。$\square$

### 定理 11.7（標準ボレル空間 $\mathbf{Meas}$ 上のGiryモナドとKL情報射影によるベイズ更新・Jeffrey更新の導出）

可測空間と可測写像の圏 $\mathbf{Meas}$（特に標準ボレル空間の圏）上で定義される**Giry確率モナド** $(\mathcal{G}, \delta, \mu^{\mathcal{G}})$（Giry 1982：ここで $\mathcal{G}(W)$ は可測空間 $(W, \Sigma_W)$ 上の確率測度全体の空間、単位 $\delta_W: W \to \mathcal{G}(W)$ はディラック測度 $w \mapsto \delta_w$、乗法 $\mu_W^{\mathcal{G}}: \mathcal{G}(\mathcal{G}(W)) \to \mathcal{G}(W)$ は積分平均 $\mu_W^{\mathcal{G}}(\Phi)(A) := \int_{\mathcal{G}(W)} Q(A)\, d\Phi(Q)$）を考える。事前確率測度 $P \in \mathcal{G}(W)$ に対し、以下の2つの確率的信念更新定理が成立する：

1. **証拠制限コモナド $\mathcal{C}_E$ の正規化とKL情報射影によるベイズ条件付けの一意導出**：
   可測な証拠事象 $E \in \Sigma_W$ が正の事前確率 $P(E) > 0$ を持つとする。第5章定義5.1・第11章定義11.3の証拠制限コモナド $\mathcal{C}_E(A) = A \cap E$ を測度 $P$ に適用した制限測度 $P(\mathcal{C}_E(A)) = P(A \cap E)$ を、全空間の制限値 $P(\mathcal{C}_E(W)) = P(E) > 0$ で正規化した確率測度を
   $$
   P_E(A) \;:=\; \frac{P(\mathcal{C}_E(A))}{P(\mathcal{C}_E(W))} \;=\; \frac{P(A \cap E)}{P(E)} \;=\; P(A \mid E) \qquad (A \in \Sigma_W)
   $$
   と置く。いま、証拠 $E$ を確率 $1$ で満たし事前分布 $P$ に関して絶対連続（$Q \ll P$）なすべての確率測度の凸集合を $\mathcal{G}_E(W) := \{Q \in \mathcal{G}(W) \mid Q(E) = 1 \text{ かつ } Q \ll P\}$ とすると、任意の $Q \in \mathcal{G}_E(W)$ は $P_E$ に関しても絶対連続（$Q \ll P_E$）であり、Kullback–Leibler情報量 $D_{\mathrm{KL}}(Q \parallel P) := \int_W \ln\left(\frac{dQ}{dP}\right) dQ \in [0, \infty]$ に関して以下のピタゴラス型分解恒等式が成立する：
   $$
   D_{\mathrm{KL}}(Q \parallel P) \;=\; D_{\mathrm{KL}}(Q \parallel P_E) \;-\; \ln P(E) \qquad (\forall Q \in \mathcal{G}_E(W))
   $$
   したがって、Gibbsの不等式（$D_{\mathrm{KL}}(Q \parallel P_E) \ge 0$、等号成立は $Q = P_E$ のときかつそのときに限る）により、ベイズ事後分布 $P_E = P(- \mid E)$ は、証拠制約 $\mathcal{G}_E(W)$ のもとで事前分布 $P$ からのKL情報量（メゾ領域変更コスト）を最小化する**一意な情報幾何学的射影（I-Projection：Csiszár 1975）**として導出される：
   $$
   P_E \;=\; \underset{Q \in \mathcal{G}_E(W)}{\mathrm{arg\,min}}\; D_{\mathrm{KL}}(Q \parallel P), \qquad \min_{Q \in \mathcal{G}_E(W)} D_{\mathrm{KL}}(Q \parallel P) \;=\; -\ln P(E) \;>\; 0 \quad (\text{for } P(E) < 1)
   $$

2. **Giryモナド乗法 $\mu_W^{\mathcal{G}}$ とKL射影によるJeffrey条件付け（Soft Evidence Update）の導出**：
   $W$ の有限または可算な可測分割 $\{E_k\}_{k \in K}$（$\bigsqcup_{k \in K} E_k = W, \; P(E_k) > 0$ for all $k \in K$）に対し、新たな周辺確率分布 $q = (q_k)_{k \in K} \in \mathcal{G}(K)$（$\sum_{k \in K} q_k = 1, \; q_k \ge 0$、かつ $\sum_{k \in K} q_k \ln(q_k / P(E_k)) < \infty$）がソフト証拠として与えられたとする。
   添字集合 $K$ から $\mathcal{G}(W)$ へのKleisli射（マルコフ核）$\kappa_P: K \to \mathcal{G}(W)$ を $k \mapsto P_{E_k} = P(- \mid E_k)$ と定め、GiryモナドのKleisli拡張 $\mu_W^{\mathcal{G}} \circ \mathcal{G}(\kappa_P): \mathcal{G}(K) \to \mathcal{G}(W)$ を分布 $q \in \mathcal{G}(K)$ に適用すると、**Jeffreyの確率更新公式（Jeffrey 1965）**
   $$
   P_q^{\mathrm{Jef}}(A) \;:=\; \left(\mu_W^{\mathcal{G}} \circ \mathcal{G}(\kappa_P)\right)(q)(A) \;=\; \sum_{k \in K} q_k \, P(A \mid E_k) \qquad (A \in \Sigma_W)
   $$
   が得られる（ただし $q_k = 0$ の項は $0$ とし、以下 $K_+ := \{k \in K \mid q_k > 0\}$ 上で和をとる）。この $P_q^{\mathrm{Jef}}$ は、周辺分布制約集合 $\mathcal{G}_q(W) := \{Q \in \mathcal{G}(W) \mid Q \ll P \text{ かつ } \forall k \in K, \, Q(E_k) = q_k\}$ においてKL情報量 $D_{\mathrm{KL}}(Q \parallel P)$ を最小化する一意な測度である：
   $$
   D_{\mathrm{KL}}(Q \parallel P) \;=\; D_{\mathrm{KL}}\left(Q \parallel P_q^{\mathrm{Jef}}\right) \;+\; \sum_{k \in K_+} q_k \ln\frac{q_k}{P(E_k)}, \qquad P_q^{\mathrm{Jef}} \;=\; \underset{Q \in \mathcal{G}_q(W)}{\mathrm{arg\,min}}\; D_{\mathrm{KL}}(Q \parallel P)
   $$

**証明**：

1. **（絶対連続性 $Q \ll P_E$ の確認）**：$Q \in \mathcal{G}_E(W)$ とし、任意の $A \in \Sigma_W$ に対して $P_E(A) = 0$ と仮定する。$P_E(A) = P(A \cap E)/P(E) = 0$ かつ $P(E) > 0$ より $P(A \cap E) = 0$ である。仮定 $Q \ll P$ より $Q(A \cap E) = 0$ であり、また $Q(E) = 1$ すなわち $Q(W \setminus E) = 0$ であるから、$Q(A) = Q(A \cap E) + Q(A \setminus E) = 0 + 0 = 0$ となる。ゆえに $Q \ll P_E$ が成立する。
   **（KL分解）**：$E$ 上において $\frac{dP_E}{dP} = \frac{1}{P(E)}$ であるから、Radon–Nikodym微分の連鎖律により $Q$-ほとんどいたるところ（$Q(E)=1$ より $E$ 上で）$\frac{dQ}{dP} = \frac{dQ}{dP_E} \frac{dP_E}{dP} = \frac{1}{P(E)} \frac{dQ}{dP_E}$ が成立する。よって
   $$
   D_{\mathrm{KL}}(Q \parallel P) = \int_E \ln\left(\frac{1}{P(E)} \frac{dQ}{dP_E}\right) dQ = \int_E \ln\left(\frac{dQ}{dP_E}\right) dQ - \ln P(E) \int_E dQ = D_{\mathrm{KL}}(Q \parallel P_E) - \ln P(E)
   $$
   が得られ、$D_{\mathrm{KL}}(Q \parallel P_E) \ge 0$（等号は $Q = P_E$ のみ）から最小化の一意性が従う。
2. **（絶対連続性 $Q \ll P_q^{\mathrm{Jef}}$ の確認）**：任意の $Q \in \mathcal{G}_q(W)$ および $A \in \Sigma_W$ に対し $P_q^{\mathrm{Jef}}(A) = \sum_{k \in K_+} q_k \frac{P(A \cap E_k)}{P(E_k)} = 0$ と仮定する。各 $k \in K_+$ で $q_k > 0$ かつ $P(E_k) > 0$ であるからすべての $k \in K_+$ について $P(A \cap E_k) = 0$ となり、仮定 $Q \ll P$ より $Q(A \cap E_k) = 0$ である。また $k \notin K_+$ では $Q(E_k) = q_k = 0$ より $Q(A \cap E_k) = 0$ であるから、可算加法性により $Q(A) = \sum_{k \in K} Q(A \cap E_k) = 0$ となり $Q \ll P_q^{\mathrm{Jef}}$ が成立する。
   **（Radon–Nikodym 連鎖律と可算分割における絶対収束・分解）**：各 $k \in K_+$ 上で $\frac{dP_q^{\mathrm{Jef}}}{dP} = \frac{q_k}{P(E_k)} > 0$ であるから、連鎖律により $E_k$ 上 $Q$-ほとんどいたるところ $\frac{dQ}{dP} = \frac{q_k}{P(E_k)} \frac{dQ}{dP_q^{\mathrm{Jef}}}$ が成立する。ここで Gibbs の点別不等式 $t \ln t - t + 1 \ge 0$（$t > 0$、$0 \ln 0 := 0$）を $t_k := \frac{q_k}{P(E_k)}$ に適用すれば $b_k := q_k \ln\frac{q_k}{P(E_k)} \ge q_k - P(E_k)$、よって負部分 $b_k^- := \max(0, -b_k) \le P(E_k)$ となり $\sum_{k \in K_+} b_k^- \le \sum_{k \in K_+} P(E_k) \le 1 < \infty$ を得る。仮定 $\sum_{k \in K_+} b_k < \infty$ と合わせると $\sum_{k \in K_+} b_k$ は絶対収束（有限値）する。同様に $f := \frac{dQ}{dP_q^{\mathrm{Jef}}}$（および $g := \frac{dQ}{dP}$）に点別不等式を適用すれば $\int_W (\ln f)^- dQ = \int_W (f \ln f)^- dP_q^{\mathrm{Jef}} \le 1 < \infty$（$\int_W (\ln g)^- dQ \le 1 < \infty$）かつ各 $k \in K_+$ で $a_k := \int_{E_k} \ln f \, dQ \ge \int_{E_k} (f - 1) \, dP_q^{\mathrm{Jef}} = Q(E_k) - P_q^{\mathrm{Jef}}(E_k) = 0$ となる。したがって可算無限分割 $K$ の場合にも $\infty - \infty$ を生じず、全空間 $W = \bigsqcup_{k \in K} E_k$ にわたる和と積分の分解が正当化される（$k \notin K_+$ では $Q(E_k) = 0$ より寄与は $0$）：
   $$
   D_{\mathrm{KL}}(Q \parallel P) = \sum_{k \in K_+} \int_{E_k} \ln\left(\frac{q_k}{P(E_k)} \frac{dQ}{dP_q^{\mathrm{Jef}}}\right) dQ = \sum_{k \in K_+} (a_k + b_k) = D_{\mathrm{KL}}\left(Q \parallel P_q^{\mathrm{Jef}}\right) + \sum_{k \in K_+} q_k \ln\frac{q_k}{P(E_k)}
   $$
   ゆえに $D_{\mathrm{KL}}(Q \parallel P_q^{\mathrm{Jef}}) \ge 0$（等号は $Q = P_q^{\mathrm{Jef}}$ のみ）より、$Q = P_q^{\mathrm{Jef}}$ において一意に最小化される。$\square$

> **備考 11.7-A（外部 $\mathbf{Meas}$ とトポス内部確率論）**
> 定理11.7におけるGiryモナド $\mathcal{G}$ およびRadon–Nikodym定理は、標準ボレル空間の圏 $\mathbf{Meas}$ 上で定式化されている。一般のGrothendieckトポス $\mathbf{Con}$ の内部において測度論およびGiryモナドを直接内部化するには、局所コンパクト空間の内部ロケール表現上の内部測度（Vickers 2008; Jackson 2006）または標本空間で添字付けられた前層トポス上の条件付き独立性構造（Simpson 2017; Fritz 2020のMarkov圏）を用いる必要があり、これは第12章の研究課題と接続する。
>

> **備考 11.7-B（確率的学習と順序的改訂の比較）**
> 定理11.7は、ベイズ更新およびJeffrey更新が、新たな証拠制約のもとで事前分布からのKL情報量（情報幾何学的コスト）を最小化する一意な I-射影として特徴づけられることを示している。一方、定性的なAGM信念改訂（定理11.4(2)）は外部に与えられたGrove球体系上の順序的最小球選択により定義され、補題11.6は $\bar{\mathbb{R}}_+$-豊穣Isbell有限値成分が1-Wasserstein距離 $W_1$ の下界を与えることを示すものであり、両者は異なる構造的次元で証拠に基づく更新を定式化している。

---

<a id="toc-heading-74"></a>
## 11.5 発話行為論・語用論の随伴双対性と文脈更新力学
前節までの意味論（第11.1節）および形式認識論（第11.2〜11.4節）に加え、自然言語における発話行為（Speech Acts / 語用論）——すなわち局所世界表現 $\bar{\mathbb{W}}_X$ が展開される共有文脈スライス圏 $\mathbf{Con}/X$ の内部における命題評価と、発話を通じた基底文脈 $X$ 自体の動的な書き換え——は、第6章の脱文脈化随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$、状態遷移余代数、および第7章の形式的閉包・自己規定構造の直接の帰結として定式化される。

### 命題 11.8（発話内力の随伴極性分類と文脈更新作用素［モデル化規約と形式的性質］）
共有文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上のスライス・トポス $\mathbf{Con}/X$（およびその上の局所世界表現 $\bar{\mathbb{W}}_X$）において、一意射 $!_X: X \to 1_{\mathbf{Con}}$ に沿った基本随伴トリプル
$$\mathcal{K}_X^{\exists} := \Sigma_{!_X} \;\dashv\; F_X := {!_X}^* \;\dashv\; \mathcal{K}_X^{\forall} := \Pi_{!_X} \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}$$
ならびにそこから誘導される直積コモナド $T_X(A) := \mathcal{K}_X^{\exists} F_X(A) = A \times X$ と指数モナド $\Box_X(A) := \mathcal{K}_X^{\forall} F_X(A) = A^X$（第6章定理6.7：$T_X \dashv \Box_X$）を用いて、発話表現と世界状態（文脈基底 $X$）の間の4つの基本調整操作（Searle の「適合の方向 Direction of Fit」）を以下の**モデル化規約**によって定式化する（各操作の well-definedness と随伴・余代数・不動点性質は以下の形式的帰結として保証される）：

1. **言明・断定型作用（Assertives / 言葉 $\to$ 世界：Words-to-World）**：
   先在する文脈基底 $X$ を固定したまま、右随伴 $\mathcal{K}_X^{\forall} = \Pi_{!_X}$（大域切断関手 $\Gamma_X$ および指数モナド $\Box_X(A) = A^X$）によって文脈 $X$ の全ファイバーにわたり整合的な切断を抽出し、評価射 $\mathrm{ev}_X: A^X \times X \to A$ によって局所命題の成立を判定する操作。また、聴者に対する新情報の伝達（公開告知）としては、命題の外延モノ射 $i_E: E \rightarrowtail X$ に沿った引き戻し関手 $F_E = i_E^*: \mathbf{Con}/X \to \mathbf{Con}/E$（定理11.4）により、共有文脈を $X$ から部分文脈 $E$ へと絞り込む（モデル制限する）基底変換として作用する。
2. **指令・命令型作用（Directives / 世界 $\to$ 言葉：World-to-Words）**：
   既存の文脈 $X$ に対して発話者が措定した要求対象 $A$ を、左随伴 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ および直積コモナド $T_X(A) = A \times X$ を通じて結合・押し出し、共有文脈の基底そのものを新しい複合文脈スライス $\mathbf{Con}/(A \times X)$ へと拡張・遷移させる操作。この新スライス内では要求 $A$ が局所終対象 $1_{\mathbf{Con}/(A \times X)}$ の直積因子として組み込まれる。
3. **誓約・約束型作用（Commissives / 自己拘束的状態遷移）**：
   第6.4節（定義6.8・定理6.9）の自律的状態遷移余代数 $\alpha = \langle \tau, \pi \rangle: S \to S \times X$ において、発話者の内部状態空間 $S$ に対する次状態遷移 $\tau: S \to S$ と行動出力 $\pi: S \to X$ を特定の規則へ固定し、終余代数ストリーム $\mathrm{unfold}_\alpha: S \to X^N$ への展開軌道を拘束する操作（さらに外部からの文脈入力 $x \in X$ に依存して出力 $Y$ を返す条件付き約束としてモデル化する場合には、Mealy 機械余代数 $\alpha_{\mathrm{Mealy}} : S \to (S \times Y)^X$ を用いる）。
4. **宣言・遂行型作用（Declarations / 双方向的同時適合：Double Fit）**：
   制度的文脈または高次単価宇宙 $\mathcal{U}_i$ において、非自明な文脈変換・様相作用 $\Psi_A : \mathcal{U}_i \to \mathcal{U}_i$ に対する関手的不動点同値性（第6章命題 6.13・第7章定義 7.9(2)）
   $$p_A \;:\; \Psi_A(A) \;\xrightarrow{\;\sim\;}\; A$$
   （および述語的自己充足性 $\Phi_A(A) = \top$）を満たす形式的閉包対象を構成する操作。この不動点同値のもとでは、発話行為の遂行そのものが新しい制度的文脈と命題の成立を同時に成立させる。

**証明（形式的性質の検証）**：語用論的類型との対応づけ自体はモデル化規約であるが、各項目で用いた圏論的操作の well-definedness および構造的性質は、それぞれ (1)〜(3) については第2章事実2.3の随伴トリプル $\Sigma_{!_X} \dashv {!_X}^* \dashv \Pi_{!_X}$、第6章定理6.7の随伴 $T_X \dashv \Box_X$、第6章定理6.9の終余代数展開 $\nu T_X \cong X^N$、および第11.3節定理11.4の開部分トポス引き戻し $i_E^*$ から、(4) については第6章命題 6.13 および第7章定義 7.9・命題 7.10（形式的閉包条件を満たす対象の非自明な実在）から従う。$\square$

### 表 11.1：発話内力の4類型と語用論的諸現象の圏論的定式化一覧

| 語用論的カテゴリー・現象 | 適合の方向 / 構造的特徴 | 一般概念論（GTC）における数理モデル | 作動する核心関手・定理 |
| :--- | :--- | :--- | :--- |
| **1. 言明・断定 (Assertives)** | 言葉 $\to$ 世界 | 右随伴 $\mathcal{K}_X^{\forall} = \Pi_{!_X}$（指数モナド $\Box_X$）と公開告知制限 $i_E^*: \mathbf{Con}/X \to \mathbf{Con}/E$ | 命題11.8(1)・定理11.4 |
| **2. 指令・命令 (Directives)** | 世界 $\to$ 言葉 | 左随伴 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$（直積コモナド $T_X$）による新スライス $\mathbf{Con}/(A \times X)$ への拡張 | 命題11.8(2)・定理6.2 |
| **3. 誓約・約束 (Commissives)** | 世界 $\to$ 言葉（自己拘束） | 状態遷移余代数 $\alpha: S \to S \times X$ と無限ストリーム展開 $\mathrm{unfold}_\alpha: S \to X^N$ | 命題11.8(3)・定理6.9 |
| **4. 宣言・遂行 (Declarations)** | 双方向的同時適合（事行） | 関手的不動点同値 $p_A : \Psi_A(A) \xrightarrow{\sim} A$（形式的閉包条件） | 命題11.8(4)・命題6.13・定義7.9 |
| **5. 語用論的前提と含意**<br>(Presupposition & Implicature) | 背景の透明化と条件推論 | スライス局所終対象 $F_X(X) \cong 1_{\mathbf{Con}/X}$ への縮退と開Lawvere–Tierney閉包モナド $j_E(Q) = (E \Rightarrow Q)$ | 定理5.8・命題5.9(1)・定理6.4 |
| **6. 間接発話行為**<br>(Indirect Speech Acts) | 字義的言明から行為要請への翻訳 | 文脈翻訳射 $f: X_{\mathrm{lit}} \to Y_{\mathrm{act}}$ に沿う随伴転置 $\mathrm{Hom}_{\mathbf{Con}/Y}(\Sigma_f P, Q) \cong \mathrm{Hom}_{\mathbf{Con}/X}(P, f^* Q)$ | 第2章事実2.3 |
| **7. ダブルバインド**<br>(Double Bind / 矛盾拘束) | 排反規範による決定不能性とメタ脱出 | 拘束文脈 $X$ 内での排反要求 $P_1 \cap P_2 = 0_X$（非ブール未決定 $\mathrm{Dec} < 1_X$）と **外延的批判関手 $\mathcal{K}_X^{\exists}$ による拘束文脈 $X$ 自体の対象化・脱出** | 定理5.10・定理6.4・定理10.1 |
| **8. 誤解と対話的修復**<br>(Misunderstanding & Repair) | 異文脈間のズレの調停と接着 | 有効エピ被覆 $p: \coprod X_i \twoheadrightarrow Y$ に沿う降下モナド $\mathbb{M}_p = p^* \Sigma_p$・層化関手 $\mathbf{a}$ による大域貼り合わせとKan拡張調停 | 命題1.17・定理10.8・命題10.9 |
| **9. 嘘・虚偽 (Deception)** | 私的認識と公開告知の意図的乖離 | 発話者の私的スライスでの評価（$\chi \circ s = \bot$）と聴者への偽の公開告知引き戻し $i_{E_{\mathrm{false}}}^*: \mathbf{Con}/W \to \mathbf{Con}/E_{\mathrm{false}}$ の不一致 | 定理11.4・定理10.8 |

> **備考 11.8-B（発話行為の「文脈自覚性」とダブルバインドの批判的相対化）**
> 1. **局所世界表現の文脈変更としての発話行為と「文脈自覚性」**：命題11.8が示す通り、発話行為とはスライス圏 $\mathbf{Con}/X$ の内部で静的な命題の真偽を照合するだけの操作ではなく、「局所世界表現 $\bar{\mathbb{W}}_X$ を支える文脈基底 $X$ そのものを、制限（$i_E^*$）・拡張（$A \times X$）・不動点同値化によって動的に変更する文脈自覚的（Context-Reflexive）な操作」として記述できる。すなわち、発話者は現在の文脈 $X$ を局所終対象 $1_{\mathbf{Con}/X} = \mathrm{id}_X$（語用論的前提）として引き受けた上で、発話が文脈 $X$ を次の文脈 $X'$ へ書き換える過程をステートモナド／余代数的に表現できる。
> 2. **「ダブルバインド（二重拘束）」に対するメタコミュニケーション的相対化の形式的モデル**：ダブルバインド（「自発的であれ」のような自己矛盾的命令が、離脱不能な関係性 $X$ の内部で課される状況）は、表11.1(7)の通り形式的にモデル化される。受け手が拘束文脈 $X$ のスライス圏 $\mathbf{Con}/X$ の内部に留まり、文脈 $X$ を局所終対象 $1_{\mathbf{Con}/X}$ として受け入れ続ける限り、排反する規範の間で決定不能性（$\mathrm{Dec}(p) < 1_X$、あるいは否定不動点非存在による内的不整合）が生じる。この状況に対して、スライス内部にとどまらず 外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}$ を適用すること がメタコミュニケーションの形式的モデルに対応する。定理6.4（終対象非保存性 $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$）により、前提とされていた拘束関係 $X$ 自体が大域圏の一対象へと相対化（客体化）され、さらに命題6.3の合目的的批判 $\Sigma_f: \mathbf{Con}/X \to \mathbf{Con}/Y$ によって上位文脈 $Y$ へと再文脈化されることで、二重拘束の前提を相対化して捉え直すことができる。

### 命題 11.9（談話接続詞の基底変換・相対的批判関手およびGrove球体系による統合定式化）
共有文脈対象 $X \in \mathrm{Ob}(\mathbf{Con})$ 上のスライス・トポス $\mathbf{Con}/X$（および定理11.4(2)の仮定 (B1)〜(B3) と Grove 球体系 $\mathcal{S}_K = \{U_\alpha\}_{\alpha \in \Lambda}$ を備えた Boolean 化部分対象束 $\mathcal{B}_X := \mathrm{Sub}_{\mathcal{E}_{\neg\neg}}(1)$）において、自然言語の談話接続詞に関する現代的動的意味論・談話理論の主要演算子は、以下の4機構として定式化される：

1. **文脈更新と動的連言（更新意味論 CCP：Heim 1982; Veltman 1996）**：
   発話 $\varphi$ が部分対象モノ射 $i_\varphi : E_\varphi \rightarrowtail X$ として与えられるとき、単文による文脈更新は公開告知引き戻し関手 $F_{i_\varphi} = i_\varphi^* : \mathbf{Con}/X \to \mathbf{Con}/E_\varphi$（定理11.4(1)）として与えられる。後件 $\psi$ が更新後文脈 $E_\varphi$ に依存する部分対象 $i_\psi : E_{\varphi;\psi} \rightarrowtail E_\varphi$ として与えられるとき、動的連言は引き戻しの逐次合成
   $$i_\psi^* \circ i_\varphi^* \;\cong\; (i_\varphi \circ i_\psi)^* \;:\; \mathbf{Con}/X \longrightarrow \mathbf{Con}/E_{\varphi;\psi}$$
   を与える（$\varphi, \psi$ がともに $X$ 上の静的部分対象である場合は $E_\varphi \times_X E_\psi \cong E_\psi \times_X E_\varphi$ により同型を除いて可換であり、非可換性は $i_\psi$ の $E_\varphi$-型依存性から生じる）。また、現在の情報状態 $K \in \mathrm{Sub}(X)$ に対するテスト条件文（「もし $\varphi$ ならば $\psi$」）の充足は、定義11.3(2)の随伴 $\mathcal{C}_{E_\varphi} \dashv \mathcal{M}_{E_\varphi}$ により
   $$\mathcal{C}_{E_\varphi}(K) = K \land E_\varphi \;\le\; E_\psi \;\Longleftrightarrow\; K \;\le\; \mathcal{M}_{E_\varphi}(E_\psi) = j_{E_\varphi}^{\mathrm{open}}(E_\psi) = (E_\varphi \Rightarrow E_\psi)$$
   と特徴づけられる。
2. **談話指示子導入・併合・アクセシビリティ制約（DRT：Kamp 1981; Kamp–Reyle 1993）**：
   談話表示構造（DRS）を、ファイバーに談話指示子の証人を担う文脈 $X$ 上の一般の構造射 $p_1 : E_1 \to X$ とみなすとき、新指示子の導入による基底拡張は引き戻し関手 $p_1^* : \mathbf{Con}/X \to \mathbf{Con}/E_1$（独立指示子 $U$ の場合は射影 $\pi_2 : U \times X \to X$ に沿う $\pi_2^*$）、2つのDRS（$p_1 : E_1 \to X, \, p_2 : E_2 \to X$）の併合はスライス圏 $\mathbf{Con}/X$ のファイバー積 $E_1 \times_X E_2 \to X$ として与えられる。従属条件文 $K_1 \Rightarrow K_2$ において、後件 $K_2$ は拡張スライス $\mathbf{Con}/E_1$ の対象 $p_2 : E_2 \to E_1$ として構成されるため $E_1$ の指示子を参照可能であるが、主文脈 $\mathbf{Con}/X$ へ戻す操作は右随伴（依存積）$\Pi_{p_1}(p_2) \in \mathrm{Ob}(\mathbf{Con}/X)$（第2章事実2.3・定理11.1(5)）によって与えられ、$E_1$ 内の局所指示子が全称束縛されるため主文脈側からの直接参照は成立しない。
3. **順接・帰結（「ゆえに」）と逆接・期待違反（「しかし」）の統一（SDRT：Asher–Lascarides 2003）**：
   * **(a) 演繹的帰結（単調）**：文脈 $X$ 上の2対象 $p_1 : E_1 \to X, \, p_2 : E_2 \to X$ の間の $\mathbf{Con}/X$ の正当化射 $f : E_1 \to E_2$（$p_2 \circ f = p_1$）の存在は、$\mathbf{Con}/E_1$ において引き戻し $p_1^*(p_2) = (E_1 \times_X E_2 \xrightarrow{\pi_1} E_1)$ が大域切断 $s = \langle \mathrm{id}_{E_1}, f \rangle : 1_{\mathbf{Con}/E_1} \to p_1^*(p_2)$ を持つことと同値である（部分対象の場合は $E_1 \le E_2$ in $\mathrm{Sub}(X)$：定理11.1(4)）。また $f$ に沿う相対的外延的批判関手 $\mathcal{K}_f^\exists = \Sigma_f : \mathbf{Con}/E_1 \to \mathbf{Con}/E_2$ が議論の基底を前提 $E_1$ から結論 $E_2$ へ移行させる。
   * **(b) 非単調デフォルト帰結と期待違反（Grove球体系＋相対的批判関手）**：$\mathcal{B}_X$ 上の Grove 球体系 $\mathcal{S}_K = \{U_\alpha\}_{\alpha \in \Lambda}$（定理11.4(2)、または命題11.2(3)の Spohn ランキング $\kappa$ の等位面）のもとで、$E_1 \land E_2 > 0_X$ を満たす前件・後件 $E_1, E_2 \in \mathcal{B}_X$ を考える。$E_1$ の最小整合球を $U_{\alpha_1} := U_{\alpha_{\min}(E_1)}$、連言の最小整合球を $U_{\alpha_{12}} := U_{\alpha_{\min}(E_1 \land E_2)}$ と置くと、以下の2類が分離される：
     * **デフォルト帰結（$\mathrm{Result}$ / 「ゆえに」）**：$U_{\alpha_1} \land E_1 \le E_2$ が成り立つとき、$\alpha_{12} = \alpha_1$ となり、期待球 $U_{\alpha_1}$ を保存したまま AGM 改訂が信念拡大に一致する（$K *_S (E_1 \land E_2) = (K *_S E_1) \land E_2$）。
     * **期待違反（$\mathrm{ViolatedExpectation}$ / 「しかし」）**：デフォルト期待 $U_{\alpha_1} \land E_1 \le \neg E_2$ が成り立つとき、$U_{\alpha_1} \land E_1 \land E_2 = 0_X$ となって期待球 $U_{\alpha_1}$ 内での不整合が生じ、真の拡張 $\alpha_1 < \alpha_{12}$（よって非同型な包含モノ射 $i : U_{\alpha_1} \rightarrowtail U_{\alpha_{12}}$）が強制される。このとき $i$ に沿う相対的外延的批判関手
       $$\mathcal{K}_i^\exists := \Sigma_i \;:\; \mathbf{Con}/U_{\alpha_1} \longrightarrow \mathbf{Con}/U_{\alpha_{12}}, \qquad \mathcal{K}_i^\exists(1_{\mathbf{Con}/U_{\alpha_1}}) = (i : U_{\alpha_1} \rightarrowtail U_{\alpha_{12}}) \not\cong 1_{\mathbf{Con}/U_{\alpha_{12}}}$$
       （第6章命題6.3(1)・定理6.4）により、自明視されていたデフォルト期待球 $U_{\alpha_1}$ が上位球 $U_{\alpha_{12}}$ 内の真部分対象へ相対化され、改訂状態 $K *_S (E_1 \land E_2) = U_{\alpha_{12}} \land E_1 \land E_2 > 0_X$ が整合的に回復される。
4. **時間的継起と手続き的意味（SDRT $\mathrm{Narration}$・関連性理論：Blakemore 2002）**：
   出来事の継起（「それから」）は、状態空間 $S$ 上の遷移作用 $\tau_1, \tau_2 : S \to S$（第6章定義6.8(1)および定理6.7(2)のモノイド文脈上の Writer モナド合成）の逐次合成 $\tau_2 \circ \tau_1$ として記述され、終余代数展開 $\mathrm{unfold} : S \to X^N$（第6章定理6.9）の連続ステップを生成する。また関連性理論における概念的意味と手続き的意味の対比は、固定スライス圏 $\mathbf{Con}/X$ の内部対象・部分対象と、スライス基底を変換・改訂する関手作用素族（$i_\varphi^*, \, p_1^*, \, \Pi_{p_1}, \, \Sigma_f, \, \mathcal{K}_i^\exists, \, *_S$）の区別にそれぞれ対応する。

**証明**：
(1) 引き戻しの擬関手性より $i_\psi^* \circ i_\varphi^* \cong (i_\varphi \circ i_\psi)^*$ が成立する。テスト条件文の同値性は定義11.3(2)の随伴 $\mathcal{C}_{E_\varphi} \dashv \mathcal{M}_{E_\varphi}$ から直ちに従う。
(2) 引き戻し $p_1^*$ の定義、スライス圏の積とファイバー積の一致、および第2章事実2.3の随伴 $p_1^* \dashv \Pi_{p_1}$ による。
(3) **(a)** $\mathbf{Con}/E_1$ における射 $s : (\mathrm{id}_{E_1} : E_1 \to E_1) \to (E_1 \times_X E_2 \xrightarrow{\pi_1} E_1)$ は、ファイバー積の普遍性により $\pi_1 \circ s = \mathrm{id}_{E_1}$ かつ $p_2 \circ (\pi_2 \circ s) = p_1 \circ (\pi_1 \circ s) = p_1$ を満たす射 $f := \pi_2 \circ s : E_1 \to E_2$ in $\mathbf{Con}/X$ と一対一に対応する。**(b)** $E_1 \land E_2 > 0_X$ より (S4) から $\alpha_{12}$ が存在し、$U_{\alpha_{12}} \land E_1 \ge U_{\alpha_{12}} \land E_1 \land E_2 > 0_X$ より $\alpha_1$ の最小性から常に $\alpha_1 \le \alpha_{12}$ である。デフォルト帰結 $U_{\alpha_1} \land E_1 \le E_2$ が成り立つときは $U_{\alpha_1} \land E_1 \land E_2 = U_{\alpha_1} \land E_1 > 0_X$ ゆえ $\alpha_{12}$ の最小性から $\alpha_{12} \le \alpha_1$、よって $\alpha_{12} = \alpha_1$ となり、定理11.4(2)の K\*8 と同じ等式 $K *_S (E_1 \land E_2) = (K *_S E_1) \land E_2$ を得る。一方、期待違反 $U_{\alpha_1} \land E_1 \le \neg E_2$ が成り立つときは $U_{\alpha_1} \land E_1 \land E_2 \le \neg E_2 \land E_2 = 0_X$ となるため $\alpha_{12} \neq \alpha_1$、よって真の不等号 $\alpha_1 < \alpha_{12}$ が従う。さらに $U_{\alpha_1} \land E_1 \land E_2 = 0_X < U_{\alpha_{12}} \land E_1 \land E_2$ より $U_{\alpha_1} \neq U_{\alpha_{12}}$ であるから、(S2)の包含モノ射 $i : U_{\alpha_1} \rightarrowtail U_{\alpha_{12}}$ は同型射ではない。ゆえに第6章命題6.3(1)により $\mathcal{K}_i^\exists(1_{\mathbf{Con}/U_{\alpha_1}}) = i \not\cong 1_{\mathbf{Con}/U_{\alpha_{12}}}$ が成立する。
(4) 第6章定理6.7(2)・定義6.8(1)・定理6.9から直接従う。$\square$

### 表 11.1b：談話接続詞の動的意味論・談話理論と一般概念論（GTC）の対応一覧

| 現代的意味論・談話理論 | 対象とする現象・演算子 | 一般概念論（GTC）における定式化 | 依拠する関手・定理 |
| :--- | :--- | :--- | :--- |
| **更新意味論 (CCP：更新)** | 単文更新 $c[\varphi]$・動的連言「$\varphi$ そして $\psi$」 | 公開告知引き戻し $i_\varphi^* : \mathbf{Con}/X \to \mathbf{Con}/E_\varphi$ と $E_\varphi$-依存部分対象の合成 $i_\psi^* \circ i_\varphi^*$ | 定理11.4(1)・命題11.9(1) |
| **更新意味論 (CCP：テスト)** | 条件文「もし $\varphi$ ならば $\psi$」 | 随伴 $\mathcal{C}_{E_\varphi}(K) \le E_\psi \iff K \le \mathcal{M}_{E_\varphi}(E_\psi) = (E_\varphi \Rightarrow E_\psi)$ | 定義11.3(2)・命題11.9(1) |
| **DRT** | 指示子導入・併合・アクセシビリティ | 一般射 $p_1 : E_1 \to X$ に沿う $p_1^*$、ファイバー積 $E_1 \times_X E_2$、依存積 $\Pi_{p_1}$ による変項束縛 | 第2章事実2.3・定理11.1(5)・命題11.9(2) |
| **SDRT ($\mathrm{Result}$)** | 演繹的帰結・デフォルト帰結（「ゆえに」） | $\mathbf{Con}/X$ の正当化射 $f : E_1 \to E_2$（$p_1^*(p_2)$ の切断）および期待保存球 $U_{\alpha_1} \land E_1 \le E_2$（$\alpha_{12} = \alpha_1$） | 定理11.4(2)・命題11.9(3) |
| **SDRT ($\mathrm{ViolatedExpectation}$)** | 期待違反・対比（「しかし」） | 期待球内矛盾 $U_{\alpha_1} \land E_1 \land E_2 = 0_X$ に対する相対的批判関手 $\mathcal{K}_i^\exists = \Sigma_i : \mathbf{Con}/U_{\alpha_1} \to \mathbf{Con}/U_{\alpha_{12}}$（$\alpha_1 < \alpha_{12}$） | 第6章命題6.3(1)・定理11.4(2)・命題11.9(3) |
| **SDRT ($\mathrm{Narration}$)** | 時間的継起（「それから」） | 状態遷移作用の合成 $\tau_2 \circ \tau_1$（Writer モナド合成）と終余代数ストリーム展開 $S \to X^N$ | 第6章定理6.7(2)・定義6.8・定理6.9 |
| **関連性理論** | 概念的意味 vs 手続き的意味 | 固定スライス $\mathbf{Con}/X$ の内部対象・部分対象 vs 基底変換・批判・改訂作用素族 | 命題11.8・命題11.9(4) |

> **備考 11.9-A（数理的注意：非単調性の外部ゲージ依存性と自然言語パーシングの分離）**
> 命題11.9(3)(b)における「ゆえに」「しかし」の非単調デフォルト推論の区別は、基礎公理（公理 0.1）のみから一意に導かれるのではなく、定理11.4(2)の外部パラメータである Grove 球体系 $\mathcal{S}_K$（または命題11.2(3)の Spohn 不信度ランキング $\kappa$）の選択に依存する。また、自然言語テキストから具体的な部分対象 $E_\varphi$ や球体系 $\mathcal{S}_K$ を抽出する自動パーシング規則自体は GTC の公理系から演繹されず、次節命題11.11(2)の領域固有剰余に属する。
>

> **備考 11.9-B（伝統的真理条件的意味論［慣習的推意］から動的・手続き的意味論への接続）**
> 伝統的な真理条件的意味論（Frege の *Färbung*、Grice の慣習的推意）では、「そして」「ゆえに」「しかし」はいずれも真理条件としては論理積 $P \land Q$ と同一視され、接続詞間の差異は真理値に関与しない語用論的付随情報として分離されてきた。命題11.9 の定式化では、これらを固定スライス内の静的な積 $E_1 \times_X E_2$（概念的意味）にとどめず、引き戻し $i_\varphi^*$・依存積 $\Pi_{p_1}$・相対的批判関手 $\mathcal{K}_i^\exists$・Grove 球体系上の改訂 $*_S$ というスライス基底遷移の演算子（手続き的意味）として同一の圏論的枠組みに配置する。とくに「ゆえに」と「しかし」の対比が、デフォルト期待球 $U_{\alpha_1}$ の保存（$\alpha_{12} = \alpha_1$）か、期待球内不整合に伴う相対的外延的批判関手 $\mathcal{K}_i^\exists$ による上位球 $U_{\alpha_{12}}$ への拡張（$\alpha_1 < \alpha_{12}$）かという2様態として記述される点は、第6章の前提批判力学が自然言語の逆接接続詞の語用論的機能と対応していることを示している。

### 命題 11.10（直示・前提宿泊・スカラー推意・曖昧性・非整合談話・意味拡充の語用論的モデル化と3階層分類［モデル化規約と形式的性質］）
共有文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ 上のスライス・トポス $\mathbf{Con}/X$（および必要に応じて定理11.4(2)の Grove 球体系 $\mathcal{S}_K$・局所 $\bar{\mathbb{R}}_+$-準距離ゲージ・単価高次トポス $\mathbf{Con}_\infty$）において、命題11.8および命題11.9で扱った発話行為・談話接続詞以外の主要語用論現象は、以下の6機構の**モデル化規約**によって定式化される（各機構における数理的等式・包含・障害分類は既出定理からの形式的帰結として保証される）：

1. **直示表現と視点移動（Deixis / Indexicals：Kaplan 1989）**：
   発話状況対象 $C \in \mathrm{Ob}(\mathbf{Con})$ と評価世界対象 $W \in \mathrm{Ob}(\mathbf{Con})$ に対し、直示表現の指標（Character）は基本ファイブレーション $\mathrm{cod} : \mathbf{Con}^\to \to \mathbf{Con}$ のスライス対象 $p : E \to C$（または指数同型 $A^{C \times W} \cong (A^W)^C$）として与えられる。具体的な発話状況 $c : 1 \to C$ の代入は引き戻し関手 $c^* : \mathbf{Con}/C \to \mathbf{Con}$ によるファイバー $c^*(E)$ の抽出であり、物語・引用における視点移動は状況変換射 $\sigma : C_1 \to C_2$ に沿う基本随伴 $\Sigma_\sigma \dashv \sigma^* \dashv \Pi_\sigma$ として記述される。
2. **前提の整合的宿泊・投影遮断・メタ言語的否定（Presupposition：Lewis 1979）**：
   現在の情報状態 $K \in \mathrm{Sub}(X)$ と前提部分対象 $i_P : E_P \rightarrowtail X$ に対し、(a) 前提の自明化は $i_P^*(E_P) \cong 1_{\mathbf{Con}/E_P}$ への縮退、(b) 未充足かつ整合的な前提（$K \not\le E_P$ かつ $K \land E_P > 0_X$）の**整合的宿泊（Accommodation）**は証拠制限コモナド $\mathcal{C}_{E_P}(K) = K \land E_P$ の事後適用（不整合 $K \land E_P = 0_X$ の場合は定理11.4(2)の Grove 球体系上の改訂 $K *_S E_P$）、(c) 条件文における前提の**投影遮断（Filtering）**は開 Lawvere–Tierney 閉包 $\mathcal{M}_{E_P} = j_{E_P}^{\mathrm{open}}$ の恒等式 $j_{E_P}^{\mathrm{open}}(E_P) = (E_P \Rightarrow E_P) = 1_X$、(d) メタ言語的否定による前提の取消は外延的批判関手 $\mathcal{K}_{E_P}^\exists(1_{\mathbf{Con}/E_P}) = E_P \not\cong 1_{\mathbf{Con}}$（第6章定理6.4）および脱文脈化・再限定モナド $\mathbb{M}_{!_{E_P}} = F_{E_P} \circ \mathcal{K}_{E_P}^\exists$（第6章定理6.7(3)）による相対化として与えられる。
3. **スカラー推意と関連性トレードオフ（Implicature & Relevance：Horn 1972; Sperber–Wilson 1986）**：
   基底サイト上の語彙データとして与えられる情報量順序（Horn 尺度）$E_{\mathrm{strong}} \le E_{\mathrm{weak}}$ in $\mathcal{B}_X$ と定理11.4(2)の Grove 球体系 $\mathcal{S}_K$ のもとで、弱い主張 $E_{\mathrm{weak}}$ に伴う取消可能なスカラー推意は、デフォルト選好球 $U_{\alpha_0}$ 上の補空間制限 $E_{\mathrm{impl}} := E_{\mathrm{weak}} \land \neg E_{\mathrm{strong}}$ として記述される（後続発話 $E_{\mathrm{strong}}$ による取消は AGM 改訂 $K *_S E_{\mathrm{strong}}$ により上位整合球へ移行する）。また関連性理論における認知的効果と処理労力の最適化は、局所 $\bar{\mathbb{R}}_+$-準距離ゲージ $d(X, X')$（処理コスト）と定理11.7の KL 情報利得 $D_{\mathrm{KL}}(P_{X'} \parallel P)$（または外部効用汎関数 $\mathcal{U}$）に対する変分条件 $X^* \in \arg\max_{X'}(\mathcal{U}(X') - \lambda \, d(X, X'))$ として定式化される。
4. **言語的曖昧性と文脈的線引き（Vagueness & Precisification）**：
   非ブール文脈 $X \not\cong 0$ 上の述語 $\varphi : X \to \Omega$ の決定領域 $\mathrm{Dec}(\varphi) := [\![\varphi \lor \neg\varphi]\!]$ は $0_X < \mathrm{Dec}(\varphi) < 1_X$ かつ $\neg\neg$-稠密性 $\neg\neg\mathrm{Dec}(\varphi) = 1_X$ を満たし（第5章定理5.10）、境界事例は双Heyting境界 $\partial A$（第5章命題5.11）に無矛盾に収容される。会話の場に応じた暫定的な線引き（Precisification）は、二重否定位相 $j_{\neg\neg}$ に伴う層化反射関手
   $$\mathbf{a}_{\neg\neg} \;:\; \mathbf{Con}/X \longrightarrow \mathrm{Sh}_{j_{\neg\neg}}(\mathbf{Con}/X)$$
   （第5章命題5.7）による局所ブール化として与えられる。
5. **非整合談話のコホモロジー・ホモトピー診断（皮肉・不条理・比喩）**：
   第8章命題8.10の2段階コホモロジー障害および第3章命題3.3のホモトピー押し出しにより、(a) 局所的には整合しつつ大域統合モデルが存在しない不条理・枠組み衝突は2次障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L) \neq 0$、(b) 大域モデルは存在するが局所的に字義的基準モデル $M_0$ と同型でありながら大域同型還元できない皮肉的ねじれは1次障害類 $[\eta] \in \check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0)) \neq \{1\}$、(c) 異なる入力空間 $I_1, I_2$ を共通基底 $G$ で接着する比喩的創発は $\mathbf{Con}_\infty$ におけるホモトピー押し出し $B_\infty = I_1 \amalg_G^{\mathbb{L}} I_2$ の非自明な基本群 $\pi_1(B_\infty) \not\simeq \mathbf{1}$ として分類される。
6. **語用論的意味拡充（Explicature：Recanati 2004）**：
   表出命題の構築における飽和（Saturation）は文脈代入引き戻し $f^*$、狭義化（Narrowing）は部分対象制限 $i_E^*$、広義化（Broadening）は粗視化射 $f : X \to Y$ に沿う像 $\exists_f$・閉包モナド $j(A) \ge A$・または局所 $\bar{\mathbb{R}}_+$-ゲージの $\varepsilon$-近傍緩和 $U_\varepsilon(A)$、転義（Modulation）は基底変換 $g : X \to Y$ に伴う随伴再構成として型分類される。

**証明（形式的性質の検証）**：各語用論現象への割り当て自体はモデル化規約（第11.6節命題11.11で領域固有剰余から分離される）であり、各項目に現れる圏論的等式・包含・障害分類の成立は以下の通り既出定理から従う：(1) は第2章定義2.1・事実2.3およびデカルト閉圏の指数法則 $A^{C \times W} \cong (A^W)^C$ による。(2) は定義11.3(2)（$\mathcal{C}_{E_P}, \mathcal{M}_{E_P}$）、定理11.4(2)（$K *_S E_P$）、完備 Heyting 代数における $(E_P \Rightarrow E_P) = 1_X$、および第6章定理6.4・定理6.7(3)から直接従う。(3) は定理11.4(2)（Grove 球体系上の改訂 K\*2・K\*5）および定理11.7・第4章定義4.10の局所ゲージ付加構造による（変分条件の解の存在には探索空間のコンパクト性・上半連続性等の外部正則条件を要する）。(4) は第5章命題5.7・定理5.10・命題5.11 による。(5) は第8章命題8.10（$H^2$ 存在障害と $\check{H}^1$ 非一意性の2段階分離）および第3章命題3.3による。(6) は第2章事実2.3および第4章定義4.7（$\varepsilon$-切片 $U_\varepsilon(A)$）から直接従う。$\square$

### 表 11.1c：語用論主要10議題の3階層統合マトリクス（命題11.8・11.9・11.10 の総括）

| 語用論の主要議題 | 統合階層 | GTC における中核的数理構造 | 依拠する章節・定理と制約 |
| :--- | :---: | :--- | :--- |
| **1. 前提 (Presupposition)** | **Tier 1**（宿泊選好は **2**） | $1_{\mathbf{Con}/E_P}$、$\mathcal{C}_{E_P}$、$j_{E_P}^{\mathrm{open}}(E_P)=1_X$、$\mathcal{K}_{E_P}^\exists$・$\mathbb{M}_{!_{E_P}}$ | 命題11.10(2)・定理6.4（大域／局所宿泊の選好はゲージ依存） |
| **2. 会話の推意 (Implicature)** | **Tier 2** | Grove 球体系 $\mathcal{S}_K$ 上の補空間制限 $E_{\mathrm{weak}} \land \neg E_{\mathrm{strong}}$、$D_{\mathrm{KL}}$ と準距離 $d$ の最適化 | 命題11.10(3)・定理11.4(2)（Horn 尺度はサイト側語彙データ） |
| **3. 発話行為 (Speech Acts)** | **Tier 1**（宣言位相は **2**） | $\mathcal{K}_X^\exists \dashv F_X \dashv \mathcal{K}_X^\forall$、余代数 $\alpha$・$X^N$、不動点同値 $p_A$・層化 $\mathbf{a}_j$ | 命題11.8・表11.1（宣言の制度的位相 $j$ はサイトデータ） |
| **4. 直示表現 (Deixis)** | **Tier 1** | 基本ファイブレーション $\mathrm{cod}$、$\mathbf{Con}/C$、引き戻し $c^*, \, \sigma^*$ | 命題11.10(1)・第2章事実2.3（追加仮定・外部ゲージ不要） |
| **5. 談話接続詞・談話構造** | **Tier 1**（非単調性は **2**） | $i_\psi^* \circ i_\varphi^*$、ファイバー積・$\Pi_{p_1}$、Grove 球体系＋相対的批判関手 $\mathcal{K}_i^\exists$、遷移合成 | 命題11.9・表11.1b（非単調デフォルトは $\mathcal{S}_K$ 依存） |
| **6. 共通基盤・共有知識・嘘** | **Tier 1** | 終余代数 $\nu F_A^{\mathrm{CK}}$、$\mathrm{Th} \dashv \mathrm{Mod}$、層化 $\mathbf{a}$・有効降下、私的／公開乖離 | 定理11.4・定理11.5(1)・表11.1(8)(9)・定理10.8 |
| **7. 非整合的語用論（皮肉・比喩等）** | **Tier 1 / 2** | $H^2 \neq 0$（存在障害）、$\check{H}^1 \neq \{1\}$（ねじれ）、$\pi_1(I_1 \amalg_G^{\mathbb{L}} I_2) \not\simeq \mathbf{1}$、4類型分離 | 命題11.10(5)・命題8.10・命題3.3・定理10.4（意図と誤謬は単一1-層で不識別） |
| **8. ポライトネス (Politeness)** | **Tier 2 / 3** | 聴者基底 $\mathbf{Con}/X_H$ への変更準距離 $d$、開位相 $j_E$ による未決定余白の保存 | 備考11.10-A・命題11.11（権力差・対人距離・情緒的配慮は Tier 3） |
| **9. 言語的曖昧性 (Vagueness)** | **Tier 1** | $0_X < \mathrm{Dec}(\varphi) < 1_X$、$\neg\neg\mathrm{Dec}(\varphi) = 1_X$、$\partial A$、局所ブール化 $\mathbf{a}_{\neg\neg}$ | 命題11.10(4)・命題5.7・定理5.10・命題5.11 |
| **10. 意味拡充 (Explicature)** | **Tier 1 / 2** | $f^*$（飽和）、$i_E^*$（狭義化）、$\exists_f / j / U_\varepsilon$（広義化）、随伴再構成（転義） | 命題11.10(6)（操作の型は Tier 1、拡充方向の選択は Tier 2） |

> **備考 11.10-A（数理的注意：3階層の基準・形式的不識別性・ポライトネスの境界）**
> 1. **3階層の分類基準**：表11.1c における **Tier 1** は基礎公理（公理 0.1）のみから演繹される純粋構造、**Tier 2** は局所認識論ゲージ（$\bar{\mathbb{R}}_+$、Grove 球体系 $\mathcal{S}_K$、事前確率 $P$）または基底サイト $(\mathcal{C}, J)$ 上の語彙・制度データの指定を要する構造、**Tier 3** は公理 0.1 から演繹されない経験的・社会学的・情緒的実質（次節命題11.11(2)の領域固有剰余）を指す。
> 2. **非整合談話における形式的不識別性**：命題11.10(5)において、単一の談話層（1-層）のみを観測する限り、「意図的な皮肉・詩的比喩」と「単なる論理破綻・言い間違い・パース誤り」は同一のコホモロジー障害（$H^2 \neq 0, \, \check{H}^1 \neq \{1\}$）や基本群 $\pi_1 \not\simeq \mathbf{1}$ として現れ、形式的に区別できない。両者の識別には、発話者の私的認識スライス $\mathbf{Con}/S$ 上のメタ射や上位目的文脈 $Y$ への合目的的射 $\Sigma_f$ を含む上位ファイブレーション構造を要する。なお、命題レベルの自己否定不動点 $p \leftrightarrow \neg p$ は第10章定理10.1により非退化トポスの内部論理で排除される一方、双Heyting境界 $\partial A = A \land \sim A$（第5章命題5.11）の保持や外延的批判関手 $\mathcal{K}_X^\exists$ による前提露出（第6章定理6.6）は修辞的逆説の語用論的機構に対応するが、その美的・情動的効果や修辞的価値の実質は Tier 3 の領域固有剰余に属する。
> 3. **ポライトネス（Brown–Levinson 1987）の境界**：聴者の自律的文脈スライス $\mathbf{Con}/X_H$ への強制変更コストを準距離 $d(X_H, X'_H)$ で計量し、ヘッジや間接表現を開位相 $j_E$ による未決定余白の保存として表現する枠組みは Tier 2 の数理モデルを与えるが、社会的権力差・対人距離・文化的負担度および情緒的配慮の実質は公理 0.1 の射程外（Tier 3）に属する。
>

> **備考 11.10-B（「意味論 vs 語用論」の幾何学的再編と文脈選択の2層構造）**
> 命題11.8・11.9・11.10 および表11.1c の総括により、従来の言語学で分離されてきた「意味論」と「語用論」の境界は、単一のトポス構造内部における役割分担へと整理される。すなわち、固定された単一のスライス・トポス $\mathbf{Con}/X$ の内部における対象・射・部分対象分類子 $\Omega_X$ の静的構造が従来の意味論に対応し、スライス間を遷移させる基底変換（$\Sigma_f \dashv f^* \dashv \Pi_f$）、前提を相対化する外延的批判関手（$\mathcal{K}_X^\exists$）、局所的整合性を判定・古典化する位相と層化（$j, \mathbf{a}_j, \mathbf{a}_{\neg\neg}$）、貼り合わせ障害の診断（$H^2, \check{H}^1, \pi_1$）、および対話の展開を担う余代数（$\alpha, \nu F$）が従来の語用論に対応する。この整理のもとでは、逆説・皮肉・比喩といった文学的・修辞的表現における不整合も、命題的真理値の爆発ではなく、これらスライス間の文脈遷移・批判関手による前提露出・コホモロジー障害類・ホモトピー創発として語用論的に記述される。なお、語用論的な文脈選択や目的設定は、固定されたサイト $(\mathcal{C}, J)$・宇宙階層 $\mathcal{U}_i$ の内部においては分類トポス $\mathcal{E}[\mathbb{T}]$ 内の局所実現パラメータの自由度として表現される一方、どの基底サイト・局所ゲージ・宇宙階層・実践的目的を採用するか自体は公理 0.1 から演繹されない領域固有剰余（次節命題11.11(2)・第12章定理12.4(1)(5)）として切り分けられる。

---

<a id="toc-heading-75"></a>
## 11.6 診断的表現論としての学際的適用範囲——形式的必然（概念現象）と領域固有剰余の峻別

第11.1節〜第11.5節では、数理論理学・形式認識論・語用論の内部構造を一般概念論（GTC）の随伴・層化・モナド構造によって定式化した。本節では、基礎公理（公理 0.1）が持つ**モデル相対性**（第12章定理12.4(1)）の帰結として、GTC を意識科学・生物学・物理学基礎論・AI安全性・規範科学などの個別領域へ適用する際の境界条件を定式化する。

### 命題 11.11（解釈付き領域固有理論に対する形式的必然［概念現象］と領域固有剰余の診断的分離）
任意の経験的・規範的領域 $D$ における解釈付き理論 $\mathcal{T}_D = (\mathbb{T}_D, \mathcal{S}_D, M_D)$（第2章定義2.12）が、公理 0.1 のモデルである $0$-切断層トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}_D, J_D)$（および必要に応じて局所 $\bar{\mathbb{R}}_+$-計量ゲージ・小部分圏の完備化 $\widehat{\mathcal{S}}_{D,0}$）において表現されるとき、その理論的挙動は以下の2成分へ排他的に分離される：

1. **公理 0.1 から演繹される形式的不変量（概念現象）**：
   基底サイト $(\mathcal{C}_D, J_D)$ の具体的選択に依存せず、基礎公理のみから必然的に生じる構造的現象。具体的には、(a) 非ブール的文脈における未決定部分対象（$0_X < \mathrm{Dec}(\varphi) < 1_X$：第5章定理5.10）、(b) 局所切断から大域切断への貼り合わせ障害（$H^2, \check{H}^1$：第8章命題8.10）、(c) 有限提示構成（始代数 $\mu F$・内部対象）と完備化境界（$\partial_{\mathrm{Pro}}\mathcal{S}_{D,0} / \partial_{\mathrm{Ind}}\mathcal{S}_{D,0}$・終余代数 $\nu F$）の非可縮な間隙（第2章命題2.15・第8章定義8.12・第9章定理9.12）、(d) 文脈限定 $F_X$ による局所内部対象化と外延的批判関手 $\mathcal{K}_X^{\exists}$・スライスモナド $\mathbb{M}_{!_X}$ による前提露出・再相対化（第6章定理6.4・定理6.7(3)・第8章命題8.13）、および (e) 局所 $\bar{\mathbb{R}}_+$-計量ゲージが基底変換（第4章命題4.2）に依存する認識論的尺度であって文脈非依存の絶対実体ではないこと。
2. **公理 0.1 から演繹不能な領域固有剰余（実質的・経験的選択）**：
   互いに非同値な小サイト $(\mathcal{C}_D, J_D)$ がすべて公理 0.1 のモデルをなすこと（第12章定理12.4(1)）により、公理系からは一意に決定されない実質的データ。具体的には、(i) どの基底サイト $(\mathcal{C}_D, J_D)$ と初期文脈 $X_D$ を採用するか、(ii) どの観測量・損失関数・距離測度を局所計量ゲージとして選定するか、(iii) 脱文脈化後にどの高次文脈 $Y_D$ へ合目的的再文脈化 $\mathcal{R}_{X_D \to Y_D}$ を行うか、という領域固有の問い。

**証明**：(1)の各項(a)–(e)はそれぞれ第2章命題2.15、第4章命題4.2、第5章定理5.10、第6章定理6.4・定理6.7(3)、第8章命題8.10・定義8.12・命題8.13、および第9章定理9.12により、公理 0.1 の任意の非退化モデル（および局所ゲージ付加構造）においてサイト $(\mathcal{C}_D, J_D)$ の細部に依らず成立する。(2)は第10章命題10.6および第12章定理12.4(1)のモデル相対性（非同値な複数サイトが公理 0.1 を充足すること）から直ちに従う。$\square$

### 表 11.2：代表的学際領域における形式的必然（概念現象）と領域固有剰余の峻別一覧

| 応用領域・主題 | 概念現象として切り分けられる形式的必然（命題11.11(1)） | 純化される領域固有の実質的問い（命題11.11(2)） |
| :--- | :--- | :--- |
| **1. 意識科学・統合情報理論（IIT）**<br>（「意識」の境界性と統合情報量 $\Phi$） | 物理測定領域 $\mathcal{S}_{\mathrm{phys}}$ における $\mathbf{Pro}$-極限性、現象学的領域 $\mathcal{S}_{\mathrm{phen}}$ における $\mathbf{Ind}$-余極限性、計算論領域での有限非構成性（定義8.12）。因果ネットワーク文脈 $F_{X_{\mathrm{causal}}}$ 上の統合情報量 $\Phi$ は**認識論的局所 $\bar{\mathbb{R}}_+$-ゲージ**であり、脱文脈化 $\mathcal{K}_X^{\exists}$ を経ずに絶対的内部対象へ実体化するとカテゴリー錯誤（不活性グリッド問題等）を生じる。 | なぜ物理的因果の統合度 $\Phi$（およびその排他境界）こそが、主観的体験の有無・質を分かつ経験的に妥当な基底サイト $(\mathcal{C}_D, J_D)$ および局所ゲージなのか。 |
| **2. 生物学・進化学・人工生命**<br>（「生命」「個体性」の境界事例） | 特定文脈（代謝・遺伝等）への限定 $F_X$ で内部定義できても、外縁事例（ウイルス・共生体・ALife）に対する脱文脈化 $\mathcal{K}_X^{\exists}$ で境界対象 $\partial\mathcal{S}_0$ へ押し戻される構造。連続的計量（$\bar{\mathbb{R}}_+$）と離散的分類（$\mathbf{2}, \Omega$）の基底変換による乖離（第4章命題4.2）。 | 自己維持・ダーウィン進化の単位として、どの物理・化学・生態スケールの基底サイト $(\mathcal{C}_D, J_D)$ を採用すれば最も高い経験的予測力を与えるか。 |
| **3. 物理学基礎論・科学哲学**<br>（量子文脈性・創発・理論間翻訳） | 局所測定基底ごとの整合結果が大域的単一実在へ貼り合わさらない層論的障害（非アーベル・コホモロジー障害 $H^2, \check{H}^1$：命題8.10）。ホモトピー押し出しによる高次創発（第3章命題3.3）と理論間翻訳随伴 $F_! \dashv F^* \dashv F_*$（第2章命題2.13）。 | 過剰な主観主義的憶測を排したうえで、物理空間がなぜ特定の非可換演算子代数やヒルベルト空間計量・対称性群に従うのか。 |
| **4. AI安全性・形式検証・表現学習**<br>（仕様と価値の乖離・汎用化） | 有限提示仕様（始代数 $\mu F$）と理念的極限（終余代数 $\nu F$・境界 $\partial\mathcal{S}_0$）の非可縮な間隙（仕様の抜け穴・Reward Hacking の構造的必然）。局所タスク適応（$F_X$）と脱文脈的汎用化（$\mathcal{K}_X^{\exists}$）の随伴、および未決定領域（$\mathrm{Dec} < 1_X$）の隔離。 | 対象タスク領域において、どのアーキテクチャの帰納バイアスと損失関数（局所ゲージ）を選べば、有限計算資源内で最適な経験的近似が得られるか。 |
| **5. 法哲学・規範倫理学**<br>（法的解釈の動態と規範更新） | 個別判決における局所的内部確定（$\mathbf{Con}/X$）と、社会変化に伴う前提の批判的露出・脱文脈化（$\mathcal{K}_X^{\exists}$）および高次再文脈化（$\mathcal{R}_{X \to Y}$）の往復運動。発話行為の随伴極性（命題11.8）。 | 絶対的自然法が形式公理から一意に演繹されないことを前提として、具体的な歴史的共同体でどの権利・価値を基底文脈 $X$ として引き受けるか。 |
| **6. 精神医学・認知臨床**<br>（操作的診断基準とスペクトラム） | 操作的診断基準（DSM等）という文脈限定 $F_X$ による局所内部対象化と、脱文脈化 $\mathcal{K}_X^{\exists}$ による境界事例・連続スペクトラム（$\bar{\mathbb{R}}_+$）の露出。自己対象化の階層構造（第7章）。 | 診断カテゴリーを実体ではなく臨床介入のための局所ゲージと位置づけたうえで、どの治療的介入が当事者の苦痛を経験的に軽減するか。 |
| **7. 知識表現・形式概念分析（FCA）**<br>（概念束・スケーリング・含意基底） | $\mathcal{V}$-プロ関手極性随伴 $I^\uparrow \dashv I^\downarrow$ による古典・$\Omega$-値・Quantale値・計量概念束の構成（第4章系 4.5）、多値文脈の概念スケーリングの上位文脈からの引き戻し $f^*$ としての表現、および固定文脈 $(G, M, I)$ の前提を相対化する外延的批判関手 $\mathcal{K}_X^{\exists}$ と再文脈化 $\mathcal{R}_{X \to Y}$。 | 有限の観測データ表から論理的に同値な極小含意基底（Duquenne–Guigues 基底等）を抽出する組み合わせ論的アルゴリズムと計算複雑性、ならびに具体的なスケーリング写像や誤分類コスト閾値 $(\alpha, \beta)$ の選定。 |

> **備考 11.11-A（数理的注意：診断的適用と経験的主張の分離）**
> 表11.2の各項目は、一般概念論（GTC）の公理系から生物学・物理学・神経科学・臨床医学等の経験的命題や規範的結論を演繹するものではない。命題11.11が保証するのは、任意の領域固有理論を解釈付き理論 $\mathcal{T}_D = (\mathbb{T}_D, \mathcal{S}_D, M_D)$ として表現した際に、**「概念操作一般の形式的必然（定義の境界揺らぎ、局所ゲージの文脈相対性、有限構成と極限境界の乖離）」を特定対象の性質や理論固有の欠陥と取り違えるカテゴリー錯誤を避け、各分野が実証的・実質的に検証すべき固有の問いを切り分けることができる**という診断的効用のみである。
>

> **備考 11.11-B（事例的注記：統合情報理論［IIT］における局所ゲージの位置づけ）**
> 意識科学における統合情報理論（IIT）を例にとれば、命題11.11の診断的分離により、統合情報量 $\Phi$ は因果ネットワークという文脈限定 $F_{X_{\mathrm{causal}}}$ のもとに定義された局所 $\bar{\mathbb{R}}_+$-計量ゲージとして位置づけられる。なお、現象学的公理系から物理空間を分節化する IIT の方法論自体は、構文からモデル空間を規定する本体系の視点とも構造的な接点を持つ。一方で、$\Phi$ を文脈非依存の絶対的な内部対象と同一視すべきではなく、統合・排他といった個別公理の妥当性や特定の計量尺度がなぜ主観的体験の記述に適合するのかという実質的問い（表11.2第1行右列）は、形式体系の外部で経験的・理論的に検証されるべき領域固有の問題として切り分けられる。

---

<a id="toc-heading-76"></a>
# 第12章：結論——一般概念論の公理的総括・不完全性境界と今後の課題

---

<a id="toc-heading-77"></a>
## 12.1 3原理・5要件・基礎公理と全11章の演繹的総括

第0章から第11章にわたり、本体系「一般概念論（General Theory of Concepts; GTC）」は、哲学本論の3原理——**$P_1$（単純性：概念は単純である）**、**$P_2$（被規定性：概念は概念によって規定される）**、**$P_3$（批判可能性：あらゆる理論［概念による構造］は批判可能である）**——から表現論が満たすべき5つの独立要件（$C_1\text{–}C_5$）を導出し、それらを単一の**基礎公理（公理 0.1：累積的単価宇宙階層 $\{\mathcal{U}_i\}$ を備えた非退化な $(\infty, 1)$-トポス $\mathbf{Con}_\infty$）**として定式化したうえで、概念の定立・文脈化・双対性・批判・自己規定・理論更新・形式認識論包摂に至る諸構造を数学的定理として演繹した。

### 定理 12.1（基礎公理および局所ゲージからの演繹的総括と3つの圏論機構による整理）
第0章の基礎公理（公理 0.1）、独立に構成される算術的理論 Pro-圏 $\mathbf{Th}_\infty$（第0章定義 0.9・第9章定義 9.8）、および第4章・第11章で明示された局所ゲージ・外部構造のもとで、第1章から第11章までに導出された基本概念・双対性・批判動態・自己規定構造は、以下の3つの圏論的機構（および外部ゲージとの接続）として整理される：

1. **特殊随伴関手定理（SAFT）と交差 Kan 拡張（$\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$）による双対性の生成（$0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$）**：
   * **第1章・第2章**：規定射 $f: X \to Y$ に沿った基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$（事実2.3）、および小充満稠密部分圏 $i_{\mathcal{C}}: \mathcal{C} \hookrightarrow \mathbf{Con}$ に沿う左 Kan 拡張（外延・小コエンド同型）と小部分圏 $j_{\mathcal{D}}: \mathcal{D} \hookrightarrow \mathbf{Con}$ に沿う右 Kan 拡張（内包・小エンド比較射、$j_{\mathcal{D}}$ が充満余稠密のときに同型）による双対結節点方程式（命題2.8）：
     $$\int^{C \in \mathcal{C}} \mathrm{Hom}_{\mathbf{Con}}(i_{\mathcal{C}}(C), X) \odot i_{\mathcal{C}}(C) \;\xrightarrow{\;\sim\;}\; X \;\xrightarrow{\;\eta_X^{\mathcal{D}}\;}\; \int_{D \in \mathcal{D}} j_{\mathcal{D}}(D)^{\mathrm{Hom}_{\mathbf{Con}}(X, j_{\mathcal{D}}(D))}$$
   * **第3章**：類種的定義の引き戻し・押し出し双対（定義3.1, 3.2）、$\mathrm{is}_B/\mathrm{has}_A$ 双対、カリー化随伴 $(- \times A) \dashv (-)^A$ による述語化（命題3.8）、および概念構成の範疇体系——4軸生成マトリクス（命題3.13）、4段階構造階層（定義3.14）、完全性・独立性・一意性・完備化構造定理（定理3.15–3.18）。
   * **第4章・第11章**：外部計量ゲージ $\bar{\mathbb{R}}_+$ に対する豊穣化基底変換 $\mathbf{2} \leftrightarrows \bar{\mathbb{R}}_+$ の随伴トリプル $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$（命題4.2）、Isbell 共役随伴 $\mathcal{O} \dashv \mathrm{Spec}$（命題4.4）、意味論的 Galois 接続 $\mathrm{Th} \dashv \mathrm{Mod}$（定義11.3）、および Polish 空間上の Kantorovich–Rubinstein 双対（実数値 1-Lipschitz 空間 $\mathrm{Lip}_{1, x_0}(W, \mathbb{R})$）と $\bar{\mathbb{R}}_+$-豊穣 Isbell 有限値成分との非全射的対応関係（補題11.6）。
   * **第6章・第11章**：終対象への射 $!_X: X \to 1$（または相対文脈射 $f: X \to Y$）に対する引き戻し限定関手 $F_X := !_X^*$ を中心とした**外延的批判関手 $\mathcal{K}_X^{\exists} := \Sigma_{!_X}$** と**内包的必然化関手 $\mathcal{K}_X^{\forall} := \Pi_{!_X}$** の基本随伴トリプル（定義6.1、定理6.2、命題6.3、定理6.4、命題11.8）：
     $$\mathcal{K}_X^{\exists} := \Sigma_{!_X} \;\dashv\; F_X := !_X^* \;\dashv\; \mathcal{K}_X^{\forall} := \Pi_{!_X} \;:\; \mathbf{Con}/X \;\stackrel{\longrightarrow}{\longleftarrow}\; \mathbf{Con}$$

2. **Lawvere–Tierney 位相 $j: \Omega \to \Omega$ と反射的層化関手（$\mathbf{a}_j \dashv i_j$）による概念結晶化と情報更新（$\mathbf{Con}_{\mathrm{geom}}$）**：
   * **第1章**：前層段階 $\widehat{\mathcal{C}}$ の局所切断から層トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \mathrm{Sh}(\mathcal{C}, J)$ の大域切断への一意貼り合わせによる Quine 述語化と Kripke 固定指示子の調停（命題1.17）。
   * **第5章**：Kripke–Joyal 局所強制意味論（命題5.4）、排中律成立部分対象 $\mathrm{Dec}(\varphi) := [\![\varphi \lor \neg\varphi]\!]$、および二重否定位相 $j_{\neg\neg} = \neg\neg$ による局所的古典化（命題5.7、定理5.10）。
   * **第11章**：証拠モノ射 $i_E: E \rightarrowtail W$ に沿った開 Lawvere–Tierney 層化による動的認識論理（DEL）の公開告知（定理11.4(1)）、Boolean 化トポス $\mathcal{E}_{\neg\neg}$ と外部 Grove 球体系 $\mathcal{S}_K$（Galois 閉条件 (S0) を含む）上の AGM 信念改訂（定理11.4(2)）、および共通知識の終余代数表現と直観主義的 Fitch 反例モデル（定理11.5）。（なお、外部の可測空間の圏 $\mathbf{Meas}$［特に標準ボレル空間］上の Giry モナド $\mathcal{G}$ と KL 情報射影によるベイズ・Jeffrey 更新［定理11.7］は、証拠制限の枠組みに接続される外部ゲージ構成であり、トポス内部化は第12.5節課題4の未解決課題である。）

3. **累積的単価宇宙階層 $\{\mathcal{U}_i\}$ による内在的自己規定・批判構造と Pro-理論圏の終余代数構造（$\mathbf{Con}_\infty$ および $\mathbf{Th}_\infty$）**：
   * **第3章・第7章**：Cantor 制約（命題3.10）と Lawvere の対偶 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$（補題7.17）を保持したまま、累積的単価宇宙階層 $\mathcal{U}_i \rightarrowtail \mathcal{U}_{i+1}$ により概念概念 $\mathbf{C}_i := \mathcal{U}_i$・概念性 $\mathbf{EssCon}_i$（定義7.1・命題7.2）、批判概念 $k_i$ と階層整合的自己批判（定理7.5・7.7）、形式的閉包条件と正当性4類型・批判手続き（定義7.9–命題7.16）、および有限自己規定的図式の極限核 $k_{\mathrm{lim}}$ と $k_i$ の3者関係（定理7.19・7.20）を宇宙内部で定式化する。
   * **第8章・第9章・第10章**：幾何理論 $\mathbb{T}$ の分類トポス $\mathcal{E}[\mathbb{T}]$ とコホモロジー障害（アーベルバンド $H^2$ と非アーベル $\check{H}^1$：命題8.10）、単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ における有向ホム型 $\mathrm{hom}_A(x,y)$（第9章）、算術的理論の前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ の Pro-完備化 $\mathbf{Th}_\infty := \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ 上の反射的批判拡張関手（哲学関手）$\mathrm{Philo} = \mathbf{Pro}(\mathrm{Philo}_0)$ の終余代数 $(\mathrm{Verity} := \mathbb{T}_\infty, \omega_{\mathrm{Ver}})$（定理9.11）、および自己言及パラドックスと非決定性の 4 類型分離（定理10.4）。

**証明**：第0章定理0.2、第9章定義9.8、および第1章〜第11章の各命題・定理の証明の結合により従う。$\square$

---

### 表 12.1：全13章および付録の公理的構成と主定理の対応一覧

| 章 | 主題領域 | 依拠構造と主要機構 | 主な定理・命題 |
| :--- | :--- | :--- | :--- |
| **第0章** | 哲学的原理・5要件・基礎公理 | $P_1\text{–}P_3 \to C_1\text{–}C_5 \to$ 公理 0.1（$\mathbf{Con}_\infty, \{\mathcal{U}_i\}$） | 基本トポス構造・$0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$・内在的批判構造の導出（定理0.2）、規律 0.6–0.8、4帰結（命題0.10） |
| **第1章** | 概念の圏 $\mathbf{Con}_{\mathrm{geom}}$ の基礎 | $0$-切断層トポス：Giraud 公理、$\Omega$、$\mathbf{a} \dashv i$ | 規定射の単一定義とスライス／余スライス双対（命題1.4）、固定指示子調停（命題1.17） |
| **第2章** | ファイブレーションと双対性 | $\mathbf{Con}_{\mathrm{geom}}$：$\Sigma_f \dashv f^* \dashv \Pi_f$、Kan 拡張 | 双対結節点方程式（命題2.8）、解釈付き理論の3者分離（定義2.12）、多項式関手における $\kappa_{F_A} \notin \mathrm{Iso}$（命題2.15）、World–Verity 境界配置と相対4項ファイブレーション（命題2.17–2.19） |
| **第3章** | 類種的定義・述語化・本質 | $\mathbf{Con}_{\mathrm{geom}}$ と宇宙階層 $\{\mathcal{U}_i\}$：カリー化 | 離散接着グラフの閉路条件と $\pi_1(B_\infty) \neq 0$（命題3.3）、Cantor 制約と宇宙階層による階層的内部化（命題3.10, 定義3.11, 定理3.12）、概念構成の範疇体系・階層独立性・完全性・一意性（命題3.13, 定義3.14, 定理3.15–3.18） |
| **第4章** | 質と量の双対性と計量ゲージ | $\mathbf{Con}_{\mathrm{geom}}$ ＋ 局所ゲージ $\bar{\mathbb{R}}_+$ | 基底変換随伴 $\tau_{<\infty} \dashv i_{12} \dashv \tau_0$（命題4.2）、Isbell 共役 $\mathcal{O} \dashv \mathrm{Spec}$（命題4.4）、本質表現の関手的対応（命題4.8）、1ステップ更新コストゲージ $c_X(\mathbb{T})$（命題4.11） |
| **第5章** | 内部論理と排中律成立部分対象 | $\mathbf{Con}_{\mathrm{geom}}$：Kripke–Joyal 強制、位相 $j$ | 局所的古典化（命題5.7）、決定領域 $\mathrm{Dec}(\varphi)$ の非ブール性と否定不動点の大域的非存在（定理5.10）、双Heyting文脈における余Heyting否定 $\sim$ と境界 $\partial A$ の双対性（命題5.11） |
| **第6章** | 批判関手とスライス圏の代数 | $\mathbf{Con}_{\mathrm{geom}}$：$\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ | $\mathcal{K}_X^{\exists}$ の終対象非保存性 $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1$（定理6.2, 定理6.4）、文脈内対立の押し出し（Aufhebung）と前提露出の同型定理（定理6.6）、積コモナド余代数同値と指数モナド非同値（命題6.11）、関手的不動点同値性（命題6.13）、更新軌道非周期性（定理6.15） |
| **第7章** | 概念概念・批判概念 $k$・自己規定性 | 基礎公理：$\mathbf{Con}_\infty$ と単価宇宙階層 $\{\mathcal{U}_i\}$ | $\mathbf{C}_i, \mathbf{EssCon}_i$ の非退化実在と水平閉包性（命題7.2）、批判概念 $k_i$ と階層整合的自己批判（定理7.5, 7.7）、形式的閉包条件と正当性4類型・批判手続き（定義7.9–命題7.16）、極限核 $k_{\mathrm{lim}}$ と $k_i$ の3者関係・非実体性（定理7.19, 7.20, 系7.21）、宇宙内実在性と境界未達性の峻別（命題7.22） |
| **第8章** | 分類トポスと理論空間位相 | $\mathbf{Con}_{\mathrm{geom}}, \mathbf{Con}_\infty$：分類トポス $\mathcal{E}[\mathbb{T}]$、Gerbe | 普遍モデル引き戻し（定理8.5）、局所特殊化前順序と閉包 $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$（定理8.8）、コホモロジー障害（アーベルバンド $H^2$ と非アーベル $\check{H}^1$）と層化 $\mathbf{a}_j$ の非忠実性（命題8.10, 系8.11）、Pro/Ind 完備化境界対象（限界概念）とジェネリック拡大の区別（定義8.12・命題8.13） |
| **第9章** | 高次トポス・HoTT と終余代数 | 基礎公理：$\mathbf{Con}_\infty$、$\mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ | 単価宇宙と有向ホム型（命題9.7）、Pro-延長哲学関手 $\mathrm{Philo}$ の逆鎖極限保存と終余代数 $\mathrm{Verity} = \mathbb{T}_\infty$ の存在（補題9.10, 定理9.11）、余代数構造非存在・$\mathrm{Verity} \in \partial\mathbf{Th}$・構文と意味の非同型性（定理9.12, 命題9.14, 系9.15） |
| **第10章** | パラドックスの4類型分離と有効降下 | 基礎公理：$\mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ および $\mathbf{Th}_\infty$ | Liar・Russell–Girard・Tarski・直観主義的非決定性の4類型分離（定理10.4）、LP 内部理論化と包摂図式対応の静的2軸分離（命題10.5）、$\mathbf{Con}_\infty, \mathbf{Con}_{\mathrm{geom}}, \mathbf{Th}_\infty$ の標準モデル（命題10.6）、有効降下と Kan 拡張調停（定理10.8, 命題10.9） |
| **第11章** | 標準意味論と形式認識論 | $\mathbf{Con}_{\mathrm{geom}}$ ＋ 局所ゲージ（$\mathcal{S}_K, \mathcal{P}_1(W), \mathcal{G}$） | 標準意味論・MTT・高次型意味論の圏論的モデル化（定理11.1）、$\mathrm{Th} \dashv \mathrm{Mod}$ と AGM 改訂（定理11.4）、3点前層トポス $[\mathbf{3}, \mathbf{Set}]$ による Fitch 限界モデル（定理11.5）、$\mathrm{Lip}_{1, x_0}(W, \mathbb{R})$ 上の Kantorovich 双対（補題11.6）、Giry ベイズ更新（定理11.7）、発話内力の随伴極性（命題11.8）、学際領域における形式的必然と領域固有剰余の診断的分離（命題11.11・表11.2） |
| **第12章** | 結論：公理的総括と境界画定 | 基礎公理のメタ数学的総括 | 基礎公理からの演繹総括（定理12.1）、認識論的動態の3領域構造（定理12.2）、静性・動性の多重双対性と基底変換の相対性（命題12.3）、5つのメタ数学的不完全性・限界境界（定理12.4）、哲学の不可能性定理（系12.5） |
| **付録** | 公理的用語辞書 | — | 全概念・記号・関手の数学的定義と哲学的解釈（備考B参照先）の総合索引 |

---

<a id="toc-heading-78"></a>
## 12.2 基礎公理から演繹される概念探求の3領域構造定理

### 定理 12.2（概念探求と理論更新における3領域の幾何学的・代数的構造）
基礎公理（公理 0.1）のもとで、算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ とその Pro-完備化 $\mathbf{Th}_\infty = \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$（第9章定義9.8）、および第9章定理9.12の4仮定（原始再帰的公理化可能性、$\mathrm{HA}$ の包含、標準モデル健全性による無矛盾性、同一証明コード体系と $\Sigma^0_1$-完全性による可証性条件 D1〜D3 の充足）を置くとき、概念規定および理論更新の運動は以下の3領域の構造によって特徴づけられる：

1. **ミクロ／局所領域（スライス文脈内での条件付き比較可能性と大域的非 $T_1$ 性）**：
   固定された局所文脈 $X \in \mathrm{Ob}(\mathbf{Con}_{\mathrm{geom}})$ のもとでは、Kripke–Joyal 強制関係が誘導する開近傍基により理論空間上に反射律・推移律を満たす**局所特殊化前順序** $\mathbb{T}_1 \le_X \mathbb{T}_2$ が定まり、演繹関係に対して位相的閉包関係が成立する（第8章定理8.8）。これにより共通文脈 $X$ の内部では理論間の条件付き比較が可能である一方、大域的な解釈位相空間は $T_1$ 分離公理を満たさず（非Hausdorff）、文脈から独立した単一の大域的スカラー順序は存在しない。
2. **メゾ／水平領域（外延的批判関手 $\mathcal{K}_X^\exists$ の終対象非保存性による前提の相対化）**：
   任意の非自明な文脈 $X \not\cong 1_{\mathbf{Con}}$ に対し、外延的批判関手 $\mathcal{K}_X^\exists = \Sigma_{!_X}: \mathbf{Con}/X \to \mathbf{Con}$ はスライス圏の局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ を大域終対象 $1_{\mathbf{Con}}$ へ写さず、
   $$\mathcal{K}_X^\exists\left(1_{\mathbf{Con}/X}\right) \;=\; X \;\not\cong\; 1_{\mathbf{Con}}$$
   という非自明な落差を生じさせる（第6章定理6.2、定理6.4）。この終対象非保存性により、局所文脈内部で自明なトートロジー（$1_{\mathbf{Con}/X}$）として機能していた前提は、脱文脈化とともに大域圏における単なる1つの特殊対象 $X$ へと相対化される。
3. **マクロ／極限領域（宇宙内部の自己規定構造と外部終余代数 $\mathrm{Verity} \in \partial\mathbf{Th}$ の境界性）**：
   基礎公理の累積的単価宇宙階層 $\{\mathcal{U}_i\}$ の内部においては、形式的閉包・自己規定的対象 $(A, \Phi_A / \Psi_A)$、極限核 $k_{\mathrm{lim}} : \mathcal{U}_i$、および階層整合的批判作用族を伴う批判概念 $k_i : \mathcal{U}_{i+1}$ が構成的に存在する（第7章定理7.5・7.7・命題7.10・定理7.19）。これに対し、算術的理論の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ の Pro-完備化 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ における反射的批判拡張関手（哲学関手）$\mathrm{Philo} = \mathbf{Pro}(\mathrm{Philo}_0)$ の終余代数（極限理念的理論）
   $$\mathrm{Verity} \;:=\; \mathbb{T}_\infty \;=\; \varprojlim_{n < \omega} i_{\mathrm{Th}}\!\left(\mathrm{Philo}_0^n(1_{\mathrm{Th}})\right) \;\in\; \mathrm{Ob}(\mathbf{Th}_\infty)$$
   に対しては、いかなる有限拡張理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ からも $\mathrm{Philo}$-余代数構造射 $\mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ が存在せず（$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$）、かつ基礎圏 $\mathbf{Th}_\infty$ における同型も存在しない（$\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$、すなわち $\mathrm{Verity} \in \partial\mathbf{Th} := \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$：第9章定理9.11, 定理9.12）。

**証明**：(1) は第8章定理8.8および第11章命題11.2(1)による。(2) は第6章定理6.2・定理6.4による。(3) は第7章定理7.5・7.7・命題7.10・定理7.19・命題7.22 および第9章補題9.10・定理9.11・定理9.12による。$\square$

> **備考 12.2-A（数理的注意：各階層の乖離指標の区別）**
> 第9章命題9.14における1-圏レベルのモデル持ち上げファイバーの空性 $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$（非標準モデル $M_0 \models \mathbb{T} + \neg\mathrm{Con}(\mathbb{T})$ が $\mathrm{Philo}_0(\mathbb{T})$ へ持ち上がらないこと）、$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ における高次分類空間のホモトピーファイバーの非可縮性、および第4章命題4.11において局所 $\bar{\mathbb{R}}_+$-計量ゲージを付加した際に測定される1ステップ反省更新コスト $c_X(\mathbb{T}) > 0$ は、それぞれ異なる圏・追加構造（Pro-理論圏 $\mathbf{Th}_\infty$、高次トポス $\mathbf{Con}_\infty$、局所 $\bar{\mathbb{R}}_+$-豊穣ゲージ）における不完全性の表現であり、一方から他方が追加仮定なしに自動演繹されるものではない。

> **備考 12.2-B（絶対主義と相対主義の2項対立を整理する3階層構造）**
> 定理12.2（および第8章表8.1）に示したミクロ・メゾ・マクロの3階層構造は、哲学史上で議論されてきた「絶対主義（普遍的真理を直接所有できるとする立場）」と「懐疑的相対主義（絶対的真理に到達できない以上、理論間の合理的比較は成り立たないとする立場）」という2項対立に対し、一つの整理を与える。
> 本枠組みでは、マクロ領域において理念的真理 $\mathrm{Verity}$ が有限理論から到達不可能であり、大域的なモデル統合がコホモロジー障害に制約されるとしても、ミクロ領域での局所的な比較可能性は失われない。具体的な問題文脈 $(X, U)$ においては局所特殊化前順序による理論の比較が可能であり、メゾ領域では批判関手 $\mathcal{K}_X^{\exists}$ と哲学関手（自己反省拡張）$\mathrm{Philo}_0$ を通じて前提の未決定領域を明示しつつ、非周期的な軌道に沿って理論を更新できる。すなわち、「大域的到達の不可能性（マクロの限界）」、「局所的判断の比較可能性（ミクロの整合性）」、および「継続的な自己批判（メゾの更新）」が相補的に位置づけられる。あわせて備考12.2-Aが区別するように、Pro-理論圏におけるモデル持ち上げファイバーの空性 $\mathrm{Gap}_1(\mathbb{T}, M_0) = \varnothing$（第9章命題9.14）、高次トポス $\mathbf{Con}_\infty$ における分類空間のホモトピーファイバーの非可縮性、および局所 $\bar{\mathbb{R}}_+$-ゲージのもとでの 1 ステップ反省更新コスト $c_X(\mathbb{T}) > 0$（第4章命題4.11）は互いに独立した表現水準に属するため、「不完全性」や「未達性」を一義的な比喩へと一括しない切り分けが保たれる。

### 命題 12.3（静性・動性の多重双対性と基底変換の相対性）
基礎公理（公理 0.1：累積的単価宇宙階層 $\{\mathcal{U}_i\}$ を備えた非退化 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$）のもとで、概念構造における静的極（受容・同一性・極限・離散）と動的極（作用・差異・余極限・連続）の関係について、外部の領域理論や離散ステップによる時間的遅延を導入することなく、以下の 4 つの帰結が演繹される：

1. **規定プロファイル対の対等性と型分離（対象総体と作用空間の非同一視）**：
   任意の階層 $i \in \mathbb{N}$ の対象 $X : \mathcal{U}_i$ に対する概念性構造 $\mathrm{Str}_{\mathrm{Con}}(X)$ の条件 (St1) には、外延的規定プロファイル $y_X := \lambda Y.\,(Y \to X)$（静的受容極）と内包的規定プロファイル $z_X := \lambda Z.\,(X \to Z)$（動的作用極）が対等のペアとして同時に含まれる一方（第7章定義7.1）、Lawvere の対偶により $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$ が成立する（第7章補題7.17）。すなわち、対象総体と作用空間は単一の型へ還元されず、型を分離した双対ペアリングとして保持される。
2. **観測解像度（$0$-切断反射）と豊穣化基底変換の相対性**：
   $\mathbf{Con}_\infty$ において同一性型 $\mathrm{Id}_A(x, y)$ は変換パスと高次ホモトピーを内包する空間であり、離散的等号（静的点）として観測するか高次パス空間（差異の軌跡）として観測するかは、$0$-切断反射随伴 $\tau_{\le 0} \dashv i_0 : \mathbf{Con}_{\mathrm{geom}} \hookrightarrow \mathbf{Con}_\infty$ の適用という観測解像度の選択である（第9章定義9.1・命題9.2）。同様に、ブール基底 $\mathbf{2}$（離散的質）と Lawvere 計量基底 $\bar{\mathbb{R}}_+$（連続的差異勾配）の切り替えは、同一ネットワークに対する豊穣化基底変換の 2-随伴トリプル $(\tau_{<\infty})_* \dashv (i_{12})_* \dashv (\tau_0)_*$ として定式化される（第0章命題0.4・第4章命題4.2）。
3. **純粋双対の対称性と構造的・有限的対称性の破れ**：
   基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ および交差 Kan 拡張 $\mathrm{Lan} \dashv \mathrm{Ran}$ は一般の随伴・Kan 拡張の水準では双対対をなす一方、非可逆な更新・脱文脈化の構造は、以下の 3 つの構造的非対称性から生じる：
   * **(a) 終対象落差と随伴単位・余単位の非同型性**：非自明文脈 $X \not\cong 1_{\mathbf{Con}}$ における $\mathcal{K}_X^\exists(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ および $\eta \not\simeq \mathrm{id},\; \varepsilon \not\simeq \mathrm{id}$（第6章定理6.4）。
   * **(b) コモナド余代数同値とモナド代数非同値の非対称性**：$\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$ が常に成立するのに対し、一般の $X$ で $\mathbf{Con}^{\Box_X\text{-Alg}} \not\simeq \mathbf{Con}/X$ となること（第6章命題6.11）。
   * **(c) 有限提示構成と無限展開の非同型性**：多項式自己関手 $F_A$ の正準比較射 $\kappa_{F_A} : \mu F_A \rightarrowtail \nu F_A$ の非同型性（第2章命題2.15）および $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$（第9章定理9.12）。
4. **基底変換としての批判作用と任意の新基底の再相対化**：
   批判概念 $k_i : \mathcal{U}_{i+1}$ の定義条件 (Cr2) により、任意の批判作用 $F \in k_i$ は基底変換射 $u_X : X \to X'$ に沿う依存和 $\Sigma_{u_X}$ として因子化される（第7章定義7.4）。さらに、いかなる非自明な新文脈 $Y : \mathcal{U}_i$（$Y \not\simeq \mathbf{1}$）へ基底を変換しても、その局所終対象 $\mathbf{1}_{/Y} := (Y \xrightarrow{\mathrm{id}_Y} Y) : \mathbf{Ctx}_i$ に完全脱文脈化 $\mathcal{K}_i^\exists \in k_i$ を適用すると
   $$\mathcal{K}_i^\exists(\mathbf{1}_{/Y}) \;=\; (Y \xrightarrow{\,!_Y\,} \mathbf{1}) \;\not\simeq\; \mathbf{1}_{/\mathbf{1}}$$
   が成立する（また批判概念 $k_i$ 自身に対しても $\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が成立する：第7章定理7.5・定理7.7）。したがって、いかなる非自明対象 $Y$ も基底変換によって大域終対象 $\mathbf{1}$ に代わる文脈非依存の固定基底へ昇格させることはできない。

**証明**：
(1) は第7章定義7.1・補題7.17、(2) は第0章命題0.4・第4章命題4.2・第9章定義9.1・命題9.2、(3) は第2章命題2.15・第6章定理6.4・命題6.11・第9章定理9.12からそれぞれ直接従う。(4) については、$\mathcal{K}_i^\exists(\mathbf{1}_{/Y}) = (Y \xrightarrow{!_Y} \mathbf{1})$ の台対象が $Y$ であるのに対し $\mathbf{1}_{/\mathbf{1}} = (\mathbf{1} \xrightarrow{\mathrm{id}_{\mathbf{1}}} \mathbf{1})$ の台対象は $\mathbf{1}$ であるため、仮定 $Y \not\simeq \mathbf{1}$ より台対象の同値性が不成立となり $\mathcal{K}_i^\exists(\mathbf{1}_{/Y}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ が従う。$k_i$ 自身への適用は第7章定理7.7(2)による。$\square$

### 表 12.2：単一高次トポス $\mathbf{Con}_\infty$ における静性・動性の多重双対対照表

| 構造領域 | 静的極（受容・同一性・極限・離散） | 動的極（作用・差異・余極限・連続） | 媒介する普遍構造（不変量） |
| :--- | :--- | :--- | :--- |
| **型構造・双対ペアリング**（第7章） | 外延的規定プロファイル $y_X$ / 対象総体 $\mathbf{C}_i$ | 内包的規定プロファイル $z_X$ / 作用空間 $[\mathbf{C}_i, \mathbf{C}_i]$ | $\mathrm{Str}_{\mathrm{Con}}(X)$ の (St1)・型分離 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$（$V \leftrightarrow V^*$ に類比される型分離） |
| **文脈随伴・Kan 拡張**（第2・6章） | 依存積 $\Pi_f$ / 右 Kan 拡張 $\mathrm{Ran}$ / 内包的エンド $\int_D$ | 依存和 $\Sigma_f$ / 左 Kan 拡張 $\mathrm{Lan}$ / 外延的コエンド $\int^C$ | 基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$・双対結節点方程式 |
| **観測解像度・計量ゲージ**（第4・9章） | $0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$ / ブール基底 $\mathbf{2}$ | 高次パス空間 $\mathrm{Id}_A(x,y)$ / 計量基底 $\bar{\mathbb{R}}_+$ | $0$-切断反射 $\tau_{\le 0} \dashv i_0$・基底変換 2-随伴 $(\tau_{<\infty})_* \dashv (i_{12})_* \dashv (\tau_0)_*$ |
| **自己規定・批判構造**（第7章） | 極限核 $k_{\mathrm{lim}}$ / 対象化された批判概念 $k_i$ | 階層整合的批判作用族 $\mathbf{K}$ / 誘導要素 $\ulcorner \mathcal{K}_{\pi_\alpha}^+ \urcorner : k_i$ | 累積的単価宇宙階層 $\{\mathcal{U}_i\}$・評価作用 $\mathrm{act}_i$・ホモトピー余ファイバー $C_{\pi_\alpha}$ |

> **備考 12.3-A（数理的注意：外部時間ステップ・領域理論・ガード付き再帰を用いない構成）**
> 命題12.3 のすべての帰結は、Scott 領域（$\omega$-CPO・ボトム元）やガード付き再帰（離散時間ステップ $\omega^{\mathrm{op}}$・遅延モダリティ $\triangleright$）といった外部の動的計算モデルを導入せず、単一の単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 内部の双対・随伴・切断・宇宙階層のみから演繹される。これにより、自己批判や自己規定性の基礎づけに外部の時間的順序（動性）を暗黙に仮定する循環が回避されている。
>

> **備考 12.3-B（哲学的解釈：同一性と差異の双対的対応および基底変換の相対性）**
> 命題12.3 は、概念における同一性（静性）と差異（動性）を、どちらかが他方より存在論的に先立つ序列関係としてではなく、単一のトポス構造 $\mathbf{Con}_\infty$ における規定プロファイル対 $(y_X, z_X)$、観測解像度（$\tau_{\le 0}$ vs $\mathbf{Con}_\infty$）、豊穣化基底（$\mathbf{2}$ vs $\bar{\mathbb{R}}_+$）、および随伴極（$\Pi_f$ vs $\Sigma_f$）の両極として対等に整理する（ドゥルーズ［Deleuze 1968］等における差異の哲学の問題意識とは異なり、本枠組みは非表象的・前概念的な領域を扱うのではなく概念宇宙の双対構造としてこれらを定式化する）。この枠組みの内部では、ある基底 $X$ を別の基底 $Y$ へ置き換える操作は定義7.4(Cr2) の意味での基底変換であり、新基底の局所終対象 $\mathbf{1}_{/Y}$ も命題12.3(4) により批判作用 $\mathcal{K}_i^\exists$ によって再相対化される。不変に保たれるのは特定の基底の選択ではなく、任意の基底変換のもとでの随伴・双対・宇宙階層の構造である。

---

<a id="toc-heading-79"></a>
## 12.3 5つのメタ数学的不完全性・限界境界

### 定理 12.4（一般概念論における5つのメタ数学的不完全性・限界境界定理）
基礎公理（公理 0.1）に基づく本体系は、自身の内部構造およびメタ理論に関して以下の5つの構造的限界（決定不可能境界）を定理として内蔵する：

1. **基底サイト $(\mathcal{C}, J)$ および局所ゲージの選択に関するモデル相対性**：
   公理 0.1 は、与えられた小サイト $(\mathcal{C}, J)$ に対する空間値層高次トポス $\mathbf{Con}_\infty = \mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$（およびその $0$-切断 $\mathbf{Con}_{\mathrm{geom}}$）の一般的構造を決定するが、特定の経験領域や初期文脈 $X_0$ に対応する唯一の具体的なサイト $(\mathcal{C}_0, J_0)$ や、第4章・第11章の局所認識論ゲージ（距離 $d$、球体系 $\mathcal{S}_K$、事前確率 $P$）が何であるかを公理系自身から演繹することはできない。
2. **直観主義内部論理の非ブール性と決定領域の中間性（排中律の局所性）**：
   非ブール的な文脈 $X \not\cong 0$ においては、ある命題 $\varphi: X \to \Omega$ が存在してその排中律成立部分対象（決定領域）$\mathrm{Dec}(\varphi) := [\![\varphi \lor \neg\varphi]\!]$ が真の中間部分対象 $0_X < \mathrm{Dec}(\varphi) < 1_X$ となる（なお、排中律部分対象 $[\![\varphi \lor \neg\varphi]\!]$ 自体は任意の命題 $\varphi: X \to \Omega$ に対して稠密性 $\neg\neg[\![\varphi \lor \neg\varphi]\!] = 1_X$ かつ $[\![\varphi \lor \neg\varphi]\!] \neq 0_X$ を満たす：第5章定理5.10）。また、否定射 $\neg: \Omega \to \Omega$ の不動点命題 $p \Leftrightarrow \neg p$ に対しては $[\![p \leftrightarrow \neg p]\!] = 0_X$ となり、そのような大域要素 $p: 1 \to \Omega$ は非退化トポス内に存在し得ない（第5章定理5.10、第7章補題7.17、第10章定理10.1）。
3. **大域的モデル貼り合わせのコホモロジー障害（アーベルバンド $H^2$ 存在障害と非アーベル $\check{H}^1$ 非一意性）**：
   理論 $\mathbb{T}$ の局所モデル族が細分被覆 $\mathcal{U}' = \{U'_i \to X\}$ 上で整合的に与えられても、アーベル群層バンド $L$ に値をとる 2-コホモロジー障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ が消滅しない限り Gerbe $\mathcal{G}_{\mathbb{T}}$ の大域切断（大域統合モデル）は存在せず、$\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) = 0$ となって大域モデルが存在する場合でも $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$ が非自明である限り大域モデルは同型を除いて一意に定まらない（第8章命題8.10）。
4. **多項式自己関手における始代数と終余代数の正準比較射の非同型性（$\kappa_{F_A} \notin \mathrm{Iso}$；濃度条件のもとで $\mu F_A \not\cong \nu F_A$）**：
   第2章命題2.15(2)で定義された多項式自己関手 $F_A(X) := 1 \amalg (A \times X)$ において、対象 $A$ が少なくとも1つの大域要素 $a: 1 \to A$ を持つとき、有限リストの始代数 $\mu F_A$ と無限ストリームを含む終余代数 $\nu F_A$ の間の正準比較射 $\kappa_{F_A}: \mu F_A \rightarrowtail \nu F_A$ は単射であるが同型にはならない（$\kappa_{F_A} \notin \mathrm{Iso}(\mathbf{Con})$、また $\mathbf{Set}$ の濃度条件のもとで $\mu F_A \not\cong \nu F_A$）。
5. **Gödel 不完全性による余代数構造の非存在と累積的宇宙階層 $\{\mathcal{U}_i\}$ の外部性**：
   算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$ の任意の有限拡張理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}})$ は自身の無矛盾性 $\mathrm{Con}(\mathbb{T})$ を証明できないため $\mathrm{Philo}_0$-余代数構造射 $\mathbb{T} \to \mathrm{Philo}_0(\mathbb{T})$ を持たず、Pro-圏 $\mathbf{Th}_\infty$ の終余代数 $\mathrm{Verity} = \mathbb{T}_\infty$ とは同型にならない（$\mathrm{Verity} \in \partial\mathbf{Th}$：第9章定理9.12）。さらに基礎公理の高次トポス $\mathbf{Con}_\infty$ が Girard パラドックスを回避して無矛盾であるためには任意の $i \in \mathbb{N}$ で $\mathcal{U}_i : \mathcal{U}_i$ を禁じる累積的宇宙階層 $\mathcal{U}_0 \rightarrowtail \mathcal{U}_1 \rightarrowtail \cdots$ が不可欠であり、累積階層全体の余極限 $\varinjlim_{i < \omega} \mathcal{U}_i$（注：可算極限基数 $\sup_{i<\omega}\kappa_i^{\mathrm{univ}}$ は特異基数ゆえそれ自体は単価宇宙をなさない）や任意の上位強到達不能基数 $\varepsilon > \sup_{i<\omega}\kappa_i^{\mathrm{univ}}$（$\varepsilon < \lambda$、あるいはさらなる上位外部宇宙 $\mathbb{V}_{\lambda'}$ 内）に対応する単価宇宙 $\mathcal{U}_\varepsilon$ を再び単価宇宙内部に収容するには、常にさらなる上位の強到達不能基数と外部宇宙を要請せざるを得ない（第9章・第10章定理10.4・命題10.6）。

**証明**：(1) は互いに同値でない複数の小サイト $(\mathcal{C}, J)$ 上の空間値層 $(\infty, 1)$-トポス $\mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ が基礎公理（公理 0.1）のモデルとなることから従う。(2) は第5章定理5.10および第7章補題7.17、(3) は第8章命題8.10、(4) は第2章命題2.15、(5) は第9章定理9.12および第10章定理10.4による。$\square$

> **備考 12.4-A（数理的注意：理念的真理への未達性を定める水平・垂直の2静的軸と3つの閾値）**
> 単一高次トポス $\mathbf{Con}_\infty$ を基礎とする本体系では、外部の計算的時間ステップやガード付き再帰（$\triangleright$）を導入することなく、理念的真理への未達性が以下の**静的な2軸**（および3つの構造的閾値）によって生じる：
> 1. **水平の境界軸（Tarski型：Pro-理論圏の無限遠境界）**：
>    * **第1の閾値（有限提示性）**：有限記号列による帰納的構成（始代数 $\mu F_A$）と無限展開（終余代数 $\nu F_A$）の正準比較射が非同型である（$\kappa_{F_A} \notin \mathrm{Iso}$：定理12.4(4)）。
>    * **第2の閾値（算術的表現力と余代数射非存在）**：$\mathrm{HA}$ を含む無矛盾な有限拡張理論 $\mathbb{T} \in \mathbf{Th}_{\mathrm{arith}}$ では Gödel の第2不完全性定理により $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$ となり、終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ との間に同型射が存在しない（定理12.4(5)）。宇宙内部の自己規定構造に到達しても、Pro-境界極限 $\mathrm{Verity}$ との断絶は埋まらない。
> 2. **垂直の階層軸（Russell–Girard型：累積的単価宇宙階層の開放性）**：
>    * **第3の閾値（総体の対象化と宇宙階層上昇）**：第 $i$ 階層の総体 $\mathbf{C}_i := \mathcal{U}_i$ や批判概念 $k_i$ を対象化すると上位宇宙 $\mathcal{U}_{i+1}$ に配置され、自己批判には必ず上位の批判作用 $\mathcal{K}_{i+1}^\exists$ が要請される（第7章定理7.5）。強到達不能基数 $\varepsilon$ 等により極限宇宙 $\mathcal{U}_\varepsilon$ を構成しても、Girard のパラドックスにより $\mathcal{U}_\varepsilon : \mathcal{U}_\varepsilon$ は禁じられ、常にさらなる上位宇宙 $\mathcal{U}_{\varepsilon'}$ を外部に要請し続ける（第10章定理10.4・命題10.6）。
> 3. **高次トポス固有のホモトピー的還元不能性（補足境界）**：
>    定理12.4(4)(5)の代数的・構文的不完全性とは独立に、$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 自体にも有限次元・外延データからの還元不能性が内在する。すなわち、(i) 垂直方向では公理 0.1 のみからハイパー完備性は演繹されず、すべての有限次元切断 $\tau_{\le n}(g)$ の同値（$\infty$-連結性）から元の射 $g$ の同値が従うにはハイパー完備性という追加条件を要する（第9章備考9.3-A(2)）。(ii) 水平方向では、非自明な基本群 $\pi_1(\Gamma_X(D_n))$ を持つ基点付き塔のホモトピー極限において、Milnor 完全列の $\varprojlim^1_n \pi_1(\Gamma_X(D_n))$ 障害により、極限の連結成分が $0$-切断の集合論的極限 $\varprojlim_n \pi_0(\Gamma_X(D_n))$ に還元されない場合がある（第8章命題8.14(4)；これは前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ 上の $\mathrm{Verity}$ 未達性とは別個の障害である）。
>

> **備考 12.4-B（哲学的解釈：時間的遅延に依らない構造的な開放性）**
> 備考12.4-A が示す2軸構造のもとでは、理念的真理への未達性は「認識が時間的に 1 ステップ遅れるから届かない」という時間的遅延ではなく、「思考が自らの前提を批判的に対象化するたびに、その対象化を支える地平（垂直の宇宙階層と水平の Pro-境界）が構造的に外側へ開かれ続けるために到達しない」という静的・構造的な開放性として理解される。この水平・垂直の 2 軸の開放性が、有限な理論体系の非完結性を支える数理的構造に対応している。
>
> **備考 12.4-C（方法論的帰結：形式的帰結［概念現象］と領域固有の剰余の区別）**
> 定理12.4(1)（基底サイト $(\mathcal{C}, J)$ および局所ゲージのモデル相対性）と定理12.4(2)–(5)（構造的不完全性境界）の結合は、一般概念論（GTC）の応用における方法論的限界を画定する。すなわち本体系は、あらゆる個別科学・経験領域の内容を演繹する理論ではなく、任意の理論的言説から「基礎公理（公理0.1）から演繹される形式的不変量（概念現象）」を抽出し、基礎公理からは演繹されない「領域固有の実質的・経験的剰余」を分離するための数学的表現論として機能する：
> 1. **基底サイトと前提の選択**：所与のサイト $(\mathcal{C}, J)$ と文脈 $X$ のもとでスライス論理・内包外延双対・脱文脈化力学が成立することは形式的帰結であるが、特定の経験領域に対してどの基底サイト $(\mathcal{C}_0, J_0)$ と前提 $X$ を採用するかは領域固有の実質的選択である（定理12.4(1)）。
> 2. **境界の非決定性と局所計量ゲージ**：非ブール的トポスにおいて未決定部分対象（$\mathrm{Dec}(\varphi) < 1_X$）が残ること、および $\bar{\mathbb{R}}_+$-ゲージの付加により距離勾配が定まることは概念一般の構造であるが、具体的な特徴量・距離測度・事前確率の選択は個別分野の経験的・技術的課題である（定理12.4(1)–(2)）。
> 3. **限界概念と再文脈化の方向**：有限提示構成（始代数・内部対象）と完備化境界（終余代数・$\partial\mathcal{S}_0$）の間に非可縮な間隙が残ること、および局所内部対象化（$F_X$）と脱文脈化（$\mathcal{K}_X^{\exists}$）の往復が生じることは構造的帰結であるが、その間隙を前にどの高次文脈 $Y$ へ再文脈化（$\mathcal{R}_{X \to Y}$）するかは各分野の実質的判断に属する（定理12.4(4)–(5)・第8章命題8.13）。
>
> この区別により、概念操作一般の形式的帰結（定義の境界揺らぎや有限対象化の限界）を特定対象に固有の性質と取り違える混同を避け、各個別分野が検証すべき実質的問いを明確化できる。
>
> **備考 12.4-D（体系の位置づけ：カノン［補論］としての一般概念論とエミール・ラスクの「論理学の哲学」との構造的対応）**
> 備考 12.4-C の区別は、本体系（『一般概念論』）と哲学本論との役割分担、および哲学史上の参照関係を明確にする：
> 1. **本論と補論（カノン）の役割分担**：純粋な現事実性（*Faktizität*：存在そのものの地平への引き込み）、前提を問い直す批判の原理的規範（$P_3$）、および個別領域の経験的・実践的選択は本論が引き受ける。これに対し『一般概念論』は、本論の諸範疇を数理的形式体系の圏へ写像する表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ として、本論が措定した規範的実践が概念構造の内部で従うべき形式的規準（カノン）を与える補論であり、文脈的事実性（*Tatsächlichkeit*：$X, T_X, 1_{\mathcal{E}_X}$）と志向性（$\Box_X, \partial\mathcal{S}_{X,0}$）の随伴・極性双対（第6章命題6.12）として演繹可能な一般概念現象を個別議論から分離する枠組みとして機能する。
> 2. **エミール・ラスク（Lask 1911, 1912）との構造的対応**：本体系の設計思想——超越論的主観性（意識）を脱中心化し、論理的形式（妥当構造）と非論理的質料の絡み合いとして意味の領野を捉え、さらに形式そのものを対象とする「範疇の範疇論」を構想した姿勢——はエミール・ラスクの『哲学の論理学』および『判断論』と構造的に対応する。具体的には、(i) 非論理的質料（*Urmaterial*）は体系外部の無規定起点 $W = \mathbf{1}_{\mathrm{Cat}}$（第2章定義2.16）として保存され、(ii) 範疇的形式と意味の領野（*Ineinander*）は規定射・スライス圏 $\mathbf{Con}/X$ および解釈関手 $M$ に、(iii) 範疇の範疇論は累積的単価宇宙階層上のメタ概念化（$\mathbf{C}_i, \mathbf{EssCon}_i, k_i$：第7章）に対応する。さらに、ラスクが未完に残した「ある段階で形式であったものが次の反省で質料へと反転する無限後退のアポリア」に対し、本体系は外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性による形式の相対化（$\mathcal{K}_X^{\exists}(1_{\mathcal{E}_X}) = X \not\cong 1_{\mathbf{Con}}$：第6章命題6.12(3)）と、完備化境界 $\partial\mathcal{S}_0 / \mathrm{Verity} \in \partial\mathbf{Th}$（第8章命題8.14・第9章定理9.12）および累積的単価宇宙階層（第7章・第10章）による無矛盾な閉包として一つの数学的定式化を与えている。

### 系 12.5（哲学の不可能性定理：無批判的絶対基盤および有限的極限完結を同時に満たす基礎づけ主義的完結体系の非存在）
基礎公理（公理 0.1）および独立に構成される算術的理論の Pro-完備化 $\mathbf{Th}_\infty = \mathbf{Pro}_{\mathbb{V}_{\kappa_{\mathrm{site}}}}(\mathbf{Th}_{\mathrm{arith}})$（第9章定義 9.8・定理 9.12 の 4 仮定）のもとで、無制限の前提相対化と極限理念への到達を同時に満たす完結的体系は、それぞれの前提に対応する以下の 3 水準のいずれにおいても存在しない：

1. **トポス・宇宙階層における無批判基底の非存在（公理 0.1 による立脚の不可能性）**：
   $\mathbf{Con}_\infty$ において、任意の非自明基底 $X : \mathcal{U}_i$（$X \not\simeq \mathbf{1}$）、有限自己規定的図式の極限核 $k_{\mathrm{lim}} : \mathcal{U}_i$（$k_{\mathrm{lim}} \not\simeq \mathbf{1}$）、および対象化された批判概念 $k_i : \mathcal{U}_{i+1}$（定理 7.5 より $k_i \not\simeq \mathbf{1}$）のいずれに対しても、完全脱文脈化写像 $\mathcal{K}_i^\exists, \mathcal{K}_{i+1}^\exists$ は局所終対象を保存しない：
   $$\mathcal{K}_i^\exists(\mathbf{1}_{/X}) \;\not\simeq\; \mathbf{1}_{/\mathbf{1}}, \qquad \mathcal{K}_i^\exists(\mathbf{1}_{/k_{\mathrm{lim}}}) \;\not\simeq\; \mathbf{1}_{/\mathbf{1}}, \qquad \mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \;\not\simeq\; \mathbf{1}_{/\mathbf{1}}$$
   さらに、累積的単価宇宙階層 $\{\mathcal{U}_i\}_{i \in \mathbb{N}}$ において $\mathcal{U}_i : \mathcal{U}_i$ は Girard パラドックスにより無矛盾に成立せず、全階層を単一の単価宇宙内部に閉包する対象は存在しない。
2. **Pro-理論圏における有限的極限完結の非存在（定義 9.8・定理 9.12 による到達の不可能性）**：
   $\mathbf{Th}_{\mathrm{arith}}$ の任意の有限拡張提示算術的理論 $\mathbb{T} = (\mathrm{HA}, A_{\mathbb{T}})$ に対し、1段階哲学関手 $\mathrm{Philo}_0$ の余代数構造射および終余代数 $\mathrm{Verity} := \mathbb{T}_\infty \in \partial\mathbf{Th}$ との同型射はともに空である：
   $$\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}\!\left(\mathbb{T}, \, \mathrm{Philo}_0(\mathbb{T})\right) \;=\; \varnothing, \qquad \mathrm{Iso}_{\mathbf{Th}_\infty}\!\left(i_{\mathrm{Th}}(\mathbb{T}), \, \mathrm{Verity}\right) \;=\; \varnothing$$
   また、単価宇宙 $\mathcal{U}_1$ への忠実な内部化を仮定する条件付き帰結のもとでは $\mathrm{Id}_{\mathcal{U}_1}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) \simeq \mathbf{0}$ が成立する（第9章系 9.13）。
3. **起点と極限の無媒介架橋の非存在（両圏の境界分離による帰結）**：
   公理 0.1 の $0$-切断層側の内部終圏 $W := \mathbf{1}_{\mathrm{Cat}} \in \mathrm{Ob}(\mathrm{IntCat}(\mathbf{Con}_{\mathrm{geom}}))$ と Pro-境界対象 $\mathrm{Verity} \in \partial\mathbf{Th}$ は所属圏および圏論的次元が異なるため両者を直接結ぶ正準随伴関手対は存在せず、また $W$ は終対象であって始対象ではないため（非退化性 $0_{\mathbf{Con}} \not\cong 1_{\mathbf{Con}}$ より空内部圏 $\mathbf{0}_{\mathrm{Cat}}$ への射が存在しない）、$W$ から単一の有限理論や $\mathrm{Verity}$ への一意な導出は強制されない。

**証明**：(1) は第6章定理 6.4、第7章定理 7.5・定理 7.7・定理 7.20、第10章定理 10.4(2)、および命題 12.3(4) による。(2) は第9章定理 9.11・定理 9.12・系 9.13 および定理 12.4(5) による。(3) は第2章命題 2.17 および命題 2.18 による。$\square$

> **備考 12.5-A（数理的注意：3 水準の型分離・一般射空間の非空性・適用範囲の限定）**
> 1. **3 水準の型・圏分離**：系 12.5 の (1) は $\mathbf{Con}_\infty$ の累積的単価宇宙階層、(2) は外部の $\mathbb{V}_{\kappa_{\mathrm{site}}}$-小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$ とその Pro-完備化 $\mathbf{Th}_\infty$、(3) は $\mathrm{IntCat}(\mathbf{Con}_{\mathrm{geom}})$ と $\mathbf{Th}_\infty$ の境界構造に関する命題であり、これら 3 者を単一の型空間へ混同せず区別して扱う必要がある。
> 2. **一般射集合 $\mathrm{Hom}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity})$ の非空性**：(2) において空となるのは余代数構造射 $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T}))$ および同型射 $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity})$ であり、一般の射集合 $\mathrm{Hom}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity})$ 自体は必ずしも空ではない。実際、標準モデル $\mathbb{N}$ で真でありすべての $n < \omega$ に対して $\mathrm{Con}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ を演繹する有限追加公理 $\psi$（例えば $\Sigma^0_1$ 真理述語を用いて単一文として有限公理化された $\mathrm{HA}$ の $\Sigma^0_1$-一様反射原理）を持つ理論 $\mathbb{T} = (\mathrm{HA}, \{\psi\}) \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ に対しては、各 $n$ で $\mathbb{T} \vdash \mathrm{Philo}_0^n(1_{\mathrm{Th}})$ となるため $\mathrm{Hom}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \{*\} \neq \varnothing$ が成立する（ただしこの場合も $\mathbb{T} \not\vdash \mathrm{Con}(\mathbb{T})$ ゆえ $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$ は保たれる）。同様に、任意の出発理論 $\mathbb{T}$ からの反復極限 $\varprojlim_{n<\omega} i_{\mathrm{Th}}(\mathrm{Philo}_0^n(\mathbb{T}))$ は、$\mathbb{T}$ が $\mathrm{Verity}$ から導出できない公理を含む限り $\mathrm{Verity}$ への忘却射を持つものの同型にはならない。
> 3. **適用範囲の限定**：系 12.5 が示すのは、基礎公理（公理 0.1）と $\mathbf{Th}_{\mathrm{arith}}$ の 4 仮定のもとでの形式的不可能性（無批判基底・有限的極限完結・無媒介架橋の非存在）であり、個別文脈 $X$ 内での局所的整合性や有限ステップでの理論更新（定理 12.2(1)(2)）を否定するものではない。
>

> **備考 12.5-B（哲学的解釈：哲学性の貫徹による自己不可能性・「無哲学」への接続・「哲学」の 7 用法の階層整理およびミュンヒハウゼンのトリレンマとの対応）**
> 系 12.5（哲学の不可能性定理）は、第 2 章・第 6 章・第 7 章・第 9 章・第 10 章で個別に導かれた否定結果を、表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ の像側における一つの限界確定として束ねるものである。本論 $\mathbf{Phl}$ との対応において、この系は以下の 5 点の哲学的含意を持つ。
> 1. **哲学性の貫徹による自己不可能性と「無哲学（aphilosophy）」への接続**：個別諸学が特定文脈 $X$ 内部の局所的・条件付き正当化（$\to_X$）に留まるのに対し、哲学は終余代数 $\mathrm{Verity}$ の普遍的一意性への志向のもとで大域的妥当性と無制限の自己批判（原理 $P_3$）を自らに課す（第 7 章備考 7.16-B(2)）。しかし系 12.5 が示す 3 水準の不可能性——いかなる基底や類型 4 の自己規定的概念・批判概念 $k_i$ も無批判の絶対基盤として固定できず、いかなる有限理論も $\mathrm{Verity} \in \partial\mathbf{Th}$ に到達・完結できず、起点 $W = \mathbf{1}_{\mathrm{Cat}}$ からの無媒介な導出も存在しないこと——により、哲学がその哲学性を堅持する限り、有限の理論・立脚空間における哲学的完結は成立しない。補論（カノン）としての一般概念論は、この形式的不可能性を証明して自らの射程を制限し、あらゆる哲学的規定が成立していない境界の彼方（概念化以前の起点 $W$ および Pro-境界の外部）において、本論固有の領野としての**「無哲学（aphilosophy）」**が開示される通路を指し示すにとどまる（無哲学そのものの実質的展開は表現論の射程外であり、本論 $\mathbf{Phl}$ の主題に属する）。
> 2. **相対主義のパラドックスとの相違**：この自己不可能性は、普遍性を放棄した主張が単一平面上の自己適用で破綻する「相対主義のパラドックス」とは構造的に異なる（第 10 章備考 10.4-B）。それは一意な極限理念 $\mathrm{Verity}$ への志向と累積的宇宙階層上昇・Pro-境界分離を貫いた帰結として、体系の無矛盾性を損なわずに確定される限界である。
> 3. **「哲学」の語が担う 7 つの用法と現行体系の対応整理**：議論の諸段階で多義的に現れる「哲学」の語は、本体系の階層構造に照らして以下の 7 用法に区別・対応づけられる：
>    * **用法 1（批判的更新運動）**：1段階および Pro-延長の哲学関手 $\mathrm{Philo}_0 / \mathrm{Philo}$（第 9 章定義 9.9・補題 9.10；局所評価への射影が更新コスト $c_X(\mathbb{T}) > 0$：第 4 章命題 4.11）。
>    * **用法 2（対象化された概念構造）**：宇宙階層内の批判概念 $k_i : \mathcal{U}_{i+1}$（第 7 章定義 7.4・定理 7.5；哲学的対応としての哲学概念 $\mathbf{Ph}_i$ は備考 7.16-B において類型 4 の自己批判的構造として位置づけられる）。
>    * **用法 3（世界についての個別理論・真理表現）**：個別の有限提示理論 $\mathbb{T} \in \mathrm{Ob}(\mathbf{Th}_{\mathrm{arith}})$ および局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$（第 2 章・第 8 章・第 9 章）。
>    * **用法 4（自己規定的対象の統合極限核）**：有限自己規定的図式の極限核 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha : \mathcal{U}_i$（第 7 章定義 7.18・定理 7.19）。
>    * **用法 5（遂行的規範・志向性［哲学性］）**：本論の原理 $P_3$（あらゆる前提・理論の批判可能性）および極限理念 $\mathrm{Verity}$ への大域的志向（第 0 章第 0.1 節・備考 7.16-B）。
>    * **用法 6（本論・学問的実質全体）**：表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ の定義域である哲学論の圏 $\mathbf{Phl}$（第 0 章第 0.1 節・備考 0.2-B・備考 12.4-D）。
>    * **用法 7（自己不可能性を確定し無哲学へ接続する極限運動）**：系 12.5（哲学の不可能性定理）によって表現論的に裏書きされる自己超克の運動。
> 4. **ミュンヒハウゼンのトリレンマ（基礎づけの三難問）への位置づけ**：古典認識論において「無前提かつ完結した究極的基礎づけ」を要求すると、根拠づけの連鎖は①独断的停止・②循環論法・③無限後退のいずれかに直面する。系 12.5 はこの三難問を「突破・解消」するものではなく、むしろ**究極的基礎づけが成立しないこと自体を形式的に裏書する**帰結として、究極的基礎づけの要求を放棄した上での条件付き正当化と批判的更新の区別を以下のように整理する：
>    * **究極的基礎づけの不可能性（①の絶対化否定と②の限定された排除）**：いかなる非自明な文脈 $X \not\simeq \mathbf{1}$ も外延的批判関手 $\mathcal{K}_i^\exists$ によって $\mathcal{K}_i^\exists(\mathbf{1}_{/X}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ へと相対化されるため、それ以上問えない無批判な絶対基盤（①独断的停止の絶対化）は認められない（系 12.5(1)・第5章定理 5.8・第6章定理 6.4）。また、一般の文脈内では相互含意 $A \rightleftarrows_X B$ 自体は排除されないものの、算術的理論の無矛盾性による拡張連鎖 $\mathrm{Philo}_0$ においては、Gödel の第2不完全性定理により余代数構造射 $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$（第9章定理 9.12(1)）および更新軌道の非周期性（第6章定理 6.15）が成り立ち、かつ累積的宇宙階層においても $\mathcal{U}_i : \mathcal{U}_i$ は無矛盾に成立しない（第10章定理 10.4(2)）ため、これらの操作に関しては自己や既出の下位段階へ戻る基礎づけの循環（②）は生じない。
>    * **未達性の受容と条件付き正当化・批判的更新の形式分離（③の位置づけ）**：有限理論から $\mathrm{Verity} \in \partial\mathbf{Th}$ への到達が不可能である以上（定理 9.12(2)）、無条件の正当化という意味での未完結性（③に類比される極限への未達性）は残存する。これに対し本体系は、(a) 個別文脈 $X$ の内部（スライス圏 $\mathbf{Con}/X$）で、前提 $X$ を絶対基盤としてではなく**いつでも $\mathcal{K}_X^\exists$ によって批判・書き換え可能な「暫定的基底」**（局所終対象 $\mathbf{1}_{/X}$）として引き受けた上で成立する**条件付きの推論的正当化**（$A \to_X B$：第2章定義 2.6）と、(b) 前提や無矛盾性を問い直し続ける**大域的反省の拡張列**（$\mathrm{Philo}_0$ の反復と統制的極限 $\mathrm{Verity} \in \partial\mathbf{Th}$：第9章定理 9.11–9.12）とを型・圏の上で明示的に分離する（これは究極的基礎づけの放棄と批判的吟味への転換を説くハンス・アルバートの可謬主義的立場と問題意識を共有しつつ、その二層構造を形式的に書き分ける試みに相当する）。
> 5. **単一「完全言語」の不可能性と翻訳実践としての表現論（エーコとの共鳴）**：ウンベルト・エーコが『完全言語の探求』（Eco 1993）において示した「事物の本質を過不足なく表現する単一の普遍的完全言語の不可能性と、複数言語間を往復する『翻訳』の実践への転回」は、系 12.5 の 2 つの帰結——脱文脈化 $\mathcal{K}_X^\exists$ を免れる無批判な原初基底の非存在（系 12.5(1)・第 6 章定理 6.4）および有限提示理論と極限理念 $\mathrm{Verity} \in \partial\mathbf{Th}$ の非同型性（系 12.5(2)・第 9 章定理 9.12）——と正確に呼応する。実際、表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$ それ自体が忠実であっても充満でも本質的全射でもない（第 0 章備考 0.2-B）と自己限定されており、単一の完全言語を僭称しない。単一完全言語が存在しないもとでの「翻訳」は、単一トポス内では脱文脈化 $\mathcal{K}_{X_1}^\exists$ と再文脈化 $F_{X_2}$ の往復（$\mathcal{R}_{X_1 \to X_2} = F_{X_2} \circ \mathcal{K}_{X_1}^\exists$：第 6 章命題 6.12(3)）、異なる理論枠組み間では分類トポス間の幾何学的射 $f^* \dashv f_*$（第 8 章命題 8.6・備考 8.6-B）として定式化され、往復に伴う非可換性・余剰（単位・余単位の非同型性：第 6 章定理 6.7(3)・第 8 章備考 8.6-B(2)）を欠陥として隠蔽せず新たな概念更新の契機として保持する開かれた実践として位置づけられる。

---

<a id="toc-heading-80"></a>
## 12.4 全13章および付録の演繹的依存関係グラフと今後の統合研究課題（Open Problems）

### 図 12.1：3原理・5要件・基礎公理から全13章・付録への演繹的依存関係グラフ

（※第0章図0.1と同一の演繹グラフであり、循環を含まない依存構造を示している。）

```mermaid
graph TD
    P["哲学的3原理 (P1-P3)<br/>P1: 単純性 / P2: 被規定性 / P3: 批判可能性"]
    C["表現論の5独立要件 (C1-C5)<br/>C1: 有向被規定と双対 / C2: 文脈と脱文脈化随伴 / C3: 自己対象化 / C4: 高次差異 / C5: 非完結性"]
    A["第0章：基礎公理（公理 0.1）<br/>累積的単価宇宙階層 {U_i} を備えた非退化 (∞, 1)-トポス Con_∞<br/>（導出：0-切断層トポス Con_geom ≃ τ_≤0 Con_∞、基本随伴トリプル）"]

    Ch1["第1章：外延的層トポス Con_geom<br/>(Giraud公理 / 規定射 / 層化 a ⊣ i / 固定指示子)"]
    Ch2["第2章：ファイブレーションと内包・外延双対<br/>(Σ_f ⊣ f* ⊣ Π_f / 双対結節点方程式 / κ_{F_A} ∉ Iso)"]
    Ch3["第3章：類種的定義・述語化・本質とCantor制約<br/>(カリー化 / is-has双対 / 宇宙階層による内部化 / 概念生成4軸)"]
    
    Ch4["第4章：質と量の双対性 (+ 局所ゲージ R_+)<br/>(|-| ⊣ N / τ_<∞ ⊣ i_12 ⊣ τ_0 / Isbell双対 / 更新コストゲージ c_X)"]
    Ch5["第5章：内部論理・Kripke-Joyal意味論と排中律成立部分対象<br/>(Lawvere-Tierney位相 j / 決定領域 Dec(φ) と非ブール性)"]
    Ch6["第6章：批判関手とスライス圏の代数<br/>(K_X^∃ ⊣ F_X ⊣ K_X^∀ / 終対象非保存 / T_X-余代数同値)"]
    
    Ch7["第7章：概念概念・批判概念 k・自己規定性<br/>(C_i, EssCon_i / 批判概念 k_i と階層整合的自己批判 / 形式的閉包・正当性4類型 / 極限核 k_lim / 宇宙内実在性と境界未達性の峻別)"]
    Ch8["第8章：分類トポス E[T] と幾何論理<br/>(普遍モデル U_T / 局所世界表現 / 非アーベル障害 H^2, H^1)"]
    
    Ch9["第9章：単価高次トポス Con_∞ と哲学関手 Philo<br/>(0-切断 τ_≤0 / Rezk有向ホム型 / 終余代数 Verity = T_∞ ∈ ∂Th)"]
    Ch10["第10章：パラドックスの4類型分離と有効降下<br/>(Liar / Russell-Girard / Tarski / 直観主義的非決定性 / 標準モデル)"]
    Ch11["第11章：圏論的意味論と形式認識論の圏論的再定式化 (+ 局所ゲージ)<br/>(AGM・DEL・Kantorovich価値双対・Giryモナドベイズ更新)"]
    
    Ch12["第12章：公理的総括と5つの不完全性境界の画定"]
    Ch13["付録：一般概念論（GTC）公理的用語辞書"]
    Th["独立枝：算術的理論圏 Th_arith と Philo_0<br/>(第0章定義 0.9 / 第9章定義 9.8–定理 9.12)"]

    P --> C
    C --> A
    A --> Ch1
    A --> Ch7
    A --> Ch9
    A --> Th
    Ch1 --> Ch2
    Ch1 --> Ch3
    Ch2 --> Ch3
    Ch2 --> Ch4
    Ch3 --> Ch4
    Th --> Ch4
    Ch2 --> Ch5
    Ch2 --> Ch6
    Th --> Ch6
    Ch3 --> Ch7
    Ch5 --> Ch7
    Ch6 --> Ch7
    Ch2 --> Ch8
    Ch5 --> Ch8
    Th --> Ch8
    Ch4 --> Ch9
    Ch6 --> Ch9
    Ch7 --> Ch9
    Ch8 --> Ch9
    Th --> Ch9
    Ch5 --> Ch10
    Ch7 --> Ch10
    Ch9 --> Ch10
    Ch4 --> Ch11
    Ch5 --> Ch11
    Ch6 --> Ch11
    Ch7 --> Ch11
    Ch8 --> Ch11
    Ch9 --> Ch12
    Ch10 --> Ch12
    Ch11 --> Ch12
    Ch12 --> Ch13
```

### 12.5 証明範囲の総括と今後の5つの数理研究課題（Open Problems）
本論文で示した定理群は、基礎公理（公理 0.1）のもとで単価高次トポス $\mathbf{Con}_\infty$、その $0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$、および算術的理論圏 $\mathbf{Th}_{\mathrm{arith}}$ とその Pro-完備化 $\mathbf{Th}_\infty$ ならびに明示された局所ゲージ仮定のもとで証明された結果である。これらの成果を基盤として、今後探究されるべき5つの未解決研究課題（Open Problems）を以下に整理する：

1. **局所ゲージ構造を含む単一高次トポス内統合モデルの構築**：
   基礎公理の単一モデル $\mathbf{Con}_\infty = \mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ に対して、第4章の計量ゲージ $\bar{\mathbb{R}}_+$、第11章の Grove 球体系・Giry モナド測度構造、および第9章の単体的 Rezk 構造を単一の高次形式体系内部で同時充足する統合モデルを明示的に構築すること。
2. **形式的閉包・自己規定的対象および批判概念 $k_i$ の一般分類理論**：
   第7章で定式化した形式的閉包・自己規定的対象 $(A, \Phi_A / \Psi_A)$（および規定射程4類型）、極限核 $k_{\mathrm{lim}}$、ならびに批判概念 $k_i$ のホモトピー型と高次自己同型群の構造を、一般的な左完全モダリティ族および単価宇宙階層 $\{\mathcal{U}_i\}$ のもとで体系的に分類すること。
3. **非アーベル高次コホモロジー障害類 $H^2(X, L)$ の具体的計算アルゴリズム**：
   第8章命題8.10で定式化された理論統合の2次コホモロジー障害類 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$ を、具体的な自然言語意味論や科学的パラダイム転換の有限サイト上で計算・判定する構成的手法を構築すること。
4. **トポス内部測度論・Markov 圏と Giry モナドの内部化**：
   第11章定理11.7で外部の標準ボレル空間圏 $\mathbf{Meas}$ 上に定式化した Giry モナドと KL 情報射影を、内部ロケール測度や Markov 圏の手法により $\mathbf{Con}_{\mathrm{geom}}$ および $\mathbf{Con}_\infty$ の内部構造として内部化すること。
5. **双代数的意味論と分配法則による複数モナド・コモナド・局所ゲージの合成理論**：
   本体系に現れる複数のモナド・コモナド・様相作用素および局所ゲージ——直積コモナド $T_X$・指数モナド $\Box_X$（第6章）、Lawvere–Tierney 位相 $j$（第5章）、証拠制限コモナド $\mathcal{C}_E$・証拠含意モナド $\mathcal{M}_E$・Giry 確率モナド $\mathcal{G}$（第11章）、および批判関手族——を複合的に適用する際の合成可能性と非可換性を、Beck の分配法則 $\lambda : ST \Rightarrow TS$（およびモナド–コモナド間の混合分配法則・双代数的意味論）の枠組みで一般的に特徴づけ、交換障害（非決定性と確率構造の合成における分配法則の非存在等）の分類理論を構築すること。

---

<a id="toc-heading-81"></a>
# 付録：一般概念論（GTC）公理的用語辞書

本付録では、本論文（全13章）において導入・定義されたすべての主要概念および記号について、第0章第0.1節の方針に従い **【数学的定義（圏論的・トポス論的実体）】** と **【哲学的対応（備考Bにおける概念論的解釈）】** を明確に分離して一覧化する。

---

### 1. 基礎枠組み・トポス階層・豊穣化基底に関する用語（第0章・第1章・第4章）

* **【概念論の3原理】（Three Principles of Concept Theory / $P_1, P_2, P_3$）**：第0章第0.1節参照。
  * **哲学的基礎**：一般概念論（GTC）が表現の対象とする哲学本論の3つの出発原理。(1) **$P_1$（単純性）**：「概念は単純である」（個々の概念自体は内部に部分構造や構成要素を持たない不可分の単一性である）、(2) **$P_2$（被規定性）**：「概念は概念によって規定される」（単純な概念は孤立して自存せず、他の概念または自己自身への有向な被規定関係においてのみ成立する）、(3) **$P_3$（批判可能性）**：「あらゆる理論（概念による構造）は批判可能である」（被規定関係が形成するいかなる複合的構造も批判を免れることはできず、脱文脈化と再編成の対象となる）。

* **【表現論の5独立要件】（Five Independent Requirements for the Representation Theory / $C_1\text{–}C_5$）**：第0章第0.1節参照。
  * **数学的仕様**：3原理 $P_1\text{–}P_3$ から演繹され、基礎公理（公理 0.1）を要請する5つの独立した構造要件。(1) **$C_1$：有向被規定性と内包・外延双対**（$P_1, P_2$ より）、(2) **$C_2$：文脈依存性と脱文脈化の随伴性**（$P_2, P_3$ より）、(3) **$C_3$：自己対象化と反省的閉包**（$P_2, P_3$ より）、(4) **$C_4$：同一性の保持と高次差異の共存**（$P_1, P_3$ より）、(5) **$C_5$：理論構造の非完結性と開放性**（$P_3$ より）。

* **【基礎公理：単一高次概念トポス $\mathbf{Con}_\infty$ と累積的単価宇宙階層 $\{\mathcal{U}_i\}$】**：第0章第0.2節、公理 0.1、定理 0.2参照。
  * **数学的定義**：外部 Grothendieck 宇宙階層 $\mathbb{V}_{\kappa_{\mathrm{site}}} \in \mathbb{V}_{\kappa_0^{\mathrm{univ}}} \in \cdots \in \mathbb{V}_\lambda$ のもとで、累積的単価宇宙階層 $\mathcal{U}_0 \xrightarrow{j_0} \mathcal{U}_1 \xrightarrow{j_1} \cdots$（$\mathcal{U}_i : \mathcal{U}_{i+1}$、普遍族の引き戻し整合条件 $\widetilde{\mathcal{U}}_i \simeq \mathcal{U}_i \times_{\mathcal{U}_{i+1}} \widetilde{\mathcal{U}}_{i+1}$ 付き）および $(-1)$-切断射（モノ射）の分類子 $\Omega : \mathcal{U}_0$（大域切断は $\Gamma(\Omega) \simeq \mathrm{Sub}_{\mathbf{Con}_\infty}(\mathbf{1})$）を備えた非退化な $\mathbb{V}_\lambda$-$(\infty, 1)$-トポス $\mathbf{Con}_\infty$。$0$-切断反射随伴 $\tau_{\le 0} \dashv i_0$ により外延的 1-トポス $\mathbf{Con}_{\mathrm{geom}} \simeq \tau_{\le 0}\mathbf{Con}_\infty \simeq \mathrm{Sh}^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ が導出される（第10章命題 10.6 により空間値層 $(\infty, 1)$-トポス $\mathrm{Sh}_\infty^{\mathbb{V}_\lambda}(\mathcal{C}, J)$ が標準モデルを与える）。
  * **哲学的対応**（備考 0.2-B）：概念の規定・文脈化・批判を外部の実体に依存せず単一の概念宇宙 $\mathbf{Con}_\infty$ の内在的関係として定式化する立場（$P_2$）と、自己対象化を無矛盾に収容するための階層的視点分離（累積的宇宙階層 $\{\mathcal{U}_i\}$ および典型多相性）の両立。

* **【概念 / 型】**（Concept / Type / 記号：$A, B, X \in \mathrm{Ob}(\mathbf{Con})$）および **【規定射】**（Determination Morphism / 記号：$f: A \to B$）
  * **数学的定義**（第0章規律0.6・第1章公理1.1・定義1.2・命題1.4・系1.5・命題1.6・第2章系2.9）：トポス $\mathbf{Con}$ の対象および射。単一の射 $f: A \to B$ は、スライス圏 $\mathbf{Con}/B$ においては共変依存和 $\Sigma_f$（および米田変換 $y(f)$）を誘導し、余スライス圏 $A/\mathbf{Con}$ においては反変引き戻し $f^*_{\mathrm{coslice}}$（および余米田変換 $z(f)$）を誘導する（命題1.4）。$n$ 項関係は直積 $P = \prod_i A_i$ 上のファイブレーション $p_R: E \to P$ として定式化され、その像分解が薄圏 $\mathrm{Sub}(P) \cong \mathrm{Hom}(P, \Omega)$ を与える一方、一般のスライス対象がファイバーの証明関連性（Proof-Relevance）を保持する（命題1.6）。さらに単一の規定射 $f: A \to B$ は、直接的規定（$f, f^*$）・外延的構成（$\Sigma_f$ およびコエンド $\mathrm{Ext}_{\mathcal{C}}(B)$）・反省的規定（スライス切断 $\gamma_f = \langle f, \mathrm{id}_A \rangle: 1_{\mathbf{Con}/A} \to_A F_A(B)$ および $\ulcorner f \urcorner: 1 \to B^A$）の3層に分離される（第2章系2.9）。
  * **哲学的対応**（備考1.4-B・備考1.6-B・備考2.6-B・備考2.9-B）：概念間では「被規定射（$A$ は $B$ に規定される／$B$ が $A$ を規定する）」、命題間では「正当化射／導出射（前提から結論への根拠づけ）」と読み分けられ、伝統的論理学における外延と内包の反比例則を $\mathrm{is}_B(A) = \mathrm{Hom}_{\mathbf{Con}}(A, B) = \mathrm{has}_A(B)$ という同一射の双対的側面として統合したもの。さらに言明水準では前提枠組みの設定としての「構成的規定（$p: A \to X$）」と根拠経路としての「推論的規定（$h: p_A \to_X p_B$）」の二層に分かれ、相互規定・反省規定も3層分離により循環なく回収される。

* **【個物概念】**（Individual Concept / 記号：$m_a: X_a \rightarrowtail A$）
  * **数学的定義**（第1章定義1.7・命題1.8）：終対象からの大域要素 $a: 1 \to A$（常に分裂モノ射）の像分解として定まる部分対象 $X_a := \mathrm{Im}(a) \cong 1 \rightarrowtail A$。
  * **哲学的対応**（備考1.8-B）：伝統的論理学・集合論における要素帰属関係（$a \in A$：第1実体）と部分集合包摂関係（$X_a \subseteq A$：第2実体）の断絶を解消し、トポスの部分対象束 $\mathrm{Sub}(A)$ 内のモノ射へと平坦化した構造。

* **【層化関手】**（Sheafification Functor / 記号：$\mathbf{a}: \widehat{\mathcal{C}} \to \mathrm{Sh}(\mathcal{C}, J)$）と **【Lawvere–Tierney位相】**（記号：$j: \Omega \to \Omega$）
  * **数学的定義**（第1章事実1.12・定義1.13・事実1.15・命題1.17）：**Lawvere–Tierney位相**とは、部分対象分類子 $\Omega$ の自己射 $j: \Omega \to \Omega$ であって (1) 真理保存 $j \circ \top = \top$、(2) 冪等性 $j \circ j = j$、(3) 連言保存 $j \circ \wedge = \wedge \circ (j \times j)$ の3公理を満たすものである。**層化関手** $\mathbf{a}$ は、前層圏 $\widehat{\mathcal{C}}$ から層トポス $\mathrm{Sh}(\mathcal{C}, J)$（または部分トポス $\mathrm{Sh}_j(\mathbf{Con})$）への左完全な左随伴関手（$\mathbf{a} \dashv i$）であり、任意の対象 $U$ の $J$-被覆族 $\{U_k \to U\}$ 上で局所的に整合する切断族 $\{s_k \in P(U_k)\}$ を $\mathbf{a}(P)(U)$ の一意な切断へと貼り合わせる（特に $U = 1$ の被覆族上で大域切断 $s \in \Gamma(\mathbf{a}(P))$ を与える）。
  * **哲学的対応**（備考1.12-B・備考1.15-B・備考1.17-B）：選択された位相的基準 $j$ に対する存在論の相対性（クワイン・パトナムへの構造的示唆）、局所文脈で整合する前層的切断族が層化関手 $\mathbf{a}$ を通じて一意の大域切断へと統合される2段階プロセス、および大域切断と特性述語射の同値性（クワイン的外延述語化とクリプキ的固定指示子の対比への示唆）。

* **【計量基底変換の随伴トリプル】**（Change-of-Base Adjoint Triple between $\mathbf{2}$ and $\bar{\mathbb{R}}_+$ / 記号：$\tau_{<\infty} \dashv i_{12} \dashv \tau_0$）
  * **数学的定義**（第4章定義4.1・命題4.2）：ブール真理値圏 $\mathbf{2} = \{\bot \le \top\}$ とLawvere拡張非負実数圏 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge, +, 0)$ の間のモノイダル随伴トリプル。埋め込み $i_{12}(\top)=0, i_{12}(\bot)=\infty$ に対し、**左随伴**は有限到達可能核 $\tau_{<\infty}$（$r<\infty \mapsto \top, \infty \mapsto \bot$）、**右随伴**はゼロ距離核 $\tau_0$（$0 \mapsto \top, r>0 \mapsto \bot$）である。
  * **哲学的対応**（備考4.2-B・備考4.8-B）：連続的な類似度・プロトタイプ距離勾配（$L_A(x) = d(x, A)$）から、右随伴 $\tau_0$ による情報縮約（正の距離の切り捨て）として古典的な2値的本質核 $U_0(A)$ が抽出される構造。

* **【豊穣 Isbell 共役・$\mathcal{V}$-プロ関手極性随伴と形式概念分析（FCA）】**（Enriched Isbell Conjugacy & Polarity Adjunction / 記号：$\mathcal{O} \dashv \mathrm{Spec}$, $I^\uparrow \dashv I^\downarrow$, $\mathfrak{B}_{\mathcal{V}}(G, M, I)$, $\mathfrak{B}_{\mathbf{Con}}(I)$）
  * **数学的定義**（第4章命題4.4・系4.5・備考4.5-A）：完備・余完備な対称モノイダル閉圏 $\mathcal{V}$ 上のプロ関手 $I: \mathcal{A}^{\mathrm{op}} \otimes \mathcal{B} \to \mathcal{V}$ が誘導する豊穣極性随伴 $I^\uparrow \dashv I^\downarrow: [\mathcal{A}^{\mathrm{op}}, \mathcal{V}] \rightleftarrows [\mathcal{B}, \mathcal{V}]^{\mathrm{op}}$ とその不動点核 $\mathrm{Nuc}_{\mathcal{V}}(I)$。対角 $\mathcal{A}=\mathcal{B}=\mathcal{M}, I=d_{\mathcal{M}}$ が Isbell 共役 $\mathcal{O} \dashv \mathrm{Spec}$・Isbell 包絡（Tight Span）$\mathcal{E}(\mathcal{M})$ を与え、離散二空間 $\mathcal{A}=G, \mathcal{B}=M$ と可換クオンタール $\mathcal{V}$ への特殊化が古典 FCA（$\mathcal{V}=\mathbf{2}$）・Quantale 値 FCA（$\mathcal{V}=Q$）・計量 FCA（$\mathcal{V}=\bar{\mathbb{R}}_+$）の概念束 $\mathfrak{B}_{\mathcal{V}}(G, M, I)$ を与える。また $\mathbf{Con}_{\mathrm{geom}}$ 内部の関係 $I \rightarrowtail G \times M$ は追加ゲージ不要の内部 $\Omega$-値概念束 $\mathfrak{B}_{\mathbf{Con}}(I) \rightarrowtail \Omega^G \times \Omega^M$ を構成する。
  * **哲学的対応**（備考4.5-B・備考4.6-B・第11章表11.2）：古典 FCA の概念束は単一文脈を固定し証明経路の多重性を捨象した静的・薄圏的断面であり、離散的本質核と連続的類似度勾配の往還および計算工学的剰余（極小含意基底アルゴリズム等）との診断的分離を与える。

---

### 2. スライス随伴・内包と外延・批判関手・余代数に関する用語（第2章・第3章・第5章・第6章）

* **【文脈依存的規定射／正当化射 $\to_X$ と様相的正当化射・CwF 厳密化】**（記号：$h: p_A \to_X p_B$, $\tilde{h}: p_A \to_X \mathbf{a}_j(p_B)$）
  * **数学的定義**（第2章定義2.6・備考2.6-A・第9章備考9.2-A）：文脈 $X \in \mathrm{Ob}(\mathbf{Con})$ 上のスライス圏 $\mathbf{Con}/X$ の射（$p_B \circ h = p_A$）。大域対象 $A, B$ に対しては $\mathrm{Hom}_{\mathbf{Con}/X}(F_X A, F_X B) \cong \mathrm{Hom}_{\mathbf{Con}}(A \times X, B) \cong \mathrm{Hom}_{\mathbf{Con}}(A, B^X)$ を満たし、局所終対象からの切断 $1_{\mathbf{Con}/X} \to_X p_A$ が文脈内真理を与える。追加の Lawvere–Tierney 位相 $j$ による層化 $\mathbf{a}_j$ を介して様相的正当化射 $p_A \to_X \mathbf{a}_j(p_B)$ が定まる。引き戻しの非一意性（コヒーレンス問題）は、1-圏では CwF の局所宇宙構成（Lumsdaine–Warren 2015）、$(\infty, 1)$-トポスでは単体前層 Cisinski モデル構造＋累積的普遍宇宙列（Kapulkin–Lumsdaine 2021; Shulman 2019）および計算可能な立方体集合モデル（CCHM 2018）によって厳密化される。
  * **哲学的対応**（備考2.6-B・備考7.16-B・備考9.2-B）：特定領域 $X$ 内での条件付き・計算的正当化（$\to_X$）、追加位相 $j$ の下での局所的・漸近的正当化、および最広文脈 $1_{\mathbf{Con}}$・無規定世界 $W = \mathbf{1}_{\mathrm{Cat}}$・哲学的正当性（脱絶対化・階層整合的自己批判・$\mathrm{Verity}$ への $\mathrm{Philo}$ 反復漸近）との構造的差異を対比する基盤。

* **【外延的コエンド密度と内包的エンド近似】**（記号：$\mathrm{Ext}_{\mathcal{C}}(X) \cong \int^{U \in \mathcal{C}} \mathrm{Hom}(i_{\mathcal{C}}(U), X) \odot i_{\mathcal{C}}(U)$, $\mathrm{Int}_{\mathcal{D}}(X) \cong \int_{Z \in \mathcal{D}} Z^{\mathrm{Hom}(X, Z)}$）
  * **数学的定義**（第2章命題2.8）：稠密小サイト $\mathcal{C}$ 上の点ごとの左Kan拡張による任意の対象 $X$ のコエンド復元同型と、小部分圏 $\mathcal{D}$ 上の右Kan拡張によるエンド近似。
  * **哲学的対応**（備考2.8-B）：概念 $X$ が「下位事例からの余極限的構成（外延）」と「上位規定からの極限的制約（内包）」の双対的結節点であることの積分表示。

* **【外延的被規定関手 $\mathrm{is}_B$ と内包的規定関手 $\mathrm{has}_A$】**（記号：$\mathrm{is}_B := y(B) = \mathrm{Hom}(-, B)$, $\mathrm{has}_A := z(A) = \mathrm{Hom}(A, -)$）
  * **数学的定義**（第3章事実3.4・定義3.5・命題3.6）：米田埋め込み $y$ と余米田埋め込み $z$ のエイリアスであり、$\mathrm{is}_B(A) = \mathrm{Hom}_{\mathbf{Con}}(A, B) = \mathrm{has}_A(B)$ を満たす。
  * **哲学的対応**（備考3.6-B）：「$A$ は $B$ である（コピュラ判断）」と「$A$ は属性 $B$ を持つ（内包判断）」の同一事態の双対表現。

* **【排中律成立部分対象（決定部分対象）】**（Excluded-Middle Subobject / 記号：$\mathrm{Dec}(\varphi) := [\![\varphi \lor \neg\varphi]\!] \rightarrowtail X$）
  * **数学的定義**（第5章定義5.5・命題5.7・定理5.10）：命題 $\varphi: X \to \Omega$（$P = [\![\varphi]\!]$）に対し $\mathrm{Dec}(\varphi) = P \lor \neg P \cong P \amalg \neg P \in \mathrm{Sub}(X)$。非空文脈 $X \not\cong 0$ 上で常に $\neg\mathrm{Dec}(\varphi) = 0_X$、$\mathrm{Dec}(\varphi) \neq 0_X$、$\neg\neg\mathrm{Dec}(\varphi) = 1_X$（二重否定稠密）を満たす。$\mathrm{Sub}(X)$ が非ブール的であることは、ある $\varphi$ で $0_X < \mathrm{Dec}(\varphi) < 1_X$ となることと同値である。
  * **哲学的対応**（備考5.7-B・備考5.14-B）：問い $P(x)$ に対して2値的な真偽判定が成立する文脈の領域（未決定領域における反実在論的留保と、二重否定層化による統制的理念としての古典論理化）。地平的前提（スライス基底 $X$）とさらなる文脈精緻化 $U \rightarrowtail \mathrm{Dec}(P)$ が与えられて初めて問いの決定可能性が保証される。

* **【余Heyting否定 $\sim A$ と境界部分対象 $\partial A$】**（Co-Heyting Negation & Boundary Subobject / 記号：$\sim A := 1_X \setminus A, \; \partial A := A \land \sim A$）
  * **数学的定義**（第5章命題5.11）：完備双Heyting代数 $\mathrm{Sub}(X)$（任意の前層トポス $\widehat{\mathcal{C}}$ で自動成立）において、$A \lor B = 1_X$ を満たす最小の部分対象 $\sim A$ と共通部分 $\partial A := A \land \sim A$。常に $\neg A \le \sim A$、$\mathrm{Dec}(A) = 1_X \iff \neg A = \sim A \iff \partial A = 0_X$、および有効な結び $A \sqcup_{\partial A} \sim A \cong 1_{\mathbf{Con}/X}$ が成立し、$\mathrm{Dec}(A) < 1_X$ のとき $\sim\mathrm{Dec}(A) \neq 0_X$ として未決定領域が切り出される。
  * **哲学的対応**（備考5.11-B）：文脈の細分化と上位文脈への遡行のズレとして現れる境界的揺らぎであり、基盤論理（直観主義・モーダス・ポネンス）を損なわずに矛盾許容論理 LP / $LP_m$ の局所的真理値 $i$（Glut）を非爆発的に回収する幾何学的機構。

* **【文脈内対立の押し出し（Aufhebung）と前提露出の同型定理】**（Aufhebung Pushout & Presupposition Exposure Isomorphism）
  * **数学的定義**（第6章定理6.6）：非自明文脈 $X \not\cong 1_{\mathbf{Con}}$ 上の部分対象 $A, B \rightarrowtail X$ が $A \cup B \cong 1_{\mathbf{Con}/X}$ かつ $C := A \cap B \not\cong 0_X$ を満たすとき、左随伴 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$（および相対的批判 $\mathcal{K}_f^{\exists} = \Sigma_f$）の押し出し保存性と終対象非保存性により $\mathcal{K}_X^{\exists}(A) \sqcup_{\mathcal{K}_X^{\exists}(C)} \mathcal{K}_X^{\exists}(B) \cong \mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$（および $\mathcal{K}_f^{\exists}(A) \sqcup_{\mathcal{K}_f^{\exists}(C)} \mathcal{K}_f^{\exists}(B) \cong (f: X \to Y)$）が成立する。高次宇宙 $\mathbf{Con}_\infty$ の批判概念 $k_i$ 内でも同値が成立する。
  * **哲学的対応**（備考6.6-B）：ローヴェアの「対象内部の水平的生成（Aufhebung 図式）」と一般概念論の「前提文脈を相対化する垂直的反省（無限判断・批判関手）」を、基礎トポス内部の純粋に静的な同型関係として統一する原理。

* **【開Lawvere–Tierney閉包モナド $j_U$ と前順序S4開核コモナド $\Box_R$】**
  * **数学的定義**（第5章命題5.9）：部分対象 $U \in \mathrm{Sub}(W)$ に対する $j_U(P) := (U \Rightarrow P)$ は拡大性 $P \le j_U(P)$ とべき等性を持つ閉包モナド（$\mathrm{Sh}_{j_U}(\mathbf{Con}/W) \simeq \mathbf{Con}/U$）。一方、反射的・推移的関係 $R \rightarrowtail W \times W$ に対する $\Box_R(P) := \forall_{p_1}(p_2^* P)$ はT公理（事実性 $\Box_R(P) \le P$）と4公理（$\Box_R(P) \le \Box_R(\Box_R(P))$）を満たすS4開核コモナドであり、非対称な前順序モデルでは5公理（負の内省）を満たさない。
  * **哲学的対応**（備考5.9-B）：仮定 $U$ のもとでの条件付き真理化（$j_U$）と、検証プロセスの進行に依存する事実的知識（$\Box_R$：未知の事柄について自分が無知であることを常にメタ把握できるわけではないという「無知の知」の限界＝S5不成立）の区別。

* **【文脈化関手 $F_X$・外延的批判関手 $\mathcal{K}_X^{\exists}$・内包的必然化関手 $\mathcal{K}_X^{\forall}$】**（記号：$\mathcal{K}_X^{\exists} = \Sigma_{!_X} \dashv F_X = {!_X}^* \dashv \mathcal{K}_X^{\forall} = \Pi_{!_X}$）
  * **数学的定義**（第2章系2.4・第6章定義6.1・定理6.2・定理6.4）：一意射 $!_X: X \to 1$ に沿う基本随伴トリプル。局所終対象 $1_{\mathbf{Con}/X} = (\mathrm{id}_X: X \to X)$ に対し、左随伴 $\mathcal{K}_X^{\exists}$ は終対象を保存せず $\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1_{\mathbf{Con}}$ を満たす（定理6.4）。また直積コモナド $T_X = \mathcal{K}_X^{\exists} F_X = (-)\times X$ の余代数圏はスライス圏と同値（$\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$）であるが、指数モナド $\Box_X = \mathcal{K}_X^{\forall} F_X \cong (-)^X$ の代数圏は一般にはスライス圏と同値にならない（命題6.11）。
  * **哲学的対応**（備考6.2-B・備考6.5-B・備考6.7-B・備考6.9-B・備考6.11-B）：$F_X$ は前提 $X$ を置いて局所宇宙を切り出す「問いの成立」、内部の射は「議論の展開」、$\mathcal{K}_X^{\exists}$ は内部で自明視されていた前提 $1_{\mathbf{Con}/X}$ を大域空間の一対象 $X$ へと取り出して相対化する「批判（およびカント的無限判断）」に対応し、「文脈における概念の意味とは批判の余代数的状態遷移である」という命題を基礎づける。

* **【概念構成の範疇体系と4軸生成マトリクス（Categorial System & Four-Axis Generative Matrix of Concept Construction）】**
  * **数学的定義**（第3章命題3.13・表3.1・定義3.14・定理3.15–3.18）：基準概念 $m_X: X \rightarrowtail D$（または関係スパン $R_X \rightarrowtail A \times B$）から派生概念を生成する4つの機能的生成軸——(1) 第1軸（本質射 $\Phi_D$ と内部Heyting否定 $\neg$：特性射 $\chi_X$、擬補元 $\neg X$、種化引き戻し $G \times_D X$、カリー化 $\ulcorner \chi_X \urcorner: 1 \to \Omega^D$）、(2) 第2軸（幾何学的配置と極限・余極限：受動射影 $\exists_{\pi_2}(R_X)$、対角引き戻し $\Delta^*(R_X)$、使役スパン合成 $C \times_A R_X$、ファイバー積 $A \times_X B$、ホモトピー押し出し $A \amalg_X^{\mathbb{L}} B$、商化 $D/{\sim_X}$）、(3) 第3軸（基本随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ と様相 $\Diamond/\Box$・位相開核 $\mathrm{Int}$：局所終対象 $1_{\mathbf{Con}/X}$、可能態 $\Diamond\exists_{\pi_i}(R_X)$、全称化 $\Pi_{!_X}$、基底外補領域 $\neg G \rightarrowtail D$）、(4) 第4軸（状態遷移余代数・層化 $\mathbf{a}$・単価宇宙 $\mathcal{U}_0$ の 1-ループ $\gamma_{\mathrm{liar}}$・型階層分離・超限／豊穣／幾何学的射完備化）——と、公理的依存関係を整理した4段階の構成可能概念クラス階層 $\mathcal{L}_0 \subsetneq \mathcal{L}_1 \subsetneq \mathcal{L}_2 \subsetneq \mathcal{L}_3$（それぞれ LCCC、初等トポス、非自明位相・状態遷移、局所提示可能 $(\infty,1)$-トポス・豊穣化・トポス2-圏上で実現）。有限構文完全性（定理3.15）、反例モデル $\mathbf{Set}_{\le 1}, \mathbf{Set}, \mathbf{FinSet}^{\mathbf{2}^{\mathrm{op}}}$ による階層的公理独立性（定理3.16）、対象同型類 $\mathrm{ObjTerm}(X)/{\sim_{\mathrm{ob}}}$ と射等式類 $\mathrm{MorTerm}(S_1, S_2)/{\sim_{\mathrm{mor}}}$ による構文的一意性と固定順序標準形の非成立（定理3.17）、および3方向完備化構造（定理3.18）を満たす。
  * **哲学的・言語学的対応**（備考3.18-A・備考3.18-B）：自然言語における接辞的造語体系（「X的」「非X」「反X」「無X」「X的者」「X性」「被X的」「自X的」「共X的」「X間的」「該X的」「可X的」「可被X的」「全X的」「内X的／外X的」「純X的／半X的」「X化」「擬似X的」等）および屈折・派生言語（サンスクリット・アラビア語・ラテン語・ドイツ語等）の態・相・分詞体系を、単一宇宙の $0$-切断・有限構文領域への射影として統一的に演繹し、科学・哲学の理念概念や間主観的制度概念をその $\mathcal{L}_3$ 完備化として連続的に位置づける。

* **【肯否疑問と補充疑問のスライス還元・前提の3重正当性（Slice Reduction of Questions & Threefold Legitimacy of Presuppositions）】**
  * **数学的定義**（第5章命題5.6・定理5.10）：基底 $X$ 上の1項述語 $\chi_P: X \to \Omega$ は文脈化関手 $F_X = {!_X}^*: \mathbf{Con} \to \mathbf{Con}/X$ のもとで $\mathbf{Con}/X$ の局所終対象 $1_{\mathbf{Con}/X}$ 上の閉命題 $\tilde{\chi}_P := \langle \chi_P, \mathrm{id}_X \rangle: 1_{\mathbf{Con}/X} \to \Omega_X$ に一意に対応し、一般化要素 $u: U \to X$ の外延充足（$[\![P]\!] \rightarrowtail X$ 経由の因子分解）は $\mathbf{Con}/X$ 上の $\tilde{\chi}_P$ の強制に、排中律決定（$\mathrm{Dec}(P) \rightarrowtail X$ 経由の因子分解）は $\tilde{\chi}_P \lor \neg\tilde{\chi}_P$ の強制にそれぞれ一対一に対応する。その非退化・決定可能性は、(1) 非空支持条件 $X \not\cong 0_{\mathbf{Con}}$、(2) 決定領域適合条件 $U \hookrightarrow \mathrm{Dec}(P)$、(3) 脱文脈化後の上位規定射 $X \to Y$ の存在、の3条件によって与えられる。
  * **哲学的対応**（備考5.10-B）：命題論理的な肯否疑問文と述語論理的な補充疑問文の表裏一体性、および「問い」が有意味に成立するために議論の前提（地平的前提 $X$）が満たすべき存在論的・認識論的・弁証法的正当性。

* **【相対的外延的批判関手 / 合目的的批判（Relative Extensional Critique Functor / Purposive Critique）】**
  * **数学的定義**（第6章命題6.3）：前提文脈 $X$ から上位文脈 $Y$ への規定射 $f: X \to Y$ に沿った基本随伴トリプル $\mathcal{K}_f^{\exists} \dashv F_f \dashv \mathcal{K}_f^{\forall}$ の左随伴（依存和関手）$\mathcal{K}_f^{\exists} := \Sigma_f: \mathbf{Con}/X \to \mathbf{Con}/Y, \, (p: A \to X) \mapsto (f \circ p: A \to Y)$、再文脈化合成 $\mathcal{R}_{X \to Y} := F_Y \circ \mathcal{K}_X^{\exists}$、および価値特性射 $\varphi_{\mathrm{val}}: X \to \Omega$ の外延 $i_{\mathrm{val}}: X_{\mathrm{val}} \rightarrowtail X$ に沿う引き戻し制限 $i_{\mathrm{val}}^*$。局所終対象は $\Sigma_f(1_{\mathbf{Con}/X}) = (f: X \to Y)$ へと写される。
  * **哲学的対応**（備考6.2-B・備考6.15-B）：前提 $X$ を終対象 $1_{\mathbf{Con}}$ へ忘却する懐疑的批判ではなく、より高次の価値・目的文脈 $Y$ のもとで旧前提 $X$ を一手段・一局所座標として相対化しつつ包摂・止揚するヘーゲル的・合目的的な内在的批判。

---

### 3. 概念概念・批判概念 $k$・自己規定性・分類トポス・高次終余代数に関する用語（第7章・第8章・第9章・第10章）

* **【「概念」という概念 $\mathbf{C}_i$ と「概念性」という概念 $\mathbf{EssCon}_i$】**
  * **数学的定義**（第7章定義 7.1・命題 7.2）：第 $i$ 宇宙そのものを第 $i+1$ 宇宙の対象として対象化した単価対象分類子 $\mathbf{C}_i := \mathcal{U}_i : \mathcal{U}_{i+1}$、および対象 $X : \mathcal{U}_i$ 上の規定プロファイル対 (St1)・非孤立性 (St2)・述語的展開可能性 (St3) を束ねた概念性構造 $\mathrm{Str}_{\mathrm{Con}}(X) : \mathcal{U}_{i+1}$ の依存和型 $\mathbf{EssCon}_i := \Sigma_{X : \mathcal{U}_i} \mathrm{Str}_{\mathrm{Con}}(X) : \mathcal{U}_{i+1}$。$\mathbf{EssCon}_i \not\simeq \mathbf{0}$ であり、個別概念の本質 $\Omega^{\Omega^X}$ は同一階層 $\mathcal{U}_i$ 内に水平に閉じる。
  * **哲学的対応**（備考 7.2-B）：概念を孤立した実体ではなく関係性の網目の結節点として捉える関係論的構造、および第 $i$ 階層の対象総体 $\mathbf{C}_i$ と概念性構造を伴う対の型 $\mathbf{EssCon}_i$ との構造的区別。

* **【文脈付き概念空間 $\mathbf{Ctx}_i$・批判概念 $k_i$・階層整合的批判作用族 $\mathbf{K}$】**
  * **数学的定義**（第7章定義 7.3〜定理 7.7）：$\mathbf{Ctx}_i := \Sigma_{A:\mathcal{U}_i}\Sigma_{X:\mathcal{U}_i}(A \to X) : \mathcal{U}_{i+1}$ 上の自己写像 $F$ が台対象保存 (Cr1)・基底変換因子化 (Cr2)・局所終対象非保存 (Cr3) を満たすことを判定する内部命題 $\mathrm{IsCrit}_i(F) : \Omega$ により定義される批判概念 $k_i := \Sigma_{F:[\mathbf{Ctx}_i,\mathbf{Ctx}_i]} \mathrm{IsCrit}_i(F) : \mathcal{U}_{i+1}$（$k_i \not\simeq \mathbf{0}, \mathbf{1}$）。累積埋め込み $\tilde{j}_i$ と整合する作用族 $\mathbf{K} = \{\mathcal{K}_i\}$（特に $\mathbf{K}^\exists, \mathbf{K}^+$）は $\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ を満たす。
  * **哲学的対応**（備考 7.7-B）：対象を破壊せず前提のみを相対化・脱絶対化する批判作用の本質、および外部の規範的格率を要さず批判概念 $k_i$ 自身の内部構造から導かれる自己批判の構造的帰結。

* **【形式的閉包条件（述語的自己充足性と関手的不動点同値性）】**
  * **数学的定義**（第7章定義 7.8〜命題 7.11）：非自明な述語的規定 $(A, \Phi_A)$ が $\Phi_A(A) = \top$ を満たす**述語的自己充足性**、および非自明な関手的作用 $(A, \Psi_A)$ が代数構造と整合する同値パス $p_A : \Psi_A(A) \xrightarrow{\sim} A$ を持つ**関手的不動点同値性**（変換非自明性の証人を伴う関手的不動点同値性からは $\Phi_A(X) := \|\Psi_A(X) \simeq X\|_{-1}$ により述語的自己充足性が誘導される）。累積埋め込み $j_i$ を介し、形式的閉包対象 $A : \mathcal{U}_i$ は概念概念 $\mathbf{C}_i : \mathcal{U}_{i+1}$ と双方向の規定関係に入る。
  * **哲学的対応**（備考 7.11-B）：作用モード（述語／関手）に応じた形式的閉包構造（フィヒテ的「事行」との緩やかな類比）、および累積埋め込みを介して総体 $\mathbf{C}_i$ の要素でありつつ $\mathbf{C}_i$ 自体を分類・変換する階層整合的相互規定。

* **【規定射程と正当性の4類型（批判規定的概念・領域限定的／全規定的自己規定的概念）】**
  * **数学的定義**（第7章定義 7.13〜命題 7.16・表 7.1）：対象レベルの内部否定 $\neg_X$ とメタレベルの前提解体作用（$k_i, \mathcal{K}_X^\exists$）を区別し、対象レベル否定可能性（$E(\Phi_{\neg A}) \not\simeq \mathbf{0}$）、スライス内否定不可能性、レベル $i$ 批判吸収射 $\kappa_A : k_i \rightarrowtail E_{\mathrm{act}}(\widetilde{\Phi}_A)$、および宇宙多相的な全域的規定性 $\{\Psi_{A, m}\}$ の組み合わせにより、(1) **類型 1（非自己規定的概念／経験的・条件付き正当性）**、(2) **類型 2（批判規定的概念／免疫化的正当性）**、(3) **類型 3（領域限定的自己規定的概念／公理的・領域閉包的正当性）**、(4) **類型 4（全規定的自己規定的概念／構造的自己定立正当性）**の 4 類型に分離する。類型 2 は 3 段階メタ批判手続きと上位階層 $\mathcal{K}_{i+1}^\exists$ により脱絶対化され（命題 7.15）、類型 3 は前提解体関手 $\mathcal{K}_{X_A}^\exists$ により仮言的必然性へ還元される（命題 7.16）。
  * **哲学的対応**（備考 7.16-B）：対象レベルの否定とメタレベルの前提解体の分離、反自己反定立的な自己免疫回路（類型 2）と公理的閉包（類型 3）および全域的自己定立（類型 4）の峻別、ならびに類型 4 の構造的閉包性が無条件の絶対的実体性を意味しないというカノン的制限。

* **【有限自己規定的図式の極限核 $k_{\mathrm{lim}}$】**
  * **数学的定義**（第7章定義 7.18〜定理 7.20）：極限保存な非自明関手 $\Psi$ に関する自己規定的図式 $\mathcal{A} : I \to \mathcal{U}_i$ のホモトピー極限 $k_{\mathrm{lim}} := \varprojlim_{\alpha \in I} A_\alpha : \mathcal{U}_i$。極限 $k_{\mathrm{lim}}$ 自身へ関手的不動点同値性が遺伝し、個別性保存（$k_{\mathrm{lim}} \not\simeq A_\alpha$）のもとで正準射影 $\pi_\alpha$ が相対的批判関手 $\Sigma_{\pi_\alpha}$ およびホモトピー余ファイバー $C_{\pi_\alpha}$ による大域的批判要素 $\ulcorner \mathcal{K}_{\pi_\alpha}^+ \urcorner : k_i$ を構成的に誘導する。
  * **哲学的対応**（備考 7.20-B）：任意の自己規定的図式の極限核 $k_{\mathrm{lim}}$ と批判作用の空間 $k_i$ との非同一視的連関。

* **【宇宙内部の自己規定・批判構造と Pro-境界対象 $\mathrm{Verity}$ の峻別（および異種構成領域の分離）】**
  * **数学的定義**（第7章命題 7.22・備考 7.22-A）：単価宇宙階層 $\{\mathcal{U}_i\}$ の内部に実在する形式的閉包・自己規定的対象 $(A, \Phi_A / \Psi_A)$・極限核 $k_{\mathrm{lim}}$・批判概念 $k_i$ と、Pro-理論圏の極限境界 $\partial\mathbf{Th}$ に属し有限提示理論からは到達不可能な終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$ との峻別。あわせて、スライス圏 $\mathbf{Con}/X$ の局所終対象 $\mathbf{1}_{/X}$、$0$-切断層 $\mathbf{Con}_{\mathrm{geom}}$ の部分対象分類子 $\Omega$、上記宇宙内部構造、および Pro-境界対象 $\mathrm{Verity}$ はそれぞれ異なる圏論的構成領域に属し互いに還元不可能である。
  * **哲学的対応**（備考 7.22-B・備考 10.4-B）：従来「真理」という同一の語で呼ばれてきた異種の対象（文脈的恒真 $\mathbf{1}_{/X}$、構成的真理値分類子 $\Omega$、宇宙内部の自己規定・批判構造、カント的統制理念に類比される極限対象 $\mathrm{Verity}$）を単一の類概念へ束ねず切り分ける整理と、それらの混同から生じる4類型のパラドックス・非決定性の分離。

* **【分類トポス $\mathcal{E}[\mathbb{T}]$・解釈付き理論 $\mathcal{T} = (\mathbb{T}, \mathcal{S}, M)$・局所世界表現 $\bar{\mathbb{W}}_X(\mathbb{T})$・相対的4項構造 $\mathfrak{D}(X)$】**
  * **数学的定義**（第2章定義2.11・定義2.12・命題2.17–2.19・第8章事実8.3・定理8.5）：構文的体系としての理論 $\mathbb{T}$、意味領域 $\mathcal{S}$、構造保存関手 $M: \mathbb{T} \to \mathcal{S}$ の3つ組 $\mathcal{T} := (\mathbb{T}, \mathcal{S}, M)$ を**解釈付き理論**と呼ぶ。幾何学的理論 $\mathbb{T}$ の構文サイト $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ 上の層トポス $\mathcal{E}[\mathbb{T}] = \mathrm{Sh}(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ に対し、任意の文脈スライス $\mathbf{Con}/X$ 上の世界モデル $M \in \mathrm{Mod}(\mathbb{T}, \mathbf{Con}/X)$ は幾何学的射 $f_M: \mathbf{Con}/X \to \mathcal{E}[\mathbb{T}]$ に沿った普遍モデル $U_{\mathbb{T}}$ の引き戻し $f_M^*(U_{\mathbb{T}})$ として一意に復元される。また基本ファイブレーション各ファイバー $\mathcal{E}_X = \mathbf{Con}/X$ 上の相対的4項構造 $\mathfrak{D}(X)$ は引き戻し $u^*$ により関手的に保存される一方、脱文脈化 $\mathcal{K}_X^{\exists}$ では局所起点 $W_X$ の相対化により非対称に破れる（命題2.19）。
  * **哲学的対応**（備考2.13-B・備考2.17-B・備考2.18-B・備考2.19-B・備考8.3-B・備考8.5-B）：有限的観察の論理（幾何論理）による構文からのモデル空間の構成（言語的転回の問題意識との接点）、異理論間翻訳における自由拡張と保守的制限の幅（寛容の原理・翻訳の不確定性への示唆）、無規定な世界 $W = \mathbf{1}_{\mathrm{Cat}}$ と理念的真理 $\mathrm{Verity}$ を媒介する**世界表現（意味論的顕現）**$\bar{\mathbb{W}}_X(\mathbb{T})$ と**真理表現（構文論的骨格）**$\mathbb{T}$ の対照、世界の無規定性から理論の複数性への一方向的帰結、および大域宇宙と個別文脈の自己相似的入れ子構造。

* **【文脈的事実性（*Tatsächlichkeit*）と志向性の3階層双対構造】**
  * **数学的定義**（第6章命題6.12・第8章定義8.12・命題8.14）：非自明な文脈 $X \not\cong 1_{\mathbf{Con}}$ における先行拘束（文脈的事実性）と本質への規定運動（志向性）の3階層双対。(1) **随伴双対**：事実性コモナド $T_X = \mathcal{K}_X^{\exists} F_X = (-)\times X$（$\mathbf{Con}_{T_X\text{-Coalg}} \simeq \mathbf{Con}/X$）と志向性モナド $\Box_X = \mathcal{K}_X^{\forall} F_X \cong (-)^X$ のデカルト閉随伴 $T_X \dashv \Box_X$。(2) **極性双対**：前提 $X$ 自身の本質たる局所終対象 $1_{\mathcal{E}_X} = (\mathrm{id}_X: X \to X)$ と、文脈内概念の純粋本質たる完備化境界対象 $\hat{p} \in \partial\mathcal{S}_{X,0}$。(3) **動的反転双対**：脱文脈化 $\mathcal{K}_X^{\exists}$ の終対象非保存性 $\mathcal{K}_X^{\exists}(1_{\mathcal{E}_X}) = X \not\cong 1_{\mathbf{Con}}$ および再文脈化 $\mathcal{R}_{X \to Y} = F_Y \mathcal{K}_X^{\exists}$ による事実性と志向対象の相互反転。
  * **哲学的対応**（備考6.12-A/B・備考12.4-D）：純粋な現事実性（*Faktizität*：圏外の無規定起点 $W = \mathbf{1}_{\mathrm{Cat}}$）と文脈的事実性（*Tatsächlichkeit*：基底 $X$・コモナド $T_X$）の区別、志向性と事実性の脱主観的な論理的対応づけ、およびエミール・ラスクにおける形式の質料化・無限後退問題への一つの定式化。

* **【完備化境界対象（限界概念）$\partial_{\mathrm{Pro}}\mathcal{S}_0, \partial_{\mathrm{Ind}}\mathcal{S}_0$ と文脈限定・ジェネリック拡大の区別】**
  * **数学的定義**（第6章定理6.7(3)・第8章定義8.12・命題8.13・命題8.14・表8.2）：小意味領域 $\mathcal{S}_0$ の $\mathbb{V}_\kappa$-Pro/Ind 完備化への定数埋め込み $i_{\mathrm{Pro}}, i_{\mathrm{Ind}}$ の本質的像の補クラス $\partial_{\mathrm{Pro}}\mathcal{S}_0, \partial_{\mathrm{Ind}}\mathcal{S}_0$ に属する境界対象（圏外性 L1・全体参照性 L2・非定常性 L3）。埋め込み $i_{\mathrm{Ind}}$ / $i_{\mathrm{Pro}}$ の稠密性／余稠密性により計量ゲージ非依存に無限接近が定式化され、$\mathcal{S}_0$ が冪等完備のとき境界対象は非（余）コンパクト対象となる。さらに射影境界では Mittag-Leffler 条件不成立や層エピ射の $\Gamma_X$ 非保存により大域切断が空となり得、高次トポス $\mathbf{Con}_\infty/X$ の基点付き塔では Milnor 完全列により $\varprojlim^1$ 障害を保持する（命題8.14）。普遍性により分岐を含まず一意に定まる形式的完備化境界と、新たな前提 $X$・幾何学的射 $f_M$ の導入によりスライス・トポス $\mathbf{Con}/X$ 内の内部対象へ局所確定する文脈限定・ジェネリック拡大（前提選択に応じた非一意分岐を伴い、$\mathcal{K}_X^{\exists}$ とスライスモナド $\mathbb{M}_{!_X} = F_X \mathcal{K}_X^{\exists}$ により再相対化される）とは区別される。
  * **哲学的対応**（備考8.13-A/B・備考12.4-C/D）：限界概念をめぐる素朴実在論（内部実体化）と虚無主義（指示対象ゼロ）の双方の回避、仮説的内部化と脱文脈化による往復循環、および一般概念論（カノン）における形式的帰結（概念現象）と領域固有剰余の区別。

* **【文脈的解釈位相 $\tau_{\mathbf{Th}}$ とコホモロジー障害 $H^2(X, L), \check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$】**
  * **数学的定義**（第8章定義8.7・定理8.8・定義8.9・命題8.10）：準開基 $O_{(X, U)} = \{\mathbb{T} \mid U \le [\![\mathbb{T}]\!]_X\}$ が定める理論空間の位相。$\mathbb{T}_1 \vdash \mathbb{T}_2$ のとき $\mathbb{T}_1 \in \overline{\{\mathbb{T}_2\}}$ となり非 $T_1$ 空間をなす（定理8.8）。また亜群スタック $\mathcal{G}_{\mathbb{T}}$ の大域対象（中立化切断＝大域モデル）の構成には、**アーベル群層バンド $L$（Abelian Band）**を備えたGerbeにおける**大域モデル存在の2次障害 $\mathrm{obs}_2(\mathcal{G}_{\mathbb{T}}) \in H^2(X, L)$**（強Leray被覆下で $\check{H}^2(\mathcal{U}, L)$）と、基準モデル $M_0$ に対する**大域的同型還元（捻じれ形式）の1次非アーベル障害 $\check{H}^1(\mathcal{U}, \mathcal{A}\mathit{ut}(M_0))$** の2段階が存在する（定義8.9・命題8.10）。
  * **哲学的対応**（備考8.8-B・備考8.10-B）：大域的非比較可能性と局所的比較可能性の両立（クーンの共約不可能性との外的類比）、および局所的世界像の大域的統合における「存在の不可能性（$\check{H}^2$）」と「還元不可能な多元主義（$\check{H}^1$）」の分離。

* **【表現関手 $\mathrm{GTC} : \mathbf{Phl} \to \mathbf{Frm}$】**（Representation Functor）
  * **方法論的位置づけ**（第0章第0.1節・備考0.2-B・備考12.4-D）：本論たる哲学論的諸範疇の体系（$\mathbf{Phl}$）を数理的形式体系の圏（$\mathbf{Frm}$）へ写像する表現関手としての一般概念論（GTC）の身分。高次トポス $\mathbf{Con}_\infty$ は $\mathbf{Frm}$ 内で忠実表現を与える標的空間として選択される一方、$\mathbf{Con}_\infty$ にはサイト選択や高次ホモトピー構造に由来する数学的剰余物が含まれるため充満・本質的全射ではなく、標的側の技術的対象を哲学的範疇と同一視しない。

* **【高次反射的様相 $\bigcirc$・安定直交分解系 $(\mathcal{L}_\bigcirc, \mathcal{R}_\bigcirc)$・高次開閉様相 $(\bigcirc_P, {\Large\bullet}_P)$ と断裂四角形】**
  * **数学的定義**（第9章定義9.4・命題9.5・備考9.5-A）：単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の宇宙 $\mathcal{U}_\alpha$ 上で普遍的反射性と $\Sigma$-閉包を満たす様相 $(\bigcirc, \eta)$。引き戻し安定な直交分解系（$\bigcirc$-接続的射 $\mathcal{L}_\bigcirc$ と $\bigcirc$-様相的射 $\mathcal{R}_\bigcirc$）と一対一に対応する（Rijke–Shulman–Spitters 2020）。$n$-切断 $\tau_{\le n}$・層化 $\mathbf{a}_J$ に加え、$(-1)$-切断命題 $P$ に対する高次開様相 $\bigcirc_P(X) := X^P$（左完全）と高次閉様相 ${\Large\bullet}_P(X) := X * P$（ジョイン押し出し）は断裂四角形 $X \simeq \bigcirc_P(X) \times_{{\Large\bullet}_P(\bigcirc_P(X))} {\Large\bullet}_P(X)$ をなし、$0$-切断真理値 $\Omega$ 上では開位相 $j_P$ と閉位相 $j^P$ に一致する。またアクセス可能様相の交わり $\bigcirc_1 \wedge \bigcirc_2$ が定義される。
  * **哲学的対応**（備考9.5-B）：概念宇宙内部の幾何学的フィルターによる表層的揺らぎと構造的規定の分離、文脈積層の推移的整合性（$\Sigma$-閉包）、前提への没入（開様相）と現象学的エポケー（閉様相）の境界的統合、および複数様相の共存。

* **【哲学関手（自己反省拡張関手）$\mathrm{Philo}_0, \mathrm{Philo}$・局所更新コスト $c_X(\mathbb{T})$・終余代数 $\mathrm{Verity} := \mathbb{T}_\infty$・モデル持ち上げ空ファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0)$】**
  * **数学的定義**（第0章定義0.9・第4章定義4.10・命題4.11・第9章定義9.8〜系9.15）：$\mathrm{HA}$ に標準モデルで真なる有限追加公理集合 $A_{\mathbb{T}}$ を付加した有限拡張提示の小前順序圏 $\mathbf{Th}_{\mathrm{arith}}$（厳密終対象 $1_{\mathrm{Th}} := (\mathrm{HA}, \varnothing)$）上の1段階哲学関手（自己反省拡張関手）$\mathrm{Philo}_0(\mathbb{T}) := (\mathrm{HA}, A_{\mathbb{T}} \cup \{\mathrm{Con}(\mathbb{T})\})$ と、定数Pro埋め込み $i_{\mathrm{Th}}: \mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty := \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$ に沿うPro-延長 $\mathrm{Philo} := \mathbf{Pro}(\mathrm{Philo}_0)$（余フィルター付き逆極限を保存：補題9.10）。終対象からの逆鎖極限 $\mathrm{Verity} := \mathbb{T}_\infty = \varprojlim_{n<\omega} i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$ は $\mathrm{Philo}$ の終余代数を与え（定理9.11）、Gödelの第2不完全性定理の4仮定のもとで $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$・$\mathrm{Verity} \in \partial\mathbf{Th} = \mathrm{Ob}(\mathbf{Th}_\infty) \setminus \mathrm{EssIm}(i_{\mathrm{Th}})$・$\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$ となる（定理9.12；単価宇宙表現は条件付き系9.13で分離）。また非標準モデル $M_0 \models \mathbb{T} + \neg\mathrm{Con}(\mathbb{T})$ 上のモデル忘却写像のファイバー $\mathrm{Gap}_1(\mathbb{T}, M_0)$ は空集合（空型 $\mathbf{0}$）となり（命題9.14）、単一標準モデル $\mathbb{N}$ を共有する無限非同値理論列 $\{\mathrm{Philo}_0^n(\mathbb{T})\}$（構文的決定不全性）と単一理論に対する非同型モデル群の並立（意味論的過剰性）から構文と意味の非同型性が従う（系9.15）。メゾ領域では、非退化 Lawvere ゲージ $d_X$ による1ステップ反省更新コスト $c_X(\mathbb{T}) := d_X(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) + d_X(\mathrm{Philo}_0(\mathbb{T}), \mathbb{T}) > 0$（命題4.11）が定義されるが、これは $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$ の局所的数値射影として $\mathrm{Philo}$ 本体および $\mathrm{Gap}_1$ から区別される。
  * **哲学的対応**（備考0.5-B・備考9.9-B・備考9.14-B・備考12.2-B・備考12.4-A/B）：自己の無矛盾性の引き受けとしての自己反省と「無限の課題」としての理性、および時間的遅延に依らず水平（Pro-境界）・垂直（宇宙階層）の2静的軸から導かれる理念的真理 $\mathrm{Verity}$ の未達性。

* **【哲学の不可能性定理（Impossibility Theorem of Philosophy）】**
  * **数学的定義**（第12章系 12.5・備考 12.5-A）：基礎公理（公理 0.1）、Pro-理論圏 $\mathbf{Th}_\infty = \mathbf{Pro}(\mathbf{Th}_{\mathrm{arith}})$、および第9章定理 9.12 の 4 仮定のもとで、無制限の前提相対化と極限理念への到達を同時に満たす完結的体系が存在しないことを 3 水準で統合する系。(1) $\mathbf{Con}_\infty$ において非自明基底 $X$・極限核 $k_{\mathrm{lim}}$・批判概念 $k_i$ はいずれも $\mathcal{K}^\exists$ により局所終対象性を剥奪され（$\mathcal{K}_{i+1}^\exists(\mathbf{1}_{/k_i}) \not\simeq \mathbf{1}_{/\mathbf{1}}$）、かつ $\mathcal{U}_i \notin \mathcal{U}_i$ により単一宇宙に閉包しない。(2) $\mathbf{Th}_{\mathrm{arith}} \hookrightarrow \mathbf{Th}_\infty$ において $\mathrm{Hom}_{\mathbf{Th}_{\mathrm{arith}}}(\mathbb{T}, \mathrm{Philo}_0(\mathbb{T})) = \varnothing$ かつ $\mathrm{Iso}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) = \varnothing$（条件付き系 9.13 のもとで $\mathrm{Id}_{\mathcal{U}_1}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity}) \simeq \mathbf{0}$）。(3) 内部終圏 $W = \mathbf{1}_{\mathrm{Cat}}$ と境界対象 $\mathrm{Verity} \in \partial\mathbf{Th}$ は直接の随伴対をなさず、$W$ は単一の有限理論を強制しない（なお、一般射集合 $\mathrm{Hom}_{\mathbf{Th}_\infty}(i_{\mathrm{Th}}(\mathbb{T}), \mathrm{Verity})$ 自体は反例により非空となり得る：備考 12.5-A(2)）。
  * **哲学的対応**（備考 7.16-B・備考 10.4-B・備考 12.5-B・備考 12.4-D）：大域的妥当性への志向と無制限の自己批判（哲学性）を貫徹するとき有限な哲学的立脚・完結が不可能となる構造的帰結、相対主義のパラドックス（単一平面での自己言及矛盾）との構造的相違、多義的な「哲学」の諸用法の階層整理、および限界確定を通じて本論 $\mathbf{Phl}$ 固有の領野としての無哲学（aphilosophy）へ接続される位置づけ。

* **【降下モナド $\mathbb{M}_f = f^*\Sigma_f$ と降下コモナド $\mathbb{G}_f = f^*\Pi_f$】**
  * **数学的定義**（第10章定義10.7・定理10.8）：有効エピ射 $f: X \twoheadrightarrow Y$ に沿う基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ から $\mathbf{Con}/X$ 上に誘導されるモナド $\mathbb{M}_f := f^*\Sigma_f$ とコモナド $\mathbb{G}_f := f^*\Pi_f$。$f^*$ は余極限と極限の双方を保存しかつ保守的であるため、Beckの定理および双対Beckの定理により $\mathbf{Con}/Y \simeq \mathrm{Alg}(f^*\Sigma_f) \simeq \mathbf{Desc}(f)$ および $\mathbf{Con}/Y \simeq \mathrm{CoAlg}(f^*\Pi_f)$ がそれぞれ独立に成立する。
  * **哲学的対応**（備考10.9-B）：個別的な視点の束 $X$ から間主観的な共有地平 $Y$ へと概念が降り立つ（合意形成される）ための整合条件。

* **【静性・動性の多重双対性と基底変換の相対性（Multifold Duality of Static/Dynamic Poles & Relativity of Base Change）】**
  * **数学的定義**（第7章定義7.1・補題7.17・備考7.17-A・第12章命題12.3・表12.2）：外部の領域理論やガード付き再帰を導入せず、単一の単価 $(\infty, 1)$-トポス $\mathbf{Con}_\infty$ 内部で成立する 4 項の双対・相対性構造。(1) 規定プロファイル対 $(y_X, z_X)$ の対等性と型分離 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$（$V \leftrightarrow V^*$ に類比される型分離）、(2) 観測解像度の $0$-切断反射 $\tau_{\le 0} \dashv i_0$ および豊穣化基底変換 2-随伴 $(\tau_{<\infty})_* \dashv (i_{12})_* \dashv (\tau_0)_*$、(3) $\Sigma_f \dashv f^* \dashv \Pi_f$・$\mathrm{Lan} \dashv \mathrm{Ran}$ の対称性と終対象落差・コモナド／モナド非対称性・$\kappa_{F_A} \notin \mathrm{Iso}$ による構造的対称性の破れ、(4) 基底変換 $\Sigma_{u_X}$ としての批判作用と任意の非自明文脈 $Y \not\simeq \mathbf{1}$ に対する脱絶対化 $\mathcal{K}_i^\exists(\mathbf{1}_{/Y}) \not\simeq \mathbf{1}_{/\mathbf{1}}$。
  * **哲学的対応**（備考7.2-B・備考12.3-A/B）：単一トポス $\mathbf{Con}_\infty$ 上で同一性（静性）と差異（動性）を対等な双対極として整理し、観測解像度・豊穣化ゲージ・随伴極の選択および基底変換の相対性を外部時間ステップの仮定なしに示す構造的帰結。

---

### 4. 形式認識論（AGM・DEL・Fitch・最適輸送・ベイズ更新）に関する用語（第11章）

* **【意味論的Galois接続 $\mathrm{Th} \dashv \mathrm{Mod}$・証拠制限コモナド $\mathcal{C}_E$・証拠含意モナド $\mathcal{M}_E$】**
  * **数学的定義**（第11章定義11.3・定理11.4；第4章系4.5）：部分対象束と命題集合双対の間のGalois接続 $\mathrm{Th}(K) = \{\varphi \mid K \le [\![\varphi]\!]_W\} \dashv \mathrm{Mod}(T) = \bigwedge_{\varphi \in T} [\![\varphi]\!]_W$（第4章系4.5の極性随伴の充足関係への特殊化）、および証拠包含 $i_E: E \rightarrowtail W$ が誘導する制限コモナド $\mathcal{C}_E(K) = \exists_{i_E} i_E^*(K) = K \land E$ と含意モナド $\mathcal{M}_E(P) = \forall_{i_E} i_E^*(P) = (E \Rightarrow P)$（静的論理式に対するDEL公開告知様相；認識様相 $K_i$ には制限様相 $K_i|_E$ を経由）。Boolean化トポス $\mathcal{E}_{\neg\neg}$ 上のブール部分代数性（B2）・強完全性仮定（B3）およびGalois閉条件（S0）を満たすGrove球体系 $\mathcal{S}_K = \{U_\alpha\}$（外部パラメータ）の最小整合球 $U_{\alpha_{\min}(E)}$ に $\mathcal{C}_E$ を適用した $T * e = \mathrm{Th}(\mathcal{C}_E(U_{\alpha_{\min}(E)}))$ はAGM改訂公準 K\*1〜K\*8 を満たす（定理11.4）。
  * **哲学的対応**（備考11.5-B）：整合的な情報追加（信念拡大）と矛盾する証拠に対する信念体系の最小変更（AGM 信念改訂・DEL 公開告知）を、文脈制限コモナド $\mathcal{C}_E$・開層化 $\mathcal{M}_E$ と外部の確信度階層（Grove 球体系）の組み合わせとして表現する枠組み。

* **【Giryモナド $\mathcal{G}$ とKL情報射影によるベイズ・Jeffrey更新】**
  * **数学的定義**（第11章定理11.7）：標準ボレル空間圏 $\mathbf{Meas}$ 上の確率モナド $(\mathcal{G}, \delta, \mu^{\mathcal{G}})$。ベイズ事後分布 $P_E(A) = P(\mathcal{C}_E(A))/P(\mathcal{C}_E(W)) = P(A \mid E)$ は、証拠制約 $\mathcal{G}_E(W) = \{Q \ll P \mid Q(E)=1\}$ のもとでKL情報量 $D_{\mathrm{KL}}(Q \parallel P)$ を最小化する一意な情報幾何学的射影（$D_{\mathrm{KL}}(Q \parallel P) = D_{\mathrm{KL}}(Q \parallel P_E) - \ln P(E)$）であり、可算分割上のソフト証拠 $q \in \mathcal{G}(K)$ に対するGiryモナドKleisli拡張 $\mu_W^{\mathcal{G}}(\mathcal{G}(\kappa_P)(q)) = \sum_k q_k P(- \mid E_k)$ はJeffrey更新を与える。
  * **哲学的対応**（備考11.7-B）：不確実性下の確率的信念更新（ベイズ条件付けおよび Jeffrey 更新）を、外部測度空間圏 $\mathbf{Meas}$ における最小情報乖離射影および確率核の Kleisli 合成として位置づけ、トポス内部の質的文脈制限と対照する外部ゲージ接続。

* **【発話内力の随伴極性とダブルバインドの批判的相対化（Adjoint Polarity of Illocutionary Forces & Critical Relativization of Double Bind）】**
  * **数学的定義**（第11章命題11.8・表11.1）：共有文脈スライス圏 $\mathbf{Con}/X$ の基本随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$ において、(1) 言明型を右随伴 $\Box_X = \mathcal{K}_X^{\forall} F_X$ および公開告知制限 $i_E^*$、(2) 指令型を左随伴 $T_X = \mathcal{K}_X^{\exists} F_X$ による $\mathbf{Con}/(A \times X)$ への基底拡張、(3) 誓約型を状態遷移余代数 $\alpha: S \to S \times X$ の軌道固定、(4) 宣言型を形式的閉包条件・関手的不動点同値 $p_A : \Psi_A(A) \xrightarrow{\sim} A$（第6章命題 6.13・第7章定義 7.9）として特徴づける体系。
  * **哲学的対応**（備考11.8-B）：Austin–Searle の発話行為論における「適合の方向（言葉 $\to$ 世界 vs 世界 $\to$ 言葉）」の随伴双対的演繹、発話行為の文脈自覚性、および拘束文脈 $X$ 内の矛盾要求（Bateson のダブルバインド）に対して外延的批判関手 $\mathcal{K}_X^{\exists}$ によりメタコミュニケーション的相対化を与える形式的モデル。

---

> **総合文献表との対応**：
> 本辞書に収録された各数理的概念・哲学的概念の原典・依拠文献の詳細な書誌情報および章別対応については、[『14_参考文献・総合文献表』](./14_参考文献・総合文献表.md) を参照のこと。

---

<a id="toc-heading-82"></a>
# 参考文献・総合文献表（References & Bibliography）

本稿は、純粋数学（圏論・トポス理論・高次圏論・ホモトピー型理論）、数理論理学（不完全性定理・構成的算術）、形式認識論・確率・情報理論（信念改訂・動的認識論理・最適輸送・マルコフ圏）、および言語哲学・形而上学・思想史（概念論・意味論・無限判断・批判哲学）にまたがる『一般概念論（General Theory of Concepts; GTC）』全13章（第0章〜第12章）および付録の参照文献をまとめた総合文献表である。

各文献には、標準的な書誌情報（著者名、出版年、書名・論文名、掲載誌・巻号・ページ・出版元）とともに、本枠組みにおける**関連章節（最新改訂版の定義・命題・定理・備考番号）**および**本体系における数学的・概念論的役割**を明記している。

---

## 目次

1. [トポス理論・圏論・高次圏論・ホモトピー型理論（Category & Topos Theory, Higher Toposes & HoTT）](#sec-ref-1)
2. [数理論理学・不完全性・構成的算術（Mathematical Logic, Incompleteness & Constructive Arithmetic）](#sec-ref-2)
3. [形式認識論・動的認識論理・確率・最適輸送・情報理論（Formal Epistemology, Belief Revision, Probability & Optimal Transport）](#sec-ref-3)
4. [言語哲学・論理哲学・形而上学・思想史（Philosophy of Language, Logic, Metaphysics & History of Ideas）](#sec-ref-4)
5. [章別・主要依拠文献クイックリファレンス表](#sec-ref-5)

---

<a id="sec-ref-1"></a>

<a id="toc-heading-83"></a>
## 1. トポス理論・圏論・高次圏論・ホモトピー型理論（Category & Topos Theory, Higher Toposes & HoTT）

* **Adámek, Jiří (1974)**. "Free algebras and automata realizations in the language of categories." *Commentationes Mathematicae Universitatis Carolinae*, 15(4), pp. 589–602.
  * **関連章節**：第2章（定義2.14、命題2.15）、第9章（定理9.11）
  * **本体系における役割**：順序数鎖に沿った反復余極限による始代数 $\mu F \cong \varinjlim F^n(0)$ の構成、および双対である $\omega^{\mathrm{op}}$-逆鎖に沿った射影極限による終余代数 $\nu F \cong \varprojlim F^n(1)$（特に第9章における理念的真理 $\mathrm{Verity} := \mathbb{T}_\infty = \varprojlim_{n<\omega} i_{\mathrm{Th}}(\mathrm{Philo}_0^n(1_{\mathrm{Th}}))$）の存在と一意性を保証するAdámekの定理の原典。

* **Adámek, Jiří, and Jiří Rosický (1994)**. *Locally Presentable and Accessible Categories*. London Mathematical Society Lecture Note Series, Vol. 189. Cambridge University Press.
  * **関連章節**：第0章（事実0.3）、第2章（命題2.15）
  * **本体系における役割**：局所表示可能圏およびアクセス可能圏（Accessible Categories）の基礎理論、ならびにFreydの特殊随伴関手定理（SAFT）と区別されるアクセス可能関手の随伴関手定理（Theorem 1.66）の数学的根拠。

* **Artin, Michael, Alexander Grothendieck, and Jean-Louis Verdier (1972–1973)**. *Théorie des topos et cohomologie étale des schémas (SGA 4)*, Tomes 1–3. Lecture Notes in Mathematics, Vols. 269, 270, 305. Springer-Verlag.
  * **関連章節**：第0章（公理 0.1、定理 0.2、定義 0.9）、第1章（公理1.11、事実1.12）、第9章（定義9.8、補題9.10）、第10章（命題10.6）
  * **本体系における役割**：Grothendieckトポスの公理的特徴づけ（Giraudの定理）、層化関手 $\mathbf{a} \dashv i$、および小圏 $\mathcal{K}$ のPro-完備化圏 $\mathbf{Pro}(\mathcal{K})$ の小余フィルター極限完備性（Exposé I, §8.10.15）と自己関手のPro-延長 $\mathbf{Pro}(F_0)$ の一意性・余フィルター極限保存性（Exposé I, Proposition 8.8.3 の双対）の原典。

* **Artin, Michael, and Barry Mazur (1969)**. *Etale Homotopy*. Lecture Notes in Mathematics, Vol. 100. Springer-Verlag.
  * **関連章節**：第0章（定義0.9）、第9章（定義9.8、補題9.10）
  * **本体系における役割**：Pro-圏 $\mathbf{Pro}(\mathcal{K})$ の圏論的構成、定数Pro対象への正準充満忠実埋め込み $i_{\mathrm{Th}}: \mathcal{K} \hookrightarrow \mathbf{Pro}(\mathcal{K})$、および関手のPro-延長に関する普遍性の基礎文献。

* **Awodey, Steve (2010)**. *Category Theory* (2nd ed.). Oxford Logic Guides, Vol. 52. Oxford University Press.
  * **関連章節**：第1章〜第3章全般、第6章（定理6.2、定理6.7）
  * **本体系における役割**：普遍性、極限と余極限、デカルト閉圏とカリー化、米田の補題、随伴関手とモナド・コモナドの標準的定式化。

* **Barr, Michael (1993)**. "Terminal coalgebras in well-founded set theory." *Theoretical Computer Science*, 114(2), pp. 299–315.
  * **関連章節**：第2章（命題2.15）、第6章（定理6.9）、第9章（定理9.11）
  * **本体系における役割**：多項式関手およびアクセス可能自己関手に対する終余代数 $\nu F$ の存在条件と、有限リスト始代数 $\mu F$ から無限ストリーム終余代数 $\nu F$ への比較構造の解析。

* **Beck, Jonathan M. (1969)**. "Distributive laws." In *Seminar on Triples and Categorical Homology Theory*, Lecture Notes in Mathematics, Vol. 80, pp. 119–140. Springer-Verlag. (および Ph.D. Thesis *Triples, Algebras and Cohomology*, Columbia University, 1967).
  * **関連章節**：第10章（定理10.8）、第12章（第12.5節課題5）
  * **本体系における役割**：モナド性定理（Beck のモナド性定理：第10章有効降下定理10.8の証明基盤）および2つのモナド間の分配法則（Distributive Law）の原典。

* **Belohlávek, Radim (2002)**. *Fuzzy Relational Systems: Foundations and Principles*. IFSR International Series on Systems Science and Engineering, Vol. 20. Kluwer Academic/Plenum Publishers.
  * **関連章節**：第4章（系4.5）
  * **本体系における役割**：完備剰余束（可換クオンタール）を真理値基底とするファジィ・多値形式概念分析（$\mathcal{V}$-FCA）のガロア接続と概念束理論の標準的基礎文献。

* **Bénabou, Jean, and Jacques Roubaud (1970)**. "Monades et descente." *Comptes Rendus Hebdomadaires des Séances de l'Académie des Sciences, Série A*, 270, pp. 96–98.
  * **関連章節**：第5章（定義5.1(2)）、第10章（定義10.7、定理10.8）
  * **本体系における役割**：双対ファイブレーションおよび基本随伴トリプル $\Sigma_f \dashv f^* \dashv \Pi_f$ における引き戻し関手 $f^*$ のモナド性・コモナド性と、有効降下データ圏 $\mathbf{Desc}(f) \simeq \mathrm{Alg}(f^*\Sigma_f)$ の同値定理（Bénabou–Roubaudの定理）の原典。

* **Bousfield, Aldridge K., and Daniel M. Kan (1972)**. *Homotopy Limits, Completions and Localizations*. Lecture Notes in Mathematics, Vol. 304. Springer-Verlag.
  * **関連章節**：第8章（命題8.14(4)）
  * **本体系における役割**：基点付き空間の可算逆鎖（塔）のホモトピー極限に関する Milnor 完全列と $\varprojlim^1$ 障害（Chapter IX, §3.1）の原典。

* **Brylinski, Jean-Luc (1993)**. *Loop Spaces, Characteristic Classes and Geometric Quantization*. Progress in Mathematics, Vol. 107. Birkhäuser.
  * **関連章節**：第8章（命題8.10）
  * **本体系における役割**：アーベル群層バンド $L$ を備えたGerbeの2次コホモロジー類 $\mathrm{obs}_2 \in H^2(X, L)$ による分類（Giraud分類定理：Theorem 5.2.8）に関する参照文献。

* **Caramello, Olivia (2018)**. *Theories, Sites, Toposes: Relating and Studying Mathematical Theories through Topos-Theoretic 'Bridges'*. Oxford University Press.
  * **関連章節**：第8章（定義8.1〜定理8.5）
  * **本体系における役割**：分類トポス $\mathcal{E}[\mathbb{T}]$ を異なる構文表示間の「意味論的ブリッジ」として捉える森田同値（$\mathbb{T}_1 \simeq_{\mathrm{Morita}} \mathbb{T}_2 \iff \mathcal{E}[\mathbb{T}_1] \simeq \mathcal{E}[\mathbb{T}_2]$）の現代的体系化。

* **Carboni, Aurelio, Stephen Lack, and R. F. C. Walters (1993)**. "Introduction to extensive and distributive categories." *Journal of Pure and Applied Algebra*, 84(2), pp. 145–158.
  * **関連章節**：第10章（第10.4節）
  * **本体系における役割**：広延圏（extensive category）および分配圏の基礎理論と、余積の引き戻し安定性・有効降下構造の定式化。

* **Cisinski, Denis-Charles (2014)**. "Univalent universes for elegant models of homotopy types." Preprint, `arXiv:1406.0058`.
  * **関連章節**：第9章（定義 9.1、備考 9.2-A）、第10章（命題 10.6(1)）
  * **本体系における役割**：任意の優雅な Reedy 圏（elegant Reedy category）上の単体前層モデル圏において、局所自明ファイブレーションを分類する厳密な単価宇宙が構成可能であることを示した基礎論文。

* **Cohen, Cyril, Thierry Coquand, Simon Huber, and Anders Mörtberg (2018)**. "Cubical Type Theory: A constructive interpretation of the univalence axiom." In *21st International Conference on Types for Proofs and Programs (TYPES 2015)*, LIPIcs, Vol. 69, pp. 5:1–5:34. Schloss Dagstuhl.
  * **関連章節**：第9章（備考 9.2-A）、第10章（備考 10.6-A）
  * **本体系における役割**：立方体前層圏 $\mathbf{PSh}(\square)$ と区間対象 $\mathbb{I}$・Glue型を用いて一価性を計算可能な定理として導出し、規格性（Canonicity）を保証する構成的モデル（CCHMモデル）の原典。

* **Cruttwell, Geoffrey S. H. (2008)**. *Normed Spaces and the Change of Base for Enriched Categories*. Ph.D. Thesis, Dalhousie University.
  * **関連章節**：第0章（命題0.4）
  * **本体系における役割**：対称モノイダル圏の随伴対 $L \dashv R$（左随伴 $L$ が強対称モノイダル関手）から誘導される豊穣圏の基底変換 2-関手の間に 2-圏的随伴 $L_* \dashv R_*: \mathcal{V}\text{-}\mathbf{Cat} \leftrightarrows \mathcal{W}\text{-}\mathbf{Cat}$ が成立すること（Theorem 2.2.2）の参照文献。

* **Diaconescu, Radu (1975a)**. "Change of base for toposes with generators." *Journal of Pure and Applied Algebra*, 6(3), pp. 191–218.
  * **関連章節**：第2章（命題2.17）、第8章（事実8.4、定理8.5）
  * **本体系における役割**：トポス間の幾何学的射と内部平坦関手（モデル）の圏同値を与えるDiaconescuの定理（$\mathrm{Geom}(\mathcal{F}, [\mathcal{D}^{\mathrm{op}}, \mathbf{Set}]) \simeq \mathrm{Flat}(\mathcal{D}, \mathcal{F})$）の原典。

* **Diaconescu, Radu (1975b)**. "Axiom of choice and complementation." *Proceedings of the American Mathematical Society*, 51(1), pp. 176–178.
  * **関連章節**：第5章（定理5.10）
  * **本体系における役割**：任意の初等トポスにおいて選択公理（すべてのエピ射の分裂性）が内部論理の排中律（ブール性）を含意することを示した定理の原典。

* **Dybjer, Peter (1996)**. "Internal type theory." In *Types for Proofs and Programs (TYPES 1995)*, Lecture Notes in Computer Science, Vol. 1158, pp. 120–134. Springer-Verlag.
  * **関連章節**：第9章（備考 9.2-A）
  * **本体系における役割**：依存型理論の厳密代入構造を圏論的に定式化する Category with Families（CwF）の原典。

* **Eilenberg, Samuel, and G. Max Kelly (1966)**. "Closed categories." In *Proceedings of the Conference on Categorical Algebra (La Jolla 1965)*, pp. 421–562. Springer-Verlag.
  * **関連章節**：第0章（命題0.4）、第4章（命題4.2）
  * **本体系における役割**：対称モノイダル閉圏 $\mathcal{V}$ 上の豊穣圏（$\mathcal{V}$-Category）の基礎理論と、弛緩モノイダル関手・モノイダル随伴に沿った豊穣化基底変換 $L_* \dashv R_*$ の定式化。

* **Freyd, Peter J. (1964)**. *Abelian Categories: An Introduction to the Theory of Functors*. Harper & Row. (Reprint: *Reprints in Theory and Applications of Categories*, No. 3, 2003).
  * **関連章節**：第0章（事実0.3）
  * **本体系における役割**：小完備・余整礎的かつ小生成元集合を持つ圏（特にGrothendieckトポス）における特殊随伴関手定理（SAFT）の原典。

* **Ganter, Bernhard, and Rudolf Wille (1999)**. *Formal Concept Analysis: Mathematical Foundations*. Springer-Verlag.
  * **関連章節**：第4章（系4.5、備考4.5-B）、第11章（表11.2）
  * **本体系における役割**：形式概念分析（FCA）の標準的教科書。概念束の基本定理、多値文脈の概念スケーリング、および極小含意基底（Duquenne–Guigues 基底）と Attribute Exploration の体系的解説。

* **Gepner, David, and Rune Haugseng (2015)**. "Enriched $\infty$-categories via non-symmetric $\infty$-operads." *Advances in Mathematics*, 279, pp. 575–716.
  * **関連章節**：第0章（命題0.4）
  * **本体系における役割**：$(\infty, 1)$-圏レベルでの高次豊穣化と基底変換の厳密枠組みを与える文献。本体系では1-圏的豊穣化基底変換と公理0.1の $(\infty, 1)$-構造を峻別する際の参照として位置づけられる。

* **Giraud, Jean (1971)**. *Cohomologie non abélienne*. Grundlehren der mathematischen Wissenschaften, Vol. 179. Springer-Verlag.
  * **関連章節**：第8章（定義8.9、命題8.10、備考8.10-A）
  * **本体系における役割**：スタックおよびGerbeの理論と非アーベル層コホモロジーの基礎文献。アーベルバンド $L$ を備えたGerbeの大域切断（大域モデル）の存在障害としての2次コホモロジー類 $\mathrm{obs}_2 \in \check{H}^2(\mathcal{U}, L)$ と、基準モデル $M_0$ が存在するときの捻じれ形式（トルソル）の分類としての1次非アーベルコホモロジー集合 $\check{H}^1(\mathcal{U}, \underline{\mathrm{Aut}}(M_0))$ の2段階分離の直接的根拠。

* **Goerss, Paul G., and John F. Jardine (1999)**. *Simplicial Homotopy Theory*. Progress in Mathematics, Vol. 174. Birkhäuser.
  * **関連章節**：第8章（命題8.14(4)）
  * **本体系における役割**：単体的ホモトピー理論の標準的教科書。特に基点付きファイブレーション塔のホモトピー極限に関する Milnor 完全列（Proposition VI.2.15）の参照文献。

* **Hakim, Monique (1972)**. *Topos annelés et schémas relatifs*. Ergebnisse der Mathematik und ihrer Grenzgebiete, Vol. 64. Springer-Verlag.
  * **関連章節**：第8章（事実8.3）
  * **本体系における役割**：幾何学的理論に対する分類トポス $\mathcal{E}[\mathbb{T}]$ の構成と普遍性の定式化。

* **Johnstone, Peter T. (1977)**. *Topos Theory*. London Mathematical Society Monographs, Vol. 10. Academic Press. (Dover reprint 2014).
  * **関連章節**：第1章〜第6章全般
  * **本体系における役割**：初等トポスとGrothendieckトポス、Lawvere–Tierney位相、部分トポス、および内部論理の標準的体系書。

* **Johnstone, Peter T. (2002)**. *Sketches of an Elephant: A Topos Theory Compendium*, Vols. 1 & 2. Oxford Logic Guides, Vols. 43 & 44. Oxford University Press.
  * **関連章節**：第0章（公理 0.1、定理 0.2、事実 0.3）、第1章（公理1.9、事実1.15）、第2章（事実2.5、命題2.13、命題2.15）、第5章（事実5.15）、第6章（定理6.9）、第8章（定義8.1〜定理8.5）、第10章（定理10.8）
  * **本体系における役割**：トポス理論の総合百科全書。局所デカルト閉性とBeck–Chevalley条件（A1.5）、自然数対象と再帰（A2.5）、内部圏と図式トポス（B2.3）、有効降下定理（B1.5）、および幾何論理と分類トポス（D1.1–D1.4）の全章にわたる数学的参照基準。

* **Joyal, André, and Myles Tierney (1984)**. *An Extension of the Galois Theory of Grothendieck*. Memoirs of the American Mathematical Society, Vol. 51, No. 309.
  * **関連章節**：第10章（定理10.8）
  * **本体系における役割**：トポス間の有効降下射（Effective Descent Morphisms）の特徴づけと、開被覆・有効エピ射に沿う引き戻し関手のコモナド性・モナド性による降下定理の証明。

* **Kan, Daniel M. (1958)**. "Adjoint functors." *Transactions of the American Mathematical Society*, 87(2), pp. 294–329. (および "Functors involving c.s.s. complexes", *ibid.*, pp. 330–346).
  * **関連章節**：第0章（事実0.3）、第2章（命題2.8）、第4章（事実4.3）、第10章（命題10.9）
  * **本体系における役割**：随伴関手の概念の創始、左・右Kan拡張（$\mathrm{Lan}_K \dashv K^* \dashv \mathrm{Ran}_K$）の定式化、および幾何学的実現と神経関手の随伴（$|-| \dashv N$：Nerve–Realisation Adjunction）の原典。

* **Kapulkin, Krzysztof, and Peter LeFanu Lumsdaine (2021)**. "The simplicial model of Univalent Foundations (after Voevodsky)." *Journal of the European Mathematical Society*, 23(6), pp. 2071–2126.
  * **関連章節**：第10章（命題10.6(1)）
  * **本体系における役割**：単体的集合の圏 $\mathbf{sSet}$ のQuillenモデル構造（Kan複体）においてVoevodskyの単価公理（Univalence Axiom）が無矛盾に成立することの証明。

* **Kashiwara, Masaki, and Pierre Schapira (2006)**. *Categories and Sheaves*. Grundlehren der mathematischen Wissenschaften, Vol. 332. Springer-Verlag.
  * **関連章節**：第8章（定義8.12、命題8.13、命題8.14）
  * **本体系における役割**：グロタンディーク宇宙サイズを明示した $\mathbf{Ind}$-圏・$\mathbf{Pro}$-圏の体系的構成、自由（余）完備化としての普遍性定理（Theorem 6.1.8）、稠密性・コンパクト対象（レトラクト）の特徴づけ（Proposition 6.1.9・Proposition 6.4.4・Theorem 6.4.5）の標準参照文献。

* **Kelly, G. Max (1974)**. "Doctrinal adjunction." In *Category Seminar (Proceedings Sydney Category Theory Seminar 1972/1973)*, Lecture Notes in Mathematics, Vol. 420, pp. 257–280. Springer-Verlag.
  * **関連章節**：第0章（命題0.4）
  * **本体系における役割**：対称モノイダル圏の間の随伴対 $L \dashv R$ において、左随伴 $L$ が強対称モノイダル関手であるとき右随伴 $R$ に lax 対称モノイダル構造が一意に誘導され、単位・余単位がモノイダル自然変換となること（Doctrinal Adjunction, §1.5）の原典。

* **Kelly, G. Max (1982)**. *Basic Concepts of Enriched Category Theory*. London Mathematical Society Lecture Note Series, Vol. 64. Cambridge University Press. (Reprint: *Reprints in Theory and Applications of Categories*, No. 10, 2005).
  * **関連章節**：第0章（事実0.3、命題0.4）、第2章（命題2.8）、第4章（命題4.2、命題4.4）
  * **本体系における役割**：豊穣圏（$\mathcal{V}$-Category）における重み付き極限・余極限、エンド・コエンド積分計算、豊穣米田の補題とコエンド密度・余密度公式（Theorem 5.1）、および豊穣Kan拡張の標準的参照文献。

* **Kraus, Nicolai, and Christian Sattler (2015)**. "Higher Homotopies in a Hierarchy of Univalent Universes." *ACM Transactions on Computational Logic (TOCL)*, 16(2), Article 18, pp. 1–12.
  * **関連章節**：第0章（備考0.2-A）、第7章（命題7.12）
  * **本体系における役割**：累積的単価宇宙階層 $\{\mathcal{U}_n\}$ において、非退化性と単価性から各宇宙 $\mathcal{U}_n$ が $n$-切断型に収まらない（任意の高次ホモトピー型が生じる）ことの証明。

* **Lai, Hongliang, and Dexue Zhang (2009)**. "Concept lattices of fuzzy contexts: Formal concept analysis vs. rough set theory." *International Journal of Approximate Reasoning*, 50(5), pp. 695–707.
  * **関連章節**：第4章（系4.5）
  * **本体系における役割**：可換クオンタール値関係（$\mathcal{V}$-プロ関手）上の導出作用素 $(I^\uparrow, I^\downarrow)$ と完備 $\mathcal{V}$-束の対応、およびラフ近似作用素との構造比較を与えた基礎論文。

* **Lambek, Joachim (1968)**. "A fixpoint theorem for complete categories." *Mathematische Zeitschrift*, 103(2), pp. 151–161.
  * **関連章節**：第2章（定義2.14）、第6章（定理6.9）、第9章（定理9.11）
  * **本体系における役割**：自己関手 $F$ の始代数 $(\mu F, \mathrm{in}_F)$ および終余代数 $(\nu F, \mathrm{out}_F)$ において、構造射 $\mathrm{in}_F: F(\mu F) \xrightarrow{\sim} \mu F$ および $\mathrm{out}_F: \nu F \xrightarrow{\sim} F(\nu F)$ が必ず同型射（不動点）となることを示すLambekの補題の原典。

* **Lambek, Joachim, and Philip J. Scott (1986)**. *Introduction to Higher Order Categorical Logic*. Cambridge Studies in Advanced Mathematics, Vol. 7. Cambridge University Press.
  * **関連章節**：第1章（定義1.2、公理1.9）、第3章（定義3.7）、第11章（定理11.1(1)）
  * **本体系における役割**：デカルト閉圏と単純型付きラムダ計算、および初等トポスと直観主義高階型理論（Mitchell–Bénabou内部言語）の圏同値（Curry–Howard–Lambek対応）を示した著作。

* **Lawvere, F. William (1963)**. *Functorial Semantics of Algebraic Theories*. Ph.D. Thesis, Columbia University. (Reprint: *Reprints in Theory and Applications of Categories*, No. 5, 2004).
  * **関連章節**：第2章（定義2.12）
  * **本体系における役割**：理論（構文的圏 $\mathbb{T}$）、意味領域（標的圏 $\mathcal{S}$）、およびモデル（構造保存関手 $M: \mathbb{T} \to \mathcal{S}$）を分離する関手意味論（Functorial Semantics）の創始論文。

* **Lawvere, F. William (1969a)**. "Adjointness in foundations." *Dialectica*, 23(3–4), pp. 281–296. (Reprint: *Reprints in Theory and Applications of Categories*, No. 16, 2006).
  * **関連章節**：第2章（事実2.3、系2.4）、第6章（定理6.2）、第11章（定理11.1(3)）
  * **本体系における役割**：概念規定における内包と外延の双対性を随伴関手として捉え、存在量化子 $\exists_f$ と全称量化子 $\forall_f$ が代入（引き戻し）関手 $f^*$ の左随伴・右随伴（$\exists_f \dashv f^* \dashv \forall_f$）であることを示したハイパードクトリン理論の基礎論文。

* **Lawvere, F. William (1969b)**. "Diagonal arguments and cartesian closed categories." In *Category Theory, Homology Theory and their Applications II*, Lecture Notes in Mathematics, Vol. 92, pp. 134–145. Springer-Verlag. (Reprint: *TAC Reprints*, No. 15, 2006).
  * **関連章節**：第3章（命題3.10）、第7章（補題7.17、定理7.20）、第10章（定理10.1、定理10.4）
  * **本体系における役割**：Cantorの定理、Russellのパラドックス、Gödelの第1不完全性定理、およびTarskiの真理定義不可能性定理を、デカルト閉圏における単一の対角線図式として統一した論文。本論文では、その対偶を概念概念の非自己指数性 $\mathbf{C}_i \not\simeq [\mathbf{C}_i, \mathbf{C}_i]$（第7章補題7.17）および外延的真理値 $\Omega$ 上の全射コード化非存在（第3章命題3.10・第10章定理10.1）の証明基盤として用いる。

* **Lawvere, F. William (1973)**. "Metric spaces, generalized logic, and closed categories." *Rendiconti del Seminario Matematico e Fisico di Milano*, 43(1), pp. 135–166. (Reprint: *TAC Reprints*, No. 1, 2002).
  * **関連章節**：第0章（命題0.4）、第4章（定義4.1、命題4.2、命題4.4）、第11章（命題11.2、補題11.6）
  * **本体系における役割**：拡張非負実数半順序集合 $\bar{\mathbb{R}}_+ = ([0, \infty], \ge, +, 0)$ 上の豊穣圏として一般化距離空間（Lawvere空間）を定式化し、論理的含意と距離の三角不等式、および豊穣Kan拡張を統合した基礎論文。

* **Lawvere, F. William (1986)**. "Taking categories seriously." *Revista Colombiana de Matemáticas*, 20, pp. 147–178. (Reprint: *TAC Reprints*, No. 8, 2005).
  * **関連章節**：第4章（命題4.4、命題4.6）
  * **本体系における役割**：米田埋め込みと余米田埋め込みの間のIsbell共役随伴 $\mathcal{O} \dashv \mathrm{Spec}$ および $\bar{\mathbb{R}}_+$-豊穣圏における幾何学的スペクトル・距離空間の包絡に関する洞察。

* **Lawvere, F. William (1991)**. "Intrinsic co-Heyting boundaries and the Leibniz rule in certain toposes." In *Category Theory*, Lecture Notes in Mathematics, Vol. 1488, pp. 279–297. Springer-Verlag.
  * **関連章節**：第5章（命題5.11）、第6章（定理6.6、備考6.6-A）
  * **本体系における役割**：前層トポス等の双ハイティング代数における余ハイティング否定 $\sim A$ と境界作用素 $\partial A = A \land \sim A$ の定式化、および対立と境界を媒介とする圏論的弁証法の基礎論文。

* **Lawvere, F. William (2007)**. "Axiomatic cohesion." *Theory and Applications of Categories*, 19(3), pp. 41–49.
  * **関連章節**：第4章（備考4.6-A）、第6章（備考6.6-A）
  * **本体系における役割**：凝集トポスの 4 連随伴 $\Pi_0 \dashv \Delta_0 \dashv \Gamma \dashv \nabla$ および離散化・密着化随伴対 $\flat \dashv \sharp$ の公理化。本体系では基礎公理に組み込まず、連続性・空間性を扱う際の局所サイト仕様パラメータ（第3種モジュール）として位置づける。

* **Lehmann, Fritz, and Rudolf Wille (1995)**. "A triadic approach to formal concept analysis." In *Conceptual Structures: Applications, Implementation and Theory (ICCS 1995)*, Lecture Notes in Computer Science, Vol. 954, pp. 32–43. Springer-Verlag.
  * **関連章節**：第4章（備考4.5-A）
  * **本体系における役割**：3項関係（三項文脈）に基づく多項形式概念分析（Triadic FCA）と三項束（trilattice）の代数構造を導入した原典。

* **Lumsdaine, Peter LeFanu, and Michael A. Warren (2015)**. "The local universes model: An overlooked coherence construction for dependent type theories." *ACM Transactions on Computational Logic*, 16(3), Article 23, pp. 1–31.
  * **関連章節**：第9章（備考 9.2-A）
  * **本体系における役割**：局所デカルト閉圏における引き戻しの非一意性（コヒーレンス問題）を局所宇宙構成により解消し、厳密な CwF を構成する標準手法の原典。

* **Lurie, Jacob (2009)**. *Higher Topos Theory*. Annals of Mathematics Studies, Vol. 170. Princeton University Press.
  * **関連章節**：第0章（公理 0.1、定理 0.2）、第3章（命題3.3）、第7章（定義 7.1）、第9章（定義9.1、命題9.2）、第10章（命題10.6(1)(2)）
  * **本体系における役割**：$(\infty, 1)$-トポス $\mathbf{Con}_\infty$ の基礎理論、切断階層 $\tau_{\le n}$、特に1-トポスをなす $0$-切断充満部分圏 $\tau_{\le 0}\mathbf{Con}_\infty$ と一般にはトポスとならないホモトピー圏 $\mathrm{h}\mathbf{Con}_\infty$ の区別（Proposition 5.5.6.18, Remark 6.5.1.4）、単価な対象分類子 $\mathcal{U}_i^{\mathrm{int}}$ の存在定理（Definition 6.1.6.4, Theorem 6.1.6.8）、および高次トポスにおけるSeifert–van Kampenの定理の根拠。

* **Mac Lane, Saunders (1998)**. *Categories for the Working Mathematician* (2nd ed.). Graduate Texts in Mathematics, Vol. 5. Springer-Verlag.
  * **関連章節**：第0章（事実0.3）、第1章〜第6章全般
  * **本体系における役割**：圏論全般の標準参照書。特に第X章（Kan拡張の点ごとのエンド・コエンド公式：Theorem X.3.1, X.4.1）および第VI章（モナドとBeckのモナド性定理：Theorem VI.7.1）。

* **Mac Lane, Saunders, and Ieke Moerdijk (1992)**. *Sheaves in Geometry and Logic: A First Introduction to Topos Theory*. Universitext. Springer-Verlag.
  * **関連章節**：第1章（事実1.12）、第2章（事実2.3）、第4章（事実4.3）、第5章（事実5.3、命題5.7、定理5.10）、第8章（事実8.4）
  * **本体系における役割**：層トポス、スライス圏の基本随伴トリプル（Theorem IV.7.2）、Lawvere–Tierney位相とブール化部分トポス $\mathrm{Sh}_{\neg\neg}$（Chapter V.1–V.3, VI.1）、Kripke–Joyal強制意味論（Theorem VI.6.1）、および分類トポスとDiaconescuの定理（Chapter VII, VIII）の標準的証明文献。

* **Makkai, Michael, and Gonzalo E. Reyes (1977)**. *First Order Categorical Logic: Model-Theoretical Methods in the Theory of Topoi and Related Categories*. Lecture Notes in Mathematics, Vol. 611. Springer-Verlag.
  * **関連章節**：第8章（定義8.1〜定理8.5）、第11章（定理11.1(3)）
  * **本体系における役割**：コヒーレント論理・幾何論理の構文サイト $(\mathcal{C}_{\mathbb{T}}, J_{\mathbb{T}})$ の構成、分類トポス $\mathcal{E}[\mathbb{T}]$ の存在と普遍モデル $U_{\mathbb{T}}$ の引き戻しによるモデル表現定理の標準文献。

* **Mikkelsen, Christian Juul (1976)**. *Lattice Theoretic and Logical Aspects of Elementary Topoi*. Aarhus Universitet, Various Publications Series, No. 25.
  * **関連章節**：第1章（公理1.9(G2)）
  * **本体系における役割**：初等トポスにおいて、有限極限・デカルト閉性・部分対象分類子（G1, G3, G4）から有限余極限の存在（G2）が定理として導出されることの証明（Paréのモナド性証明と並ぶ古典的結果）。

* **Quillen, Daniel (1973)**. "Higher algebraic K-theory: I." In *Algebraic K-Theory I: Higher K-Theories*, Lecture Notes in Mathematics, Vol. 341, pp. 85–147. Springer-Verlag.
  * **関連章節**：第4章（命題4.9(1)）
  * **本体系における役割**：圏の単体的神経 $N(\mathcal{A})$ において、自然変換が単体的ホモトピーを誘導し、特に始対象または終対象を持つ圏（例えば終対象 $0$ を持つ $\bar{\mathbb{R}}_+$）の神経がホモトピー的に可縮（$|N(\bar{\mathbb{R}}_+)| \simeq *$）となることの証明根拠（Quillen's Theorem A / Corollary 2）。

* **Reyes, Gonzalo E., and Houman Zolfaghari (1996)**. "Bi-Heyting algebras, toposes and modalities." *Journal of Philosophical Logic*, 25(1), pp. 25–43.
  * **関連章節**：第5章（命題5.11）
  * **本体系における役割**：前層トポスにおける完備双ハイティング代数構造と、ハイティング否定 $\neg$・余ハイティング否定 $\sim$・境界作用素 $\partial$ が誘導する様相構造の体系的分析。

* **Riehl, Emily, and Michael Shulman (2017)**. "A type theory for synthetic $\infty$-categories." *Higher Structures*, 1(1), pp. 147–224.
  * **関連章節**：第9章（定義9.6、命題9.7）
  * **本体系における役割**：単体的ホモトピー型理論（Simplicial HoTT）において、Segal条件とRezk完備性（局所単価性）を満たすRezk型を導入し、対称な同一性パス空間 $\mathrm{Id}_A(x, y) \simeq \mathrm{iso}_A(x, y)$ と非対称な有向ホム型 $\mathrm{hom}_A(x, y)$ を両立させる構成的枠組み。

* **Rijke, Egbert, Michael Shulman, and Bas Spitters (2020)**. "Modalities in homotopy type theory." *Logical Methods in Computer Science*, 16(1), pp. 2:1–2:79.
  * **関連章節**：第9章（定義9.4、命題9.5、備考9.5-A）
  * **本体系における役割**：単価 $(\infty, 1)$-トポス（HoTT）における反射的様相（$\Sigma$-閉包を持つ冪等モナド）と引き戻し安定な直交分解系との同値性、アクセス可能様相の交わり、ならびに高次開様相 $\bigcirc_P$・閉様相 ${\Large\bullet}_P$ による断裂四角形（Fracture Square）の標準的基礎文献。

* **Shen, Lili, and Dexue Zhang (2013)**. "The concept lattice functors." *International Journal of Approximate Reasoning*, 54(1), pp. 166–183.
  * **関連章節**：第4章（系4.5）
  * **本体系における役割**：可換クオンタール $\mathcal{V}$ 上の豊穣圏・プロ関手極性と Isbell 共役・概念束関手の関係を定式化した論文。

* **Shulman, Michael (2018)**. "Brouwer's fixed-point theorem in real-cohesive homotopy type theory." *Mathematical Structures in Computer Science*, 28(6), pp. 856–941.
  * **関連章節**：第9章（備考9.5-A）
  * **本体系における役割**：凝集ホモトピー型理論（Real-cohesive HoTT）における平坦コモナド $\flat$ と二重文脈クリスプ型理論（Crisp Type Theory）の定式化（本体系では基礎公理外の追加的サイト仕様モジュールとして位置づける参照点）。

* **Shulman, Michael (2019)**. "All $(\infty, 1)$-toposes have strict univalent universes." Preprint, `arXiv:1904.07004`.
  * **関連章節**：第0章（公理 0.1）、第7章（定義 7.1）、第9章（定義 9.1、備考 9.2-A）、第10章（命題 10.6(1)）
  * **本体系における役割**：任意の Grothendieck $(\infty, 1)$-トポスが厳密な累積的単価宇宙階層 $\{\mathcal{U}_\alpha\}$ を備えるモデル表示を持ち、ホモトピー型理論（HoTT）のモデルとなることを証明した基礎定理。

* **The Univalent Foundations Program (2013)**. *Homotopy Type Theory: Univalent Foundations of Mathematics* (HoTT Book). Institute for Advanced Study, Princeton.
  * **関連章節**：第3章（命題3.3）、第9章（定義9.1、系9.13、命題9.14）、第10章（命題10.3、定理10.4）
  * **本体系における役割**：マルティン＝レーフ同一性型 $\mathrm{Id}_A(x, y)$、$n$-切断階層、Voevodskyの単価公理、高次帰納的型（円周 $S^1$ とホモトピー押し出し）、ホモトピーファイバー $\mathrm{fib}_b(f)$、およびブール型 $\mathbf{2}$ の自己同値 $\mathrm{not}$ が単価宇宙 $\mathcal{U}_0$ 内に生成する非自明な1-ループ $\pi_1(\mathcal{U}_0, \mathbf{2}) \cong \mathbb{Z}/2\mathbb{Z}$ の標準的教科書。

* **Tierney, Myles (1972)**. "Sheaf theory and the continuum hypothesis." In *Toposes, Algebraic Geometry and Logic*, Lecture Notes in Mathematics, Vol. 274, pp. 13–42. Springer-Verlag.
  * **関連章節**：第8章（命題8.13）
  * **本体系における役割**：Cohenの強制法（ジェネリック拡大）を層トポス・Lawvere–Tierney位相・幾何学的射の引き戻しとしてトポス論的に再定式化した古典論文。

* **Voevodsky, Vladimir (2010)**. "The equivalence axiom and univalent models of type theory." (Talk at CMU, February 2010; arXiv:1402.5556).
  * **関連章節**：第0章（公理 0.1）、第7章（定義 7.1）、第9章（定義9.1）
  * **本体系における役割**：単価公理（Univalence Axiom：$\mathrm{Id}_{\mathcal{U}}(A, B) \simeq (A \simeq B)$）とホモトピー型理論の創始。

* **Waterhouse, William C. (1972)**. "An empty inverse limit." *Proceedings of the American Mathematical Society*, 36(2), p. 618.
  * **関連章節**：第8章（命題8.14(3)）
  * **本体系における役割**：すべての遷移写像が全射であっても逆極限が空集合となり得る非可算余フィルター逆系の簡潔な反例（可算逆系に対する従属選択公理 DC との境界を画定する参照点）。

* **Wille, Rudolf (1982)**. "Restructuring lattice theory: An approach based on hierarchies of concepts." In *Ordered Sets*, NATO Advanced Study Institutes Series, Vol. 83, pp. 445–470. Reidel, Dordrecht.
  * **関連章節**：第4章（系4.5、備考4.5-B）、第11章（表11.2）
  * **本体系における役割**：形式的文脈 $(G, M, I)$・反変ガロア接続・概念束 $\mathfrak{B}(G, M, I)$ および概念束の基本定理を確立した形式概念分析（FCA）の創始論文。

* **Willerton, Simon (2013)**. "Tight spans, Isbell completions and semi-tropical modules." *Theory and Applications of Categories*, 28(22), pp. 696–732.
  * **関連章節**：第4章（命題4.4、系4.5、命題4.6）、第11章（補題11.6(1)）
  * **本体系における役割**：$\bar{\mathbb{R}}_+$-豊穣圏におけるIsbell共役 $\mathcal{O} \dashv \mathrm{Spec}$ の不動点部分圏（Isbell包絡）が、距離空間のTight Span（Dress 1984 / Isbell 1964）および熱帯幾何的Legendre–Fenchel変換と一致することの詳細な証明。

---

<a id="sec-ref-2"></a>

<a id="toc-heading-84"></a>
## 2. 数理論理学・不完全性・構成的算術（Mathematical Logic, Incompleteness & Constructive Arithmetic）

* **Feferman, Solomon (1962)**. "Transfinite recursive progressions of axiomatic theories." *The Journal of Symbolic Logic*, 27(3), pp. 259–316.
  * **関連章節**：第0章（定義0.9）、第6章（定義6.14、定理6.15）、第9章（定義9.9、定理9.11）
  * **本体系における役割**：算術的理論 $\mathbb{T}$ に自身の無矛盾性命題 $\mathrm{Con}(\mathbb{T})$ や一様反映原理を段階的に付加していくTuring–Feferman反省進行列（Reflective Progressions）の原典であり、本体系における1段階哲学関手（自己反省拡張関手）$\mathrm{Philo}_0(\mathbb{T}) = \mathbb{T} + \mathrm{Con}(\mathbb{T})$ の証明論的基盤。

* **Girard, Jean-Yves (1972)**. *Interprétation fonctionnelle et élimination des coupures de l'arithmétique d'ordre supérieur*. Thèse d'État, Université Paris VII. (および Hurkens, Antonius J. C. 1995, "A simplification of Girard's paradox", in *TLCA 1995*, LNCS Vol. 902, pp. 266–278).
  * **関連章節**：第0章（公理 0.1、命題 0.11(5)）、第10章（定理 10.4(2)）、第12章（定理 12.4(5)）
  * **本体系における役割**：自己所属宇宙 $\mathcal{U} : \mathcal{U}$ を許容する型理論において任意の型が有居（矛盾）となる Girard–Hurkens パラドックスの原典。本体系における累積的単価宇宙階層 $\mathcal{U}_0 \rightarrowtail \mathcal{U}_1 \rightarrowtail \cdots$ 要請の直接的根拠。

* **Gödel, Kurt (1931)**. "Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I." *Monatshefte für Mathematik und Physik*, 38(1), pp. 173–198.
  * **関連章節**：第0章（定義0.9）、第4章（命題4.11）、第6章（定理6.15）、第9章（定義9.9、定理9.12、命題9.14）、第10章（定理10.4）、第12章（第12.2節）
  * **本体系における役割**：初等算術を含む無矛盾な有限提示理論 $\mathbb{T}$ が自身の無矛盾性 $\mathrm{Con}(\mathbb{T})$ を証明できないこと（第2不完全性定理）の原典。本体系では、これにより1段階反省拡張の非不動点性 $\mathrm{Philo}_0(\mathbb{T}) \not\simeq \mathbb{T}$ および終余代数 $\mathrm{Verity} \in \partial\mathbf{Th}$ の本質像からの排除（定理9.12）が証明される。

* **Troelstra, Anne Sjerp, and Dirk van Dalen (1988)**. *Constructivism in Mathematics: An Introduction*, Vols. I & II. Studies in Logic and the Foundations of Mathematics, Vols. 121 & 123. North-Holland.
  * **関連章節**：第9章（命題9.14(1)）
  * **本体系における役割**：直観主義一階述語論理およびHeyting算術 $\mathrm{HA}$ のKripke完全性定理（Vol. I, Chapter 2, Theorem 6.8）の標準文献であり、$\mathbb{T} \nvdash_{\mathrm{HA}} \mathrm{Con}(\mathbb{T})$ から直観主義Kripkeモデル亜群における忘却関手のホモトピーファイバー空性 $\mathrm{Fib}_{\mathcal{K}_0}(U_{\pi_{\mathbb{T}}}) = \varnothing$ を導出する根拠。


---

<a id="sec-ref-3"></a>

<a id="toc-heading-85"></a>
## 3. 形式認識論・動的認識論理・確率・最適輸送・情報理論（Formal Epistemology, Belief Revision, Probability & Optimal Transport）

* **Abramsky, Samson, and Adam Brandenburger (2011)**. "The sheaf-theoretic structure of non-locality and contextuality." *New Journal of Physics*, 13(11), 113036.
  * **関連章節**：第8章（命題8.10）
  * **本体系における役割**：文脈依存的な観測系や確率モデルにおいて、局所的には整合的な割り当て（局所切断）が存在しながら大域的な貼り合わせ（大域切断）が存在しない現象を、層理論およびČechコホモロジー障害として定式化する枠組み。

* **Alchourrón, Carlos E., Peter Gärdenfors, and David Makinson (1985)**. "On the logic of theory change: Partial meet contraction and revision functions." *The Journal of Symbolic Logic*, 50(2), pp. 510–530.
  * **関連章節**：第11章（定義11.3、定理11.4）
  * **本体系における役割**：信念拡大（Expansion $K + \varphi$）、信念縮小（Contraction $K \div \varphi$）、信念改訂（Revision $K * \varphi$）に関するAGM公準（K\*1〜K\*8）を定式化した形式認識論の基礎論文。

* **Baltag, Alexandru, Lawrence S. Moss, and Sławomir Solecki (1998)**. "The logic of public announcements, common knowledge, and private suspicions." In *Proceedings of the 7th Conference on Theoretical Aspects of Rationality and Knowledge (TARK 1998)*, pp. 43–56.
  * **関連章節**：第11章（定義11.3(2)、定理11.4(1)、定理11.5(1)）
  * **本体系における役割**：動的認識論理（Dynamic Epistemic Logic; DEL）における公開告知作用素 $[!E]\varphi$、アクション・モデル、および共通知識の更新構造の定式化。

* **Cho, Kensuke, and Bart Jacobs (2019)**. "Disintegration and Bayesian inversion via string diagrams." *Mathematical Structures in Computer Science*, 29(7), pp. 938–971.
  * **関連章節**：第11章（定理11.7）
  * **本体系における役割**：マルコフ圏および確率モナドにおける条件付き確率分解（disintegration）とベイズ反転の圏論的定式化。

* **Csiszár, Imre (1975)**. "I-divergence geometry of probability distributions and minimization problems." *The Annals of Probability*, 3(1), pp. 146–158.
  * **関連章節**：第11章（定理11.7(1)(2)）
  * **本体系における役割**：Kullback–Leibler情報量（$I$-divergence）$D_{\mathrm{KL}}(Q \parallel P)$ の最小化問題（情報射影 / $I$-projection）の幾何学を定式化し、ベイズ条件付けおよびJeffrey更新が線形制約集合上への一意なKL直交射影に一致することの数学的証明基盤。

* **Fitch, Frederic B. (1963)**. "A logical analysis of some value concepts." *The Journal of Symbolic Logic*, 28(2), pp. 135–142.
  * **関連章節**：第11章（定理11.5(2)）
  * **本体系における役割**：「すべての真なる命題は可知である（$P \to \Diamond K P$）」という検証主義的仮定から、古典論理のもとでは「すべての真なる命題は現に知られている（$P \to K P$：全知性）」が導かれてしまうFitchの可知性パラドックス（Paradox of Knowability）の原典。

* **Fritz, Tobias (2020)**. "A synthetic approach to Markov kernels, conditional independence and theorems on sufficient statistics." *Advances in Mathematics*, 370, 107239.
  * **関連章節**：第11章（定理11.7、備考11.7-A）
  * **本体系における役割**：確率的遷移核（Kleisli射）を射とする対称モノイダル圏としてのマルコフ圏（Markov Categories）の公理化。

* **Giry, Michèle (1982)**. "A categorical approach to probability theory." In *Categorical Aspects of Topology and Analysis*, Lecture Notes in Mathematics, Vol. 915, pp. 68–85. Springer-Verlag.
  * **関連章節**：第11章（定理11.7）
  * **本体系における役割**：可測空間の圏 $\mathbf{Meas}$（およびポーランド空間の圏）上の確率測度空間関手が、ディラック測度を単位 $\delta$、積分平均化を乗法 $\mu$ とするモナド（Giryモナド $\mathcal{G}$）をなし、そのKleisli射がマルコフ遷移核に一致することを証明した圏論的確率論の原典。

* **Grove, Adam (1988)**. "Two modellings for theory change." *Journal of Philosophical Logic*, 17(2), pp. 157–170.
  * **関連章節**：第11章（定理11.4(2)）
  * **本体系における役割**：AGM信念改訂公準 K\*1〜K\*8 を満たす改訂作用素が、Stone表現空間（可能世界空間）上の球体系（System of Spheres $\{U_\alpha\}$：最小整合球 $U_{\alpha_{\min}(E)}$ との交差）によって特徴づけられることを証明した表現定理の原典。

* **Jackson, Matthew (2006)**. *A Sheaf Theoretic Approach to Measure Theory*. Ph.D. Thesis, University of Pittsburgh.
  * **関連章節**：第11章（備考11.7-A）
  * **本体系における役割**：層論的・トポス内部的な測度論の構成を与え、外部圏 $\mathbf{Meas}$ 上のGiryモナドを一般トポス内部へ拡張する際の参照文献。

* **Jeffrey, Richard C. (1965)**. *The Logic of Decision*. McGraw-Hill. (2nd ed., University of Chicago Press, 1983).
  * **関連章節**：第11章（定理11.7(2)）
  * **本体系における役割**：観測証拠が100%の確実性（$Q(E)=1$）ではなく可測分割 $\{E_k\}$ 上の確率分布 $\{q_k\}$（ソフトな証拠）として与えられた際の確率更新規則（Jeffrey's Rule of Conditioning）の原典。

* **Kantorovich, Leonid V. (1942)**. "On the translocation of masses." *Doklady Akademii Nauk SSSR*, 37(7–8), pp. 227–229. (および Kantorovich, L. V., and G. S. Rubinstein 1958).
  * **関連章節**：第11章（補題11.6(2)）
  * **本体系における役割**：最適輸送問題におけるKantorovich双対性と、1-Wasserstein距離が1-Lipschitzポテンシャル関数に関する双対上限に一致すること（Kantorovich–Rubinstein双対定理）の原典。

* **Litvinov, Grigori L. (2007)**. "The Maslov dequantization, idempotent and tropical mathematics: A brief introduction." *Journal of Mathematical Sciences*, 140(3), pp. 426–444.
  * **関連章節**：第11章（命題11.2(3)）
  * **本体系における役割**：プランク定数に対応するパラメータ $\varepsilon \downarrow 0$ の対数変換極限（Maslov脱量子化：$\lim_{\varepsilon \downarrow 0} (-\varepsilon \ln(e^{-a/\varepsilon} + e^{-b/\varepsilon})) = \min(a, b)$）によって、通常の確率半環が熱帯（トロピカル）半環へと連続的に退化する構造の数学的解説。

* **Plaza, Jan (1989)**. "Logics of public communications." In *Proceedings of the 4th International Symposium on Methodologies for Intelligent Systems (ISMIS 1989)*, pp. 201–216. (Reprint: *Synthese*, 158(2), 2007, pp. 165–179).
  * **関連章節**：第11章（定義11.3(2)、定理11.4(1)）
  * **本体系における役割**：公開告知論理（Public Announcement Logic; PAL）の創始と還元公理系の定式化。

* **Simpson, Alex (2017)**. "Probability sheaves and the Giry monad." In *7th Conference on Algebra and Coalgebra in Computer Science (CALCO 2017)*, LIPIcs, Vol. 72.
  * **関連章節**：第11章（備考11.7-A）
  * **本体系における役割**：標本空間で添字付けられた前層トポス上の確率層（Probability Sheaves）と条件付き独立性・Giryモナドの対応を定式化した参照文献。

* **Spohn, Wolfgang (1988)**. "Ordinal conditional functions: A dynamic theory of epistemic states." In *Causation in Decision, Belief Change, and Statistics II*, pp. 105–134. Kluwer Academic Publishers. (および *The Laws of Belief: Ranking Theory and Its Philosophical Applications*, Oxford University Press, 2012).
  * **関連章節**：第11章（命題11.2(3)）
  * **本体系における役割**：不確実性の度合いを非負整数または非負実数の不信度 $\kappa(A) \in [0, \infty]$（$\kappa(A \cup B) = \min(\kappa(A), \kappa(B))$）として表現するランキング理論（Ordinal Conditional Functions）の原典。本体系では命題11.2(3)において確率測度のMaslov脱量子化極限およびGrove球体系のメゾ領域計量表現として導出される。

* **van Benthem, Johan (2011)**. *Logical Dynamics of Information and Interaction*. Cambridge University Press.
  * **関連章節**：第11章（定義11.3、定理11.4、定理11.5）
  * **本体系における役割**：動的認識論理（DEL）、信念改訂、およびマルチエージェント間の情報更新の総合的体系書。

* **Vickers, Steven (1989)**. *Topology via Logic*. Cambridge Tracts in Theoretical Computer Science, Vol. 5. Cambridge University Press.
  * **関連章節**：第8章（備考8.3-B）
  * **本体系における役割**：幾何論理（有限連言・任意選言・存在量化）を「有限的に確証可能な観察の論理」として特徴づけ、ロケールおよびトポス理論と接続する標準文献。

* **Vickers, Steven (2008)**. "A localic theory of lower and upper integrals." *Mathematical Logic Quarterly*, 54(1), pp. 109–123.
  * **関連章節**：第11章（備考11.7-A）
  * **本体系における役割**：局所コンパクト空間の内部ロケール表現における下積分・上積分および内部測度論の構成を与える参照文献。

* **Villani, Cédric (2009)**. *Optimal Transport: Old and New*. Grundlehren der mathematischen Wissenschaften, Vol. 338. Springer-Verlag.
  * **関連章節**：第11章（補題11.6(2)）
  * **本体系における役割**：ポーランド距離空間上の最適輸送理論、Kantorovich–Rubinstein双対定理（Theorem 5.10 & Particular Case 5.16）、および1-Wasserstein距離 $W_1(P, Q)$ の標準的参照書。

* **Williamson, Timothy (1982 / 1988)**. "Intuitionism disproved?" *Analysis*, 42(4), pp. 203–207 (1982) / "Knowability and constructivism", *The Philosophical Quarterly*, 38(153), pp. 422–432 (1988). (および *Knowledge and its Limits*, Oxford University Press, 2000).
  * **関連章節**：第11章（定理11.5(2)）
  * **本体系における役割**：直観主義論理のもとでは、Fitchの対角命題 $P \land \neg K(P)$ の不可知性から導かれるのは二重否定 $P \le \neg\neg K(P)$ にとどまり、排中律（二重否定除去）が成り立たない限り全知性 $P \le K(P)$ へは崩壊しないという論理的構造の分析。

---

<a id="sec-ref-4"></a>

<a id="toc-heading-86"></a>
## 4. 言語哲学・論理哲学・形而上学・思想史（Philosophy of Language, Logic, Metaphysics & History of Ideas）

* **Agamben, Giorgio (1999)**. *Potentialities: Collected Essays in Philosophy* (ed. and trans. Daniel Heller-Roazen). Stanford University Press.
  * **関連章節**：第6章（備考6.12-B）
  * **本体系における役割**：ハイデガー読解において *Faktizität*（存在そのものの現事実性）と *Tatsächlichkeit*（既成的な事象的事実性）を区別する概念的参照点。本体系では前者を圏外の無規定起点 $W = \mathbf{1}_{\mathrm{Cat}}$、後者をスライス基底 $X$ および直積コモナド $T_X$ として分離する。

* **Albert, Hans (1968)**. *Traktat über kritische Vernunft* (『批判的理性論考』). J. C. B. Mohr (Paul Siebeck), Tübingen.
  * **関連章節**：第12章（備考 12.5-B）
  * **本体系における役割**：究極的基礎づけの不可能性を示すミュンヒハウゼンのトリレンマ（無限後退・循環・独断的中断）の定式化。本体系の系 12.5（哲学の不可能性定理）との哲学的対照参照点。

* **Aristotle (アリストテレス)**. *Organon (Categories, Prior Analytics, Posterior Analytics, Topics)* / *Metaphysics*.
  * **関連章節**：第3章（定義3.1、備考3.3-B、定義3.5）、第4章（命題4.8）
  * **本体系における役割**：類（Genus $G$）と種差（Differentia $D$）による本質的定義（第3章定義3.1のファイバー積 $G \times_S D$）および「何であるか（$\tau\acute{\iota}\;\tilde{\eta}\nu\;\varepsilon\tilde{\iota}\nu\alpha\iota$：本質）」の古典的源泉。

* **Arnauld, Antoine, and Pierre Nicole (1662)**. *La Logique, ou l'art de penser* (ポル・ロワイヤル論理学).
  * **関連章節**：第1章（命題1.4、備考1.4-B）、第2章（命題2.8、備考2.8-B）
  * **本体系における役割**：概念の「内包（Comprehension / Intension）」と「外延（Extension）」の明確な区別と反比例則の古典的定式化。本体系では第1章命題1.4において米田埋め込み $y$（スライス圏）と余米田埋め込み $z$（余スライス圏）の反変双対性として証明される。

* **Asher, Nicholas, and Alex Lascarides (2003)**. *Logics of Conversation*. Cambridge University Press.
  * **関連章節**：第11章（第11.5節 命題11.9(3)(4)・表11.1b・備考11.9-B）
  * **本体系における役割**：分節化談話表示理論（SDRT）において、談話接続詞を非単調推論に基づく修辞的談話関係（$\mathrm{Result}, \, \mathrm{ViolatedExpectation}, \, \mathrm{Narration}$ 等）として定式化した標準文献。本体系では命題11.9(3)において、Grove球体系上の期待保存球と期待違反に伴う相対的外延的批判関手 $\mathcal{K}_i^\exists = \Sigma_i$ として統合される。

* **Austin, J. L. (1962)**. *How to Do Things with Words*. Oxford University Press.
  * **関連章節**：第11章（第11.5節 命題11.8・表11.1・備考11.8-B）
  * **本体系における役割**：事実確認的発言（Constative）と行為遂行的発言（Performative）の区分および発話内力（Illocutionary Force）を、共有文脈スライス圏 $\mathbf{Con}/X$ の内部命題評価と基底 $X$ 自体の関手的書き換え（随伴トリプル $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$）として定式化する語用論的基盤。

* **Bateson, Gregory (1972)**. *Steps to an Ecology of Mind*. Chandler Publishing Company.
  * **関連章節**：第6章（第6.2節 定理6.4）、第11章（第11.5節 表11.1・備考11.8-B）
  * **本体系における役割**：離脱不能な拘束文脈 $X$ における排反規範の賦課（ダブルバインド / 二重拘束）をスライス圏内部の決定不能状態としてモデル化し、外延的批判関手 $\mathcal{K}_X^{\exists} = \Sigma_{!_X}$ の終対象非保存性による文脈 $X$ 自体の対象化（メタコミュニケーションによる脱出）と対応づける参照枠。

* **Blakemore, Diane (2002)**. *Relevance and Linguistic Meaning: The Semantics and Pragmatics of Discourse Markers*. Cambridge University Press.
  * **関連章節**：第11章（第11.5節 命題11.9(4)・表11.1b・備考11.9-B）
  * **本体系における役割**：関連性理論に基づき、談話標識の意味を「概念的意味」ではなく推論過程を制御する「手続き的意味」として位置づけた文献。本体系では、固定スライス圏 $\mathbf{Con}/X$ の内部対象とスライス基底を遷移・改訂させる関手作用素族の対比に対応する。

* **Brandom, Robert B. (1994)**. *Making It Explicit: Reasoning, Representing, and Discursive Commitment*. Harvard University Press. (および *Between Saying and Doing: Towards an Analytic Pragmatism*, Oxford University Press, 2008).
  * **関連章節**：第5章（命題5.4）、第11章（定理11.1(4)）
  * **本体系における役割**：概念の意味を実質的推論（Material Inference）と実質的両立不可能性（Material Incompatibility）のネットワークによって規定する推論主義（Inferentialism）。本体系ではトポス内の部分対象間の順序射 $P \le Q$ と直観主義的擬補元 $P \times_X Q \cong 0$（命題5.4）として包摂される。

* **Brown, Penelope, and Stephen C. Levinson (1987)**. *Politeness: Some Universals in Language Usage*. Cambridge University Press.
  * **関連章節**：第11章（第11.5節 表11.1c・備考11.10-A）
  * **本体系における役割**：フェイス侵害度に基づくポライトネス理論の標準文献。本体系では聴者スライス $\mathbf{Con}/X_H$ の変更準距離 $d$ と開位相 $j_E$ による未決定余白保存として Tier 2 モデルを与えつつ、社会的権力差・対人距離・情緒的配慮の実質を Tier 3（領域固有剰余）へ切り分ける参照点となる。

* **Deleuze, Gilles (1968)**. *Différence et Répétition* (差異と反復). Presses Universitaires de France.
  * **関連章節**：第12章（命題12.3、備考12.3-B）
  * **本体系における役割**：同一性（静性）に従属しない根源的な差異（動性・生成）を第1原理として措定する差異の哲学の代表典拠。本体系では第12章命題12.3において、静性（受容・同一性・極限・離散）と動性（作用・差異・余極限・連続）は単一高次トポス $\mathbf{Con}_\infty$ における双対対・観測解像度・豊穣化基底の相対的両極であり、差異を新基底 $Y$ へ据え直す転回も $\mathcal{K}_i^\exists(\mathbf{1}_{/Y}) \not\simeq \mathbf{1}_{/\mathbf{1}}$ により再相対化される基底変換にすぎないことが示される。

* **Eco, Umberto (1976 / 1984 / 1990 / 1992 / 1993)**. *A Theory of Semiotics* (1976) / *Semiotics and the Philosophy of Language* (1984) / *The Limits of Interpretation* (1990) / *Interpretation and Overinterpretation* (with R. Rorty, J. Culler & C. Brooke-Rose, ed. S. Collini, Cambridge University Press, 1992) / *La ricerca della lingua perfetta nella cultura europea* (1993; 英訳 *The Search for the Perfect Language*, Blackwell, 1995).
  * **関連章節**：第3章（備考3.2-B、備考3.3-B）、第6章（備考6.5-B）、第7章（備考7.16-B）、第8章（備考8.6-B）、第12章（備考12.5-B）
  * **本体系における役割**：静的辞書モデル（ポルフュリオスの樹）からリゾーム状百科事典モデル（および文脈によって局所的に切り出される「規制された百科事典」）への転換、パース的記号過程と「ヘルメス的漂流（過剰解釈）」の分離、テクストの意図（*Intentio Operis*）による解釈と使用の区別、および単一「完全言語」の不可能性と翻訳実践の擁護。本体系ではそれぞれ、非木的トポス構造と局所スライス・二重否定層化（第3章・第6章）、類型2免疫化構造の命題7.15による階層上昇解体（第7章）、構造保存関手 $M : \mathcal{C}_{\mathbb{T}} \to \mathcal{S}$ と非構造保存的基底変換 $\Sigma_f$ の保存強度階層（第8章）、および系12.5・非充満な表現関手 $\mathrm{GTC}$・幾何学的射による翻訳往復（第12章）と対照される。

* **Fauconnier, Gilles, and Mark Turner (2002)**. *The Way We Think: Conceptual Blending and the Mind's Hidden Complexities*. Basic Books.
  * **関連章節**：第3章（定義3.2、命題3.3、備考3.3-B）
  * **本体系における役割**：2つの入力メンタルスペース $M_1, M_2$ を共通の総称スペース $C$ を介して融合し創発的構造を生む「概念ブレンディング」理論（Goguen 1999による圏論的余極限モデルを含む）。本体系では第3章命題3.3において高次トポス $\mathbf{Con}_\infty$ のホモトピー押し出し $M_1 \amalg_C^{\mathbb{L}} M_2$ と基本群 $\pi_1 \neq 0$ の創発として定式化される。

* **Fichte, Johann Gottlieb (1794/1795)**. *Grundlage der gesamten Wissenschaftslehre* (全知識学の基礎). Gabler.
  * **関連章節**：第6章（第6.6節 命題6.13）、第7章（第7.3節 定義7.9・命題7.10・備考7.11-B）、第11章（第11.5節 命題11.8(4)）
  * **本体系における役割**：客観的所与としての「事実（Tatsache）」と自己措定的行為としての「事行（Tathandlung）」の対比を、外部基底に依存する一般概念と、単価宇宙階層 $\{\mathcal{U}_i\}$ において述語的自己充足性 $\Phi_A(A) = \top$ および関手的不動点同値性 $p_A : \Psi_A(A) \xrightarrow{\sim} A$ を満たす形式的閉包対象・全規定的自己規定的対象（および宣言型発話の不動点同値）の対比として解釈する思想史的参照点。

* **Frege, Gottlob (1891 / 1892)**. *Funktion und Begriff* (1891) / "Über Sinn und Bedeutung", *Zeitschrift für Philosophie und philosophische Kritik*, 100, pp. 25–50 (1892).
  * **関連章節**：第1章（定義1.2、定義1.7）、第3章（定義3.7）、第9章（定義9.1）
  * **本体系における役割**：概念を不飽和な関数（特性射 $\chi_P: X \to \Omega$）として捉える発想、および外延的指示対象（Bedeutung：$0$-切断像）とそこへ至る与えられ方の経路（Sinn：高次パス空間 $\mathrm{Id}_A(x, y)$ の軌跡）の区別。

* **Gallin, Daniel (1975)**. *Intensional and Higher-Order Modal Logic*. North-Holland.
  * **関連章節**：第11章（定理11.1(2)）
  * **本体系における役割**：Montague可能世界内包意味論を2ソート高階型理論 $\mathsf{TY}_2$ として定式化した標準文献。本体系ではスライス・トポス $\mathbf{Con}/W$ および指数対象 $A^W$ のデカルト閉構造として解釈される。

* **Gärdenfors, Peter (2000)**. *Conceptual Spaces: The Geometry of Thought*. MIT Press.
  * **関連章節**：第4章（定義4.7、命題4.8）
  * **本体系における役割**：概念を距離空間内の凸領域やプロトタイプからの距離勾配として捉える認知意味論モデル。本体系では第4章においてLawvere空間上の豊穣米田距離プロファイル $L_A = d(-, A)$ とIsbell包絡として圏論的に基礎づけられる。

* **Grice, H. Paul (1975)**. "Logic and conversation." In *Syntax and Semantics, Vol. 3: Speech Acts* (eds. P. Cole & J. L. Morgan), pp. 41–58. Academic Press. (Reprint in *Studies in the Way of Words*, Harvard University Press, 1989).
  * **関連章節**：第11章（第11.5節 備考11.9-B）
  * **本体系における役割**：自然言語の接続詞における真理条件的意味と慣習的推意（Conventional Implicature）の分離を定式化した語用論の古典。本体系では命題11.9・備考11.9-Bにおいて、静的な積とスライス基底遷移関手の対比として整理される。

* **Hegel, Georg Wilhelm Friedrich (1812–1816)**. *Wissenschaft der Logik* (大論理学).
  * **関連章節**：第6章（定理6.7、命題6.11、定理6.15、備考6.15-B）
  * **本体系における役割**：概念の自己規定と否定を通じた高次段階への運動（Aufhebung）。本体系では、論理規則の改変としてではなく、スライス随伴 $\mathcal{K}_X^{\exists} \dashv F_X$ が誘導する余代数的状態遷移と、不完全性定理に駆動される自己反省更新軌道 $\mathrm{Orb}(\mathbb{T}_0)$ の非周期的進行（定理6.15）として数学的に再定式化される。

* **Heim, Irene (1982)**. *The Semantics of Definite and Indefinite Noun Phrases*. Ph.D. thesis, University of Massachusetts, Amherst.
  * **関連章節**：第11章（第11.5節 命題11.9(1)・表11.1b）
  * **本体系における役割**：ファイル変化意味論において文の意味を文脈変化ポテンシャル（CCP）として定式化した基礎文献。本体系では命題11.9(1)において公開告知引き戻し関手 $i_\varphi^* : \mathbf{Con}/X \to \mathbf{Con}/E_\varphi$ の合成として記述される。

* **Horn, Laurence R. (1972)**. *On the Semantic Properties of Logical Operators in English*. Ph.D. thesis, University of California, Los Angeles.
  * **関連章節**：第11章（第11.5節 命題11.10(3)・表11.1c）
  * **本体系における役割**：情報量順序をなす語彙的代替尺度（Horn 尺度）とスカラー推意の古典文献。本体系では命題11.10(3)においてサイト上の語彙データと Grove 球体系 $\mathcal{S}_K$ 上の取消可能な補空間制限 $E_{\mathrm{weak}} \land \neg E_{\mathrm{strong}}$ として定式化される。

* **Kamp, Hans (1981)** / **Kamp, Hans, and Uwe Reyle (1993)**. "A theory of truth and semantic representation", in *Formal Methods in the Study of Language*, pp. 277–322 (1981) / *From Discourse to Logic: Introduction to Modeltheoretic Semantics of Natural Language, Formal Logic and Discourse Representation Theory*, Kluwer Academic Publishers (1993).
  * **関連章節**：第11章（第11.5節 命題11.9(2)・表11.1b）
  * **本体系における役割**：談話表示理論（DRT）における談話指示子の導入・併合・照応アクセシビリティ制約の標準文献。本体系では命題11.9(2)において一般射 $p_1 : E_1 \to X$ に沿う引き戻し $p_1^*$、ファイバー積 $E_1 \times_X E_2$、および依存積 $\Pi_{p_1}$ による変項束縛として定式化される。

* **Kant, Immanuel (1781 / 1787)**. *Kritik der reinen Vernunft* (純粋理性批判), A/B版.
  * **関連章節**：第0章（備考0.5-B）、第2章（命題2.17、備考2.17-B）、第6章（定理6.4、命題6.5、備考6.5-B）、第9章（定理9.11、定理9.12、備考9.14-B）
  * **本体系における役割**：
    1. 判断表における「肯定判断・否定判断・無限判断（Unendliches Urteil）」の3分類（第6章命題6.5において、スライス圏内部の正領域 $P$・擬補元 $\neg_X P$ と、外延的批判関手 $\mathcal{K}_X^{\exists}$ によるスライス基底 $X$ 自体からの脱出として定式化）。
    2. 経験の可能性の超越論的条件（文脈化関手 $F_X$ による局所終対象 $1_{\mathbf{Con}/X}$ の措定）とその限界の批判（定理6.4：$\mathcal{K}_X^{\exists}(1_{\mathbf{Con}/X}) = X \not\cong 1$）。
    3. 構成的カテゴリーと、経験の対象として完結・所有され得ない「統制的理念（Regulative Idee）」の区別（第7章命題7.22および第9章定理9.12における境界終余代数 $\mathrm{Verity} = \mathbb{T}_\infty \in \partial\mathbf{Th}$ の未達性に対応）。

* **Kaplan, David (1989)**. "Demonstratives: An Essay on the Semantics, Logic, Metaphysics, and Epistemology of Demonstratives and Other Indexicals." In *Themes from Kaplan* (eds. J. Almog, J. Perry & H. Wettstein), pp. 481–563. Oxford University Press.
  * **関連章節**：第11章（第11.5節 命題11.10(1)・表11.1c）
  * **本体系における役割**：直示表現における指標（Character）と内容（Content）の2段階意味論の標準文献。本体系では命題11.10(1)において基本ファイブレーション $\mathbf{Con}/C$（指数同型 $A^{C \times W} \cong (A^W)^C$）と発話状況代入引き戻し $c^*$ として正準的に統合される。

* **Kripke, Saul A. (1975)**. "Outline of a theory of truth." *The Journal of Philosophy*, 72(19), pp. 690–716.
  * **関連章節**：第10章（命題10.2、備考10.3-A）
  * **本体系における役割**：部分定義的真理述語と自己言及的真理の未決定性に関する古典的対照文献。本体系では第10章定理10.1〜命題10.3において、直観主義的非決定性・部分射分類子 $\widetilde{\Omega}$ の役割限定と、単価宇宙 $\mathcal{U}_0$ の 1-ループ $\gamma_{\mathrm{liar}}$ による高次分離として対比的に位置づけられる。

* **Kripke, Saul A. (1980)**. *Naming and Necessity*. Harvard University Press.
  * **関連章節**：第1章（命題1.17、備考1.17-B）
  * **本体系における役割**：あらゆる可能世界（局所文脈）を通じて同一の対象を指示する固定指示子（Rigid Designator）。本体系では層化関手 $\mathbf{a} \dashv i$ によって局所整合族から一意に貼り合わされる層の大域切断 $s \in \Gamma(F) = \mathrm{Hom}_{\mathbf{Con}}(1, F)$ として解釈される。

* **Lask, Emil (1911 / 1912)**. *Die Logik der Philosophie und die Kategorienlehre* (1911) / *Die Lehre vom Urteil* (1912). J. C. B. Mohr (Paul Siebeck), Tübingen.
  * **関連章節**：第12章（備考12.4-D）
  * **本体系における役割**：超越論的主観性を脱中心化し、非論理的質料（*Urmaterial*）とカテゴリー的形式（妥当構造）の絡み合い（意味の領野）および「カテゴリーのカテゴリー論」を構想した哲学的参照点。本体系では、形式の質料化に伴う無限後退のアポリアに対し、外延的批判関手 $\mathcal{K}_X^{\exists}$ の終対象非保存性、完備化境界 $\partial\mathcal{S}_0 / \mathrm{Verity}$、および累積的単価宇宙階層による一つの定式化を与える。

* **Lewis, David (1979)**. "Scorekeeping in a Language Game." *Journal of Philosophical Logic*, 8(1), pp. 339–359.
  * **関連章節**：第11章（第11.5節 命題11.10(2)・表11.1c）
  * **本体系における役割**：会話スコアボードと未共有前提の事後補完（宿泊 / Accommodation）の古典文献。本体系では命題11.10(2)において証拠制限コモナド $\mathcal{C}_{E_P}(K) = K \land E_P$（整合的宿泊）および Grove 球体系上の改訂 $K *_S E_P$（非単調宿泊）として定式化される。

* **Luo, Zhaohui (2012)**. "Formal Semantics in Modern Type Theories with Coercive Subtyping." *Linguistics and Philosophy*, 35(6), pp. 491–513.
  * **関連章節**：第3章（第3.2節 備考3.6-B、第3.5節 命題3.13）、第11章（第11.1節 定理11.1(5)）
  * **本体系における役割**：共通名詞を型として扱い $\Sigma$ 型・$\Pi$ 型によって文脈依存的修飾や型強制を表現する現代的依存型自然言語意味論（MTT意味論）を、$\mathbf{Con}$ の局所デカルト閉構造（$\Sigma_f \dashv f^* \dashv \Pi_f$）の内部言語として圏論的にモデル化（および強制部分型付けの外部条件の分離）を行うための基礎文献。

* **Montague, Richard (1973)**. "The proper treatment of quantification in ordinary English." In *Approaches to Natural Language*, pp. 221–242. D. Reidel. (Reprint in *Formal Philosophy*, Yale University Press, 1974).
  * **関連章節**：第3章（定義3.7）、第11章（定理11.1(2)）
  * **本体系における役割**：内包論理学と高階型理論のカリー化階層による自然言語の形式意味論（モンタギュー意味論）。本体系ではトポス $\mathbf{Con}/W$ のデカルト閉構造として圏論的にモデル化される（古典性等の追加仮定を分離して位置づける）。

* **Peirce, Charles Sanders (1931–1958)**. *Collected Papers of Charles Sanders Peirce*, Vols. 1–8 (eds. C. Hartshorne, P. Weiss & A. W. Burks). Harvard University Press.
  * **関連章節**：第7章（備考7.16-B）
  * **本体系における役割**：解釈項の連鎖としての無限の記号過程（Unlimited Semiosis）、動的対象（Dynamic Object）による抵抗、および解釈共同体の習慣（Habit）への収束を論じた記号論・可謬主義の古典。本体系では、スライス整合性と実質的非両立性による反証（第11章定理11.4）、反省更新軌道 $\mathrm{Orb}(\mathbb{T}_0)$（第6章定理6.15・第9章定理9.12）、共通知識終余代数 $\mathrm{CK}_{\mathcal{I}}(A)$（第11章定理11.5）、および動的対象の3契機（非退化性・無規定起点 $W$・不可能性境界）としてヘルメス的漂流から分離して対照される。

* **Priest, Graham (1979)**. "The Logic of Paradox." *Journal of Philosophical Logic*, 8(1), pp. 219–241.
  * **関連章節**：第5章（命題5.11、備考5.11-B）、第10章（命題10.5）
  * **本体系における役割**：矛盾許容論理 LP（3値真理値 $\{t, f, i\}$ と非爆発的矛盾保持）の基礎論文。本体系では基盤論理（直観主義・モーダス・ポネンス）を置き換えずに、前層段階の双ハイティング境界 $\partial A = A \land \sim A$ 上の局所的振る舞いおよびトポス内部理論 $\mathbb{T}_{\mathrm{LP}}$ として回収する。

* **Priest, Graham (1995 / 2002)**. *Beyond the Limits of Thought* (2nd ed., 2002). Oxford University Press.
  * **関連章節**：第6章（定理6.4、定理6.15）、第10章（定理10.4、命題10.5）
  * **本体系における役割**：思考の限界（包摂閉包性と言表可能性・超越性）において生じる自己言及構造の図式化（Inclosure Schema）。本体系は無矛盾な直観主義トポスと高次単価宇宙の階層分離（定理10.4）によって爆発律を回避しつつ、累積的宇宙階層と Pro-境界 $\partial\mathbf{Th}$ という静的 2 軸の平坦化射影（命題10.5・備考10.5-A/B）として包摂図式を大局的に回収する。

* **Quine, Willard Van Orman (1948 / 1960)**. "On what there is", *The Review of Metaphysics*, 2(5), pp. 21–38 (1948) / *Word and Object*, MIT Press (1960).
  * **関連章節**：第1章（命題1.17、備考1.17-B）
  * **本体系における役割**：固有名を述語と存在量化に還元する記述理論と翻訳の不確定性。本体系では前層圏 $\widehat{\mathcal{C}}$ における局所的記述の束と、層化関手 $\mathbf{a}$ による大域切断（Kripke的な固定指示）への随伴移行として調停される。

* **Recanati, François (2004)**. *Literal Meaning*. Cambridge University Press.
  * **関連章節**：第11章（第11.5節 命題11.10(6)・表11.1c）
  * **本体系における役割**：表出命題構築における語用論的意味拡充（Saturation・Narrowing・Broadening・Modulation）の代表文献。本体系では命題11.10(6)において引き戻し $f^*, i_E^*$、像・閉包・$\varepsilon$-近傍緩和、および基底変換に伴う随伴再構成として型分類される。

* **Rorty, Richard (1992)**. "The pragmatist's progress." In *Interpretation and Overinterpretation* (by U. Eco et al., ed. S. Collini), pp. 89–108. Cambridge University Press.
  * **関連章節**：第8章（備考8.6-B）
  * **本体系における役割**：エーコの「解釈（*Intentio Operis*）」と「使用（Use）」の区別を本質主義の残滓として批判し、テクスト関与を目的に応じた道具的使用へ一元化するネオ・プラグマティズム的対照文献。本体系では、構造保存関手（モデル）$M : \mathcal{C}_{\mathbb{T}} \to \mathcal{S}$ と合目的的基底変換 $\Sigma_f : \mathbf{Con}/X_{\mathbb{T}} \to \mathbf{Con}/Y$ の保存強度スペクトラムおよび非両立性保存の反証規準との対比において位置づけられる。

* **Rosch, Eleanor (1975)**. "Cognitive representations of semantic categories." *Journal of Experimental Psychology: General*, 104(3), pp. 192–233.
  * **関連章節**：第4章（定義4.7、命題4.8）
  * **本体系における役割**：カテゴリーの境界が古典的な2値集合ではなく、典型例（プロトタイプ）からの類似度・距離勾配を持つことを示した認知心理学の古典。本体系の第4章において $\bar{\mathbb{R}}_+$-豊穣米田プロファイル $L_A = d(-, A)$ と $\varepsilon$-切片 $U_\varepsilon(A)$ として定式化される。

* **Russell, Bertrand (1905 / 1908)**. "On denoting", *Mind*, 14(56), pp. 479–493 (1905) / "Mathematical logic as based on the theory of types", *American Journal of Mathematics*, 30(3), pp. 222–262 (1908).
  * **関連章節**：第1章（備考1.17-B）、第3章（命題3.10）、第10章（定理10.4(2)）
  * **本体系における役割**：確定記述の理論および自己言及的集合のパラドックスを回避するための型階層理論。

* **Searle, John R. (1969 / 1979)**. *Speech Acts: An Essay in the Philosophy of Language* (1969) / *Expression and Meaning: Studies in the Theory of Speech Acts* (1979). Cambridge University Press.
  * **関連章節**：第11章（第11.5節 命題11.8・表11.1・備考11.8-B）
  * **本体系における役割**：発話内力の基本分類（言明・指令・誓約・宣言）と「適合の方向（Direction of Fit: Words-to-World / World-to-Words / Double Fit）」が、基本随伴トリプルが誘導する指数モナド $\Box_X$（右随伴）・直積コモナド $T_X$（左随伴）・状態遷移余代数・自己規定的不動点の4極性によってモデル化規約として整理されることを示す語用論的対照文献。

* **Sperber, Dan, and Deirdre Wilson (1986 / 1995)**. *Relevance: Communication and Cognition* (2nd ed., 1995). Blackwell.
  * **関連章節**：第11章（第11.5節 命題11.10(3)・表11.1c）
  * **本体系における役割**：認知的効果と処理労力の最適化に基づく関連性理論の基礎文献。本体系では命題11.10(3)において、局所 $\bar{\mathbb{R}}_+$-準距離（処理コスト）と KL 情報利得・外部効用汎関数の変分トレードオフとして Tier 2 で定式化される。

* **Tarski, Alfred (1933 / 1935)**. "Der Wahrheitsbegriff in den formalisierten Sprachen." *Studia Philosophica*, 1, pp. 261–405.
  * **関連章節**：第7章（補題7.17、命題7.22）、第9章（定義9.9、定理9.11、定理9.12）、第10章（定理10.1、定理10.4(3)）
  * **本体系における役割**：形式言語における真理の意味論的定義と、十分に豊かな言語が自身の全域的真理述語を内部に含み得ないというTarskiの真理定義不可能性定理。本体系では第7章補題7.17および第9章定理9.12（$\mathrm{Verity} \in \partial\mathbf{Th}$）において圏論的・高次トポス論的に再定式化される。

* **Veltman, Frank (1996)**. "Defaults in Update Semantics." *Journal of Philosophical Logic*, 25(3), pp. 221–261.
  * **関連章節**：第11章（第11.5節 命題11.9(1)・表11.1b）
  * **本体系における役割**：更新意味論における動的連言・テスト演算子・デフォルト期待更新の標準文献。本体系では命題11.9(1)(3)において引き戻し合成・証拠含意モナド $\mathcal{M}_{E_\varphi}$・Grove球体系上の改訂として定式化される。

* **Wilkins, John (1668)**. *An Essay towards a Real Character, and a Philosophical Language*. Printed for Sa: Gellibrand, and for John Martyn, Printer to the Royal Society, London.
  * **関連章節**：第6章（備考6.5-B）
  * **本体系における役割**：世界の全事物を階層的カテゴリー表へ分類するアプリオリ哲学言語の代表的試み。本体系では、局所スライス $\mathbf{Con}/X$ 内で自明化された分類基準（局所終対象 $1_{\mathbf{Con}/X}$）が外延的批判関手 $\mathcal{K}_X^{\exists}$ により歴史的・文化的文脈 $X$ へと露出・相対化される構造（定理6.4）の思想史的事例として、エーコ（Eco 1993）の批判とともに参照される。

---

<a id="sec-ref-5"></a>

<a id="toc-heading-87"></a>
## 5. 章別・主要依拠文献クイックリファレンス表

| 章 | 主題 | 数学的・論理学的主要文献 | 哲学的・概念論的対照文献（備考B） |
| :--- | :--- | :--- | :--- |
| **第0章** | 哲学的3原理・5要件・基礎公理（公理 0.1）・Kan拡張・Pro-完備化 | Artin–Grothendieck–Verdier (1972–1973 [SGA4]); Lurie (2009); Shulman (2019); Johnstone (2002); Mac Lane (1998); Adámek–Rosický (1994); Eilenberg–Kelly (1966); Kelly (1974, 1982); Cruttwell (2008); Gepner–Haugseng (2015); Gödel (1931) | Kant (1781/1787); Frege (1892) |
| **第1章** | 幾何学的層トポス $\mathbf{Con}_{\mathrm{geom}}$・Giraud公理・層化随伴 $\mathbf{a} \dashv i$ | Artin–Grothendieck–Verdier (1972–1973); Mac Lane–Moerdijk (1992); Johnstone (1977, 2002); Mikkelsen (1976) | Arnauld–Nicole (1662); Quine (1948, 1960); Kripke (1980); Russell (1905) |
| **第2章** | 基本随伴 $\Sigma_f \dashv f^* \dashv \Pi_f$・コエンド密度公式・$\kappa_{F_A} \notin \mathrm{Iso}$ | Lawvere (1969a); Kelly (1982); Johnstone (2002); Adámek (1974); Lambek (1968); Barr (1993); Carboni–Lack–Walters (1993) | Arnauld–Nicole (1662); Kant (1781/1787) |
| **第3章** | 類種引き戻し・ホモトピー押し出し・$\mathrm{is}_B/\mathrm{has}_A$・Cantor制約・階層的内部化・範疇体系（4軸生成・階層独立性・完全性・一意性・完備化） | Mac Lane (1998); Lawvere (1969b); Mikkelsen (1976); Lambek–Scott (1986); Johnstone (2002); Adámek (1974); Adámek–Rosický (1994); Kelly (1982); Lurie (2009); HoTT Book (2013) | Aristotle (*Organon*, *Metaphysics*); Kant (1781/1787 [範疇演繹]); Fauconnier–Turner (2002); Frege (1891); Luo (2012); Eco (1984, 1993) |
| **第4章** | 計量基底 $\bar{\mathbb{R}}_+$・$\tau_{<\infty} \dashv i_{12} \dashv \tau_0$・Isbell双対・$\mathcal{V}$-プロ関手極性とFCAモデル化・Nerve可縮性・凝集トポス局所モジュール | Lawvere (1973, 1986, 2007); Kan (1958); Willerton (2013); Wille (1982); Ganter–Wille (1999); Belohlávek (2002); Lai–Zhang (2009); Shen–Zhang (2013); Lehmann–Wille (1995); Quillen (1973); Kelly (1982) | Rosch (1975); Gärdenfors (2000) |
| **第5章** | Kripke–Joyal意味論・様相 $j_U$ と $\Box_R$ の区別・$\mathrm{Dec}(\varphi)$ の稠密性・双ハイティング境界 $\partial A$ | Mac Lane–Moerdijk (1992); Johnstone (2002); Diaconescu (1975b); Lawvere (1991); Reyes–Zolfaghari (1996) | Brandom (1994); Priest (1979) |
| **第6章** | 批判随伴 $\mathcal{K}_X^{\exists} \dashv F_X \dashv \mathcal{K}_X^{\forall}$・相対的批判 $\mathcal{K}_f^{\exists}$・Aufhebung前提露出・コモナド余代数同値 | Lawvere (1969a, 1991, 2007); Johnstone (2002); Barr (1993); Feferman (1962); Gödel (1931) | Kant (1781/1787 [無限判断・超越論的弁証論]); Hegel (1812–1816); Wilkins (1668); Eco (1993) |
| **第7章** | 概念概念 $\mathbf{C}_i$・批判概念 $k_i$・形式的閉包条件と正当性4類型・極限核 $k_{\mathrm{lim}}$・宇宙内実在性と境界未達性の峻別 | Lurie (2009); Voevodsky (2010); HoTT Book (2013); Shulman (2019); Lawvere (1969b) | Fichte (1794/1795); Tarski (1933/1935); Kant (1781/1787); Peirce (1931–1958); Eco (1990, 1992) |
| **第8章** | 分類トポス $\mathcal{E}[\mathbb{T}]$・非 $T_1$ 性・アーベルバンド $H^2(X, L)$ (Gerbe) と非アーベル $\check{H}^1$ (Torsor) | Makkai–Reyes (1977); Hakim (1972); Diaconescu (1975a); Caramello (2018); Giraud (1971); Vickers (1989); Abramsky–Brandenburger (2011); Kashiwara–Schapira (2006); Bousfield–Kan (1972); Goerss–Jardine (1999); Waterhouse (1972); Tierney (1972) | Eco (1992); Rorty (1992) |
| **第9章** | 単価高次トポス $\mathbf{Con}_\infty$・CwF厳密化・高次反射的様相と断裂四角形・Rezk型・$\mathrm{Philo}$ 終余代数 $\mathrm{Verity} \in \partial\mathbf{Th}$ | Lurie (2009); Voevodsky (2010); Dybjer (1996); Lumsdaine–Warren (2015); Kapulkin–Lumsdaine (2021); Cisinski (2014); Shulman (2019); Cohen–Coquand–Huber–Mörtberg (2018); Rijke–Shulman–Spitters (2020); Shulman (2018); Riehl–Shulman (2017); Artin–Mazur (1969); Adámek (1974); Gödel (1931); Feferman (1962); Troelstra–van Dalen (1988) | Kant (1781/1787 [統制的理念]); Tarski (1933/1935) |
| **第10章** | パラドックスの4類型分離・LP内部理論化と包摂図式静的2軸・標準モデル・有効降下 $\mathbb{M}_f = f^*\Sigma_f, \mathbb{G}_f = f^*\Pi_f$ | Lawvere (1969b); Girard (1972); Lurie (2009); HoTT Book (2013); Cisinski (2014); Shulman (2019); Kapulkin–Lumsdaine (2021); Beck (1969); Bénabou–Roubaud (1970); Joyal–Tierney (1984) | Russell (1908); Tarski (1933/1935); Kripke (1975); Priest (1979, 2002) |
| **第11章** | 形式意味論・形式認識論・語用論の圏論的再定式化と外部ゲージ接続（AGM・DEL・Fitch・Isbell/Kantorovich・Giryベイズ・発話行為・談話接続詞・直示/前提/推意/曖昧性） | Lambek–Scott (1986); Alchourrón–Gärdenfors–Makinson (1985); Grove (1988); Plaza (1989); Baltag–Moss–Solecki (1998); Fitch (1963); Williamson (1982/1988); Kantorovich (1942); Villani (2009); Giry (1982); Csiszár (1975); Jeffrey (1965); Spohn (1988); Litvinov (2007) | Montague (1973); Brandom (1994, 2008); Austin (1962); Searle (1969, 1979); Bateson (1972); Luo (2012); Horn (1972); Grice (1975); Lewis (1979); Heim (1982); Kamp (1981) / Kamp–Reyle (1993); Sperber–Wilson (1986/1995); Brown–Levinson (1987); Kaplan (1989); Veltman (1996); Blakemore (2002); Asher–Lascarides (2003); Recanati (2004) |
| **第12章** | 基礎公理の演繹的総括・静動双対性と基底変換の相対性・メタ数学的境界・今後の課題 | 全章の主要文献の統合 | Kant (1781/1787); Deleuze (1968); Lask (1911/1912); Albert (1968); Eco (1993) |
| **付録** | 一般概念論（GTC）公理的用語辞書 | 全章の定義・定理の索引 | 全章の備考Bの索引 |

---

<a id="toc-heading-88"></a>
# あとがき——執筆経緯・謝辞およびAIとの共同作業に関する注記

<a id="toc-heading-89"></a>
## 本論との関係および執筆経緯

本書『一般概念論（General Theory of Concepts; GTC）』は、本稿作成時点において執筆中の本論『哲学論と無哲学』の補論として企図されたものを、独立の体系として定式化・編成したものである。

本論における問題圏を背景としつつ、本書は、概念・被規定性・批判という基本構造を、単価高次トポスおよび圏論的・トポス論的枠組みによって独立かつ厳密に定式化することを目的として編成された。

---

<a id="toc-heading-90"></a>
## 謝辞・著者貢献およびAIとの共同作業に関する注記

補論である本書（本体系）の執筆および理論構築の過程においては、大規模言語モデル（AI）を研究の対話的パートナーおよび定式化・執筆の補助ツールとして活用している（なお、AIの活用は本書に限られており、本論『哲学論と無哲学』の執筆においてAIは使用していない）。本研究における基本的な発想、問題設定、哲学と数学・計算機科学などの諸領域をいかに統合するかという構想、ならびに採用する数学的枠組みの選定は著者自身が主導した。一方で、それらの構想に基づく具体的なテキストの記述、圏論的・トポス論的な定式化、および数学的証明の細部の構成においては、AIとの反復的な対話と生成プロセスを用いている。

AIによって生成されたすべての数理的記述および証明は、著者自身による批判的精査を経て統合されており、本書の内容および論理的・学術的妥当性に関する最終的な責任はすべて著者に帰属する。
