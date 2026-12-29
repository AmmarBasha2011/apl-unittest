Last updated: 2026-12-06

# مكتبة unittest للغة APL

كلمات عربية إضافية للغة APL (unittest).

## التثبيت

```
عمار مكتبة تحميل unittest
```

أو من داخل مشروعك:

```apl
استورد unittest
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `setUp` | `setUp` | دالة |
| `tearDown` | `tearDown` | دالة |
| `setUpClass` | `setUpClass` | دالة |
| `tearDownClass` | `tearDownClass` | دالة |
| `assertEqual` | `assertEqual` | دالة |
| `assertNotEqual` | `assertNotEqual` | دالة |
| `assertTrue` | `assertTrue` | دالة |
| `assertFalse` | `assertFalse` | دالة |
| `assertIs` | `assertIs` | دالة |
| `assertIsNot` | `assertIsNot` | دالة |
| `assertIsNone` | `assertIsNone` | دالة |
| `assertIsNotNone` | `assertIsNotNone` | دالة |
| `assertIn` | `assertIn` | دالة |
| `assertNotIn` | `assertNotIn` | دالة |
| `assertIsInstance` | `assertIsInstance` | دالة |
| `assertNotIsInstance` | `assertNotIsInstance` | دالة |
| `assertRaises` | `assertRaises` | دالة |
| `assertRaisesRegex` | `assertRaisesRegex` | دالة |
| `assertWarns` | `assertWarns` | دالة |
| `assertWarnsRegex` | `assertWarnsRegex` | دالة |
| `assertLogs` | `assertLogs` | دالة |
| `assertAlmostEqual` | `assertAlmostEqual` | دالة |
| `assertNotAlmostEqual` | `assertNotAlmostEqual` | دالة |
| `assertGreater` | `assertGreater` | دالة |
| `assertGreaterEqual` | `assertGreaterEqual` | دالة |
| `assertLess` | `assertLess` | دالة |
| `assertLessEqual` | `assertLessEqual` | دالة |
| `assertRegex` | `assertRegex` | دالة |
| `assertNotRegex` | `assertNotRegex` | دالة |
| `assertCountEqual` | `assertCountEqual` | دالة |
| `assertMultiLineEqual` | `assertMultiLineEqual` | دالة |
| `assertSequenceEqual` | `assertSequenceEqual` | دالة |
| `assertListEqual` | `assertListEqual` | دالة |
| `assertTupleEqual` | `assertTupleEqual` | دالة |
| `assertSetEqual` | `assertSetEqual` | دالة |
| `assertDictEqual` | `assertDictEqual` | دالة |
| `ساوي` | `assertEqual` | دالة |
| `لا_ساوي` | `assertNotEqual` | دالة |
| `تأكيد` | `assertTrue` | دالة |
| `خطأ_اختبار` | `assertFalse` | دالة |
| `هو` | `assertIs` | دالة |
| `ليس_هو` | `assertIsNot` | دالة |
| `لا_شيء` | `assertIsNone` | دالة |
| `ليس_لا_شيء` | `assertIsNotNone` | دالة |
| `في_اختبار` | `assertIn` | دالة |
| `ليس_في` | `assertNotIn` | دالة |
| `من_نوع` | `assertIsInstance` | دالة |
| `ليس_من_نوع` | `assertNotIsInstance` | دالة |
| `يرفع` | `assertRaises` | دالة |
| `يرفع_نمط` | `assertRaisesRegex` | دالة |
| `يحذر` | `assertWarns` | دالة |
| `يحذر_نمط` | `assertWarnsRegex` | دالة |
| `يسجل` | `assertLogs` | دالة |
| `تقريبا` | `assertAlmostEqual` | دالة |
| `ليس_تقريبا` | `assertNotAlmostEqual` | دالة |
| `أكبر_اختبار` | `assertGreater` | دالة |
| `أكبر_أو_يساوي` | `assertGreaterEqual` | دالة |
| `أصغر_اختبار` | `assertLess` | دالة |
| `أصغر_أو_يساوي` | `assertLessEqual` | دالة |
| `يطابق_نمط` | `assertRegex` | دالة |
| `لا_يطابق_نمط` | `assertNotRegex` | دالة |
| `نفس_العدد` | `assertCountEqual` | دالة |
| `نفس_السطر` | `assertMultiLineEqual` | دالة |
| `نفس_التسلسل` | `assertSequenceEqual` | دالة |
| `نفس_القائمة` | `assertListEqual` | دالة |
| `نفس_الصف` | `assertTupleEqual` | دالة |
| `نفس_المجموعة` | `assertSetEqual` | دالة |
| `نفس_القاموس` | `assertDictEqual` | دالة |
| `أضف_اختبار` | `testSuite.addTest` | دالة |
| `شغل_اختبارات` | `unittest.TextTestRunner` | دالة |
| `نفذ_اختبار` | `testRunner.run` | دالة |
| `رئيسي` | `unittest.main` | دالة |
| `تخطى` | `unittest.skip` | دالة |
| `تخطى_إذا` | `unittest.skipIf` | دالة |
| `تخطى_ما_لم` | `unittest.skipUnless` | دالة |
| `فشل_متوقع` | `unittest.expectedFailure` | دالة |
| `mock` | `unittest.mock` | دالة |
| `Mock` | `unittest.mock.Mock` | دالة |
| `MagicMock` | `unittest.mock.MagicMock` | دالة |
| `تصحيح_اختبار` | `unittest.mock.patch` | دالة |
| `patch.object` | `unittest.mock.patch.object` | دالة |
| `صحيح` | `assertTrue` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `unittest_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
