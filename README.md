# Hebrew TTS Benchmark · מבחן דיבור עברי

Offline Hebrew text-to-speech: a benchmark of 12 engines on hard Hebrew text, a Hebrew text normalizer, and a local web studio for listening, trying text and fixing nikud. Built for air-gapped environments (no internet at runtime).

השוואה של מנועי דיבור עברי (TTS) שרצים מקומית, בלי אינטרנט. הפרויקט כולל:
- **מנרמל טקסט עברי:** מספרים, תאריכים, שעות, טלפונים, ראשי תיבות ואנגלית הופכים למילים.
- **בדיקה של 34 מילים בעייתיות:** מילים שנכתבות זהה ונקראות שונה.
- **אתר מקומי:** האזנה, ניסוי טקסט חופשי, תיקון ניקוד ושמירת הקלטות.

## התוצאות

כל מנוע הקריא 8 טקסטים קשים ([texts.json](texts.json)):
- מספרים וכסף
- מילים זהות בכתיב
- ראשי תיבות ואנגלית
- שפה משפטית ורפואית
- טלפונים ושעות
- טקסט ספרותי

כל הקלטה תומללה בחזרה עם Whisper העברי של ivrit.ai והושוותה לטקסט המקורי. **דיוק** = 100 פחות שיעור שגיאות המילים (WER). **RTF** = זמן ההפקה חלקי אורך האודיו (נמוך = מהיר). נמדד על MacBook M1 Pro.

| מנוע | רץ מקומית | דיוק | משפט קצר | RTF | רישיון |
|---|---|---|---|---|---|
| **VoxCPM2** + מנרמל 🆕 | ✅ | **95** | 1.4 שנ׳ | 0.72 (Apple GPU) | **Apache-2.0, מסחרי** |
| **Kokoro עברית** + מנרמל | ✅ | **95** | 0.67 שנ׳ | 0.25 (CPU) | לא מסחרי |
| **F5-TTS עברית v2** + מנרמל | ✅ | **95** | ~20 שנ׳ | ~4.5 (Apple GPU) | Apache-2.0* |
| Phonikud + Piper · מיכאל + מנרמל | ✅ | 92 | 0.15 שנ׳ | 0.045 | לא מסחרי |
| Phonikud + Piper · ברירת מחדל + מנרמל | ✅ | 91 | 0.14 שנ׳ | 0.043 | לא מסחרי |
| Phonikud + Piper · שאול + מנרמל | ✅ | 89 | 0.11 שנ׳ | 0.054 | לא מסחרי |
| macOS Carmit | ✅ | 85 | 1.8 שנ׳ | 0.078 | macOS בלבד |
| OmniVoice + מנרמל 🆕 | ✅ | 72 | 2.6 שנ׳ | 0.31 | CC-BY-NC |
| Meta MMS-TTS + מנרמל | ✅ | 79 | 0.44 שנ׳ | 0.12 | CC-BY-NC 4.0 |
| Phonikud + Piper · מיכאל, **בלי** מנרמל | ✅ | 77 | 0.14 שנ׳ | 0.037 | לא מסחרי |
| Chatterbox Multilingual (3 טקסטים) | ✅ | 23 | 19 שנ׳ | ~8 | MIT |
| Google Translate TTS (ענן, להשוואה) | ❌ | 94 | 0.56 שנ׳ | 0.13 | לא רשמי |
| Microsoft Hila (ענן, להשוואה) | ❌ | 91 | 1.9 שנ׳ | 0.35 | Azure, בתשלום |
| Microsoft Avri (ענן, להשוואה) | ❌ | 90 | 2.3 שנ׳ | 0.28 | Azure, בתשלום |

\* F5-TTS Hebrew מסומן Apache-2.0, אבל אומן בין השאר על SASPEECH, שהוא לא מסחרי. לבדוק לפני שימוש מסחרי.

**מסקנות** (עודכן בנובמבר 2026):
- **VoxCPM2** (חדש) מדויק כמו הטובים ביותר, **וזה המודל המדויק היחיד ברשימה עם רישיון מסחרי מפורש.** הוא משכפל קול מהקלטה ומהיר מזמן אמת כבר על Mac. ל־H100 זו כנראה הבחירה הטובה ביותר.
- **Kokoro עברית** נותן את האיזון הכי טוב בין איכות למהירות, על מעבד רגיל.
- **F5-TTS** מדויק באותה מידה ומשכפל כל קול מהקלטה של 10 שניות, אבל צריך GPU של NVIDIA כדי להיות מהיר.
- **המנרמל העברי** מעלה את הדיוק של Phonikud מ־77 ל־92.
- **מילים בעייתיות:** בבדיקה של 34 משפטים ([homographs.json](homographs.json)), רכיב הניקוד (Phonikud) קרא נכון 28. כל המנועים המקומיים חולקים את הרכיב הזה, ולכן גם את הטעויות. הטעויות היו:
  - עָרֵב (ערבות)
  - הַלֹּוֶה
  - לִוָּה
  - הַסַּפָּר
  - חָלָק
  - הַיִּתְרָה

  באתר אפשר לתקן את הניקוד ידנית.

## המודלים שנבדקו: קישורים, למה מתאימים, ו־H100

### רצים מקומית
| מודל | קישור | מתאים ל־ | על H100 |
|---|---|---|---|
| **VoxCPM2** 🆕 | https://huggingface.co/openbmb/VoxCPM2 · https://github.com/OpenBMB/VoxCPM | איכות גבוהה ורישיון מסחרי, שכפול קול, 30 שפות כולל עברית. קורא עברית בלי ניקוד, בעצמו | ✅✅ **מתאים מאוד ל־H100.** על Mac רץ מהר מזמן אמת, על GPU מהיר בהרבה |
| **Kokoro Hebrew** (ONNX) | https://huggingface.co/thewh1teagle/kokoro-hebrew-nc · מקור: https://huggingface.co/avris/kokoro-hebrew-saspeech | דיבור בזמן אמת: מוקד, IVR, עוזר קולי. איזון הכי טוב בין איכות למהירות | ✅ רץ על ה־GPU (עם `onnxruntime-gpu`). רץ טוב גם על CPU, כך שה־GPU לא חובה |
| **F5-TTS Hebrew v2** | https://huggingface.co/Yzamari/f5tts-hebrew-v2 · בסיס: https://github.com/SWivid/F5-TTS · vocoder: https://huggingface.co/charactr/vocos-mel-24khz | איכות גבוהה וקול משלכם (שכפול מהקלטה של 10 שניות): הודעות מוקלטות, תוכן | ✅✅ **הכי מתאים ל־H100.** צריך GPU של NVIDIA, על CPU ועל Mac הוא איטי מאוד |
| Phonikud + Piper (שאול, מיכאל, ברירת מחדל) | https://huggingface.co/Phonikud/phonikud-tts-checkpoints · ניקוד: https://github.com/thewh1teagle/phonikud · https://huggingface.co/Phonikud/phonikud-onnx | מהירות מקסימלית, חומרה חלשה, גיבוי | ✅ רץ, אבל לא צריך GPU |
| OmniVoice 🆕 | https://huggingface.co/k2-fsa/OmniVoice · https://github.com/k2-fsa/OmniVoice | לא מומלץ לעברית: מהיר, אבל משבש מילים רבות | אפשרי, לא מומלץ |
| Meta MMS-TTS Hebrew | https://huggingface.co/facebook/mms-tts-heb | לא מומלץ: הכי הרבה שגיאות | אפשרי, לא מומלץ |
| Chatterbox Multilingual | https://github.com/resemble-ai/chatterbox · https://huggingface.co/ResembleAI/chatterbox | לא מומלץ לעברית: הדיבור כמעט לא מובן | ירוץ מהר יותר, אבל העברית לא תשתפר |
| macOS Carmit | הקול המובנה של macOS (`say -v Carmit`) | בדיקות מהירות על Mac | ❌ רק macOS |

### בדיקה (תמלול חוזר)
| מודל | קישור |
|---|---|
| ivrit.ai Whisper large-v3-turbo | https://huggingface.co/ivrit-ai/whisper-large-v3-turbo-ct2 |

### מקומיים שנמצאו אבל לא נבדקו (מתאימים ל־GPU)
| מודל | קישור | הערות |
|---|---|---|
| ZONOS3-Mini 🆕 (Zyphra, נובמבר 2026) | https://huggingface.co/Zyphra/ZONOS3-Mini · https://github.com/Zyphra/ZONOS3-Mini | 43 שפות כולל עברית, **Apache-2.0**. רץ דרך שרת משלו (CUDA ל־NVIDIA, MLX ל־Mac). עוד לא נבדק כאן |
| Meorav 🆕 (Hebrish, נובמבר 2026) | https://huggingface.co/Hebrish/Meorav · https://huggingface.co/Hebrish/Meorav-Daniel | מודלים עבריים על בסיס OmniVoice ו־Qwen3-TTS. רישיון CC-BY-NC, וההורדה דורשת התחברות ל־Hugging Face |
| Zonos-Hebrew | https://huggingface.co/notmax123/Zonos-Hebrew | דורש GPU של NVIDIA, ולכן מתאים ל־H100. רישיון CC-BY-NC |
| HebTTS (הטכניון) | https://github.com/slp-rl/HebTTS | מודל מחקר, עובד בלי ניקוד, דורש GPU |
| Orpheus Hebrew 3B | https://huggingface.co/Trojanssafsdg/hebrewTTS-orpheus3b | מבוסס מודל שפה, דורש GPU |

## השוואה למודלים בענן

**מה נמדד:** אותם 8 טקסטים, אותה שיטת ציון.

| | דיוק | משפט קצר | רץ בלי אינטרנט |
|---|---|---|---|
| **VoxCPM2** (מקומי) 🆕 | **95** | 1.4 שנ׳ (Mac) | ✅ |
| **Kokoro עברית** (מקומי) | **95** | 0.67 שנ׳ (CPU של Mac) | ✅ |
| **F5-TTS עברית** (מקומי) | **95** | ~20 שנ׳ (Mac), מהיר בהרבה על GPU | ✅ |
| Google Translate TTS (ענן) | 94 | 0.56 שנ׳ | ❌ |
| Microsoft Hila (ענן) | 91 | 1.9 שנ׳ | ❌ (יש קונטיינר בתשלום, ראו למטה) |
| Microsoft Avri (ענן) | 90 | 2.3 שנ׳ | ❌ (יש קונטיינר בתשלום, ראו למטה) |

**המסקנה:** בבדיקה הזו, המודלים המקומיים הטובים הובנו טוב כמו מנועי הענן שנבדקו, ואף יותר. הבדיקה מודדת **הבנה**, לא טבעיות הקול. את זה צריך לשפוט באוזן.

### ספקי ענן עם עברית
| ספק / מודל | עברית | נבדק כאן | התקנה מקומית | קישור |
|---|---|---|---|---|
| Microsoft Azure Neural TTS (Hila, Avri) | ✅ | ✅ דיוק 90–91 | ✅ קונטיינר מנותק. רץ על CPU (6 ליבות, 12GB), דורש אישור מיקרוסופט ותוכנית בתשלום | https://learn.microsoft.com/azure/ai-services/speech-service/speech-container-ntts |
| Google Translate TTS (gTTS) | ✅ | ✅ דיוק 94 | ❌ ממשק לא רשמי | https://github.com/pndurette/gTTS |
| Google Cloud TTS, Chirp 3 HD | ✅ he-IL | ❌ | ❌ | https://cloud.google.com/text-to-speech/docs/chirp3-hd |
| Gemini TTS | ✅ (ב־Cloud TTS עדיין Preview) | ❌ | ❌ | https://cloud.google.com/text-to-speech/docs/gemini-tts |
| ElevenLabs v3 | ✅. אין עברית ב־Flash v2.5 וב־Multilingual v2 | ❌ | ❌ | https://elevenlabs.io/docs/help-center/other/what-languages-do-you-support |
| Cartesia Sonic 3.5 | ✅ | ❌ | ✅ בחוזה ארגוני. דורש GPU של NVIDIA מדור Ampere ומעלה עם 24GB לפחות, **ו־H100 עומד בזה** | https://cartesia.ai/languages/hebrew · https://docs.cartesia.ai/self-hosted/introduction |
| OpenAI gpt-4o-mini-tts | לא מאושר רשמית (התיעוד: "מותאם לאנגלית") | ❌ | ❌ | https://platform.openai.com/docs/guides/text-to-speech |
| Amazon Polly | לא נמצא קול עברי | ❌ | ❌ | https://docs.aws.amazon.com/polly/latest/dg/available-voices.html |

## מה מתאים לשרת H100 בלי אינטרנט

1. **VoxCPM2** 🆕: דיוק 95, **רישיון מסחרי**, שכפול קול. ההמלצה הראשונה ל־H100.
2. **F5-TTS עברית:** אותה רמת דיוק ושכפול קול, אבל הרישיון בעייתי בגלל נתוני האימון.
3. **Kokoro עברית:** הכי פשוט ומהיר. ירוץ על ה־GPU, אבל לא באמת צריך אותו.
4. **ZONOS3-Mini** (Apache-2.0, חדש) ו־**Cartesia Sonic** בהתקנה מקומית: חלופות מסחריות שה־H100 עומד בדרישות שלהן. עוד לא נבדקו.
5. **אימון קול משלכם:** אימון Kokoro או F5 על הקלטות שבבעלות הארגון. ה־H100 מספיק לזה, וזו הדרך הנקייה ביותר מבחינת רישיון.

איך מכינים את השרת: [SETUP_HE.md](SETUP_HE.md).

## שיפורים מוצעים (דצמבר 2026)

כל המנועים המקומיים שמשתמשים ב־Phonikud חולקים את אותו רכיב ניקוד, ולכן גם את אותן טעויות. השיפורים הבאים מכוונים לרכיב הזה:

1. **מילון בנקאי לפני שלב הניקוד.** מילון קטן שכופה את הניקוד הנכון למילים בנקאיות, למשל עָרֵב, לֹוֶה, לִוָּה, יִתְרָה, כשהן מופיעות בהקשר בנקאי. זה מתקן את הטעויות הידועות מבדיקת המילים הבעייתיות מיד, בלי מודל חדש. המקום הטבעי: שכבה ב־`scripts/engines_local.py`, בין המנרמל לניקוד.
2. **לבדוק את ReNikud במקום Phonikud.** מודל ניקוד/G2P חדש שאומן על הקלטות אמיתיות (כ־1,700 שעות מהכנסת) ולא על טקסט. לפי המאמר, בבנצ'מרק MILIM שיעור שגיאות התווים ירד מ־16.0% (Phonikud) ל־9.8%, והשיפור הגדול הוא בשפה מדוברת וסלנג. לא ידוע עדיין אם הפלט שלו מתאים ישירות ל־Kokoro, וצריך לבדוק. קישורים: https://renikud.github.io · https://arxiv.org/abs/2606.20179
3. **קול משלכם** (סעיף 5 למעלה): אימון Kokoro או F5 על הקלטות שבבעלות הארגון. פותר את בעיית הרישיון ונותן קול בית.

שני השיפורים הראשונים לא רלוונטיים ל־VoxCPM2, שקורא עברית בלי ניקוד בעצמו.

**הסתייגות על שיטת המדידה:** הדיוק נמדד בתמלול חוזר עם Whisper של ivrit.ai. Whisper יכול "לתקן" מילה שהוקראה לא נכון לפי ההקשר, ולכן הציונים עלולים להחמיא למנועים דווקא במילים הבעייתיות. כדאי לבדוק את המילים הבעייתיות גם באוזן, או להשוות לתמלול פונטי.

## הפעלה

```bash
uv venv --python 3.12 .venv
VIRTUAL_ENV=.venv uv pip install -r requirements-studio.txt   # להוספת F5 ו־VoxCPM2: requirements-f5.txt
bash scripts/download_models.sh                               # Kokoro, Phonikud, קולות Piper (להוספת F5: --f5)
.venv/bin/python scripts/app.py                               # http://localhost:8800
```

הלשוניות "נסו בעצמכם" ו"ההקלטות שלי" עובדות מיד. ההקלטות של הבדיקה לא נמצאות בריפו. כדי לייצר אותן, מריצים:

```bash
.venv/bin/python scripts/synth.py kokoro_he_norm phonikud_shaul_norm   # ההקלטות
.venv/bin/python scripts/score.py kokoro_he_norm phonikud_shaul_norm   # הציונים
.venv/bin/python scripts/homographs.py                                 # המילים הבעייתיות
```

**F5-TTS:** משכפל קול מהקלטת ייחוס. שמים ב־`models/f5he/ref/`:
- קובץ `ref_57.wav`: 8–12 שניות של דיבור נקי
- קובץ `ref.json`: התמלול

**שרת NVIDIA (למשל H100) בלי אינטרנט:** ראו [SETUP_HE.md](SETUP_HE.md) ואת `scripts/prepare_h100_bundle.sh`. הסקריפט בונה תיקייה אחת עם הקוד, המודלים וכל חבילות Python ל־Linux, להעברה לרשת סגורה.

## מבנה

| קובץ | תפקיד |
|---|---|
| `scripts/he_normalize.py` | מנרמל טקסט עברי לפני TTS |
| `scripts/engines_local.py` | ממשק אחיד: מנרמל, ואז ניקוד, ואז דיבור (Kokoro, F5, Piper) |
| `scripts/app.py`, `web/index.html` | האתר המקומי |
| `scripts/synth.py`, `scripts/score.py` | הבדיקה: הפקה ומדידה |
| `scripts/homographs.py` | בדיקת המילים הבעייתיות |
| `results/` | תוצאות הבדיקה (תמלולים, זמנים, הערות) |

## רישיון
הקוד בריפו הזה ברישיון MIT. המודלים לא כלולים בריפו, ולכל אחד יש רישיון משלו (ראו את הטבלה). חלק מהם לא מסחריים.
