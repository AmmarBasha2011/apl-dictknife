# مكتبة dictknife للغة APL

مكتبة dictknife للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dictknife`.

## التثبيت

```
عمار مكتبة تحميل dictknife
```

أو من داخل مشروعك:

```apl
استورد dictknife
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dictknife`، فلازم تكون متسطبة:

```
pip install dictknife
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 244، الثوابت: 1).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ديكتكنيف_اكسيسينج_اكسيسور` | `dictknife.accessing.Accessor` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_اسيجن` | `dictknife.accessing.Accessor.assign` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_اكسيس` | `dictknife.accessing.Accessor.access` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_ميب_احذف` | `dictknife.accessing.Accessor.maybe_remove` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_ميب_اكسيس` | `dictknife.accessing.Accessor.maybe_access` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_ميب_اكسيس_كونتينير` | `dictknife.accessing.Accessor.maybe_access_container` | دالة |
| `ديكتكنيف_اكسيسينج_اكسيسور_يكسيستس` | `dictknife.accessing.Accessor.exists` | دالة |
| `ديكتكنيف_اكسيسينج_جلب_موديفير` | `dictknife.accessing.get_modifier` | دالة |
| `ديكتكنيف_اكسيسينج_ديكتماب` | `dictknife.accessing.dictmap` | دالة |
| `ديكتكنيف_اكسيسينج_سكوب` | `dictknife.accessing.Scope` | دالة |
| `ديكتكنيف_اكسيسينج_سكوب_اسحب` | `dictknife.accessing.Scope.pop` | دالة |
| `ديكتكنيف_اكسيسينج_سكوب_بوش` | `dictknife.accessing.Scope.push` | دالة |
| `ديكتكنيف_اكسيسينج_سكوب_جلب` | `dictknife.accessing.Scope.get` | دالة |
| `ديكتكنيف_اكسيسينج_سكوب_سكوب` | `dictknife.accessing.Scope.scope` | دالة |
| `ديكتكنيف_اكسيسينج_موتابل_موديفير` | `dictknife.accessing.MutableModifier` | دالة |
| `ديكتكنيف_اكسيسينج_موتابل_موديفير_موديفي_قائمة` | `dictknife.accessing.MutableModifier.modify_list` | دالة |
| `ديكتكنيف_اكسيسينج_موتابل_موديفير_موديفي_قاموس` | `dictknife.accessing.MutableModifier.modify_dict` | دالة |
| `ديكتكنيف_اكسيسينج_موتابل_موديفير_موديفي_قاموس_ويث_مفاتيح` | `dictknife.accessing.MutableModifier.modify_dict_with_keys` | دالة |
| `ديكتكنيف_اكسيسينج_يموتابل_موديفير` | `dictknife.accessing.ImmutableModifier` | دالة |
| `ديكتكنيف_اكسيسينج_يموتابل_موديفير_موديفي_قائمة` | `dictknife.accessing.ImmutableModifier.modify_list` | دالة |
| `ديكتكنيف_اكسيسينج_يموتابل_موديفير_موديفي_قاموس` | `dictknife.accessing.ImmutableModifier.modify_dict` | دالة |
| `ديكتكنيف_اكسيسينج_يموتابل_موديفير_موديفي_قاموس_ويث_مفاتيح` | `dictknife.accessing.ImmutableModifier.modify_dict_with_keys` | دالة |
| `ديكتكنيف_ترانسفورم_حدّث_مفاتيح` | `dictknife.transform.update_keys` | دالة |
| `ديكتكنيف_ترانسفورم_روس` | `dictknife.transform.rows` | دالة |
| `ديكتكنيف_ترانسفورم_سطّح` | `dictknife.transform.flatten` | دالة |
| `ديكتكنيف_ترانسفورم_شرينك` | `dictknife.transform.shrink` | دالة |
| `ديكتكنيف_ترانسفورم_فقط_نص` | `dictknife.transform.only_str` | دالة |
| `ديكتكنيف_ترانسفورم_فقط_نوم` | `dictknife.transform.only_num` | دالة |
| `ديكتكنيف_ترانسفورم_ونفلاتين` | `dictknife.transform.unflatten` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اسيجن_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.assign_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيس_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.access_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين` | `dictknife.jsonknife.accessor.AccessingMixin` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_اسيجن` | `dictknife.jsonknife.accessor.AccessingMixin.assign` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_اسيجن_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.AccessingMixin.assign_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_اكسيس` | `dictknife.jsonknife.accessor.AccessingMixin.access` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_اكسيس_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.AccessingMixin.access_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_ميب_احذف_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.AccessingMixin.maybe_remove_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_اكسيسينج_ميكسين_ميب_اكسيس` | `dictknife.jsonknife.accessor.AccessingMixin.maybe_access` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_جسون_بوينتير_إلى_مسار` | `dictknife.jsonknife.accessor.json_pointer_to_path` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ستاكيد_اكسيسور` | `dictknife.jsonknife.accessor.StackedAccessor` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ستاكيد_اكسيسور_اس_جسون` | `dictknife.jsonknife.accessor.StackedAccessor.as_json` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ستاكيد_اكسيسور_اسحب_ستاك` | `dictknife.jsonknife.accessor.StackedAccessor.pop_stack` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ستاكيد_اكسيسور_اكسيس` | `dictknife.jsonknife.accessor.StackedAccessor.access` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ستاكيد_اكسيسور_بوش_ستاك` | `dictknife.jsonknife.accessor.StackedAccessor.push_stack` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_مخزّن_عنصر` | `dictknife.jsonknife.accessor.CachedItem` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_مخزّن_عنصر_اكسيسور` | `dictknife.jsonknife.accessor.CachedItemAccessor` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_مسار_إلى_جسون_بوينتير` | `dictknife.jsonknife.accessor.path_to_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_اكسيسور_ميب_احذف_حسب_جسون_بوينتير` | `dictknife.jsonknife.accessor.maybe_remove_by_json_pointer` | دالة |
| `ديكتكنيف_جسونكنيف_باتش_ديف` | `dictknife.jsonknife.patch.diff` | دالة |
| `ديكتكنيف_جسونكنيف_باتش_ماك_جسونباتش` | `dictknife.jsonknife.patch.make_jsonpatch` | دالة |
| `ديكتكنيف_جسونكنيف_بوندل` | `dictknife.jsonknife.bundle` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_إنشاء_سكانير_فاكتوري_فروم_فلافور` | `dictknife.jsonknife.bundler.create_scanner_factory_from_flavor` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_بوندلير` | `dictknife.jsonknife.bundler.Bundler` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_بوندلير_بوندل` | `dictknife.jsonknife.bundler.Bundler.bundle` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_بوندلير_سكانير` | `dictknife.jsonknife.bundler.Bundler.scanner` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_بوندلير_يميتير` | `dictknife.jsonknife.bundler.Bundler.emitter` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سكانير` | `dictknife.jsonknife.bundler.Scanner` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سكانير_ريف_والكينج` | `dictknife.jsonknife.bundler.Scanner.ref_walking` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سكانير_سكان` | `dictknife.jsonknife.bundler.Scanner.scan` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سكانير_كونفليكت_فيكسير` | `dictknife.jsonknife.bundler.Scanner.conflict_fixer` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سيمبل_كونفليكت_فيكسير` | `dictknife.jsonknife.bundler.SimpleConflictFixer` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سيمبل_كونفليكت_فيكسير_فيكس_كونفليكت` | `dictknife.jsonknife.bundler.SimpleConflictFixer.fix_conflict` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_سيمبل_كونفليكت_فيكسير_هل_سام_عنصر` | `dictknife.jsonknife.bundler.SimpleConflictFixer.is_same_item` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_لوكالريف_فيكسير` | `dictknife.jsonknife.bundler.LocalrefFixer` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_لوكالريف_فيكسير_جويس_اسم` | `dictknife.jsonknife.bundler.LocalrefFixer.guess_name` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_لوكالريف_فيكسير_فيكس_لوكالريف` | `dictknife.jsonknife.bundler.LocalrefFixer.fix_localref` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير` | `dictknife.jsonknife.bundler.Emitter` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير_جلب_عنصر_حسب_جلوبالريف` | `dictknife.jsonknife.bundler.Emitter.get_item_by_globalref` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير_جلب_عنصر_حسب_لوكالريف` | `dictknife.jsonknife.bundler.Emitter.get_item_by_localref` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير_ريبلاك_ريف` | `dictknife.jsonknife.bundler.Emitter.replace_ref` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير_ريف_والكينج` | `dictknife.jsonknife.bundler.Emitter.ref_walking` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_يميتير_يميت` | `dictknife.jsonknife.bundler.Emitter.emit` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_ROOT` | `dictknife.jsonknife.resolver.ROOT` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_بويلد_سوبسيت` | `dictknife.jsonknife.resolver.build_subset` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_جلب_ريسولفير` | `dictknife.jsonknife.resolver.get_resolver` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_واحد_دوك_ريسولفير` | `dictknife.jsonknife.resolver.OneDocResolver` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_واحد_دوك_ريسولفير_ريسولف` | `dictknife.jsonknife.resolver.OneDocResolver.resolve` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير` | `dictknife.jsonknife.resolver.ExternalFileResolver` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_جديد` | `dictknife.jsonknife.resolver.ExternalFileResolver.new` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_دوك` | `dictknife.jsonknife.resolver.ExternalFileResolver.doc` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_ريسولف` | `dictknife.jsonknife.resolver.ExternalFileResolver.resolve` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_ريسولف_باثسيت` | `dictknife.jsonknife.resolver.ExternalFileResolver.resolve_pathset` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_ريسولف_سوبريسولفير` | `dictknife.jsonknife.resolver.ExternalFileResolver.resolve_subresolver` | دالة |
| `ديكتكنيف_جسونكنيف_ريسولفير_يكستيرنال_ملف_ريسولفير_مسار_قائمة` | `dictknife.jsonknife.resolver.ExternalFileResolver.path_list` | دالة |
| `ديكتكنيف_جسونكنيف_ريلباث_ريلباث` | `dictknife.jsonknife.relpath.relpath` | دالة |
| `ديكتكنيف_جسونكنيف_ريلباث_ريلريف` | `dictknife.jsonknife.relpath.relref` | دالة |
| `ديكتكنيف_جسونكنيف_ريلباث_فيكسباث` | `dictknife.jsonknife.relpath.fixpath` | دالة |
| `ديكتكنيف_جسونكنيف_ريلباث_فيكسريف` | `dictknife.jsonknife.relpath.fixref` | دالة |
| `ديكتكنيف_جسونكنيف_ريلباث_نورمباث` | `dictknife.jsonknife.relpath.normpath` | دالة |
| `ديكتكنيف_جسونكنيف_سيبارات` | `dictknife.jsonknife.separate` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سكانير` | `dictknife.jsonknife.separator.Scanner` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سكانير_ريف_والكير` | `dictknife.jsonknife.separator.Scanner.ref_walker` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سكانير_سكان` | `dictknife.jsonknife.separator.Scanner.scan` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سيباراتور` | `dictknife.jsonknife.separator.Separator` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سيباراتور_سكانير` | `dictknife.jsonknife.separator.Separator.scanner` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سيباراتور_سيبارات` | `dictknife.jsonknife.separator.Separator.separate` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_سيباراتور_يميتير` | `dictknife.jsonknife.separator.Separator.emitter` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_يميتير` | `dictknife.jsonknife.separator.Emitter` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_يميتير_ريف_والكير` | `dictknife.jsonknife.separator.Emitter.ref_walker` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_يميتير_يميت` | `dictknife.jsonknife.separator.Emitter.emit` | دالة |
| `ديكتكنيف_جسونكنيف_سيباراتور_يميتير_يميت_مين` | `dictknife.jsonknife.separator.Emitter.emit_main` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_فلاتينير` | `dictknife.jsonknife.lifting.Flattener` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_فلاتينير_ريتورن_ديفينيتيون` | `dictknife.jsonknife.lifting.Flattener.return_definition` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_فلاتينير_عند_اري_يملك_عناصر` | `dictknife.jsonknife.lifting.Flattener.on_array_has_items` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_فلاتينير_عند_وبجيكت_يملك_بروبيرتيس` | `dictknife.jsonknife.lifting.Flattener.on_object_has_properties` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_فلاتينير_يكستراكت` | `dictknife.jsonknife.lifting.Flattener.extract` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير` | `dictknife.jsonknife.lifting.Handler` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_أضف_اري_عنصر` | `dictknife.jsonknife.lifting.Handler.add_array_item` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_أضف_اسم` | `dictknife.jsonknife.lifting.Handler.add_name` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_اسحب_اسم` | `dictknife.jsonknife.lifting.Handler.pop_name` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_ساف_اري` | `dictknife.jsonknife.lifting.Handler.save_array` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_ساف_وبجيكت` | `dictknife.jsonknife.lifting.Handler.save_object` | دالة |
| `ديكتكنيف_جسونكنيف_ليفتينج_هاندلير_فول_اسم` | `dictknife.jsonknife.lifting.Handler.full_name` | دالة |
| `ديكتكنيف_جسونكنيف_ميرج_ميرج` | `dictknife.jsonknife.merge.merge` | دالة |
| `ديكتكنيف_جسونكنيف_يكسامبل_حالة` | `dictknife.jsonknife.example.State` | دالة |
| `ديكتكنيف_جسونكنيف_يكسامبل_يكستراكت` | `dictknife.jsonknife.example.extract` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباند` | `dictknife.jsonknife.expand` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_ديتيكت_سيركور_ريفيرينك` | `dictknife.jsonknife.expander.detect_circur_reference` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_يكسباندير` | `dictknife.jsonknife.expander.Expander` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_يكسباندير_اكسيس` | `dictknife.jsonknife.expander.Expander.access` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_يكسباندير_ريف_والكينج` | `dictknife.jsonknife.expander.Expander.ref_walking` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_يكسباندير_يكسباند` | `dictknife.jsonknife.expander.Expander.expand` | دالة |
| `ديكتكنيف_جسونكنيف_يكسباندير_يكسباندير_يكسباند_سوبارت` | `dictknife.jsonknife.expander.Expander.expand_subpart` | دالة |
| `ديكتكنيف_جويسينج_جويس` | `dictknife.guessing.guess` | دالة |
| `ديكتكنيف_جويسينج_جويسير` | `dictknife.guessing.Guesser` | دالة |
| `ديكتكنيف_جويسينج_جويسير_جويس` | `dictknife.guessing.Guesser.guess` | دالة |
| `ديكتكنيف_جويسينج_جويسير_جويس_افتراضي` | `dictknife.guessing.Guesser.guess_default` | دالة |
| `ديكتكنيف_جويسينج_جويسير_هل_صحيح` | `dictknife.guessing.Guesser.is_int` | دالة |
| `ديكتكنيف_جويسينج_جويسير_هل_عشري` | `dictknife.guessing.Guesser.is_float` | دالة |
| `ديكتكنيف_جويسينج_جويسير_هل_قائمة` | `dictknife.guessing.Guesser.is_list` | دالة |
| `ديكتكنيف_جويسينج_جويسير_هل_قاموس` | `dictknife.guessing.Guesser.is_dict` | دالة |
| `ديكتكنيف_جويسينج_جويسير_هل_منطقي` | `dictknife.guessing.Guesser.is_bool` | دالة |
| `ديكتكنيف_سواجيركنيف_سطّح_سطّح` | `dictknife.swaggerknife.flatten.flatten` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_ميجراتيون` | `dictknife.swaggerknife.migration.Migration` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_ميجراتيون_ترانسفورم` | `dictknife.swaggerknife.migration.Migration.transform` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_ميجراتيون_ديفير` | `dictknife.swaggerknife.migration.Migration.differ` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_ميجراتيون_ميجرات` | `dictknife.swaggerknife.migration.Migration.migrate` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_ميجراتيون_وبداتير` | `dictknife.swaggerknife.migration.Migration.updater` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_هل_يمبتي` | `dictknife.swaggerknife.migration.is_empty` | دالة |
| `ديكتكنيف_سواجيركنيف_ميجراتيون_هل_يمبتي_كوليكتيون` | `dictknife.swaggerknife.migration.is_empty_collection` | دالة |
| `ديكتكنيف_كليوتيلس_تراسيباك_شورتلي` | `dictknife.cliutils.traceback_shortly` | دالة |
| `ديكتكنيف_كليوتيلس_يكسترارجومينتس_يكسترا_ارجومينتس_بارسيرس` | `dictknife.cliutils.extraarguments.ExtraArgumentsParsers` | دالة |
| `ديكتكنيف_كليوتيلس_يكسترارجومينتس_يكسترا_ارجومينتس_بارسيرس_أضف_بارسير` | `dictknife.cliutils.extraarguments.ExtraArgumentsParsers.add_parser` | دالة |
| `ديكتكنيف_كليوتيلس_يكسترارجومينتس_يكسترا_ارجومينتس_بارسيرس_اس_يبيلوج` | `dictknife.cliutils.extraarguments.ExtraArgumentsParsers.as_epilog` | دالة |
| `ديكتكنيف_كليوتيلس_يكسترارجومينتس_يكسترا_ارجومينتس_بارسيرس_بارس_ارجس` | `dictknife.cliutils.extraarguments.ExtraArgumentsParsers.parse_args` | دالة |
| `ديكتكنيف_كليوتيلس_يكسترارجومينتس_يكسترا_ارجومينتس_بارسيرس_بيند` | `dictknife.cliutils.extraarguments.ExtraArgumentsParsers.bind` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_بوندل` | `dictknife.commands.jsonknife.bundle` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_ديريف` | `dictknife.commands.jsonknife.deref` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_سيبارات` | `dictknife.commands.jsonknife.separate` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_سيليكت` | `dictknife.commands.jsonknife.select` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_كوت` | `dictknife.commands.jsonknife.cut` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_مين` | `dictknife.commands.jsonknife.main` | دالة |
| `ديكتكنيف_كوماندس_جسونكنيف_يكسامبليس` | `dictknife.commands.jsonknife.examples` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_ترانسفورم` | `dictknife.commands.dictknife.transform` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_ديف` | `dictknife.commands.dictknife.diff` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_شاب` | `dictknife.commands.dictknife.shape` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_شرينك` | `dictknife.commands.dictknife.shrink` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_كات` | `dictknife.commands.dictknife.cat` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_مكديكت` | `dictknife.commands.dictknife.mkdict` | دالة |
| `ديكتكنيف_كوماندس_ديكتكنيف_مين` | `dictknife.commands.dictknife.main` | دالة |
| `ديكتكنيف_لانغيلبيرس_اس_جسونبوينتير` | `dictknife.langhelpers.as_jsonpointer` | دالة |
| `ديكتكنيف_لانغيلبيرس_اس_مسار_نود` | `dictknife.langhelpers.as_path_node` | دالة |
| `ديكتكنيف_لانغيلبيرس_بيرسبليت` | `dictknife.langhelpers.pairrsplit` | دالة |
| `ديكتكنيف_لانغيلبيرس_بيرسبليت_2` | `dictknife.langhelpers.pairsplit` | دالة |
| `ديكتكنيف_لانغيلبيرس_ريفي` | `dictknife.langhelpers.reify` | دالة |
| `ديكتكنيف_لودينج_تومل_حمّل` | `dictknife.loading.toml.load` | دالة |
| `ديكتكنيف_لودينج_تومل_فرّغ` | `dictknife.loading.toml.dump` | دالة |
| `ديكتكنيف_لودينج_جسون_حمّل` | `dictknife.loading.json.load` | دالة |
| `ديكتكنيف_لودينج_جسون_فرّغ` | `dictknife.loading.json.dump` | دالة |
| `ديكتكنيف_لودينج_جلب_فورماتس` | `dictknife.loading.get_formats` | دالة |
| `ديكتكنيف_لودينج_جلب_وبينير` | `dictknife.loading.get_opener` | دالة |
| `ديكتكنيف_لودينج_جلب_ونكنون` | `dictknife.loading.get_unknown` | دالة |
| `ديكتكنيف_لودينج_دومبير` | `dictknife.loading.Dumper` | دالة |
| `ديكتكنيف_لودينج_دومبير_أضف_فورمات` | `dictknife.loading.Dumper.add_format` | دالة |
| `ديكتكنيف_لودينج_دومبير_دومبس` | `dictknife.loading.Dumper.dumps` | دالة |
| `ديكتكنيف_لودينج_دومبير_دومبفيل` | `dictknife.loading.Dumper.dumpfile` | دالة |
| `ديكتكنيف_لودينج_دومبير_فرّغ` | `dictknife.loading.Dumper.dump` | دالة |
| `ديكتكنيف_لودينج_ديسباتشير` | `dictknife.loading.Dispatcher` | دالة |
| `ديكتكنيف_لودينج_ديسباتشير_أضف_فورمات` | `dictknife.loading.Dispatcher.add_format` | دالة |
| `ديكتكنيف_لودينج_ديسباتشير_جويس_فورمات` | `dictknife.loading.Dispatcher.guess_format` | دالة |
| `ديكتكنيف_لودينج_ديسباتشير_ديسباتش` | `dictknife.loading.Dispatcher.dispatch` | دالة |
| `ديكتكنيف_لودينج_راو_حمّل` | `dictknife.loading.raw.load` | دالة |
| `ديكتكنيف_لودينج_راو_سيتوب_يكسترا_بارسير` | `dictknife.loading.raw.setup_extra_parser` | دالة |
| `ديكتكنيف_لودينج_راو_فرّغ` | `dictknife.loading.raw.dump` | دالة |
| `ديكتكنيف_لودينج_سبريدشيت_جويس` | `dictknife.loading.spreadsheet.guess` | دالة |
| `ديكتكنيف_لودينج_سبريدشيت_جويسيد` | `dictknife.loading.spreadsheet.Guessed` | دالة |
| `ديكتكنيف_لودينج_سبريدشيت_حمّل` | `dictknife.loading.spreadsheet.load` | دالة |
| `ديكتكنيف_لودينج_سبريدشيت_فرّغ` | `dictknife.loading.spreadsheet.dump` | دالة |
| `ديكتكنيف_لودينج_سبريدشيت_نوت_افتح` | `dictknife.loading.spreadsheet.not_open` | دالة |
| `ديكتكنيف_لودينج_سيتوب` | `dictknife.loading.setup` | دالة |
| `ديكتكنيف_لودينج_كسف_حمّل` | `dictknife.loading.csv.load` | دالة |
| `ديكتكنيف_لودينج_كسف_سيتوب_يكسترا_بارسير` | `dictknife.loading.csv.setup_extra_parser` | دالة |
| `ديكتكنيف_لودينج_كسف_فرّغ` | `dictknife.loading.csv.dump` | دالة |
| `ديكتكنيف_لودينج_لودير` | `dictknife.loading.Loader` | دالة |
| `ديكتكنيف_لودينج_لودير_أضف_فورمات` | `dictknife.loading.Loader.add_format` | دالة |
| `ديكتكنيف_لودينج_لودير_حمّل` | `dictknife.loading.Loader.load` | دالة |
| `ديكتكنيف_لودينج_لودير_لودس` | `dictknife.loading.Loader.loads` | دالة |
| `ديكتكنيف_لودينج_لودير_لودفيل` | `dictknife.loading.Loader.loadfile` | دالة |
| `ديكتكنيف_لودينج_مد_حمّل` | `dictknife.loading.md.load` | دالة |
| `ديكتكنيف_لودينج_مد_فرّغ` | `dictknife.loading.md.dump` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_سطّح_سيتوب` | `dictknife.loading.modification.flatten.setup` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_كومباكت_سيتوب` | `dictknife.loading.modification.compact.setup` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_هل_وسيد` | `dictknife.loading.modification.is_used` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_وس` | `dictknife.loading.modification.use` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_ونيسكاب_ورل_سيتوب` | `dictknife.loading.modification.unescape_url.setup` | دالة |
| `ديكتكنيف_لودينج_موديفيكاتيون_ونيسكاب_ونيكود_سيتوب` | `dictknife.loading.modification.unescape_unicode.setup` | دالة |
| `ديكتكنيف_لودينج_يامل_حمّل` | `dictknife.loading.yaml.load` | دالة |
| `ديكتكنيف_لودينج_يامل_فرّغ` | `dictknife.loading.yaml.dump` | دالة |
| `ديكتكنيف_لودينج_ينف_بارس_قيمة` | `dictknife.loading.env.parse_value` | دالة |
| `ديكتكنيف_لودينج_ينف_حمّل` | `dictknife.loading.env.load` | دالة |
| `ديكتكنيف_لودينج_ينف_يميت_ينفيرون` | `dictknife.loading.env.emit_environ` | دالة |
| `ديكتكنيف_مكديكت_توكينيز` | `dictknife.mkdict.tokenize` | دالة |
| `ديكتكنيف_مكديكت_مكديكت` | `dictknife.mkdict.mkdict` | دالة |
| `ديكتكنيف_نامينج_باسكالكاس` | `dictknife.naming.pascalcase` | دالة |
| `ديكتكنيف_نامينج_تيتليز` | `dictknife.naming.titleize` | دالة |
| `ديكتكنيف_نامينج_سناكيكاس` | `dictknife.naming.snakecase` | دالة |
| `ديكتكنيف_نامينج_كاميلكاس` | `dictknife.naming.camelcase` | دالة |
| `ديكتكنيف_نامينج_كيبابكاس` | `dictknife.naming.kebabcase` | دالة |
| `ديكتكنيف_نامينج_نورماليز` | `dictknife.naming.normalize` | دالة |
| `ديكتكنيف_نامينج_ونتيتليز` | `dictknife.naming.untitleize` | دالة |
| `ديكتكنيف_والكيرس_بيانات_هاندلير` | `dictknife.walkers.DataHandler` | دالة |
| `ديكتكنيف_والكيرس_بيانات_هاندلير_يدينتيتي` | `dictknife.walkers.DataHandler.identity` | دالة |
| `ديكتكنيف_والكيرس_ريك_مسار_كونتيكست` | `dictknife.walkers.RecPathContext` | دالة |
| `ديكتكنيف_والكيرس_سيمبل_كونتيكست` | `dictknife.walkers.SimpleContext` | دالة |
| `ديكتكنيف_والكيرس_سيمبل_كونتيكست_اسحب` | `dictknife.walkers.SimpleContext.pop` | دالة |
| `ديكتكنيف_والكيرس_سيمبل_كونتيكست_بوش` | `dictknife.walkers.SimpleContext.push` | دالة |
| `ديكتكنيف_والكيرس_سيمبل_كونتيكست_جديد_تشيلد` | `dictknife.walkers.SimpleContext.new_child` | دالة |
| `ديكتكنيف_والكيرس_قاموس_والكير` | `dictknife.walkers.DictWalker` | دالة |
| `ديكتكنيف_والكيرس_قاموس_والكير_إنشاء_كونتيكست` | `dictknife.walkers.DictWalker.create_context` | دالة |
| `ديكتكنيف_والكيرس_قاموس_والكير_عند_فاوند` | `dictknife.walkers.DictWalker.on_found` | دالة |
| `ديكتكنيف_والكيرس_قاموس_والكير_كرر` | `dictknife.walkers.DictWalker.iterate` | دالة |
| `ديكتكنيف_والكيرس_قاموس_والكير_والك` | `dictknife.walkers.DictWalker.walk` | دالة |
| `ديكتكنيف_والكيرس_كونتينير_هاندلير` | `dictknife.walkers.ContainerHandler` | دالة |
| `ديكتكنيف_والكيرس_كونتينير_هاندلير_يدينتيتي` | `dictknife.walkers.ContainerHandler.identity` | دالة |
| `ديكتكنيف_والكيرس_مسار_كونتيكست` | `dictknife.walkers.PathContext` | دالة |
| `ديكتكنيف_والكيرس_مسار_كونتيكست_اسحب` | `dictknife.walkers.PathContext.pop` | دالة |
| `ديكتكنيف_والكيرس_مسار_كونتيكست_بوش` | `dictknife.walkers.PathContext.push` | دالة |
| `ديكتكنيف_وبيراتورس_أي` | `dictknife.operators.Any` | دالة |
| `ديكتكنيف_وبيراتورس_ابلي` | `dictknife.operators.apply` | دالة |
| `ديكتكنيف_وبيراتورس_اند` | `dictknife.operators.And` | دالة |
| `ديكتكنيف_وبيراتورس_ريبر` | `dictknife.operators.repr` | دالة |
| `ديكتكنيف_وبيراتورس_ريجيكسب` | `dictknife.operators.Regexp` | دالة |
| `ديكتكنيف_وبيراتورس_نوت` | `dictknife.operators.Not` | دالة |
| `ديكتكنيف_وبيراتورس_ور` | `dictknife.operators.Or` | دالة |
| `ديكتكنيف_جسونكنيف_بوندلير_TYPE_تشيكينج` | `dictknife.jsonknife.bundler.TYPE_CHECKING` | ثابت |
