# handover

研究の手順

alkali-silicate-automation（triton上で実行）
1. auto_mq.ipynbでメルトクエンチ（in.mq）
2. auto_phonon.ipynbでエネルギー最小化とDynamical Matrixの算出（in.dyn）
3. auto_elasticでせん断弾性率を計算（in.elastic）
4. 原子配列などの結果をtritonからmac上にコピー（ターミナルでscp -r (コピー元) (コピー先)）

shear_modulus
せん断弾性率の図示

homcloudを
https://homcloud.dev/install-guide/install_guide_for_Ubuntu_venv.html
よりインストール（以下の解析で必須）

以下のようなデータをまとめる
・handover/analysis/data/000.txt（シミュレーション結果）
・handover/analysis/pd/0000.pdgm（PDに関する情報）
pdgmはhomcloudの
https://homcloud.dev/py-tutorial/pointcloud.html
を参考にすると良い
（まとめたものが以下のフォルダに入っている）

analysis
1. pca_linear.ipynbで主成分分析（PCA）
2. ridge.ipynbでリッジ回帰

inverse_analysis
各フォルダにおいて（例はPC1）
1. PC1/pc1_bestcoef.ipynbで領域の決定
2. PC1/pc1_inverse.ipynbで逆解析
ただし逆解析のコードは不完全であり、1つのリングに10秒以上かかっている場合は
「Interrupt（割り込み）を押した後にキャンセル」
する必要があり、この操作をしても10秒以上詰まる場合は1つのリングにつき最大3回この操作を繰り返す
（ノイズスケール(eps)を手動で大きくするコードしか書けなかったが、自動化することが望ましい）

ring_analysis
各フォルダにおいて（例はPC1）
1. PC1/ring/ring.ipynbでリングの整理及び辺と角の計算（実行済み）
2. PC1/vertex/vertex.ipynbで頂点数に関するグラフの描画
3. PC1/edge_angle/edge_angle.ipynbで辺と角に関するグラフの描画



注意点など
・alkali-silicate-automationは南谷先生にもらったファイル
・やったことが一通り分かるように、大体のコードは動くようになってるはず
・生成AIに書かせたものが大半を占めるため、コードが正しい確証はない

とりあえず適当に動かすだけなら
・shear_modulus
・homcloudのインストール
・analysis
・inverse_analysis
・ring_analysis
で木田がやった研究の全体像は掴めるはず
