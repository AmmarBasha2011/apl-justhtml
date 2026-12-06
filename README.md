# مكتبة justhtml للغة APL

مكتبة justhtml للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `justhtml`.

## التثبيت

```
عمار مكتبة تحميل justhtml
```

أو من داخل مشروعك:

```apl
استورد justhtml
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `justhtml`، فلازم تكون متسطبة:

```
pip install justhtml
```

## الكلمات اللي بتضيفها

**236 عنصراً عربياً** (الدوال: 163، الثوابت: 73).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جوسثتمل_بارسير_تدفق_تدفق` | `justhtml.parser.stream.stream` | دالة |
| `جوسثتمل_بارسير_جوست_HTML` | `justhtml.parser.JustHTML` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_إلى_ماركدون` | `justhtml.parser.JustHTML.to_markdown` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_إلى_نص` | `justhtml.parser.JustHTML.to_text` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_إلى_هتمل` | `justhtml.parser.JustHTML.to_html` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_كلين_ورل_قيمة` | `justhtml.parser.JustHTML.clean_url_value` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_كلين_ورل_ين_جس_نص` | `justhtml.parser.JustHTML.clean_url_in_js_string` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_كويري` | `justhtml.parser.JustHTML.query` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_كويري_واحد` | `justhtml.parser.JustHTML.query_one` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_يسكاب_اتر_قيمة` | `justhtml.parser.JustHTML.escape_attr_value` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_يسكاب_جس_نص` | `justhtml.parser.JustHTML.escape_js_string` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_يسكاب_هتمل_نص_ين_جس_نص` | `justhtml.parser.JustHTML.escape_html_text_in_js_string` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_يسكاب_ورل_قيمة` | `justhtml.parser.JustHTML.escape_url_value` | دالة |
| `جوسثتمل_بارسير_جوست_HTML_يسكاب_ورل_ين_جس_نص` | `justhtml.parser.JustHTML.escape_url_in_js_string` | دالة |
| `جوسثتمل_بارسير_خيارات_بارسير_خيارات` | `justhtml.parser.options.ParserOptions` | دالة |
| `جوسثتمل_بارسير_خيارات_بارسير_خيارات_انسخ` | `justhtml.parser.options.ParserOptions.copy` | دالة |
| `جوسثتمل_بارسير_سكانير_اسي_جد` | `justhtml.parser.scanner.ascii_find` | دالة |
| `جوسثتمل_بارسير_سكانير_اسي_رفيند` | `justhtml.parser.scanner.ascii_rfind` | دالة |
| `جوسثتمل_بارسير_سكانير_اسي_ستارتسويث` | `justhtml.parser.scanner.ascii_startswith` | دالة |
| `جوسثتمل_بارسير_سكانير_جد_تاج_نهاية` | `justhtml.parser.scanner.find_tag_end` | دالة |
| `جوسثتمل_بارسير_سكانير_جد_راوتيكست_نهاية_تاج` | `justhtml.parser.scanner.find_rawtext_end_tag` | دالة |
| `جوسثتمل_بارسير_سكانير_جد_سكريبت_بدء_ماركير` | `justhtml.parser.scanner.find_script_start_marker` | دالة |
| `جوسثتمل_بارسير_سكانير_جد_سكريبت_نهاية_تاج` | `justhtml.parser.scanner.find_script_end_tag` | دالة |
| `جوسثتمل_بارسير_صارم_نمط_خطأ` | `justhtml.parser.StrictModeError` | دالة |
| `جوسثتمل_بارسير_كونتيكست_فراجمينت_كونتيكست` | `justhtml.parser.context.FragmentContext` | دالة |
| `جوسثتمل_بارسير_ينجين_بارس_ينجين` | `justhtml.parser.engine.ParseEngine` | دالة |
| `جوسثتمل_بارسير_ينجين_بارس_ينجين_بارس` | `justhtml.parser.engine.ParseEngine.parse` | دالة |
| `جوسثتمل_بارسير_ينجين_تاج_اكتيون` | `justhtml.parser.engine.TagAction` | دالة |
| `جوسثتمل_بارسير_ينجين_كان_كومبيل_ينجين_بلان` | `justhtml.parser.engine.can_compile_engine_plan` | دالة |
| `جوسثتمل_بارسير_ينجين_كومبيل_افتراضي_ينجين_بلان` | `justhtml.parser.engine.compile_default_engine_plan` | دالة |
| `جوسثتمل_بارسير_ينجين_كومبيل_راو_ينجين_بلان` | `justhtml.parser.engine.compile_raw_engine_plan` | دالة |
| `جوسثتمل_بارسير_ينجين_كومبيل_ينجين_بلان` | `justhtml.parser.engine.compile_engine_plan` | دالة |
| `جوسثتمل_بارسير_ينجين_ينجين_بلان` | `justhtml.parser.engine.EnginePlan` | دالة |
| `جوسثتمل_بارسير_ينكودينج_ديكود_هتمل` | `justhtml.parser.encoding.decode_html` | دالة |
| `جوسثتمل_بارسير_ينكودينج_سنيف_هتمل_ينكودينج` | `justhtml.parser.encoding.sniff_html_encoding` | دالة |
| `جوسثتمل_بارسير_ينكودينج_نورماليز_ينكودينج_لابيل` | `justhtml.parser.encoding.normalize_encoding_label` | دالة |
| `جوسثتمل_ترانسفورمس_ابلي_كومبيليد_ترانسفورمس` | `justhtml.transforms.apply_compiled_transforms` | دالة |
| `جوسثتمل_ترانسفورمس_رونتيم_ابلي_كومبيليد_ترانسفورمس` | `justhtml.transforms.runtime.apply_compiled_transforms` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط` | `justhtml.transforms.spec.Drop` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط_اترس` | `justhtml.transforms.spec.DropAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط_دوكتيب` | `justhtml.transforms.spec.DropDoctype` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط_فوريجن_ناميسباسيس` | `justhtml.transforms.spec.DropForeignNamespaces` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط_كومينتس` | `justhtml.transforms.spec.DropComments` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_أسقط_ورل_اترس` | `justhtml.transforms.spec.DropUrlAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_اطوِ_وهيتيسباك` | `justhtml.transforms.spec.CollapseWhitespace` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_الو_ستيل_اترس` | `justhtml.transforms.spec.AllowStyleAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_الوليست_اترس` | `justhtml.transforms.spec.AllowlistAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_برون_يمبتي` | `justhtml.transforms.spec.PruneEmpty` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد` | `justhtml.transforms.spec.Decide` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون` | `justhtml.transforms.spec.DecideAction` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_سانيتيز` | `justhtml.transforms.spec.Sanitize` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_ضبط_اترس` | `justhtml.transforms.spec.SetAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_لينكيفي` | `justhtml.transforms.spec.Linkify` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_ميرج_اترس` | `justhtml.transforms.spec.MergeAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_هاردين_راوتيكست` | `justhtml.transforms.spec.HardenRawtext` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_ونوراب` | `justhtml.transforms.spec.Unwrap` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_يديت` | `justhtml.transforms.spec.Edit` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_يديت_اترس` | `justhtml.transforms.spec.EditAttrs` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_يديت_دوكومينت` | `justhtml.transforms.spec.EditDocument` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_يسكاب` | `justhtml.transforms.spec.Escape` | دالة |
| `جوسثتمل_ترانسفورمس_سبيك_يمبتي` | `justhtml.transforms.spec.Empty` | دالة |
| `جوسثتمل_ترانسفورمس_ستاج` | `justhtml.transforms.Stage` | دالة |
| `جوسثتمل_ترانسفورمس_كومبيل_ترانسفورمس` | `justhtml.transforms.compile_transforms` | دالة |
| `جوسثتمل_ترانسفورمس_كومبيل_كومبيل_ترانسفورمس` | `justhtml.transforms.compile.compile_transforms` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_ابلي_لينكيفي_ترانسفورم` | `justhtml.transforms.linkify.apply_linkify_transform` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كور_جد_لينكس` | `justhtml.transforms.linkify_core.find_links` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كور_جد_لينكس_ويث_إعداد` | `justhtml.transforms.linkify_core.find_links_with_config` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كور_لينك_طابق` | `justhtml.transforms.linkify_core.LinkMatch` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كور_لينكيفي_إعداد` | `justhtml.transforms.linkify_core.LinkifyConfig` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كور_لينكيفي_إعداد_ويث_يكسترا_تلدس` | `justhtml.transforms.linkify_core.LinkifyConfig.with_extra_tlds` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كومبيل_لينكيفي_ترانسفورم` | `justhtml.transforms.linkify.compile_linkify_transform` | دالة |
| `جوسثتمل_ترانسفورمس_لينكيفي_كومبيليد_لينكيفي_ترانسفورم` | `justhtml.transforms.linkify.CompiledLinkifyTransform` | دالة |
| `جوسثتمل_ترانسفورمس_يميت_خطأ` | `justhtml.transforms.emit_error` | دالة |
| `جوسثتمل_دوم_بروسيسينج_ينستروكتيون` | `justhtml.dom.ProcessingInstruction` | دالة |
| `جوسثتمل_دوم_بروسيسينج_ينستروكتيون_كلون_نود` | `justhtml.dom.ProcessingInstruction.clone_node` | دالة |
| `جوسثتمل_دوم_بويلدير_دوكتيب` | `justhtml.dom.builder.doctype` | دالة |
| `جوسثتمل_دوم_بويلدير_كومينت` | `justhtml.dom.builder.comment` | دالة |
| `جوسثتمل_دوم_بويلدير_نص` | `justhtml.dom.builder.text` | دالة |
| `جوسثتمل_دوم_بويلدير_يليمينت` | `justhtml.dom.builder.element` | دالة |
| `جوسثتمل_دوم_تيمبلات` | `justhtml.dom.Template` | دالة |
| `جوسثتمل_دوم_تيمبلات_كلون_نود` | `justhtml.dom.Template.clone_node` | دالة |
| `جوسثتمل_دوم_دوكومينت` | `justhtml.dom.Document` | دالة |
| `جوسثتمل_دوم_دوكومينت_فراجمينت` | `justhtml.dom.DocumentFragment` | دالة |
| `جوسثتمل_دوم_دوكومينت_فراجمينت_كلون_نود` | `justhtml.dom.DocumentFragment.clone_node` | دالة |
| `جوسثتمل_دوم_دوكومينت_كلون_نود` | `justhtml.dom.Document.clone_node` | دالة |
| `جوسثتمل_دوم_كومينت` | `justhtml.dom.Comment` | دالة |
| `جوسثتمل_دوم_كومينت_كلون_نود` | `justhtml.dom.Comment.clone_node` | دالة |
| `جوسثتمل_دوم_نص` | `justhtml.dom.Text` | دالة |
| `جوسثتمل_دوم_نص_إلى_ماركدون` | `justhtml.dom.Text.to_markdown` | دالة |
| `جوسثتمل_دوم_نص_إلى_نص` | `justhtml.dom.Text.to_text` | دالة |
| `جوسثتمل_دوم_نص_كلون_نود` | `justhtml.dom.Text.clone_node` | دالة |
| `جوسثتمل_دوم_نص_يملك_تشيلد_نوديس` | `justhtml.dom.Text.has_child_nodes` | دالة |
| `جوسثتمل_دوم_نود` | `justhtml.dom.Node` | دالة |
| `جوسثتمل_دوم_نود_أدرج_قبل` | `justhtml.dom.Node.insert_before` | دالة |
| `جوسثتمل_دوم_نود_ألحق_تشيلد` | `justhtml.dom.Node.append_child` | دالة |
| `جوسثتمل_دوم_نود_إلى_ماركدون` | `justhtml.dom.Node.to_markdown` | دالة |
| `جوسثتمل_دوم_نود_إلى_نص` | `justhtml.dom.Node.to_text` | دالة |
| `جوسثتمل_دوم_نود_إلى_هتمل` | `justhtml.dom.Node.to_html` | دالة |
| `جوسثتمل_دوم_نود_احذف_تشيلد` | `justhtml.dom.Node.remove_child` | دالة |
| `جوسثتمل_دوم_نود_ريبلاك_تشيلد` | `justhtml.dom.Node.replace_child` | دالة |
| `جوسثتمل_دوم_نود_كلون_نود` | `justhtml.dom.Node.clone_node` | دالة |
| `جوسثتمل_دوم_نود_كويري` | `justhtml.dom.Node.query` | دالة |
| `جوسثتمل_دوم_نود_كويري_واحد` | `justhtml.dom.Node.query_one` | دالة |
| `جوسثتمل_دوم_نود_يملك_تشيلد_نوديس` | `justhtml.dom.Node.has_child_nodes` | دالة |
| `جوسثتمل_دوم_يليمينت` | `justhtml.dom.Element` | دالة |
| `جوسثتمل_دوم_يليمينت_كلون_نود` | `justhtml.dom.Element.clone_node` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_سانيتيزاتيون_بوليسي` | `justhtml.sanitizer.policy.SanitizationPolicy` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_سانيتيزاتيون_بوليسي_ريسيت_كوليكتيد_سيكوريتي_يرورس` | `justhtml.sanitizer.policy.SanitizationPolicy.reset_collected_security_errors` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_سانيتيزاتيون_بوليسي_كوليكتيد_سيكوريتي_يرورس` | `justhtml.sanitizer.policy.SanitizationPolicy.collected_security_errors` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_سانيتيزاتيون_بوليسي_كومبيل` | `justhtml.sanitizer.policy.SanitizationPolicy.compile` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_سانيتيزاتيون_بوليسي_هاندل_ونساف` | `justhtml.sanitizer.policy.SanitizationPolicy.handle_unsafe` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_كومبيليد_سانيتيزاتيون_بوليسي` | `justhtml.sanitizer.policy.CompiledSanitizationPolicy` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_كومبيليد_سانيتيزاتيون_بوليسي_ابلي_إلى` | `justhtml.sanitizer.policy.CompiledSanitizationPolicy.apply_to` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_ونساف_هاندلير` | `justhtml.sanitizer.policy.UnsafeHandler` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_ونساف_هاندلير_ريسيت` | `justhtml.sanitizer.policy.UnsafeHandler.reset` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_ونساف_هاندلير_كوليكتيد` | `justhtml.sanitizer.policy.UnsafeHandler.collected` | دالة |
| `جوسثتمل_سانيتيزير_بوليسي_ونساف_هاندلير_هاندل` | `justhtml.sanitizer.policy.UnsafeHandler.handle` | دالة |
| `جوسثتمل_سانيتيزير_دوم_سانيتيز_دوم` | `justhtml.sanitizer.dom.sanitize_dom` | دالة |
| `جوسثتمل_سانيتيزير_قيم_ريجيكس` | `justhtml.sanitizer.values.Regex` | دالة |
| `جوسثتمل_سانيتيزير_ورل_بوليسي_ورل_بروكسي` | `justhtml.sanitizer.url.policy.UrlProxy` | دالة |
| `جوسثتمل_سانيتيزير_ورل_بوليسي_ورل_بوليسي` | `justhtml.sanitizer.url.policy.UrlPolicy` | دالة |
| `جوسثتمل_سانيتيزير_ورل_بوليسي_ورل_رول` | `justhtml.sanitizer.url.policy.UrlRule` | دالة |
| `جوسثتمل_سانيتيزير_ورل_بوليسي_ونساف_هتمل_خطأ` | `justhtml.sanitizer.url.policy.UnsafeHtmlError` | دالة |
| `جوسثتمل_سانيتيزير_ورل_سبيك_ورل_سينك` | `justhtml.sanitizer.url.spec.UrlSink` | دالة |
| `جوسثتمل_سيرياليزير_ماركدون_إلى_ماركدون` | `justhtml.serializer.markdown.to_markdown` | دالة |
| `جوسثتمل_سيرياليزير_هتمل_HTML_كونتيكست` | `justhtml.serializer.html.HTMLContext` | دالة |
| `جوسثتمل_سيرياليزير_هتمل_إلى_تيست_فورمات` | `justhtml.serializer.html.to_test_format` | دالة |
| `جوسثتمل_سيرياليزير_هتمل_إلى_هتمل` | `justhtml.serializer.html.to_html` | دالة |
| `جوسثتمل_سيرياليزير_هتمل_سيرياليز_بدء_تاج` | `justhtml.serializer.html.serialize_start_tag` | دالة |
| `جوسثتمل_سيرياليزير_هتمل_سيرياليز_نهاية_تاج` | `justhtml.serializer.html.serialize_end_tag` | دالة |
| `جوسثتمل_سيليكتور_كور_بارس_سيليكتور` | `justhtml.selector.core.parse_selector` | دالة |
| `جوسثتمل_سيليكتور_كور_بارينت_سيليكتور_بيانات` | `justhtml.selector.core.ParentSelectorData` | دالة |
| `جوسثتمل_سيليكتور_كور_توكين` | `justhtml.selector.core.Token` | دالة |
| `جوسثتمل_سيليكتور_كور_توكين_نوع` | `justhtml.selector.core.TokenType` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_بارسير` | `justhtml.selector.core.SelectorParser` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_بارسير_بارس` | `justhtml.selector.core.SelectorParser.parse` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_توكينيزير` | `justhtml.selector.core.SelectorTokenizer` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_توكينيزير_توكينيز` | `justhtml.selector.core.SelectorTokenizer.tokenize` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_خطأ` | `justhtml.selector.core.SelectorError` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_قائمة` | `justhtml.selector.core.SelectorList` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_كويري_كونتيكست` | `justhtml.selector.core.SelectorQueryContext` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_كويري_كونتيكست_تيك` | `justhtml.selector.core.SelectorQueryContext.tick` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_كويري_كونتيكست_تيك_بايتات` | `justhtml.selector.core.SelectorQueryContext.tick_bytes` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_ليميتس` | `justhtml.selector.core.SelectorLimits` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_ماتشير` | `justhtml.selector.core.SelectorMatcher` | دالة |
| `جوسثتمل_سيليكتور_كور_سيليكتور_ماتشير_مطابقات` | `justhtml.selector.core.SelectorMatcher.matches` | دالة |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور` | `justhtml.selector.core.SimpleSelector` | دالة |
| `جوسثتمل_سيليكتور_كور_كومباوند_سيليكتور` | `justhtml.selector.core.CompoundSelector` | دالة |
| `جوسثتمل_سيليكتور_كور_كومبليكس_سيليكتور` | `justhtml.selector.core.ComplexSelector` | دالة |
| `جوسثتمل_سيليكتور_كور_كويري` | `justhtml.selector.core.query` | دالة |
| `جوسثتمل_سيليكتور_كور_مطابقات` | `justhtml.selector.core.matches` | دالة |
| `جوسثتمل_سيليكتور_كور_نود_اتريبوت_بيانات` | `justhtml.selector.core.NodeAttributeData` | دالة |
| `جوسثتمل_كور_أنواع_بارس_خطأ` | `justhtml.core.types.ParseError` | دالة |
| `جوسثتمل_كور_أنواع_بارس_خطأ_اس_استثناء` | `justhtml.core.types.ParseError.as_exception` | دالة |
| `جوسثتمل_كور_أنواع_دوكتيب` | `justhtml.core.types.Doctype` | دالة |
| `جوسثتمل_كور_دوكتيب_دوكتيب_خطأ_اند_كويركس` | `justhtml.core.doctype.doctype_error_and_quirks` | دالة |
| `جوسثتمل_كور_دوكتيب_يحتوي_بريفيكس` | `justhtml.core.doctype.contains_prefix` | دالة |
| `جوسثتمل_كور_راوتيكست_نيوتراليز_راوتيكست_نهاية_تاج_سيكوينسيس` | `justhtml.core.rawtext.neutralize_rawtext_end_tag_sequences` | دالة |
| `جوسثتمل_كور_نص_اسي_لوير` | `justhtml.core.text.ascii_lower` | دالة |
| `جوسثتمل_كور_وهيتيسباك_قسّم_هتمل_وهيتيسباك` | `justhtml.core.whitespace.split_html_whitespace` | دالة |
| `جوسثتمل_كور_يرورس_جينيرات_خطأ_ميساج` | `justhtml.core.errors.generate_error_message` | دالة |
| `جوسثتمل_كور_ينتيتيس_ديكود_نوميريك_ينتيتي` | `justhtml.core.entities.decode_numeric_entity` | دالة |
| `جوسثتمل_كور_ينتيتيس_ديكود_ينتيتيس_ين_نص` | `justhtml.core.entities.decode_entities_in_text` | دالة |
| `جوسثتمل_بارسير_TYPE_تشيكينج` | `justhtml.parser.TYPE_CHECKING` | ثابت |
| `جوسثتمل_بارسير_تدفق_TYPE_تشيكينج` | `justhtml.parser.stream.TYPE_CHECKING` | ثابت |
| `جوسثتمل_بارسير_سكانير_ATTR_NAME_STOP` | `justhtml.parser.scanner.ATTR_NAME_STOP` | ثابت |
| `جوسثتمل_بارسير_سكانير_ATTR_VALUE_STOP` | `justhtml.parser.scanner.ATTR_VALUE_STOP` | ثابت |
| `جوسثتمل_بارسير_سكانير_SPACE` | `justhtml.parser.scanner.SPACE` | ثابت |
| `جوسثتمل_بارسير_سكانير_TAG_END_NAME_STOP` | `justhtml.parser.scanner.TAG_END_NAME_STOP` | ثابت |
| `جوسثتمل_بارسير_سكانير_TAG_NAME_STOP` | `justhtml.parser.scanner.TAG_NAME_STOP` | ثابت |
| `جوسثتمل_بارسير_ينجين_TYPE_تشيكينج` | `justhtml.parser.engine.TYPE_CHECKING` | ثابت |
| `جوسثتمل_بارسير_ينكودينج_HTML_SPACE_تشاراكتيرس` | `justhtml.parser.encoding.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_HTML_SPACE_تشاراكتيرس` | `justhtml.transforms.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_HTML_فورماتينج_SPACE_تشاراكتيرس` | `justhtml.transforms.HTML_FORMATTING_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_TYPE_تشيكينج` | `justhtml.transforms.TYPE_CHECKING` | ثابت |
| `جوسثتمل_ترانسفورمس_رونتيم_HTML_SPACE_تشاراكتيرس` | `justhtml.transforms.runtime.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_رونتيم_TYPE_تشيكينج` | `justhtml.transforms.runtime.TYPE_CHECKING` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_HTML_SPACE_تشاراكتيرس` | `justhtml.transforms.spec.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_TYPE_تشيكينج` | `justhtml.transforms.spec.TYPE_CHECKING` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_DROP` | `justhtml.transforms.spec.Decide.DROP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_EMPTY` | `justhtml.transforms.spec.Decide.EMPTY` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_KEEP` | `justhtml.transforms.spec.Decide.KEEP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون_DROP` | `justhtml.transforms.spec.DecideAction.DROP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون_EMPTY` | `justhtml.transforms.spec.DecideAction.EMPTY` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون_KEEP` | `justhtml.transforms.spec.DecideAction.KEEP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون_ونوراب` | `justhtml.transforms.spec.DecideAction.UNWRAP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_اكتيون_يسكاب` | `justhtml.transforms.spec.DecideAction.ESCAPE` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_ونوراب` | `justhtml.transforms.spec.Decide.UNWRAP` | ثابت |
| `جوسثتمل_ترانسفورمس_سبيك_ديسيد_يسكاب` | `justhtml.transforms.spec.Decide.ESCAPE` | ثابت |
| `جوسثتمل_ترانسفورمس_كومبيل_HTML_SPACE_تشاراكتيرس` | `justhtml.transforms.compile.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_ترانسفورمس_كومبيل_TYPE_تشيكينج` | `justhtml.transforms.compile.TYPE_CHECKING` | ثابت |
| `جوسثتمل_ترانسفورمس_لينكيفي_TYPE_تشيكينج` | `justhtml.transforms.linkify.TYPE_CHECKING` | ثابت |
| `جوسثتمل_دوم_TYPE_تشيكينج` | `justhtml.dom.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سانيتيزير_بوليسي_TYPE_تشيكينج` | `justhtml.sanitizer.policy.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سانيتيزير_دوم_TYPE_تشيكينج` | `justhtml.sanitizer.dom.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سانيتيزير_كس_HTML_SPACE_تشاراكتيرس` | `justhtml.sanitizer.css.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سانيتيزير_ورل_رونتيم_HTML_SPACE_تشاراكتيرس` | `justhtml.sanitizer.url.runtime.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سانيتيزير_ورل_رونتيم_TYPE_تشيكينج` | `justhtml.sanitizer.url.runtime.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سانيتيزير_ورل_سبيك_TYPE_تشيكينج` | `justhtml.sanitizer.url.spec.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سيرياليزير_ماركدون_HTML_SPACE_تشاراكتيرس` | `justhtml.serializer.markdown.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سيرياليزير_ماركدون_TYPE_تشيكينج` | `justhtml.serializer.markdown.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_SPACE_تشاراكتيرس` | `justhtml.serializer.html.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_فورماتينج_SPACE_تشاراكتيرس` | `justhtml.serializer.html.HTML_FORMATTING_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_كونتيكست_HTML` | `justhtml.serializer.html.HTMLContext.HTML` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_كونتيكست_HTML_ATTR_VALUE` | `justhtml.serializer.html.HTMLContext.HTML_ATTR_VALUE` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_كونتيكست_JS_نص` | `justhtml.serializer.html.HTMLContext.JS_STRING` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_HTML_كونتيكست_URL` | `justhtml.serializer.html.HTMLContext.URL` | ثابت |
| `جوسثتمل_سيرياليزير_هتمل_TYPE_تشيكينج` | `justhtml.serializer.html.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سيليكتور_كور_HTML_SPACE_تشاراكتيرس` | `justhtml.selector.core.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_سيليكتور_كور_TYPE_تشيكينج` | `justhtml.selector.core.TYPE_CHECKING` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_ATTR_END` | `justhtml.selector.core.TokenType.ATTR_END` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_ATTR_OP` | `justhtml.selector.core.TokenType.ATTR_OP` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_ATTR_START` | `justhtml.selector.core.TokenType.ATTR_START` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_CLASS` | `justhtml.selector.core.TokenType.CLASS` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_COLON` | `justhtml.selector.core.TokenType.COLON` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_COMMA` | `justhtml.selector.core.TokenType.COMMA` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_EOF` | `justhtml.selector.core.TokenType.EOF` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_ID` | `justhtml.selector.core.TokenType.ID` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_PAREN_CLOSE` | `justhtml.selector.core.TokenType.PAREN_CLOSE` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_PAREN_OPEN` | `justhtml.selector.core.TokenType.PAREN_OPEN` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_TAG` | `justhtml.selector.core.TokenType.TAG` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_كومبيناتور` | `justhtml.selector.core.TokenType.COMBINATOR` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_نص` | `justhtml.selector.core.TokenType.STRING` | ثابت |
| `جوسثتمل_سيليكتور_كور_توكين_نوع_ونيفيرسال` | `justhtml.selector.core.TokenType.UNIVERSAL` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_ATTR` | `justhtml.selector.core.SimpleSelector.TYPE_ATTR` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_CLASS` | `justhtml.selector.core.SimpleSelector.TYPE_CLASS` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_ID` | `justhtml.selector.core.SimpleSelector.TYPE_ID` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_TAG` | `justhtml.selector.core.SimpleSelector.TYPE_TAG` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_بسيودو` | `justhtml.selector.core.SimpleSelector.TYPE_PSEUDO` | ثابت |
| `جوسثتمل_سيليكتور_كور_سيمبل_سيليكتور_TYPE_ونيفيرسال` | `justhtml.selector.core.SimpleSelector.TYPE_UNIVERSAL` | ثابت |
| `جوسثتمل_كور_دوكتيب_TYPE_تشيكينج` | `justhtml.core.doctype.TYPE_CHECKING` | ثابت |
| `جوسثتمل_كور_راوتيكست_HTML_SPACE_OR_TAG_END_تشاراكتيرس` | `justhtml.core.rawtext.HTML_SPACE_OR_TAG_END_CHARACTERS` | ثابت |
| `جوسثتمل_كور_كونستانتس_HTML_SPACE_OR_TAG_END_تشاراكتيرس` | `justhtml.core.constants.HTML_SPACE_OR_TAG_END_CHARACTERS` | ثابت |
| `جوسثتمل_كور_كونستانتس_HTML_SPACE_تشاراكتيرس` | `justhtml.core.constants.HTML_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_كور_كونستانتس_HTML_فورماتينج_SPACE_تشاراكتيرس` | `justhtml.core.constants.HTML_FORMATTING_SPACE_CHARACTERS` | ثابت |
| `جوسثتمل_كور_ينتيتيس_TYPE_تشيكينج` | `justhtml.core.entities.TYPE_CHECKING` | ثابت |
