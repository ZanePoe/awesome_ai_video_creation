🌐 [English](../../README.md) · [简体中文](../zh/README.md) · [Español](../es/README.md) · **हिन्दी** · [Français](../fr/README.md)

# awesome_ai_video_creation

**ओपन-सोर्स AI वीडियो जनरेशन, वीडियो संपादन, ज्ञान-आधारित शॉर्ट वीडियो, डिजिटल प्रस्तोता, Agent Skills, ComfyUI और मीडिया CLI का संकलन।**

क्यूरेटेड ओपन-सोर्स AI वीडियो जनरेशन, एडिटिंग, एजेंटिक प्रोडक्शन, code-to-video, डिजिटल प्रस्तोता, ComfyUI वर्कफ़्लो, मीडिया CLI और benchmark — प्रमाण-लिंक वाले विवरण और दोबारा चलायी जा सकने वाली GitHub मेंटेनेंस रैंकिंग के साथ।

यह डायरेक्टरी कानूनी रूप से अधिकृत सामग्री के डाउनलोड, स्क्रिप्ट और शॉट प्लानिंग, इमेज/वीडियो जनरेशन, डिजिटल प्रस्तोता, टाइमलाइन संपादन, उपशीर्षक और वॉइसओवर, मोशन, क्वालिटी जाँच से लेकर एक्सपोर्ट तक की पूरी श्रृंखला को कवर करती है। मॉडल, वर्कबेंच, Skill, CLI और benchmark अलग-अलग श्रेणियों में रखे गए हैं।

[श्रेणी सूची](#श्रेणी-सूची) · [प्रोजेक्ट विवरण तालिका](docs/projects.md) · [CLI तुलना](docs/cli-comparison.md) · [रैंकिंग](docs/rankings.md) · [खोज रिकॉर्ड](docs/research.md) · [योगदान](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[विषय / स्क्रिप्ट / सामग्री] --> B[शॉट प्लानिंग / स्टोरीबोर्ड]
    B --> C[लाइव शूट / जनरेटिव मॉडल / कोड मोशन]
    C --> D[टाइमलाइन / उपशीर्षक / वॉइसओवर / म्यूज़िक]
    D --> E[स्क्रीनिंग / क्वालिटी जाँच / फ़िक्स]
    E --> D
    E --> F[एक्सपोर्ट / पब्लिश पैकेज]
```

प्रारंभिक संस्करण एक जाँच-योग्य इकोसिस्टम नक्शा देता है; यह दावा नहीं करता कि सारे वीडियो मॉडल, वाणिज्यिक API या पारंपरिक NLE प्लगइन शामिल हैं।

## श्रेणी पर जाएँ

[वीडियो संपादक और प्रोडक्शन वर्कबेंच](#वीडियो-संपादक-और-प्रोडक्शन-वर्कबेंच) · [Agent वीडियो प्रोडक्शन और ऑटोमेशन](#agent-वीडियो-प्रोडक्शन-और-ऑटोमेशन) · [ज्ञान-आधारित शॉर्ट वीडियो, क्लिप और एक्सप्लेनर](#ज्ञान-आधारित-शॉर्ट-वीडियो-क्लिप-और-एक्सप्लेनर) · [Agent Skills, MCP और संपादन उपकरण](#agent-skills-mcp-और-संपादन-उपकरण) · [Code-to-video और मोशन](#code-to-video-और-मोशन) · [एनिमेशन, 3D और एन्कोडिंग बुनियादी घटक](#एनिमेशन-3d-और-एन्कोडिंग-बुनियादी-घटक) · [ComfyUI और ओपन-सोर्स वीडियो जनरेशन](#comfyui-और-ओपन-सोर्स-वीडियो-जनरेशन) · [डिजिटल प्रस्तोता, पोर्ट्रेट एनिमेशन और लिप-सिंक](#डिजिटल-प्रस्तोता-पोर्ट्रेट-एनिमेशन-और-लिप-सिंक) · [डाउनलोड, संग्रह, ट्रांसकोडिंग और सामग्री CLI](#डाउनलोड-संग्रह-ट्रांसकोडिंग-और-सामग्री-cli) · [बेंचमार्क, शोध और बाहरी इंडेक्स](#बेंचमार्क-शोध-और-बाहरी-इंडेक्स) · [ऐतिहासिक और प्रतिबंधित संस्करण](#ऐतिहासिक-और-प्रतिबंधित-संस्करण)

## वर्तमान संग्रह

**कुल 128 प्रोजेक्ट, जिनमें 22 उपयोगकर्ता संदर्भ प्रोजेक्ट हैं और 106 इस दौर में जोड़े गए।** फ़ंक्शन सत्यापन: 2026-12-21; मीट्रिक स्नैपशॉट: `2026-12-21T06:09:49+00:00` (UTC)।

हर श्रेणी में पहले मेंटेनेंस स्थिति के अनुसार लेयर बनाई जाती है, फिर star (40%), 90 दिन की डिफ़ॉल्ट-ब्रांच कमिट (35%) और नवीनतम कमिट (25%) मिलाकर क्रम तय होता है। मेंटेनेंस स्कोर फ़ाइनल वीडियो की गुणवत्ता, मॉडल की क्षमता, कॉपीराइट सुरक्षा या प्रोडक्शन परिपक्वता को नहीं दर्शाता।

## सक्रिय मुख्य प्रोजेक्ट की झलक

केवल मुख्य उम्मीदवार, सत्यापित खुला लाइसेंस रखने वाले और पिछले 90 दिनों में कमिट हुए प्रोजेक्ट ही यहाँ दिखते हैं; प्रतिबंधित लाइसेंस, बेस मॉडल, शोध बेंचमार्क और संलग्न उपकरण इस तालिका में नहीं आते।

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर |
| --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS आधारित कोड-वीडियो और Agent Skill इकोसिस्टम; Remotion आदि से माइग्रेशन और फ़्रेम-दर-फ़्रेम सत्यापन के साथ। | 111,182 | 4,862 | 2026-12-21 | 100.0 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | coding agent के लिए मल्टी-पाइपलाइन वीडियो प्रोडक्शन सिस्टम: रिसर्च, स्क्रिप्ट, सामग्री, वॉइसओवर, सबटाइटल और रेंडरिंग। | 90,073 | 274 | 2026-12-18 | 95.6 |
| [Concat](https://github.com/jub0t/Concat) | लोकल क्रॉस-प्लेटफ़ॉर्म मल्टी-ट्रैक संपादक, जिसमें सबटाइटल, TTS, बैकग्राउंड हटाना, कीफ़्रेम, इफ़ेक्ट और 4K एक्सपोर्ट है। | 28,789 | 1,322 | 2026-12-18 | 95.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | लोकल coding agent के लिए रेफ़रेंस-वीडियो रिप्लिकेशन और ब्रांडेड मोशन वर्कबेंच; Motion.md, विज़ुअल टाइमलाइन और MP4 एक्सपोर्ट के साथ। | 20,491 | 948 | 2026-12-19 | 93.9 |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | coding agent के लिए लोकल FFmpeg कट, सबटाइटल, फ़ॉर्मेट एक्सपोर्ट और आउटपुट जाँच का CLI और MCP। | 18,193 | 887 | 2026-12-19 | 93.6 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | बहुत सारी साइट सपोर्ट करने वाला फ़ीचर-समृद्ध कमांड-लाइन ऑडियो-वीडियो डाउनलोडर। | 217,130 | 161 | 2026-12-18 | 93.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | पूरी तरह Rust में लिखा open-source motion-design और compositing studio: keyframes, 308 effects, layer styles, expressions, 3D cameras और lighting, तथा render queue; macOS, Windows, Linux और browser पर native रूप से चलता है। | 10,017 | 7,551 | 2026-12-20 | 91.8 |
| [OpenFilm](https://github.com/openfilm/openfilm) | coding agent को कोड से वीडियो बनाने, जाँचने, एडिट करने और रेंडर करने देता है, साथ में एडिट-योग्य इंटरफ़ेस। | 11,007 | 397 | 2026-12-20 | 90.9 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Coding agent को लघु फ़िल्मों का निर्देशक बनाने वाली skill: Remotion component kit, kinetic typography, असली brand icons और transients के साथ aligned sound effects से launch videos, update videos और motion-design segments बनते हैं। | 7,390 | 1,209 | 2026-12-19 | 90.6 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI शॉर्ट ड्रामा प्रोडक्शन वर्कबेंच: स्क्रिप्ट ब्रेकडाउन, शॉट-वाइज़, कैरेक्टर व सीन एसेट मैनेजमेंट, शॉट जनरेशन और एक्सपोर्ट। | 7,736 | 2,362 | 2026-12-15 | 89.5 |
| [Clypra](https://github.com/AIEraDev/Clypra) | Rust/Tauri/React से बना हार्डवेयर-एक्सेलेरेटेड क्रॉस-प्लेटफ़ॉर्म वीडियो संपादक। | 3,419 | 1,024 | 2026-12-20 | 88.2 |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Claude Code के लिए स्क्रिप्ट, वॉइसओवर, म्यूज़िक, इमेज और वीडियो जनरेशन, क्वालिटी जाँच, रेंडरिंग और पब्लिशिंग की Skills, टेम्पलेट, कमांड व टूल; Codex और Kiro CLI में भी माइग्रेट हो सकता है। | 3,106 | 1,016 | 2026-12-20 | 87.8 |

## श्रेणी सूची

`★उपयोगकर्ता संदर्भ` उन प्रोजेक्टों को दर्शाता है जो उपयोगकर्ता ने सीधे दिए थे। मॉडल, संपादक, Skill, CLI और benchmark अलग-अलग श्रेणियों में रखे गए हैं।

| श्रेणी | संख्या | मेंटेनेंस क्रम में सबसे आगे के प्रोजेक्ट |
| --- | --- | --- |
| वीडियो संपादक और प्रोडक्शन वर्कबेंच | 22 | Concat, EffectCraft, Jellyfish |
| Agent वीडियो प्रोडक्शन और ऑटोमेशन | 9 | OpenMontage, OpenMotion, Rea Video |
| ज्ञान-आधारित शॉर्ट वीडियो, क्लिप और एक्सप्लेनर | 10 | NeonClipping, Clipmint, ChrisHKAI Video |
| Agent Skills, MCP और संपादन उपकरण | 22 | FFmpeg Skill, Agent Video Toolkit, Video Shotcraft |
| Code-to-video और मोशन | 13 | HyperFrames, Remotion, cinetic |
| एनिमेशन, 3D और एन्कोडिंग बुनियादी घटक | 20 | three.js, Godot, Blender |
| ComfyUI और ओपन-सोर्स वीडियो जनरेशन | 9 | VRGameDevGirl AI Video Builder, LTX-Video, HunyuanVideo |
| डिजिटल प्रस्तोता, पोर्ट्रेट एनिमेशन और लिप-सिंक | 5 | LiveTalking, MuseTalk, LivePortrait |
| डाउनलोड, संग्रह, ट्रांसकोडिंग और सामग्री CLI | 9 | FFmpeg, yt-dlp, Downvid |
| बेंचमार्क, शोध और बाहरी इंडेक्स | 8 | Awesome AI Video for Creators, Aurora / AgentEdit-Bench, Awesome Video Editing |
| ऐतिहासिक और प्रतिबंधित संस्करण | 1 | Palmier Pro |

### वीडियो संपादक और प्रोडक्शन वर्कबेंच

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Concat](https://github.com/jub0t/Concat) · ★उपयोगकर्ता संदर्भ | लोकल क्रॉस-प्लेटफ़ॉर्म मल्टी-ट्रैक संपादक, जिसमें सबटाइटल, TTS, बैकग्राउंड हटाना, कीफ़्रेम, इफ़ेक्ट और 4K एक्सपोर्ट है। | 28,789 | 1,322 | 2026-12-18 | 95.0 | AGPL-3.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | पूरी तरह Rust में लिखा open-source motion-design और compositing studio: keyframes, 308 effects, layer styles, expressions, 3D cameras और lighting, तथा render queue; macOS, Windows, Linux और browser पर native रूप से चलता है। | 10,017 | 7,551 | 2026-12-20 | 91.8 | MIT OR Apache-2.0 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | AI शॉर्ट ड्रामा प्रोडक्शन वर्कबेंच: स्क्रिप्ट ब्रेकडाउन, शॉट-वाइज़, कैरेक्टर व सीन एसेट मैनेजमेंट, शॉट जनरेशन और एक्सपोर्ट। | 7,736 | 2,362 | 2026-12-15 | 89.5 | Apache-2.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) · ★उपयोगकर्ता संदर्भ | Rust/Tauri/React से बना हार्डवेयर-एक्सेलेरेटेड क्रॉस-प्लेटफ़ॉर्म वीडियो संपादक। | 3,419 | 1,024 | 2026-12-20 | 88.2 | MIT |
| [Editroom](https://github.com/robbietilton/Editroom) · लाइसेंस चेतावनी | macOS के लिए native Swift वीडियो एडिटर: बिना proxy रियल-टाइम 4K, अंदरूनी ग्रेडिंग, स्पीड-रैंप, ट्रांज़िशन, ऑडियो-मिक्सिंग और loudness-target एक्सपोर्ट, साथ ही Claude, ChatGPT या on-device मॉडल से स्वाभाविक भाषा में कट। | 3,198 | 656 | 2026-12-21 | 88.0 | MIT (app) + अंदरूनी FFmpeg LGPL-2.1+, Sparkle MIT |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) · ★उपयोगकर्ता संदर्भ | लोकल-प्राथमिक बातचीत-आधारित AI वीडियो संपादक, मल्टी-ट्रैक टाइमलाइन, Agent Skills, MCP और Remotion रेंडरिंग के साथ। | 3,709 | 327 | 2026-12-21 | 86.1 | AGPL-3.0 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) · ★उपयोगकर्ता संदर्भ | ब्राउज़र में सीन बनाने, कैरेक्टर मुवमेंट, शॉट कट और AI वीडियो प्रीविज़ करने का टूल। | 1,783 | 1,945 | 2026-12-18 | 85.4 | AGPL-3.0 |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | बातचीत, कैनवास, सामग्री संगठन से लेकर टाइमलाइन एक्सपोर्ट तक का Agent वीडियो क्रिएशन वर्कफ़्लो। | 1,008 | 683 | 2026-12-21 | 84.0 | Apache-2.0 |
| [Huobao Drama](https://github.com/chatfire-AI/huobao-drama) · लाइसेंस चेतावनी | एक वाक्य या पेस्ट किया गया उपन्यास लेकर स्वतः स्क्रिप्ट, छवि, शॉट-ब्रेकडाउन वीडियो, वॉइसओवर, सबटाइटल बनाकर पूरी शॉर्ट ड्रामा जोड़ देने वाला Web/डेस्कटॉप प्लेटफ़ॉर्म, जिसका बैकएंड Mastra Agent ऑर्केस्ट्रेट करता है और स्किल UI में एडिट किए जा सकते हैं। | 18,565 | 57 | 2026-12-17 | 81.0 | CC BY-NC-SA-4.0 (व्यावसायिक उपयोग निषिद्ध) |
| [OpenReel Video](https://github.com/Augani/openreel-video) · ★उपयोगकर्ता संदर्भ | ब्राउज़र और डेस्कटॉप पर ओपन-सोर्स टाइमलाइन संपादक; कट, सबटाइटल, ऑडियो मिक्सिंग और बिना वॉटरमार्क एक्सपोर्ट के साथ। | 6,841 | 64 | 2026-12-18 | 78.4 | MIT |
| [ComfyReel](https://github.com/jtydhr88/ComfyReel) | अपने ComfyUI के अंदर चलने वाला open-source infinite-canvas फ़िल्म-वीडियो वर्कबेंच: स्क्रिप्ट, किरदार, शॉट, क्लिप, संगीत और आवाज़ें नोड हैं, साथ में 3D Director, multi-track Smart Edit टाइमलाइन और हर feature चलाने वाला Agent/MCP। | 269 | 272 | 2026-12-21 | 76.0 | MIT |
| [MakeMyClip Editor](https://github.com/MakeMyClip/editor) | लोकल ब्राउज़र टाइमलाइन, CLI, MCP और Skill से FFmpeg की एडिटिंग क्षमता को लपेटने वाला टूल। | 127 | 463 | 2026-12-17 | 75.3 | MIT |
| [AID Studio](https://github.com/shijue-aid/aid-studio) | सेल्फ-होस्ट होने योग्य AI कॉमिक-ड्रामा, शॉर्ट ड्रामा व फ़िल्म वर्कबेंच: स्क्रिप्ट-से-कट पाइपलाइन, अनंत कैनवास, डायरेक्टर डेस्क और 3D प्रीविज़ स्टेज, साथ में मॉडल, बिलिंग, Agent/Skill व compute nodes के लिए admin console। | 2,106 | 81 | 2026-12-16 | 75.2 | MIT |
| [CutVoke](https://github.com/frankShan001/CutVoke) | लोकल-प्राथमिक क्रॉस-प्लेटफ़ॉर्म ओपन-सोर्स वीडियो एडिटर, भीतर MCP server, जिससे Claude Code, Codex, Cursor जैसे Agent और इंसान एक ही नॉन-डेस्ट्रक्टिव मल्टी-ट्रैक टाइमलाइन पर काट सकते हैं। | 77 | 644 | 2026-12-20 | 74.9 | MIT |
| [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor) · ★उपयोगकर्ता संदर्भ | स्क्रिप्ट, डायरेक्शन, स्टोरीबोर्ड, जनरेटेड शॉट से लेकर कट, कलर ग्रेडिंग और एक्सपोर्ट तक का लोकल वर्कबेंच। | 223 | 180 | 2026-12-14 | 71.3 | GPL-3.0 |
| [OpenKatana](https://github.com/rk0neki/OpenKatana) | Agent-संचालित Studio, CLI, MCP और ComfyUI वीडियो एडिटिंग इंजन। | 110 | 136 | 2026-12-17 | 68.0 | Apache-2.0 |
| [OpenScene](https://github.com/Theorvane/OpenScene) | लोकल डेस्कटॉप वीडियो संपादक, जिसमें AI Agent टाइमलाइन चला सकते हैं, मीडिया बना सकते हैं और एक्सपोर्ट कर सकते हैं। | 11 | 112 | 2026-12-14 | 58.4 | MIT |
| [Moyin Creator](https://github.com/MemeCalculate/moyin-creator) · लाइसेंस चेतावनी | AI फ़िल्म-स्तर का Electron डेस्कटॉप टूल, जो स्क्रिप्ट→कैरेक्टर→सीन→डायरेक्शन→Seedance 2.0 के पाँच चरणों की पाइपलाइन में स्वतः कड़ी जोड़कर शॉर्ट ड्रामा और एनिमेटेड सीरीज़ बड़ी संख्या में बनाता है। | 4,936 | 1 | 2026-11-30 | 53.3 | AGPL-3.0 + वाणिज्यिक डुअल-लाइसेंस |
| [SeeCut](https://github.com/YeJe-cpu/SeeCut) · ★उपयोगकर्ता संदर्भ · लाइसेंस चेतावनी | coding agent को कैमरे-सामने बोलने वाले शॉर्ट वीडियो को समझने, काटने, रेंडर करने और विज़ुअल क्वालिटी जाँचने में मदद करने वाला Skill वर्कस्पेस। | 615 | 11 | 2026-10-30 | 50.4 | PolyForm Noncommercial-1.0.0 |
| [ScriptCut](https://github.com/FernandoAbishai/ScriptCut) | ट्रांसक्रिप्ट टेक्स्ट एडिट करके लोकल कट, शॉर्ट वीडियो पैकेजिंग और सोशल मीडिया एक्सपोर्ट। | 23 | 20 | 2026-11-27 | 47.3 | AGPL-3.0 |
| [Cutline](https://github.com/Aepzie/cutline) | ब्राउज़र टाइमलाइन संपादक, जिसमें Agent के रियल-टाइम संचालन के लिए प्रथम-श्रेणी MCP इंटरफ़ेस है। | 1 | 109 | 2026-10-16 | 40.9 | MIT |
| [Waoowaoo](https://github.com/waooAI/waoowaoo) · लाइसेंस चेतावनी | AI इमेज और वीडियो क्रिएशन वर्कबेंच, जिसमें कैनवास और Assistant से संदर्भ सामग्री, जनरेटेड कंटेंट और वीडियो क्लिप के मर्ज को मैनेज किया जाता है। | 15,120 | 0 | 2026-09-21 | 42.5 | Elastic License 2.0 |

### Agent वीडियो प्रोडक्शन और ऑटोमेशन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | coding agent के लिए मल्टी-पाइपलाइन वीडियो प्रोडक्शन सिस्टम: रिसर्च, स्क्रिप्ट, सामग्री, वॉइसओवर, सबटाइटल और रेंडरिंग। | 90,073 | 274 | 2026-12-18 | 95.6 | AGPL-3.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | लोकल coding agent के लिए रेफ़रेंस-वीडियो रिप्लिकेशन और ब्रांडेड मोशन वर्कबेंच; Motion.md, विज़ुअल टाइमलाइन और MP4 एक्सपोर्ट के साथ। | 20,491 | 948 | 2026-12-19 | 93.9 | Apache-2.0 |
| [Rea Video](https://github.com/JuneYaooo/rea-video) · ★उपयोगकर्ता संदर्भ | वीडियो के लाइव-शूट, AI और कोड हिस्सों का उलटी-तरफ़ा विश्लेषण कर शॉट-स्तर रिप्लिकेशन प्लान और VIDEO.md देता है। | 20,713 | 304 | 2026-12-19 | 91.1 | Apache-2.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | coding agent को कोड से वीडियो बनाने, जाँचने, एडिट करने और रेंडर करने देता है, साथ में एडिट-योग्य इंटरफ़ेस। | 11,007 | 397 | 2026-12-20 | 90.9 | MIT |
| [Hypit](https://github.com/hypit-ai/hypit) · लाइसेंस चेतावनी | coding agent को रेफ़रेंस वीडियो को एडिट-योग्य, बार-बार चलने योग्य पूरी वर्कफ़्लो में बदलने और बड़े पैमाने पर कंटेंट वेरिएंट बनाने देता है। | 33,268 | 122 | 2026-12-09 | 85.2 | Hypit Open Source License (संशोधित Apache-2.0) |
| [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit) · ★उपयोगकर्ता संदर्भ | वीडियो प्लानिंग, ऑडिट, स्क्रीनिंग और इफ़ेक्ट-लर्निंग का ऑटोमेशन फ्रेमवर्क। | 2,438 | 37 | 2026-12-02 | 67.8 | MIT |
| [Video Director](https://github.com/win4r/video-director) · ★उपयोगकर्ता संदर्भ | Claude Code को HTML/Canvas/SVG/Three.js/GSAP/Remotion से शॉर्ट फ़िल्म की प्लानिंग, रेंडरिंग और जाँच करना सिखाता है। | 619 | 21 | 2026-12-01 | 59.8 | MIT |
| [Video Use](https://github.com/browser-use/video-use) | coding agent और FFmpeg से कच्ची सामग्री काटने, सबटाइटल, कलर ग्रेडिंग, मोशन ओवरले और आउटपुट जाँच। | 32,599 | 2 | 2026-10-08 | 53.4 | MIT |
| [WeVisCut](https://github.com/Tencent/WeVisCut) | ज्ञान-लेख या व्याख्या-स्क्रिप्ट से प्लानिंग, सामग्री खोज, कट, जाँच और फ़िक्स कर कई मिनट का वीडियो बनाता है। | 128 | 10 | 2026-10-30 | 44.4 | Apache-2.0 |

### ज्ञान-आधारित शॉर्ट वीडियो, क्लिप और एक्सप्लेनर

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [NeonClipping](https://github.com/iamajmeena/neonclipping) | लिंक पेस्ट करते ही लोकल YouTube/Twitch/Kick के लंबे वीडियो या अपनी MP4 को burn-in सबटाइटल वाले 9:16 क्लिप में काटता है, और शीर्षक व hook बनाता है। | 3,722 | 91 | 2026-12-06 | 75.2 | MIT |
| [Clipmint](https://github.com/kleZ799/clipmint) | पॉडकास्ट, इंटरव्यू, ट्यूटोरियल और VOD को सबटाइटल वाले 9:16 Shorts/Reels/TikTok में बदलता है। | 90 | 448 | 2026-12-19 | 74.5 | MIT |
| [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video) · ★उपयोगकर्ता संदर्भ | क्रिएटर की सार्वजनिक सामग्री को 3D टॉय-शैली के शॉर्ट वीडियो में बदलने वाला coding-agent Skill। | 178 | 214 | 2026-12-02 | 68.5 | MIT |
| [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ★उपयोगकर्ता संदर्भ | विषय या स्क्रिप्ट से जाँचे हुए डिजिटल प्रस्तोता/शैली-आधारित व्याख्या वीडियो बनाने का Agent Skill। | 3,140 | 17 | 2026-11-26 | 63.3 | MIT |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) · ★उपयोगकर्ता संदर्भ | Three.js, Remotion, बैकग्राउंड म्यूज़िक और SFX से 9:16 एनिमेटेड स्टोरी शॉर्ट्स बनाने का Skill। | 7,391 | 2 | 2026-11-01 | 51.5 | MIT |
| [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge) · ★उपयोगकर्ता संदर्भ | ज्ञान-बिंदु की पुष्टि, स्क्रिप्ट, वॉइसओवर, कोड से वीडियो, क्वालिटी जाँच और पब्लिश पैकेज तक का ज्ञान-शॉर्ट वीडियो Skill। | 1,235 | 3 | 2026-10-28 | 46.3 | MIT |
| [Vox Director](https://github.com/alisa0808/vox-director) | विषय से Vox-शैली के कागज़-कोलाज व्याख्या/विज्ञापन वीडियो तक का एंड-टू-एंड Agent Skill। | 3,694 | 1 | 2026-10-05 | 43.1 | MIT |
| [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill) | Agent से लंबा वीडियो या पॉडकास्ट शब्द-दर-शब्द सबटाइटल वाले 9:16 शॉर्ट्स में बदलना, वैकल्पिक पब्लिश के साथ। | 7 | 3 | 2026-11-11 | 31.1 | MIT |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | विषय देने पर स्क्रिप्ट, छवि या वीडियो, वॉइसओवर बनाकर शॉर्ट वीडियो जोड़ता है; ComfyUI वर्कफ़्लो और मीडिया API सपोर्ट के साथ। | 31,020 | 0 | 2026-06-14 | 39.0 | Apache-2.0 |
| [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer) | एक विषय से वॉइसओवर और कागज़-शिल्प शैली का ज्ञान-व्याख्या वीडियो बनाने वाला Skill/CLI। | 3 | 0 | 2026-07-10 | 8.9 | MIT |

### Agent Skills, MCP और संपादन उपकरण

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | coding agent के लिए लोकल FFmpeg कट, सबटाइटल, फ़ॉर्मेट एक्सपोर्ट और आउटपुट जाँच का CLI और MCP। | 18,193 | 887 | 2026-12-19 | 93.6 | MIT |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Claude Code के लिए स्क्रिप्ट, वॉइसओवर, म्यूज़िक, इमेज और वीडियो जनरेशन, क्वालिटी जाँच, रेंडरिंग और पब्लिशिंग की Skills, टेम्पलेट, कमांड व टूल; Codex और Kiro CLI में भी माइग्रेट हो सकता है। | 3,106 | 1,016 | 2026-12-20 | 87.8 | MIT |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ★उपयोगकर्ता संदर्भ | Agent के लिए शॉट रेसिपी, स्टोरीबोर्ड, Remotion एनिमेशन, बीट-कटिंग और फ़्रेम-बाय-फ़्रेम जाँच। | 28,142 | 86 | 2026-12-21 | 85.7 | Apache-2.0 |
| [Remocn](https://github.com/Remocn/remocn) | Remotion वीडियो बनाने के लिए Claude Code plugin, Agent Skill और MCP server, 935 MIT-लाइसेंस वाले components के साथ; Agent पहले storyboard बनाता है, फिर वीडियो का कोड लिखता है। | 2,282 | 219 | 2026-12-14 | 80.4 | MIT |
| [Kinocut](https://github.com/KyaniteLabs/kinocut) | गार्ड, प्रीफ़्लइट, रसीप्ट और क्वालिटी गेट वाला लोकल वीडियो एडिटिंग MCP/Python/CLI। | 320 | 562 | 2026-12-12 | 77.8 | Apache-2.0 |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 परीक्षित Blender skills coding agent से पूरा 3D workflow कराते हैं, जिसमें modeling, UV, texturing, baking, rigging, animation, cloth, hair, environments, toon और optimization शामिल हैं। | 6,954 | 50 | 2026-12-16 | 76.6 | MIT |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) · लाइसेंस चेतावनी | coding agent से Remotion वीडियो बनाने, प्रीव्यू और रेंडर करने के लिए आधिकारिक Skills। | 9,891 | 25 | 2026-12-14 | 73.5 | लाइसेंस असत्यापित |
| [Manju Laoli Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | AI कॉमिक-ड्रामा और शॉर्ट ड्रामा के लिए OpenClaw Skill सूट: स्क्रिप्ट, एसेट लॉक, स्टोरीबोर्ड, फ़ाइट सीन, Seedance के लिए प्रॉम्प्ट और मशीन जाँच। | 4,019 | 42 | 2026-12-14 | 73.2 | MIT |
| [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer) · लाइसेंस चेतावनी | Wall Street-शैली के वित्त/टेक व्याख्या शॉर्ट्स का coding agent Skill: स्टाइल लैंग्वेज, ग्राफ़िक्स घटक टेम्पलेट, साथ में फ़ुटेज खोज, स्क्रीनशॉट, वॉइसओवर, रोटोस्कोपिंग, रेंडरिंग और मिक्सिंग स्क्रिप्ट। | 1,591 | 21 | 2026-12-12 | 65.7 | MIT (कोड और डॉक) + सैंपल वीडियो की थर्ड-पार्टी सामग्री छोड़कर |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | पाँच इंस्टॉल करने योग्य SKILL.md मोशन वर्कफ़्लो (remotion-video-agent और web-motion-auditor सहित) और GSAP, Motion, Remotion, Rive, Lottie व 3D टूल्स का चुनिंदा इंडेक्स। | 364 | 35 | 2026-12-21 | 65.6 | CC0-1.0 |
| [Video Agent Skills](https://github.com/Melvynx/video-agent-skills) | Markdown Skills से शॉर्ट वीडियो/YouTube की स्क्रिप्ट, रिसर्च, एडिटिंग, अनुवाद और पब्लिशिंग व्यवस्थित करता है। | 334 | 39 | 2026-12-13 | 63.8 | MIT |
| [pixelfx](https://github.com/patch-gg/pixelfx) · लाइसेंस चेतावनी | कोड से बने 244 पिक्सल इफ़ेक्ट और एनिमेशन की लाइब्रेरी, साथ में Claude Code इफ़ेक्ट-जनरेशन Skill, spritesheet तथा GIF/MP4 एक्सपोर्ट टूल। | 13,491 | 10 | 2026-11-12 | 62.8 | MIT (कोड और इफ़ेक्ट) + Patch Pixel फ़ॉन्ट छोड़कर |
| [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5) · लाइसेंस चेतावनी | 137 सिनेमाई कैमरा-मूव टेम्पलेट और previs पाइपलाइन: three.js प्लस Remotion धारीदार pill रैफरेंस क्लिप रेंडर करते हैं, तैयार prompts उन्हें Seedance 2.5 को देते हैं, और Tein MCP/API सेटअप तथा cinematic-previs skill काम चलाती है। | 811 | 5 | 2026-11-07 | 48.8 | MIT (कोड, prompts, नोट्स, pill क्लिप) + Remotion का अपना लाइसेंस, Quaternius CC0, थर्ड-पार्टी सामग्री बाहर |
| [ReelBench Skills](https://github.com/eternityspring/reelbench-skills) · ★उपयोगकर्ता संदर्भ | Claude Code/Codex के लिए वीडियो विश्लेषण, रिप्लिकेशन और प्रोडक्शन Skill का संग्रह। | 1,296 | 3 | 2026-11-09 | 48.5 | Apache-2.0 |
| [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | 'AI slop' animation को motion designer के स्तर तक निखारने वाली agent skill, जिसमें 12 परीक्षित easing curves, G0–G5 gates और lint script हैं जो composition, rhythm और transitions को व्यक्तिपरक वर्णन के बजाय संख्यात्मक रूप से परखते हैं। | 2,338 | 2 | 2026-10-06 | 43.9 | Apache-2.0 |
| [Maestro MCP](https://github.com/AceDataCloud/MaestroMCP) | MCP टूल जो ब्रीफ़ और अधिकृत संदर्भ सामग्री से वाचन और कैप्शन वाला वीडियो ड्राफ़्ट बनाते हैं और टास्क आईडी से उसकी स्थिति और नतीजा देखते हैं। | 1 | 21 | 2026-12-15 | 43.2 | MIT |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) · ★उपयोगकर्ता संदर्भ | HyperFrames को केंद्र रखकर बनाई गई लोकल मोशन टेम्पलेट और पैरामीट्रिक एसेट लाइब्रेरी। | 371 | 2 | 2026-10-28 | 40.5 | MIT |
| [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill) | Agent से talking-head, कोर्स, इंटरव्यू और vlog का पहला कट और सबटाइटल प्रोसेसिंग कराना। | 67 | 3 | 2026-11-11 | 38.6 | MIT |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | आधिकारिक Agent Skills, जो coding agent को GSAP टाइमलाइन, मोशन और प्लगइन इस्तेमाल करना सिखाते हैं। | 20,230 | 0 | 2026-04-21 | 36.1 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) · ★उपयोगकर्ता संदर्भ | Agent को narrator-ai-cli बुलाकर फ़िल्म-व्याख्या वीडियो अपने आप बनाने का निर्देश देने वाला Skill। | 3,522 | 0 | 2026-07-05 | 32.2 | MIT |
| [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills) | Agent के लिए लंबे वीडियो की क्लिप, ट्रांसक्रिप्शन, कन्वर्ज़न, थंबनेल, बैकग्राउंड हटाना और UGC क्रिएटिव Skill। | 6 | 0 | 2026-08-07 | 12.3 | MIT |
| [MCP Video Editing](https://github.com/mfortne/mcp-video-editing) | MCP, Python लाइब्रेरी और CLI से FFmpeg, HyperFrames और लोकल पुन: उपयोग प्रवाह का लपेटा हुआ रूप। | 2 | 0 | 2026-06-04 | 6.5 | Apache-2.0 |

### Code-to-video और मोशन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS आधारित कोड-वीडियो और Agent Skill इकोसिस्टम; Remotion आदि से माइग्रेशन और फ़्रेम-दर-फ़्रेम सत्यापन के साथ। | 111,182 | 4,862 | 2026-12-21 | 100.0 | Apache-2.0 |
| [Remotion](https://github.com/remotion-dev/remotion) · लाइसेंस चेतावनी | React/TypeScript से कोड द्वारा वीडियो बनाने और रेंडर करने का बुनियादी फ्रेमवर्क। | 80,610 | 7,802 | 2026-12-19 | 98.8 | Remotion License |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Coding agent को लघु फ़िल्मों का निर्देशक बनाने वाली skill: Remotion component kit, kinetic typography, असली brand icons और transients के साथ aligned sound effects से launch videos, update videos और motion-design segments बनते हैं। | 7,390 | 1,209 | 2026-12-19 | 90.6 | MIT |
| [raea](https://github.com/shinyobjectz/raea) · लाइसेंस चेतावनी | React/TypeScript से वीडियो, मोशन, 3D और गेम लिखकर लोकल GPU पर रेंडर करने वाला इंजन और डेस्कटॉप Agent वर्कबेंच। | 6,473 | 2,245 | 2026-12-19 | 90.1 | FSL-1.1-ALv2 |
| [Manim Community](https://github.com/ManimCommunity/manim) | Python कोड से गणित और ज्ञान-व्याख्या एनिमेशन बनाने का वीडियो इंजन। | 44,603 | 68 | 2026-12-21 | 86.0 | MIT |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · लाइसेंस चेतावनी | सिनेमैटिक शैली, उदाहरण और STYLE.md मार्गदर्शन देता है ताकि coding agent कोड से वीडियो बना सके। | 31,425 | 151 | 2026-11-26 | 83.2 | MIT कोड + CC BY-NC डॉक (अतिरिक्त लाइसेंस) |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | 32 brush styles में कोड से हाथ से बनी illustrations और animation बनाता है—illustration, drawing time-lapse, explainers, interactive web art और संगीत वाली तैयार रचनाएँ; वही source code किसी भी मशीन और आकार पर वही चित्र फिर बनाता है। | 3,310 | 317 | 2026-12-07 | 82.1 | Apache-2.0 |
| [GiveMotion](https://github.com/givemotion/givemotion) | Agent को HTML/CSS लिखने, प्रीव्यू-जाँच करने और MP4 रेंडर करने देना वाला कोड-वीडियो इंजन। | 590 | 276 | 2026-12-17 | 77.8 | MIT |
| [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15) | 15 motion-design स्टाइल, हर एक 10-सेकंड की तैयार रचना के रूप में, सभी Claude Opus 5.5 से कोड की गईं; हर स्टाइल का विवरण, पूरा prompt और संपूर्ण source भी प्रकाशित है। | 5,002 | 49 | 2026-12-21 | 76.6 | MIT |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | कला-एनीमेशन skill में 36 style recipe cards, 9 narration grammars, 8 parametric snippets और narrated video के लिए पूरा reference code है, जिससे coding agent पहले एक फ्रेम डिज़ाइन करता है और फिर उसे animate करता है। | 8,947 | 35 | 2026-12-11 | 74.2 | MIT |
| [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · ★उपयोगकर्ता संदर्भ · लाइसेंस चेतावनी | छोटे ओपन मॉडल से चलने-योग्य कोड जनरेट कर छोटा वीडियो रेंडर करता है। | 866 | 3 | 2026-11-26 | 50.3 | असत्यापित |
| [Manim](https://github.com/3b1b/manim) | गणित व्याख्या के लिए Python एनिमेशन इंजन। | 97,977 | 0 | 2026-09-09 | 47.9 | MIT |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript और generator फ़ंक्शन से एनिमेशन, व्याख्या और मोशन ग्राफ़िक्स बनाना। | 21,446 | 0 | 2026-07-02 | 38.4 | MIT |

### एनिमेशन, 3D और एन्कोडिंग बुनियादी घटक

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [three.js](https://github.com/mrdoob/three.js) | JavaScript 3D सीन और रेंडरिंग लाइब्रेरी, कोड मोशन के लिए 3D सामग्री देती है। | 121,848 | 979 | 2026-12-21 | 100.0 | MIT |
| [Godot](https://github.com/godotengine/godot) | 2D और 3D सीन, इंटरैक्शन और एनिमेशन बनाने का ओपन-सोर्स गेम इंजन। | 122,582 | 1,998 | 2026-12-18 | 99.4 | MIT |
| [Blender](https://github.com/blender/blender) | मॉडलिंग, रिगिंग, एनिमेशन, रेंडरिंग, कॉम्पोज़िटिंग और वीडियो एडिटिंग तक का 3D क्रिएशन सूट। | 24,064 | 3,588 | 2026-12-21 | 95.0 | GPL-2.0-or-later |
| [Motion](https://github.com/motiondivision/motion) | JavaScript, React और Vue के लिए UI और लेआउट एनिमेशन लाइब्रेरी। | 37,061 | 1,487 | 2026-12-15 | 95.0 | MIT |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | JavaScript 3D सीन, गेम और रेंडरिंग इंजन, कोड मोशन की बुनियादी के रूप में। | 26,733 | 457 | 2026-12-19 | 94.5 | Apache-2.0 |
| [Konva](https://github.com/konvajs/konva) | 2D Canvas सीन लाइब्रेरी; ऑब्जेक्ट इंटरैक्शन, ट्रांसफ़ॉर्म, एनिमेशन और एक्सपोर्ट के साथ। | 15,425 | 108 | 2026-12-20 | 84.7 | MIT |
| [librosa](https://github.com/librosa/librosa) | Python audio और music signal-processing library, जो beat, onset और spectrum के बुनियादी algorithms देती है और sound के timestamps को beat cuts तथा editing cues में बदल सकती है। | 10,304 | 143 | 2026-12-14 | 83.3 | ISC |
| [Two.js](https://github.com/jonobr1/two.js) | WebGL, Canvas या SVG से 2D आकृतियाँ और एनिमेटेड सीन बनाना। | 9,113 | 54 | 2026-12-12 | 76.9 | MIT |
| [Anime.js](https://github.com/juliangarnier/anime) | CSS, SVG, DOM और JavaScript प्रॉपर्टी पर टाइमलाइन एनिमेशन बनाना। | 76,230 | 7 | 2026-12-16 | 74.4 | MIT |
| [WhisperX](https://github.com/m-bain/whisperX) | Word-level timestamps और speaker diarization वाला automatic speech recognition: batched faster-whisper inference के लिए 70× real time का दावा है, जबकि wav2vec2 forced alignment सटीक word times देता है, जो spoken-word subtitles, keyword highlighting और audio-video sync के काम आते हैं। | 27,011 | 11 | 2026-11-21 | 67.4 | BSD-2-Clause |
| [Shifty](https://github.com/jeremyckahn/shifty) | TypeScript ट्वीन एनिमेशन इंजन, easing और प्लेबैक कंट्रोल के साथ। | 1,907 | 13 | 2026-12-07 | 62.5 | MIT |
| [react-postprocessing](https://github.com/pmndrs/react-postprocessing) | postprocessing को react-three-fiber components के रूप में उपलब्ध कराता है और कम code में depth of field, bloom, noise, vignette जैसे post-processing effects की chain जोड़ता है। | 1,994 | 45 | 2026-10-21 | 60.7 | MIT |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | three.js के लिए high-performance TypeScript particle और visual-effects library, जिसमें emitter, velocity और lifetime parameters से real-time VFX बनते हैं और visual editor भी मिलता है। | 1,505 | 8 | 2026-11-17 | 54.9 | MIT |
| [Ola](https://github.com/franciscop/ola) | रियल-टाइम संख्यात्मक स्मूथ इंटरपोलेशन की हल्की एनिमेशन लाइब्रेरी। | 2,223 | 3 | 2026-10-24 | 47.8 | MIT |
| [Tweakpane](https://github.com/cocopon/tweakpane) | Compact parameter-panel library, जो code के values, colors और positions को interactive controls में बदलती और बदलावों को real time में monitor करती है; इसमें dependencies नहीं हैं, यह extensible है और dat.GUI से प्रेरित है। | 4,885 | 0 | 2026-03-15 | 30.6 | MIT |
| [Proton](https://github.com/drawcall/Proton) | JavaScript पार्टिकल एनिमेशन लाइब्रेरी; आग, आतिशबाज़ी और धमाके जैसे पार्टिकल इफ़ेक्ट। | 2,607 | 0 | 2026-03-06 | 28.3 | MIT |
| [Lottie Web](https://github.com/airbnb/lottie-web) | वेब पर एक्सपोर्ट किए Lottie वेक्टर एनिमेशन को पार्स और रेंडर करता है। | 33,241 | 0 | 2024-11-19 | 36.2 | MIT |
| [TweenJS](https://github.com/CreateJS/TweenJS) | JavaScript संख्याओं और CSS प्रॉपर्टी के लिए ट्वीन और चेन्ड प्लेबैक। | 3,859 | 0 | 2021-03-27 | 28.7 | MIT |
| [LUME](https://github.com/lume/lume) | HTML एलिमेंट से इंटरैक्टिव 2D और 3D ग्राफ़िक्स सीन बनाना। | 1,898 | 0 | 2025-10-14 | 26.4 | MIT |
| [gifenc](https://github.com/mattdesl/gifenc) | ब्राउज़र या Node.js में एनिमेशन और ट्रांसपैरेंसी वाला GIF एन्कोड करता है। | 682 | 0 | 2024-09-19 | 22.7 | MIT |

### ComfyUI और ओपन-सोर्स वीडियो जनरेशन

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) · ★उपयोगकर्ता संदर्भ · लाइसेंस चेतावनी | ComfyUI में सीन-स्तर पर प्लानिंग, प्रॉम्प्ट, जनरेशन, रिदम, समीक्षा और अंतिम असेंबली मैनेज करना। | 983 | 582 | 2026-12-20 | 83.9 | VRGameDevGirl Community and Commercial License |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | टेक्स्ट/इमेज-टू-वीडियो और ऑडियो-वीडियो जनरेशन के लिए ओपन वीडियो मॉडल व इनफ़रेंस टूल। | 11,782 | 2 | 2026-11-02 | 53.4 | Apache-2.0 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · लाइसेंस चेतावनी | Tencent का ओपन-सोर्स बड़ा वीडियो-जनरेशन बेस मॉडल और इनफ़रेंस फ्रेमवर्क। | 12,951 | 3 | 2026-10-08 | 51.7 | Tencent Hunyuan Community License |
| [Mochi](https://github.com/genmoai/mochi) | Genmo का ओपन-सोर्स वीडियो-जनरेशन मॉडल और इनफ़रेंस कोड। | 3,774 | 2 | 2026-10-22 | 47.7 | Apache-2.0 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Alibaba के Wan सीरीज़ के ओपन वीडियो-जनरेशन मॉडल; टेक्स्ट/इमेज-टू-वीडियो आदि टास्क। | 20,421 | 0 | 2026-09-21 | 43.6 | Apache-2.0 |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | ओपन-सोर्स कुशल वीडियो-जनरेशन ट्रेनिंग और इनफ़रेंस फ्रेमवर्क। | 30,004 | 0 | 2026-04-09 | 37.3 | Apache-2.0 |
| [Bernini](https://github.com/bytedance/Bernini) | सेमांटिक प्लानर और DiT रेंडरर जोड़ने वाला वीडियो जनरेशन व एडिटिंग रिसर्च फ्रेमवर्क। | 1,386 | 0 | 2026-08-13 | 31.1 | Apache-2.0 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) · लाइसेंस चेतावनी | HunyuanVideo पर आधारित कस्टमाइज़ होने योग्य इमेज-टू-वीडियो फ्रेमवर्क। | 1,863 | 0 | 2026-04-07 | 27.6 | Tencent Hunyuan Community License |
| [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo) | ओपन-सोर्स टेक्स्ट/इमेज-टू-वीडियो मॉडल और इनफ़रेंस कोड। | 13,413 | 0 | 2025-11-04 | 33.3 | Apache-2.0 |

### डिजिटल प्रस्तोता, पोर्ट्रेट एनिमेशन और लिप-सिंक

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [LiveTalking](https://github.com/lipku/LiveTalking) | कई डिजिटल-प्रस्तोता बैकएंड जोड़ने वाला रियल-टाइम इंटरैक्टिव स्ट्रीमिंग सिस्टम। | 12,038 | 18 | 2026-12-17 | 73.2 | Apache-2.0 |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | रियल-टाइम उच्च-क्वालिटी लिप-सिंक के लिए ऑडियो-ड्रिवन वर्चुअल ह्यूमन मॉडल। | 7,284 | 4 | 2026-12-17 | 63.9 | MIT |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | कुशल पोर्ट्रेट एनिमेशन, stitching और रीडायरेक्शन कंट्रोल फ्रेमवर्क। | 19,815 | 0 | 2026-06-01 | 37.0 | MIT |
| [SadTalker](https://github.com/OpenTalker/SadTalker) | एक पोर्ट्रेट छवि और ऑडियो से बोलते चेहरे का वीडियो बनाना। | 14,259 | 0 | 2023-10-10 | 33.2 | Apache-2.0 |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) · लाइसेंस चेतावनी | क्लासिक ऑडियो-वीडियो लिप-सिंक का रिसर्च इम्प्लीमेंटेशन। | 13,316 | 0 | 2025-06-22 | 33.0 | व्यक्तिगत/शोध/ग़ैर-व्यावसायिक लाइसेंस |

### डाउनलोड, संग्रह, ट्रांसकोडिंग और सामग्री CLI

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · लाइसेंस चेतावनी | वीडियो ट्रांसकोडिंग, फ़िल्टर, मक्स, कॉम्पोज़िटिंग और स्ट्रीम प्रोसेसिंग की नीचे की टूलचेन। | 70,024 | 3,682 | 2026-12-21 | 98.8 | LGPL-2.1+; GPL घटक चालू करने पर GPL-2.0+ |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | बहुत सारी साइट सपोर्ट करने वाला फ़ीचर-समृद्ध कमांड-लाइन ऑडियो-वीडियो डाउनलोडर। | 217,130 | 161 | 2026-12-18 | 93.0 | Unlicense |
| [Downvid](https://github.com/Downvid/downvid) · ★उपयोगकर्ता संदर्भ | yt-dlp और FFmpeg पर बना क्रॉस-प्लेटफ़ॉर्म वीडियो डाउनलोड GUI/WebUI। | 2,092 | 415 | 2026-12-16 | 84.2 | MIT |
| [Streamlink](https://github.com/streamlink/streamlink) | ऑनलाइन लाइव स्ट्रीम को पार्स कर लोकल प्लेयर में पाइप करने वाला CLI। | 12,059 | 107 | 2026-12-19 | 83.4 | BSD-2-Clause |
| [Openverse](https://github.com/WordPress/openverse) | खुली licenses वाले media search engine का monorepo, जिसमें Airflow-आधारित संग्रह और cataloging, Django REST API और GPL-compatible images, audio तथा अन्य media खोजने के लिए frontend है। | 1,315 | 261 | 2026-12-17 | 80.3 | MIT |
| [VidBee](https://github.com/nexmoe/VidBee) | मीडिया डाउनलोड करता है, फिर लोकल ट्रांसक्रिप्शन, स्पीकर लेबलिंग, सारांश, अनुवाद और मीडिया से बातचीत कराता है। | 11,350 | 61 | 2026-12-14 | 78.8 | MIT |
| [cobalt](https://github.com/imputnet/cobalt) · लाइसेंस चेतावनी | बिना विज्ञापन और ट्रैकिंग का मीडिया-डाउनलोड Web ऐप और सेल्फ-होस्ट होने योग्य API; YouTube, TikTok, Instagram जैसी साइट। | 48,087 | 0 | 2026-04-06 | 38.9 | AGPL-3.0 (api और शेष हिस्सा) + CC-BY-NC-SA-4.0 (web) |
| [Lux](https://github.com/iawia002/lux) | Go में लिखा मल्टी-साइट वीडियो डाउनलोड CLI। | 31,879 | 0 | 2025-12-29 | 36.5 | MIT |
| [you-get](https://github.com/soimort/you-get) | वेबपेज से मीडिया डाउनलोड करने वाला Python कमांड-लाइन टूल। | 56,835 | 0 | 2025-04-27 | 38.1 | MIT |

### बेंचमार्क, शोध और बाहरी इंडेक्स

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators) | क्रिएटर वर्कफ़्लो के हिसाब से ओपन-सोर्स एडिटिंग, सबटाइटल, क्लिप, वॉइसओवर और कोड-वीडियो टूल व्यवस्थित करता है। | 29 | 20 | 2026-12-14 | 52.2 | CC0-1.0 |
| [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora) | टूल-यूज़िंग Agent से वीडियो एडिटिंग को एकस रूप में कराना, और AgentEdit-Bench देना। | 473 | 4 | 2026-11-13 | 47.0 | MIT |
| [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) | ओपन-सोर्स वीडियो एडिटिंग टूल, Agent Skills और उपयोग-योग्य सामग्री का संग्रह। | 7 | 2 | 2026-10-17 | 25.6 | CC0-1.0 |
| [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video) | टेक्स्ट/इमेज-टू-वीडियो मॉडल, टूल और संसाधनों का संग्रह। | 3 | 3 | 2026-09-27 | 22.4 | CC0-1.0 |
| [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench) · लाइसेंस चेतावनी | मल्टी-शॉट ऑडियो-वीडियो जनरेशन में प्रोफ़ेशनल एडिटिंग-तकनीक के निष्पादन का मूल्यांकन, साथ में Agent baseline। | 45 | 0 | 2026-09-14 | 21.7 | असत्यापित |
| [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench) | सामान्य वीडियो एडिटिंग और विज़ुअल इफ़ेक्ट में निर्देश-पालन व क्वालिटी का मूल्यांकन। | 170 | 0 | 2026-05-16 | 20.1 | Apache-2.0 |
| [EditVerse](https://github.com/adobe-research/EditVerse) · लाइसेंस चेतावनी | इमेज/वीडियो जनरेशन व एडिटिंग का रिसर्च कोड और EditVerseBench। | 141 | 0 | 2025-10-09 | 17.4 | Adobe Research License (कुछ फ़ाइलें) |
| [Video-Bench](https://github.com/Video-Bench/Video-Bench) | वीडियो-जनरेशन मॉडल के बहु-आयामी मूल्यांकन को व्यवस्थित और चलाता है। | 82 | 0 | 2025-06-09 | 15.4 | Apache-2.0 |

### ऐतिहासिक और प्रतिबंधित संस्करण

| प्रोजेक्ट | भूमिका | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) · ★उपयोगकर्ता संदर्भ · संग्रहित/ऐतिहासिक · लाइसेंस चेतावनी | AI-केन्द्रित वीडियो संपादक, जिसके पुराने संस्करण का सोर्स GPLv3 पर जारी हुआ था। | 14,874 | 21 | 2026-12-17 | 74.7 | GPL-3.0 (v0.7.6 तक के सोर्स) / बाद की बाइनरी प्रोप्राइटेरी |

## कैसे चुनें

- पास सामग्री है और काटना है: संपादक/वर्कबेंच या Skills/MCP देखें।
- विषय या स्क्रिप्ट से फ़ाइनल वीडियो तक: Agent प्रोडक्शन और ज्ञान-शॉर्ट वीडियो देखें।
- मोशन, प्रोडक्ट डेमो और डेटा स्टोरी बनानी है: Code-to-video देखें।
- लोकल डिफ़्यूजन जनरेशन चाहिए: ComfyUI और ओपन-सोर्स मॉडल देखें।
- डिजिटल प्रस्तोता या टॉकिंग वीडियो बनाना है: पोर्ट्रेट एनिमेशन और लिप-सिंक देखें, और पहले व्यक्ति की अनुमति जाँचें।
- कानूनी रूप से अधिकृत सामग्री चाहिए: [CLI तुलना](docs/cli-comparison.md) देखें।

पूरी सीमा [प्रोजेक्ट विवरण तालिका](docs/projects.md) में, श्रेणी के मानक [दायरा और श्रेणियाँ](docs/taxonomy.md) में दिए हैं।

## डेटा और मेंटेनेंस

- [समग्र, Star, गतिविधि और नवीनतम कमिट के अनुसार रैंकिंग](docs/rankings.md)
- [Downvid और डाउनलोड/मीडिया CLI तुलना](docs/cli-comparison.md)
- [रैंकिंग विधि और सीमाएँ](docs/methodology.md)
- [खोज कीवर्ड, स्रोत और कवरेज](docs/research.md)
- [योगदान मार्गदर्िका](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

## लाइसेंस और आभार

यह क्यूरेटेड संकलन और स्क्रिप्ट [MIT](../../LICENSE) के तहत हैं, जबकि लिंक किए गए प्रोजेक्ट, मॉडल, वेट, सामग्री और फ़ॉन्ट अपने-अपने लाइसेंस से चलते हैं। Source-available, ग़ैर-व्यावसायिक, कम्युनिटी मॉडल और शर्तयुक्त लाइसेंस अपनी सीमा बरक़रार रखते हैं।

प्रोजेक्ट खोज में [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) जैसे बाहरी इंडेक्स से संदर्भ लिया गया, पर हर अंतिम प्रविष्टि आधिकारिक रिपॉज़िटरी पर जाँची गई है।

[परिवर्तन रिकॉर्ड](../../record/) में सत्यापन के समय का मूल पाठ (चीनी में) रखा गया है, ताकि हर निर्णय के स्रोत और उस समय के शब्द-चयन का ऑडिट हो सके।
