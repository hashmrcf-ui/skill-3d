# skill-3d

مهارة Claude Code لإنشاء موديلات 3D في Blender. تغطي النمذجة الإجرائية بـ Python، التوليد بالذكاء الاصطناعي (Hunyuan3D / Hyper3D)، استيراد الأصول (Sketchfab / PolyHaven)، المواد، الإضاءة، والرندر.

**تطوير:** هاشم جميل — بدعم من شركة افاقي

## المتطلبات

- Claude Code مع دعم MCP
- Blender MCP Server متصل ومُفعّل
- Blender مفتوح على الجهاز

## التثبيت

استنسخ المستودع:

```bash
git clone https://github.com/hashmrcf-ui/skill-3d.git
```

انسخ المهارة إلى مجلد مهارات Claude Code:

```bash
# macOS / Linux
cp -r skill-3d/.claude/skills/* ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse skill-3d/.claude/skills/* "$env:USERPROFILE/.claude/skills/"
```

أو انسخها إلى مجلد `.claude/skills/` في مشروعك المحدد.

## الاستخدام

```
/blender3d مكتب خشبي عصري
/3d تنين واقعي
/blender3d غرفة معيشة كاملة مع أثاث
```

أو بعبارات طبيعية:
- "اصنع موديل 3D لكرسي"
- "صمم فيلا في بلندر"
- "أنشئ مشهد 3D لغرفة نوم"

## المسارات الأربعة

| المسار | متى يُستخدم | مثال |
|---|---|---|
| **Python إجرائي** | أشكال هندسية، أثاث، مباني، قطع ميكانيكية | مكتب، برج، طاولة |
| **توليد AI** | أشكال عضوية، شخصيات، حيوانات، أشياء معقدة | تنين، شجرة، وجه |
| **استيراد مكتبات** | موديلات جاهزة واقعية بسرعة | سيارة، صخور |
| **هجين** | مشاهد كاملة | غرفة معيشة، مكتب عمل |

## الأدوات المستخدمة (Blender MCP)

- `execute_blender_code` — تنفيذ كود Python في Blender
- `generate_hunyuan3d_model` / `generate_hyper3d_model_via_text` — توليد AI
- `search_sketchfab_models` / `download_sketchfab_model` — استيراد من Sketchfab
- `search_polyhaven_assets` / `download_polyhaven_asset` — أصول PolyHaven
- `get_viewport_screenshot` — تصوير للتحقق البصري
- `set_texture` — تطبيق الخامات

## الترخيص

CC BY 4.0 — حر الاستخدام والتعديل والمشاركة مع ذكر المصدر.
