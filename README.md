# ARCADIA HEN

An original icy diamond-glass interface concept and offline UI preview for a personal PS5 homebrew launcher. The initial release is intentionally a **design preview**, not a jailbreak or a HEN distribution. It does not connect to a console, load payloads, or change firmware.

## Preview

Open `index.html` locally in a browser. The interface is bilingual (English / العربية), responsive, and supports keyboard navigation and compatible controller navigation via the browser Gamepad API. Buttons demonstrate the interface only. Actual device actions are not enabled.

## Scope and upstream

The user-supplied Kraken/Inkjet archive was reviewed for its presentation structure. Its source warns that changing pre-exploit DOM/image loading can alter WebKit's layout and affect reliability. ARCADIA therefore keeps the preview separate from the upstream launcher while the design is evaluated. No original exploit code or binary has been republished or modified here.

Upstream: [Kraken / Inkjet](https://github.com/MotoSquid/PS5-Kraken-Jailbreak), credited to its original contributors under the upstream license. The native AniketosHEN Toolbox runs separately from the web launcher and this preview does not modify it. PS5 is a trademark of its respective owner; this is independent and unofficial.

## العربية

معاينة لتصميم ARCADIA HEN الزجاجي الماسي. لا تتصل بجهاز PS5، ولا تشغّل أي استغلال أو ملفات HEN. افتح `index.html` في المتصفح للتجربة. تعديل قائمة HEN داخل الجهاز يحتاج إلى مشروع منفصل واختبارات على جهاز حقيقي؛ لم يتم التحقق من ذلك بعد.
