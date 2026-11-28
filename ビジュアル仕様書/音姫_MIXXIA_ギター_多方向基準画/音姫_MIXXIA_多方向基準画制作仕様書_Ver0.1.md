# 音姫_MIXXIA_多方向基準画制作仕様書_Ver0.1

螺旋巻貝ギター保持版／依頼Ver1.1対応

## 1. 制作概要

音姫＋螺旋巻貝ギター保持・8方向試験版。2026年11月5日。依頼Ver1.1に対応。正面原本1枚＋新規7枚。生成完了と品質適合、ユーザー正式採用を区別する。

## 2. 制作目的

同じ音姫が同じギターを同じ演奏姿勢で保持した状態を各方向で比較する。Reels・動画・漫画の人物・楽器参照候補を整備する。

## 3. 参照資料と優先順位

上位資料の関連箇所は同スレッドの直前制作で指定順に確認したものを継続適用。今回の変更はギター省略の許可を廃し、添付依頼Ver1.1と最新指示によって全方向保持を必須にした点である。過去のギターなし画像を今回の人物・楽器入力に使わない。

|順|資料|参照内容|
|---|---|---|
|1|00_運用規約_Ver1.9|正本・保存媒体・設定マスター・優先順位|
|2|正式設定Ⅰ章_Ver2.8|音姫の位置付け、理解・共感の関連箇所|
|3|世界設定_Ver1.83|音姫とANIMAの関係|
|4|創世カノン_Ver1.2|音姫の人格・理解。本文の「創生」表記は独断修正しない|
|5|作風定義と執筆憲章_Ver1.8|音姫・人物描写|
|6|六姫MIXXIA仕様_Ver0.5|Identity/Geometry、Pencil/COPIC/Lighting、正面・多方向、指定海姫方法記述|
|7|絵画的リアリズム_ver2.2|Geometry非補正・Lock、85mm F1.4、Loop Lighting|
|8|Chatty反省文・再発防止規約_Ver1.5|無断変更禁止、最新訂正と制作状態の保持|

正本はチャットで確定した最新版、Word等は保存媒体。下位ログで上位設定を更新しない。全資料を再度全文監査したという意味ではない。

### GitHub読取記録

`JINBOX-GIT/-PROJECT`の再帰ツリーおよび以下の本文を直前制作で取得済み。

- `ビジュアル仕様書/OTOHIME_MIXXIA_8DIRECTION_Ver0.1/音姫_MIXXIA_多方向基準画制作仕様書_Ver0.1.md`
- `ビジュアル仕様書/OTOHIME_MIXXIA_8DIRECTION_Ver0.1/QA_Report.md`

過去の左15°頭胴不一致、左45°襟反転、装飾再配置を再発防止の参考とした。今回追加の「螺旋巻貝」検索は結果0件。ギター専用の正式構造仕様は取得できていない。海姫専用多方向Markdownも直前のツリー確認範囲では未発見のため、提供MIXXIA本文の指定3記述を方法として参照。GitHubにある人物画像は今回閲覧せず、Commit・Push・上書きも行っていない。

### 共通規則と案件条件

Identity・GeometryをRenderingと分離する。元の癖・比率を美化補正しない。正面をGeometry Referenceとし、頭・胴体・肩・腰を同じY軸角度へ回す。視線だけカメラへ戻さない。遮蔽は許可、装飾の左右交換は不可。単体の美しさより角度間連続性を比較する。

Pencilは構造線、COPICは彩色層、Lightingは光・質感層。今回はそれらを新規実行せず、完成済み添付を直接回転候補へ展開した。

海姫10.5.6の85mm F1.4＋Loop Lighting、重複番号10.5.7の右90°・右45°の依頼記述を方法として参照。詳細な剛体回転・QAは共通回転章を参照した。他姫の画像・外観・人物固有プロンプトは入力していない。

背面180°追加、ギター必須保持、人物とギターを一体で回す条件は今回依頼の適用条件。過去仕様の「腰前面の大きな白貝」は今回添付のギターと混同せず、追加しない。添付にある人物左腰の小貝飾りは保持対象。瞳の波紋意匠は添付で細部が確定できず、新規模様を追加しない。

## 4. 音姫正面基準画の定義

唯一の人物・ギター画像入力は今回再添付のf1505346-20eb-4993-a961-23b113e00d71(1).png。941×1671px。原本は無変更のバイトコピー。ギター・顔・衣装・画角・色調・アスペクト比を補正しない。直前の原本とバイト同一を確認。正面0°は登録名で、軽い頭の傾きがあり厳密0°の実測値ではない。

## 5. Identity Lock仕様

顔骨格、年齢印象、微笑み、ラベンダー紫の高い髷、前髪、人物左側の貝と真珠、衣装・羽衣・体格を保持。ギターは真珠色の螺旋巻貝胴、金色唐草と格子、暗い指板、斜めネック、貝のヘッドと雫下がりが識別要素。全方向で保持必須。ギターなし画像はNG。背面の自然な遮蔽は省略と区別する。

## 6. Facial Geometry仕様

額・頬・顎・顔の縦横比、眼眉鼻口の形状・相対配置を変更しない指示。横顔の鼻・唇・顎・頭蓋の奥行きは推定。数値的一致率は未測定。

## 7. Hair Geometry仕様

高いアップスタイル、前髪、後れ毛、毛量、人物左側の貝・真珠下がりを継承。左側は正面で画面右、背面で画面左。後頭部の構造は未確定。

## 8. Costume Geometry仕様

淡いラベンダー、重ねV襟、刺繍、肩フリル、真珠列、左腰の既存小貝、両腕の半透明羽衣を保持。羽衣の長さ・幅・透過感は固定対象。大きな中央貝や新しい装飾を追加しない。

## 9. Body Geometry仕様

首長・肩幅・胸郭の幅と厚み・胴体・胸部・腰・腕・頭部との比率を固定。ギターに隠れていても細く再解釈しない。左手はネック、右前腕は身体前を横切り右手は胴の弦上。人物へ楽器を合わせるため身体を縮めない。

## 10. Rotation Geometry仕様

Rは人物自身の右、鼻先は画面左。Lは人物自身の左、鼻先は画面右。頭・肩・胸郭・腰・両腕・ギターを同一Y軸回転として設計。弦面の投影は角度に応じて狭まり、側面で無理に正面意匠を全部見せない。背面も楽器は身体の前で保持し、見せるため背中へ移動しない。手の接触・ネック角度・胴の位置を比較する。

## 11. Rendering仕様

85mm F1.4相当、柔らかなLoop Lighting、白背景、原本の絵画的リアリズムLighting Renderingを指示。肌・髪・レース・真珠・金属・貝の質感を継承。実レンズや灯体の測定値ではない。目視で近似しても厳密一致を保証しない。

## 12. Composition仕様

原本941×1671pxは9:16近似。原本をトリミング・伸縮・色補正しない。新規にも9:16と同倍率（髷全体〜太腿上部）を指定。原本画角を優先し、腰下だけに拡大し直さない。生成出力は9:16指定でも端数差を含む場合がある。後処理による縦横伸縮はしていない。実寸と楽器先端の収まりをQAで記録する。

## 13. 8方向基準画一覧

### 00_Front

![[images/OTO_00_Front.png]]

### R15

![[images/OTO_R15.png]]

### L15

![[images/OTO_L15.png]]

### R45

![[images/OTO_R45.png]]

### L45

![[images/OTO_L45.png]]

### R90

![[images/OTO_R90.png]]

### L90

![[images/OTO_L90.png]]

### 180_Back

![[images/OTO_180_Back.png]]

## 14. 画像生成プロンプト

全呼出しで参照入力は今回添付正面1枚のみ。内蔵image_gen使用、内部モデル識別名・Seed・CFG・Stepsは取得不可。原本は生成処理なし。ネガティブ指定は各指示のNo/Do not/Never節に含む。

### OTO_R15

- 生成日時UTC：2026-11-05T02:08:40.003Z
- 実寸：(941, 1671) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。左手ネック・右手弦上を目視確認。
- 形状・保持関係：画面左への小回転。螺旋胴・金色唐草・貝ヘッドを継承。頭部と肩とギターの厳密15°、弦・フレット・下がり金具数、ネック長の完全一致は未計測。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction R15: 15 degree yaw her own RIGHT, nose and sternum toward SCREEN LEFT slightly. Both eyes visible, subtle rotation of shoulder line, collar, hips AND guitar. Keep source guitar silhouette foreshortened only slightly.
```

### OTO_L15

- 生成日時UTC：2026-11-05T02:09:35.924Z
- 実寸：(941, 1671) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。左手ネック・右手弦上を目視確認。
- 形状・保持関係：画面右への小回転。人物とギターは同じ側へ向くが、15°の厳密一致は要確認。腕位置と指の接触、羽衣の形、金具と真珠列の配置に差がある。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction L15: 15 degree yaw her own LEFT, nose and sternum toward SCREEN RIGHT slightly. Both eyes visible, subtle rotation of shoulder line, collar, hips AND guitar. Keep source guitar silhouette foreshortened only slightly.
```

### OTO_R45

- 生成日時UTC：2026-11-05T02:12:11.762Z
- 実寸：(941, 1670) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。左手ネック・右手弦上を保持。
- 形状・保持関係：画面左向き。巻貝胴は斜めに投影され厚みが見える。顔・肩・ギターの45°一致と手指接触の精度は未測定。金色縁とヘッドの細線・雫飾りに変動がある。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction R45: clear 45 degree THREE QUARTER view her own RIGHT: NOSE and chest point SCREEN LEFT. Her anatomical LEFT side nearest camera, hair shell visible near side. Guitar neck held by left hand recedes diagonally away toward screen right/depth with torso rotation. Entire guitar plane foreshortens with torso to 45 degrees, not flat frontal shell pasted on rotated body. Maintain source guitar position low in front, BOTH hands in original contacts. Far shoulder behind near, no face-only rotation.
```

### OTO_L45

- 生成日時UTC：2026-11-05T02:15:37.549Z
- 実寸：(941, 1672) px
- 結果：生成成功、未承認
- 再生成回数：2
- ギター保持：あり。方向修正後も左手ネック・右手弦上を保持。
- 形状・保持関係：再生成2回。最終像は鼻先が画面右となり、ギター弦面も斜めに投影される。左45°初回の正面寄り弦面と2回目の逆方向は除外。最終像のネック長、胴の楕円投影、胸郭・腕・弦との接触、金具の完全一致は要確認。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. DIRECTION IS SCREEN RIGHT. Make LEFT45 view: woman turns toward RIGHT EDGE OF PICTURE, NOSE POINTS RIGHT, sternum points RIGHT, whole body yaw45 toward viewer's RIGHT. This is her own left turn. Her RIGHT cheek/shoulder are nearest viewer. Left temple hair ornament is FAR SIDE, mostly hidden. NOT nose toward screen left. The fixed guitar also turns45 toward viewer's RIGHT; spiral body appears foreshortened ellipse rather than frontal circle, preserve source size. Left fingers on neck and right palm over strings remain exactly same anatomical hands. Whole assembly turns right in picture together.
```

### OTO_R90

- 生成日時UTC：2026-11-05T02:14:49.367Z
- 実寸：(941, 1671) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。側面胴・ネック・両手の接触が見える。
- 形状・保持関係：画面左向きの横顔と胴体側面。巻貝胴の厚みと狭い弦面が見える。ネック角度・長さと左手の高さが原本と厳密に同じか要確認。人物とギターの奥行き、金具裏側は推定。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction R90: STRICT TRUE SIDE PROFILE 90 degrees her own RIGHT: nose points SCREEN LEFT, anatomical LEFT side nearest camera, left hair ornament visible. Guitar lies in front of torso toward SCREEN LEFT; left hand raised toward neck recedes away in depth. ONLY ONE eye visible, far eye completely hidden. Shoulders, ribcage, hips AND GUITAR STRING PLANE all in side elevation. Guitar conch body seen EDGE ON as thickness and narrow curved rim; do NOT twist its round spiral front to camera. Source neck rises diagonally across her front, from side its horizontal reach is foreshortened, not stretched horizontally. Preserve BOTH original hand contacts despite occlusion, no extra fingers. No change to chest thickness or source pose to show instrument. 
```

### OTO_L90

- 生成日時UTC：2026-11-05T02:13:46.235Z
- 実寸：(941, 1670) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。弦面の側面投影とネック保持を確認。
- 形状・保持関係：画面右向き。左髪飾りは奥側へ隠れている。ギターは身体前方にあり、右前腕と弦上の接触を描写。ギター胴の厚み・ネックの投影・手指・胸郭の奥行きは推定を含む。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction L90: STRICT TRUE SIDE PROFILE 90 degrees her own LEFT: nose points SCREEN RIGHT, anatomical RIGHT side nearest camera, left hair shell far side occluded. Guitar lies in front of torso toward SCREEN RIGHT; right forearm crosses toward guitar strings, left hand holds raised neck farther in depth. ONLY ONE eye visible, far eye completely hidden. Shoulders, ribcage, hips AND GUITAR STRING PLANE all in side elevation. Guitar conch body seen EDGE ON as thickness and narrow curved rim; do NOT twist its round spiral front to camera. Source neck rises diagonally across her front, from side its horizontal reach is foreshortened, not stretched horizontally. Preserve BOTH original hand contacts despite occlusion, no extra fingers. No change to chest thickness or source pose to show instrument. 
```

### OTO_180_Back

- 生成日時UTC：2026-11-05T02:16:34.301Z
- 実寸：(941, 1671) px
- 結果：生成成功、未承認
- 再生成回数：0
- ギター保持：あり。画面左のヘッド・ネックと画面右腰の胴縁を確認。
- 形状・保持関係：完全な後ろ向きでギター本体の大部分は胴体に自然に遮蔽される。左手側のネック・ヘッドが画面左へ出て、右腰側に貝胴の縁が見えるため、省略とは判定しない。両肘は曲がっており前面保持に整合するが、隠れた指接触は検査不能。ギター裏面の装飾・厚み、頭部飾り裏、背面縫製・真珠列は未確定推定。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction BACK180, exact REAR ELEVATION of woman, face entirely hidden. Head, both shoulders and hips face away. She STILL HOLDS THE SAME GUITAR IN FRONT OF HER ABDOMEN, NEVER behind back. Her LEFT upper arm/elbow is bent upward toward neck in front; RIGHT elbow bends forward across front at waist; hands mostly OCCLUDED by torso from rear. Natural projection: guitar neck/headstock rises beyond HER LEFT shoulder = SCREEN LEFT in back view; visible only portions extending outside her silhouette, seen from instrument BACK/EDGE. Shell guitar BODY remains offset to HER RIGHT = SCREEN RIGHT in back view; most of its body is hidden by her torso, a narrow pearlescent gold-rimmed BACK/EDGE may protrude near right waist. Do NOT show full decorated spiral string face through woman's back. Do not shift instrument sideways just to show it. No guitar sling or extra strap. Conservative matching pearlescent back thickness, no invented back emblems/hardware. High bun rear and left hair ornament also SCREEN LEFT, same size. Rear lavender embroidered dress covers back with source-consistent collar and waist sash; NO new back bow/cut-out/shell. BOTH shawl drapes stay on upper arms with source-like lengths. No hands clasped behind back, no arms relaxed down.
```

## 15. 品質検査結果

|方向|Identity|Facial Geometry|Hair|Costume|Body|Guitar Identity|Guitar Geometry|Rotation|Rendering|Composition|総合|
|---|---|---|---|---|---|---|---|---|---|---|---|
|正面0°|OK|OK|OK|OK|OK|OK|OK|要確認|要確認|OK|原本保存|
|R15|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|L15|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|R45|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|L45|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|R90|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|L90|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|
|180_Back|要確認|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|要確認|


### R15

画面左への小回転。螺旋胴・金色唐草・貝ヘッドを継承。頭部と肩とギターの厳密15°、弦・フレット・下がり金具数、ネック長の完全一致は未計測。

### L15

画面右への小回転。人物とギターは同じ側へ向くが、15°の厳密一致は要確認。腕位置と指の接触、羽衣の形、金具と真珠列の配置に差がある。

### R45

画面左向き。巻貝胴は斜めに投影され厚みが見える。顔・肩・ギターの45°一致と手指接触の精度は未測定。金色縁とヘッドの細線・雫飾りに変動がある。

### L45

再生成2回。最終像は鼻先が画面右となり、ギター弦面も斜めに投影される。左45°初回の正面寄り弦面と2回目の逆方向は除外。最終像のネック長、胴の楕円投影、胸郭・腕・弦との接触、金具の完全一致は要確認。

### R90

画面左向きの横顔と胴体側面。巻貝胴の厚みと狭い弦面が見える。ネック角度・長さと左手の高さが原本と厳密に同じか要確認。人物とギターの奥行き、金具裏側は推定。

### L90

画面右向き。左髪飾りは奥側へ隠れている。ギターは身体前方にあり、右前腕と弦上の接触を描写。ギター胴の厚み・ネックの投影・手指・胸郭の奥行きは推定を含む。

### 180_Back

完全な後ろ向きでギター本体の大部分は胴体に自然に遮蔽される。左手側のネック・ヘッドが画面左へ出て、右腰側に貝胴の縁が見えるため、省略とは判定しない。両肘は曲がっており前面保持に整合するが、隠れた指接触は検査不能。ギター裏面の装飾・厚み、頭部飾り裏、背面縫製・真珠列は未確定推定。

ギターの存在と同一形状の完全一致を区別する。弦・フレット数、金具、真珠の粒数は厳密一致未検証。体格100％の数値保証なし。原本のOKは自己一致、Renderingの生成画像OKは目視の近似のみ。

## 16. 制作履歴・再生成履歴

左右15°→左右45°→左右90°→背面の順で生成・比較。今回のギターなし画像は0枚。総生成試行9回、再生成2回。ギター省略版は別成果物として保持し、今回の画像や仕様へ流用していない。

### L45 試行1・除外

理由：人物に比べてギターの弦面が正面寄り。人物と楽器の投影角度一致を修正。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction L45: clear 45 degree THREE QUARTER view her own LEFT: NOSE and chest point SCREEN RIGHT. Her anatomical RIGHT side nearest camera, left hair ornament far side partly occluded. Guitar neck held by her left hand projects forward diagonally toward screen right/depth with torso rotation. Entire guitar plane foreshortens with torso to 45 degrees, not flat frontal shell pasted on rotated body. Maintain source guitar position low in front, BOTH hands in original contacts. Far shoulder behind near, no face-only rotation.
```

### L45 試行2・除外

理由：透視短縮は改善したが鼻先が画面左となり、指定した左回転（鼻先画面右）と逆。方向NGとして除外。

```text
Use case: identity-preserve. ONE reference portrait of EXACT same adult woman Otohime HOLDING EXACT SAME SPIRAL SEASHELL GUITAR as sole reference image. Rotate entire person AND guitar assembly about vertical Y axis, do not redesign. Preserve source face bone structure, age, brown eyes, soft smile, lavender purple high intricate bun/updo, wispy straight bangs, flyaways. Single pearlescent shell with dangling pearl/crystal hair ornament stays HER ANATOMICAL LEFT (screen right in front), not duplicated or moved. Preserve exact shoulder width, ribcage width AND depth, bust, torso, waist, arm thickness and head/body ratio. No slimming, shrinking ribcage, narrowing shoulders, beautifying or baby-face. Same lavender overlapping V-collar embroidered sleeveless dress, shoulder ruffles, pearl chains and existing SMALL shell at HER LEFT waist. BOTH long translucent lace shawl arm drapes remain, exact source width/length/transparency. No new large shell at central waist. Source playing pose MUST remain: HER LEFT HAND grips guitar NECK high near upper chest/left shoulder; HER RIGHT FOREARM crosses in front of lower torso with RIGHT HAND resting on STRINGS over spiral body. Both elbows and fingers stay anatomically connected, no swapping hands, lowering arms, moving instrument to back or changing posture. EXACT guitar: large pearlescent pink lavender round SPIRAL conch body in front of her lower torso/abdomen offset to her RIGHT, ornate delicate GOLD FILIGREE rim and lattice over shell, dark narrow fretboard/neck rising diagonally toward HER LEFT shoulder, same strings/frets, large decorative golden scroll-and-shell headstock with hanging pearl teardrops. Keep same instrument/body ratio, neck length, diagonal angle relative to torso, right palm contact on shell strings, left fingers around neck. Rotate guitar plane with torso; allow natural foreshortening/occlusion. No ordinary acoustic guitar, no wood finish, no extra instruments/strings/paws/hands. White background vertical near9:16, preferably1080x1920; camera scale same source high bun top to upper thighs, do not shrink head to fit guitar. 85mm F1.4 soft Loop Lighting, source painterly realism Lighting Rendering, natural source skin/hair/cloth/gold/pearl texture, no anime/plastic smoothing. Head and torso same yaw, original tilt relative to torso; gaze follows head, never look back at camera. No text, labels, collage, mirror image. Direction LEFT45: whole woman AND fixed guitar yaw 45 degrees to SCREEN RIGHT. Correct the instrument perspective: spiral guitar front is an ELLIPSE about 0.7 its frontal width due to 45deg projection, with narrow visible rim thickness, NOT round frontal disc. Guitar remains exactly fixed against her lower front torso offset her RIGHT, left hand still on neck and right hand over strings. Neck and headstock ALSO foreshortened with same plane, no rotation toward camera to display decorations. Her head and torso same 45deg; far eye smaller, far shoulder behind near shoulder. Do not change instrument size or body proportions to create ellipse; use perspective only.
```

## 17. 未確定事項・承認管理

総合NG0枚、要確認7枚。正式採用0枚。人物の背面、後頭部、衣装裏、ギター胴の厚み・裏面とネック背面・裏金具は未確認推定。ギターが隠す体格は完全検証不可。厳密回転・両手接触・楽器のサイズ比・細部装飾はユーザー確認対象。今後は承認済みギター側面・背面の設計資料を作ると検査可能範囲を増やせる。既存設定とGitHubの資料は変更していない。
