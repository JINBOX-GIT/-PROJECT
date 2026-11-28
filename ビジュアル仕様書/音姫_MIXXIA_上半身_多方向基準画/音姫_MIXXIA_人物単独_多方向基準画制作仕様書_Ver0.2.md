# 音姫_MIXXIA_人物単独_多方向基準画制作仕様書_Ver0.2

## 1. 制作概要

2026年11月5日、依頼Ver2.1対応・人物単独の上半身8方向試験版Ver0.2。正面原本1枚＋新規7方向。ギター版とは別フォルダ。

## 2. 制作目的

同じ音姫の顔・体格・衣装・腕姿勢を、同じ上半身倍率で比較する。Reels・AI動画・漫画の参照候補を整備する。

## 3. 参照資料と優先順位

指定資料の関連箇所を、このスレッドの直前制作で指定順に確認済みとして継続参照した。今回は新しい人物単独正面画像と依頼Ver2.1を直接基準とし、旧ギター版や別の人物単独画像を入力していない。

|順|提供資料|確認範囲|
|---|---|---|
|1|00_運用規約_Ver1.9(1).docx|正本・保存媒体・優先順位・設定マスター|
|2|01_正式設定Ⅰ章_Ver2.8_正式Word版(1).docx|音姫の位置付け・理解と共感の箇所|
|3|02_世界設定_Ver1.83.docx|音姫とANIMAの関係|
|4|04_創世カノン_Ver1.2.docx|音姫の人格・理解。本文表題「創生」の表記差は未修正|
|5|第一部 作風定義と執筆憲章_Ver.1.8.docx|音姫・人物描写|
|6|六姫MIXXIAビジュアル制作仕様書_Ver0.5.docx|Identity/Geometry、Pencil/COPIC/Lighting、正面・多方向、海姫の指定3記述は方法のみ|
|7|絵画的リアリズムMarkDown転記モード_ver2.2.md|Geometry非補正・Lock、85mm F1.4、Loop Lighting|
|8|10_Chatty反省文・再発防止規約_Ver1.5(1).docx|無断変更禁止、訂正後の制作状態・具体的指定を維持|

チャット確定正本→正本保存媒体→参考資料の扱いを継承。上記は関連箇所の確認であり全文・全版の監査ではない。ファイル名Ver0.5とMIXXIA本文管理欄のテンプレート版表記差、10.5.7の重複を独断修正しない。

### GitHub確認

JINBOX-GIT/-PROJECTの実フォルダ構成は同スレッドで再帰ツリーを取得済み。以下の過去仕様とQA本文を参照し、今回QAを再取得した。

- `ビジュアル仕様書/OTOHIME_MIXXIA_8DIRECTION_Ver0.1/音姫_MIXXIA_多方向基準画制作仕様書_Ver0.1.md`
- `ビジュアル仕様書/OTOHIME_MIXXIA_8DIRECTION_Ver0.1/QA_Report.md`

過去の左15°頭胴不一致、左45°の襟反転、真珠再配置を検査上の参考とする。海姫専用多方向Markdownは直前の検索範囲で未発見のため、提供MIXXIA本文の10.5.6、重複10.5.7の制作依頼記録を方法として参照した。他姫の人物画像や外見プロンプトは閲覧・入力していない。GitHubの画像を今回の基準にせず、Commit/Push/既存資料上書きも行っていない。

### 抽出規則と今回の応用

IdentityとGeometryをRenderingから分離し、元の癖・体格を補正しない。正面をGeometry Referenceとして、頭・肩・胴体・腰・腕を同一Y軸角度で回す。視線だけカメラへ戻さない。透視・遮蔽のみを許し、装飾の左右交換をしない。単体の美しさより角度間連続性を比較する。

Pencilは構造線、COPICは彩色、Lightingは光と質感の層。今回は3工程を再制作せず、完成済み添付から直接多方向へ展開する。海姫10.5.6は85mm F1.4＋Loop Lighting、10.5.7は正面から右90°・右45°を作る依頼記述で、詳細剛体回転・QAは共通回転章にある。

背面180°追加、941×1672目標の近似9:16、人物単独、添付の腕姿勢維持、10項目QAは今回条件。前回のギター保持条件は別成果物の条件として分離し、今回へ持ち込まない。中央の大きな貝飾りは今回添付に実在するため保持対象。旧画像の左腰小貝へ置換しない。今回の外観は新基準として扱い、以前の正本設定そのものを無断更新しない。

## 4. 音姫正面基準画の定義

唯一の直接人物入力：b1debfc4-4b2c-4a6a-b73a-891cfeb959f4(1).png。941×1672px、ほぼ9:16。原本は無加工コピーで顔・衣装・色・構図を変更していない。頭にはわずかな傾きがあり、0°は登録名。手と指先は画面外で完全には検査できない。

## 5. Identity Lock仕様

顔骨格、年齢印象、微笑み、瞳の見える特徴、ラベンダーのアップヘア、前髪、人物左側の貝と真珠、中央腰貝・真珠、両腕の羽衣を固定。過去画像から外見を補完しない。

## 6. Facial Geometry仕様

額・頬・顎・顔高と幅、目眉鼻口の形状・相対配置を継承。横顔の鼻・顎・頭蓋の突出は単一正面から確定できない。ランドマークの一致率や精密角度の数値は未測定。

## 7. Hair Geometry仕様

高い髷・アップスタイル、細い直線的前髪、後れ毛と毛量を固定。貝殻髪飾りは人物左側：正面で画面右、背面で画面左。裏面・後頭部の編み上げは推定。

## 8. Costume Geometry仕様

淡ラベンダーの重ねV襟、密な刺繍・レース・ビーズ、肩フリル、中央の大きな貝と真珠放射列、雫ネックレス、腕を包む半透明羽衣を継承。回転での遮蔽は許可するが装飾の追加・削除をしない。羽衣の見かけの幅と重なりは方向で変化する。

## 9. Body Geometry仕様

首長・肩幅・胸郭の幅と厚み・胸部・胴腰・腕・頭部比率を固定。体格100は変更しない品質条件で、実測生成パラメータではない。両腕は身体側面から下り、前腕が下腹部の前で内側へ向く原本姿勢。手が画面外でも楽器保持や背中で組む姿勢に変更しない。

## 10. Rotation Geometry仕様

R＝人物自身の右、鼻先は画面左。L＝人物自身の左、鼻先は画面右。顔・肩・胸郭・中央腰飾り・腕を一体で回し、頭の元の相対傾斜を維持。90°は片目側面、180°は顔を隠す。左右反転による制作なし。

## 11. Rendering仕様

85mm F1.4、Loop Lighting、白背景、原本の絵画的リアリズムLighting Renderingを指定。肌・髪・真珠・レースの質感と色を継承。実機の焦点距離や照明測定を証明する値ではない。

## 12. Composition仕様

941×1672px目標、モデル出力は近似9:16を許容。原本の大きい顔、髷の上余白、肩高さ、胸・腰飾り、下端で切れる前腕を基準として同倍率を指定。新規画像を縦横別々に伸縮していない。実寸と縮尺の目視上の差はQAに記録。厳密な9:16一致数と近似適合を混同しない。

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

入力：毎回今回添付の正面1枚のみ。内蔵image_genを使用。内部モデルの正式名・Seed・CFG・Stepsは取得不可。正面はモデル・プロンプトなし。ネガティブ指定はNo/Do not/Never節。全方向Propsはなし。

### OTO_R15

- 生成日時UTC：2026-11-05T02:40:01.598Z
- 実寸：(941, 1671) px
- 縦横比：941:1671
- 再生成：0回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：鼻・胸・腰が画面左へ向く小回転。顔立ちと前腕の内向き姿勢は概ね継承。元の頭傾斜、肩幅、顔の倍率、真珠と髪飾りの細部は精密照合が必要。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring. Direction R15: slight 15 degree whole-body yaw her own RIGHT: NOSE, sternum and central waist shell point slightly to SCREEN LEFT. Both eyes visible. Shoulder line/central waist brooch/forearms turn together, not just head. Keep exact close upper-body framing of reference.
```

### OTO_L15

- 生成日時UTC：2026-11-05T02:40:34.439Z
- 実寸：(941, 1672) px
- 縦横比：941:1672
- 再生成：0回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：画面右へ向く小回転。髪飾りは人物左側、腰貝は前中央を維持。前腕は下腹部前。目線と正確な15°、首の長さ・胸郭厚み、飾り列は要確認。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring. Direction L15: slight 15 degree whole-body yaw her own LEFT: NOSE, sternum and central waist shell point slightly to SCREEN RIGHT. Both eyes visible. Shoulder line/central waist brooch/forearms turn together, not just head. Keep exact close upper-body framing of reference.
```

### OTO_R45

- 生成日時UTC：2026-11-05T02:45:25.688Z
- 実寸：(941, 1671) px
- 縦横比：941:1671
- 再生成：0回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：画面左への三四分方向で頭・胸・腰を連動。近側の左髪飾りが見える。45°の定量精度、胸郭と頭部の回転差、腰真珠と肩フリルの配置差は要確認。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction R45: rotate entire subject exactly45degrees toward her own RIGHT, nose points SCREEN LEFT. True threequarter head AND chest AND waist, not frontal chest. Keep arms in same front abdomen pose, source close upperbody scale. Far features naturally foreshortened. Sole original reference.
```

### OTO_L45

- 生成日時UTC：2026-11-05T02:44:56.344Z
- 実寸：(941, 1671) px
- 縦横比：941:1671
- 再生成：0回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：画面右への三四分方向。遠側髪飾りが一部見え、腰飾りも回転。目視では指定45°より浅い可能性があり、Rotation要確認。微細装飾・前腕角度・体格の完全一致は保証しない。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction L45: rotate entire subject exactly45degrees toward her own LEFT, nose points SCREEN RIGHT. True threequarter head AND chest AND waist, not frontal chest. Keep arms in same front abdomen pose, source close upperbody scale. Far features naturally foreshortened. Sole original reference.
```

### OTO_R90

- 生成日時UTC：2026-11-05T02:48:24.302Z
- 実寸：(941, 1671) px
- 縦横比：941:1671
- 再生成：1回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：再生成で遠側の目を隠し、画面左向きの横顔へ修正。腰貝も側面へ遮蔽。鼻・顎・頭蓋・胸郭奥行きは単一正面からの推定。原本の腕姿勢・装飾の精密一致と角度は要確認。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  CORRECTION exact90degree RIGHT yaw, nose SCREEN LEFT. STRICT perpendicular side profile, far eye COMPLETELY OCCLUDED, exactlyONEeye, no far lashes or far cheek. Chest/waist perpendicular too; front shell seen edgeon. Anatomicalleft shellhair ornament nearcamera. Maintain forearms forward abdomen and proportions.
```

### OTO_L90

- 生成日時UTC：2026-11-05T02:46:10.520Z
- 実寸：(941, 1672) px
- 縦横比：941:1672
- 再生成：0回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：画面右向きの側面で片目のみ。左髪飾りは遠側に隠れる。横顔の鼻・顎・後頭部と胸郭の奥行きは正面からの推定。胴体・腰貝が厳密90°か、胸部厚みと羽衣位置は要確認。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction L90: exact90degree TRUE SIDE PROFILE. Her own LEFT, nose points SCREEN RIGHT, her left ornament-bearing side farther from camera. Only ONE eye visible. Nose lips chin clear silhouette. Sternum and entire torso/waist90degrees too, one shoulder overlaps other; same chest depth and forearms in front abdomen not behind. Hide far ornaments naturally. No camera eyecontact. Preserve close upperbody scale.
```

### OTO_180_Back

- 生成日時UTC：2026-11-05T02:49:19.583Z
- 実寸：(941, 1672) px
- 縦横比：941:1672
- 再生成：1回
- 生成成功、正式採用前
- Identity／Geometry／Composition：要確認。Rendering：目視近似。Props：なし。
- QA：再生成で前腕を胴体前方へ遮蔽し、背中に腕を組む形を除外。顔は非表示、人物左髪飾りは画面左。後頭部の結い方、後襟・背中刺繍・腰帯・羽衣接続は未承認推定。前腕が見えないため保持姿勢の独立検証は不可。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction exact180degrees BACK, noface. Crucial arm geometry: elbows gently bent FORWARD toward FRONT of abdomen AWAY from viewer. Forearms and hands completely OCCLUDED behind torso as seen from rear, NOT visible across lower back, NOT crossed behind back. Only upper arms/elbow sides and draped shawl at outer edges visible; unobstructed back panel all way down to waist. Camera cannot see forearms across lower back. Same lavender embroidered back dress and shoulder ruffles inferred, plain continuous waistbelt no rear shell/no rear pendant, anatomicalleft shellhair ornament SCREEN LEFT. Same high bun and source closeupperbody scale. No invented jewelry.
```

## 15. 品質検査結果

|方向|Identity|Facial Geometry|Hair|Costume|Body|Hands & Arms|Rotation|Rendering|Composition|Props|総合|
|---|---|---|---|---|---|---|---|---|---|---|---|
|正面0°|OK|OK|OK|OK|OK|要確認|要確認|要確認|OK|OK|原本保存|
|R15|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|L15|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|R45|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|L45|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|R90|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|L90|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|
|180_Back|要確認|要確認|要確認|要確認|要確認|要確認|要確認|OK|要確認|OK|要確認|


### R15

鼻・胸・腰が画面左へ向く小回転。顔立ちと前腕の内向き姿勢は概ね継承。元の頭傾斜、肩幅、顔の倍率、真珠と髪飾りの細部は精密照合が必要。

### L15

画面右へ向く小回転。髪飾りは人物左側、腰貝は前中央を維持。前腕は下腹部前。目線と正確な15°、首の長さ・胸郭厚み、飾り列は要確認。

### R45

画面左への三四分方向で頭・胸・腰を連動。近側の左髪飾りが見える。45°の定量精度、胸郭と頭部の回転差、腰真珠と肩フリルの配置差は要確認。

### L45

画面右への三四分方向。遠側髪飾りが一部見え、腰飾りも回転。目視では指定45°より浅い可能性があり、Rotation要確認。微細装飾・前腕角度・体格の完全一致は保証しない。

### R90

再生成で遠側の目を隠し、画面左向きの横顔へ修正。腰貝も側面へ遮蔽。鼻・顎・頭蓋・胸郭奥行きは単一正面からの推定。原本の腕姿勢・装飾の精密一致と角度は要確認。

### L90

画面右向きの側面で片目のみ。左髪飾りは遠側に隠れる。横顔の鼻・顎・後頭部と胸郭の奥行きは正面からの推定。胴体・腰貝が厳密90°か、胸部厚みと羽衣位置は要確認。

### 180_Back

再生成で前腕を胴体前方へ遮蔽し、背中に腕を組む形を除外。顔は非表示、人物左髪飾りは画面左。後頭部の結い方、後襟・背中刺繍・腰帯・羽衣接続は未承認推定。前腕が見えないため保持姿勢の独立検証は不可。

原本のOKは自己一致。原本の手は画面外、厳密正面角度・実光学条件は独立検証していない。新規RenderingのOKは目視上の画風近似。微細な真珠数・刺繍の完全一致、背面、正確な角度・人物倍率は未検証。

## 16. 制作履歴・再生成履歴

左右15°→左右45°→左右90°→背面を順に生成・比較。総試行9、再生成2回。過去のギター保持版と別画像基準の人物単独版は変更していない。

### R90 試行1・除外

理由：右90°候補に遠側の目が見え、厳密な横顔になっていない。横顔と胴体角度を修正するため再生成。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction R90: exact90degree TRUE SIDE PROFILE. Her own RIGHT, nose points SCREEN LEFT, her left ornament-bearing side nearer camera. Only ONE eye visible. Nose lips chin clear silhouette. Sternum and entire torso/waist90degrees too, one shoulder overlaps other; same chest depth and forearms in front abdomen not behind. Hide far ornaments naturally. No camera eyecontact. Preserve close upperbody scale.
```

### 180_Back 試行1・除外

理由：背面候補で前腕が背中側へ寄るように見えるため除外。前腕は腹部前へ置き、背面では胴体で隠れる遮蔽を明示して再生成。

```text
Use case: identity-preserve. ONE upper-body reference portrait of EXACT same ADULT woman Otohime from sole supplied image. Change ONLY viewing yaw by rotating whole woman rigidly, not redesigning. Match exact face/bone structure/age/eye shape and brown iris detail/soft smile, lavender-purple intricate high bun/updo, wispy straight bangs and flyaways. Her anatomical LEFT temple has single pearlescent shell with dangling pearl/crystals (front image SCREEN RIGHT), never duplicate or switch sides. Same lavender sleeveless overlapping V collar, densely delicate embroidery and beads, ruffled shoulder edges, large pearlescent shell brooch centered at FRONT WAIST with pearl chains radiating below/side, teardrop pearl necklace. BOTH long sheer lavender lace shawl drapes wrap low upper arms and forearms with same width/length/opacity. Preserve EXACT original shoulder width, ribcage WIDTH AND THICKNESS, bust shape and volume, waist, neck length, arm thickness, head/body ratios. No slimming, narrowing shoulders, flattening or enlarging chest, big head, beautifying or youthful reinterpretation. Preserve ORIGINAL ARM POSE: upper arms low at sides, elbows slightly bent and FOREARMS angle INWARD toward each other down in FRONT OF LOWER ABDOMEN; wrists/hands are BELOW bottom crop and should NOT be newly shown. Do not lower arms straight at sides, cross arms behind back, or hold objects. NO GUITAR, instruments, props. White background, vertical SAME source framing and size target 941x1672 (near9:16). CRITICAL CAMERA SCALE: high bun nearly touches upper frame at same source position, face same large size, shoulders around halfway down, waist shell near lower quarter, forearms cut by bottom edge. Crop is upper body to just below waist, NOT thigh-length/full body; DO NOT ZOOM OUT, don't show legs or whole hands. Center same axis. 85mm F1.4 soft Loop Lighting, same painterly realism Lighting Rendering, source color/material/skin/hair/lace/pearl texture, no anime, plastic smoothing, new jewelry or extra shells. Head, shoulders, torso, waist AND arms rotate SAME yaw and retain source head tilt relative to torso; gaze follows head, do not look back at camera. Natural occlusion allowed. No text, labels, collage, mirroring.  Direction180degrees directly BACK. Head and entirebody face away, no face or eyes visible. Same highbun posterior volume; anatomicalLEFT shellhair ornament appears SCREEN LEFT at side. Frontwaist shell and neck pendant HIDDEN, do NOT invent rear shell or rear pendant. Infer simple continuous embroidered lavender backpanel consistent with sleeveless shoulder ruffles, same waistband and sheer shawls low on arms. Arms stay bent inward IN FRONT of abdomen, never clasp behindback. Same closeupperbody framing. Rear structures are provisional inference, no new accessories.
```

## 17. 未確定事項・承認管理

新規7枚の総合NG0・要確認7。正式採用0。後頭部、鼻・顎・胸郭の奥行き、背面襟・腰帯・真珠列・羽衣接続は未承認推定。隠れた手と指の構造、微細装飾、人物倍率も確認対象。側面・背面の承認図と装飾配置図を用意すると検査を改善できる。設定資料やGitHubへ自動反映しない。
