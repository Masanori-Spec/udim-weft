# UdimWeft｜合成素材のUDIM配置をまとめる

[配布ZIPをダウンロード](./UdimWeft-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実Cycles比較PDF（配布ZIP内: `examples/proof.pdf`） · 候補レビュー（配布ZIP内: `examples/harbor/result/review.html`） · Blender完成例（配布ZIP内: `examples/harbor/result/proof.blend`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

複数の小物用に独立したテクスチャ画像を作成したあと、1つのUDIMセットに整理したい。UdimWeftは各島の元画像・許可したUDIM番号・整数UV移動・編集共有グループを守り、占有UDIMタイル数と選択費用を順番に最小化します。画素が完全一致している画像でも、指定した編集共有グループが別なら同じタイルにしません。

主例は4元画像IDからUDIM3枚・費用2。固定案は3枚・費用3。1001が存在しない1011/1022の疎配置で実動作も確認。元のローカルUV領域はそのままで、UV整数部分だけ動かします。

## 試す

1. ZIP展開後、examples/proof.pdf と examples/harbor/result/review.html を確認。
2. Blender 4.3.2で examples/harbor/result/proof.blend を開く。Atlas.1001.pngなど関連PNGを同じフォルダに維持してください。全島が共通のUDIM画像とマテリアルを参照する合成見本。F12でレンダー。
3. 自作または改変許可済み画像の場合、Python 3.10+、Pillow（13.0.0検証）を使って新しい計画を作る。

```sh
python udimweft.py examples/harbor/input.json my-atlas
blender --background --disable-autoexec --python-exit-code 8 --python blender_udimweft.py -- build examples/harbor/input.json my-atlas
```

新規/空の出力フォルダ。計画はstudy.json・plan.json・review.html、成立時にはAtlas.<UDIM>.png形式の元画像ファイルコピー。二段目で新規proof.blendを作る（既存出力は拒否）。保留時は画像/BLENDなし。終了0=成立、3=保留、2=不正/未対応。

## 入力

- version:1、size（4/8/16/32/64の同サイズ正方形PNG）。
- tiles 1〜16種、id、file（入力JSON隣接PNG名）、share_group（同じ将来編集を許す明示グループ）。画素完全同一かつグループ同一でない限り同一UDIMに入れません。
- islands 1〜12、id、source、old（1001〜1099）、crop（左下UV基準の整数テクセル境界[x0,y0,x1,y1]、1画素以上の周囲余白）。options 1〜8候補 {udim,cost}。固定番号はその番号だけに制限。costは0〜1000整数。
- 同一サイズの8bit不透明RGB/RGBA PNG、色プロファイル・ガンマ・物理寸法等メタデータなし限定。容量/候補積上限あり。

UDIM番号は1001+u+10v。ローカルUV点は維持し、整数(u,v)差だけ移す計画です。付属BLENDは矩形島と単純なNearest/Closest、Non-Color、Emissionを使う合成検証。一般的なメッシュの自動読取/変更、跨ぎ島、補間境界、ミップマップ、色管理、透明度、元マテリアルの性質を丸ごと保存する用途ではありません。共有タイル数はメモリやGPU速度の測定ではありません。
