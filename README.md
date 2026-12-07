# مكتبة puresnmp للغة APL

مكتبة puresnmp للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `puresnmp`.

## التثبيت

```
عمار مكتبة تحميل puresnmp
```

أو من داخل مشروعك:

```apl
استورد puresnmp
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `puresnmp`، فلازم تكون متسطبة:

```
pip install puresnmp
```

## الكلمات اللي بتضيفها

**262 عنصراً عربياً** (الدوال: 184، الثوابت: 78).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بوريسنمب_أنواع_جاوج` | `puresnmp.types.Gauge` | دالة |
| `بوريسنمب_أنواع_كاونتير` | `puresnmp.types.Counter` | دالة |
| `بوريسنمب_أنواع_كاونتير_64` | `puresnmp.types.Counter64` | دالة |
| `بوريسنمب_أنواع_مين` | `puresnmp.types.main` | دالة |
| `بوريسنمب_أنواع_نساب_ادريس` | `puresnmp.types.NsapAddress` | دالة |
| `بوريسنمب_أنواع_وباكوي` | `puresnmp.types.Opaque` | دالة |
| `بوريسنمب_أنواع_وقت_تيكس` | `puresnmp.types.TimeTicks` | دالة |
| `بوريسنمب_أنواع_وقت_تيكس_بيثونيز` | `puresnmp.types.TimeTicks.pythonize` | دالة |
| `بوريسنمب_أنواع_يب_ادريس` | `puresnmp.types.IpAddress` | دالة |
| `بوريسنمب_أنواع_يب_ادريس_ديكود_راو` | `puresnmp.types.IpAddress.decode_raw` | دالة |
| `بوريسنمب_أنواع_يب_ادريس_ينكود_راو` | `puresnmp.types.IpAddress.encode_raw` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف` | `puresnmp.api.pythonic.PyWrapper` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_بولكتابل` | `puresnmp.api.pythonic.PyWrapper.bulktable` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_بولكجيت` | `puresnmp.api.pythonic.PyWrapper.bulkget` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_بولكوالك` | `puresnmp.api.pythonic.PyWrapper.bulkwalk` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_تابل` | `puresnmp.api.pythonic.PyWrapper.table` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_جلب` | `puresnmp.api.pythonic.PyWrapper.get` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_جيتنيكست` | `puresnmp.api.pythonic.PyWrapper.getnext` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_ضبط` | `puresnmp.api.pythonic.PyWrapper.set` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_مولتيجيت` | `puresnmp.api.pythonic.PyWrapper.multiget` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_مولتيسيت` | `puresnmp.api.pythonic.PyWrapper.multiset` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_مولتيوالك` | `puresnmp.api.pythonic.PyWrapper.multiwalk` | دالة |
| `بوريسنمب_ابي_بيثونيك_بي_غلاف_والك` | `puresnmp.api.pythonic.PyWrapper.walk` | دالة |
| `بوريسنمب_ابي_بيثونيك_تراب_معلومات` | `puresnmp.api.pythonic.TrapInfo` | دالة |
| `بوريسنمب_ابي_راو_ديدوبيد_فاربيندس` | `puresnmp.api.raw.deduped_varbinds` | دالة |
| `بوريسنمب_ابي_راو_ريجيستير_تراب_رد_نداء` | `puresnmp.api.raw.register_trap_callback` | دالة |
| `بوريسنمب_ابي_راو_كلينت` | `puresnmp.api.raw.Client` | دالة |
| `بوريسنمب_ابي_راو_كلينت_إعداد` | `puresnmp.api.raw.ClientConfig` | دالة |
| `بوريسنمب_ابي_راو_كلينت_بولكتابل` | `puresnmp.api.raw.Client.bulktable` | دالة |
| `بوريسنمب_ابي_راو_كلينت_بولكجيت` | `puresnmp.api.raw.Client.bulkget` | دالة |
| `بوريسنمب_ابي_راو_كلينت_بولكوالك` | `puresnmp.api.raw.Client.bulkwalk` | دالة |
| `بوريسنمب_ابي_راو_كلينت_تابل` | `puresnmp.api.raw.Client.table` | دالة |
| `بوريسنمب_ابي_راو_كلينت_جلب` | `puresnmp.api.raw.Client.get` | دالة |
| `بوريسنمب_ابي_راو_كلينت_جيتنيكست` | `puresnmp.api.raw.Client.getnext` | دالة |
| `بوريسنمب_ابي_راو_كلينت_ريكونفيجور` | `puresnmp.api.raw.Client.reconfigure` | دالة |
| `بوريسنمب_ابي_راو_كلينت_ضبط` | `puresnmp.api.raw.Client.set` | دالة |
| `بوريسنمب_ابي_راو_كلينت_كونفيجور` | `puresnmp.api.raw.Client.configure` | دالة |
| `بوريسنمب_ابي_راو_كلينت_مولتيجيت` | `puresnmp.api.raw.Client.multiget` | دالة |
| `بوريسنمب_ابي_راو_كلينت_مولتيجيتنيكست` | `puresnmp.api.raw.Client.multigetnext` | دالة |
| `بوريسنمب_ابي_راو_كلينت_مولتيسيت` | `puresnmp.api.raw.Client.multiset` | دالة |
| `بوريسنمب_ابي_راو_كلينت_مولتيوالك` | `puresnmp.api.raw.Client.multiwalk` | دالة |
| `بوريسنمب_ابي_راو_كلينت_والك` | `puresnmp.api.raw.Client.walk` | دالة |
| `بوريسنمب_ابي_راو_كونتيكست` | `puresnmp.api.raw.Context` | دالة |
| `بوريسنمب_ادت_V_3_أعلام` | `puresnmp.adt.V3Flags` | دالة |
| `بوريسنمب_ادت_V_3_أعلام_ديكود` | `puresnmp.adt.V3Flags.decode` | دالة |
| `بوريسنمب_ادت_بلين_ميساج` | `puresnmp.adt.PlainMessage` | دالة |
| `بوريسنمب_ادت_سكوبيد_PDU` | `puresnmp.adt.ScopedPDU` | دالة |
| `بوريسنمب_ادت_سكوبيد_PDU_اس_سنمب_نوع` | `puresnmp.adt.ScopedPDU.as_snmp_type` | دالة |
| `بوريسنمب_ادت_سكوبيد_PDU_بريتي` | `puresnmp.adt.ScopedPDU.pretty` | دالة |
| `بوريسنمب_ادت_سكوبيد_PDU_ديكود` | `puresnmp.adt.ScopedPDU.decode` | دالة |
| `بوريسنمب_ادت_ميساج` | `puresnmp.adt.Message` | دالة |
| `بوريسنمب_ادت_ميساج_بريتي` | `puresnmp.adt.Message.pretty` | دالة |
| `بوريسنمب_ادت_ميساج_ديكود` | `puresnmp.adt.Message.decode` | دالة |
| `بوريسنمب_ادت_ميساج_فروم_تسلسل` | `puresnmp.adt.Message.from_sequence` | دالة |
| `بوريسنمب_ادت_هيدير_بيانات` | `puresnmp.adt.HeaderData` | دالة |
| `بوريسنمب_ادت_هيدير_بيانات_اس_سنمب_نوع` | `puresnmp.adt.HeaderData.as_snmp_type` | دالة |
| `بوريسنمب_ادت_هيدير_بيانات_بريتي` | `puresnmp.adt.HeaderData.pretty` | دالة |
| `بوريسنمب_ادت_ينكريبتيد_ميساج` | `puresnmp.adt.EncryptedMessage` | دالة |
| `بوريسنمب_بدو_PDU` | `puresnmp.pdu.PDU` | دالة |
| `بوريسنمب_بدو_PDU_بريتي` | `puresnmp.pdu.PDU.pretty` | دالة |
| `بوريسنمب_بدو_PDU_ديكود_راو` | `puresnmp.pdu.PDU.decode_raw` | دالة |
| `بوريسنمب_بدو_PDU_كونتينت` | `puresnmp.pdu.PDUContent` | دالة |
| `بوريسنمب_بدو_PDU_ينكود_راو` | `puresnmp.pdu.PDU.encode_raw` | دالة |
| `بوريسنمب_بدو_بولك_جلب_ريكويست` | `puresnmp.pdu.BulkGetRequest` | دالة |
| `بوريسنمب_بدو_بولك_جلب_ريكويست_بريتي` | `puresnmp.pdu.BulkGetRequest.pretty` | دالة |
| `بوريسنمب_بدو_تراب` | `puresnmp.pdu.Trap` | دالة |
| `بوريسنمب_بدو_جلب_التالي_ريكويست` | `puresnmp.pdu.GetNextRequest` | دالة |
| `بوريسنمب_بدو_جلب_ريسبونس` | `puresnmp.pdu.GetResponse` | دالة |
| `بوريسنمب_بدو_جلب_ريكويست` | `puresnmp.pdu.GetRequest` | دالة |
| `بوريسنمب_بدو_ريبورت` | `puresnmp.pdu.Report` | دالة |
| `بوريسنمب_بدو_ضبط_ريكويست` | `puresnmp.pdu.SetRequest` | دالة |
| `بوريسنمب_بدو_نهاية_من_ميب_عرض` | `puresnmp.pdu.EndOfMibView` | دالة |
| `بوريسنمب_بدو_نو_سوتش_وبجيكت` | `puresnmp.pdu.NoSuchObject` | دالة |
| `بوريسنمب_بدو_نو_سوتش_ينستانك` | `puresnmp.pdu.NoSuchInstance` | دالة |
| `بوريسنمب_بدو_ينفورم_ريكويست` | `puresnmp.pdu.InformRequest` | دالة |
| `بوريسنمب_بلوجينس_اوث_T_اوث` | `puresnmp.plugins.auth.TAuth` | دالة |
| `بوريسنمب_بلوجينس_اوث_T_اوث_اوثينتيكات_اوتجوينج_ميساج` | `puresnmp.plugins.auth.TAuth.authenticate_outgoing_message` | دالة |
| `بوريسنمب_بلوجينس_اوث_T_اوث_اوثينتيكات_ينكومينج_ميساج` | `puresnmp.plugins.auth.TAuth.authenticate_incoming_message` | دالة |
| `بوريسنمب_بلوجينس_اوث_إنشاء` | `puresnmp.plugins.auth.create` | دالة |
| `بوريسنمب_بلوجينس_اوث_هل_فاليد_اوث_مود` | `puresnmp.plugins.auth.is_valid_auth_mod` | دالة |
| `بوريسنمب_بلوجينس_بريف_T_بريف` | `puresnmp.plugins.priv.TPriv` | دالة |
| `بوريسنمب_بلوجينس_بريف_T_بريف_ديكريبت_بيانات` | `puresnmp.plugins.priv.TPriv.decrypt_data` | دالة |
| `بوريسنمب_بلوجينس_بريف_T_بريف_ينكريبت_بيانات` | `puresnmp.plugins.priv.TPriv.encrypt_data` | دالة |
| `بوريسنمب_بلوجينس_بريف_إنشاء` | `puresnmp.plugins.priv.create` | دالة |
| `بوريسنمب_بلوجينس_بريف_هل_فاليد_بريف_مود` | `puresnmp.plugins.priv.is_valid_priv_mod` | دالة |
| `بوريسنمب_بلوجينس_بريف_ينكريبتيون_نتيجة` | `puresnmp.plugins.priv.EncryptionResult` | دالة |
| `بوريسنمب_بلوجينس_بلوجينباس_ديسكوفير_بلوجينس` | `puresnmp.plugins.pluginbase.discover_plugins` | دالة |
| `بوريسنمب_بلوجينس_بلوجينباس_لودير` | `puresnmp.plugins.pluginbase.Loader` | دالة |
| `بوريسنمب_بلوجينس_بلوجينباس_لودير_إنشاء` | `puresnmp.plugins.pluginbase.Loader.create` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_T_سيكوريتي_بلوجين` | `puresnmp.plugins.security.TSecurityPlugin` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_T_سيكوريتي_بلوجين_إنشاء` | `puresnmp.plugins.security.TSecurityPlugin.create` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_إنشاء` | `puresnmp.plugins.security.create` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_سيكوريتي_موديل` | `puresnmp.plugins.security.SecurityModel` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_سيكوريتي_موديل_بروسيس_ينكومينج_ميساج` | `puresnmp.plugins.security.SecurityModel.process_incoming_message` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_سيكوريتي_موديل_جينيرات_ريكويست_ميساج` | `puresnmp.plugins.security.SecurityModel.generate_request_message` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_سيكوريتي_موديل_سيند_ديسكوفيري_ميساج` | `puresnmp.plugins.security.SecurityModel.send_discovery_message` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_سيكوريتي_موديل_ضبط_ينجين_تيمينج` | `puresnmp.plugins.security.SecurityModel.set_engine_timing` | دالة |
| `بوريسنمب_بلوجينس_سيكوريتي_هل_فاليد_سيك_بلوجين` | `puresnmp.plugins.security.is_valid_sec_plugin` | دالة |
| `بوريسنمب_بلوجينس_مبم_TMPM_بلوجين` | `puresnmp.plugins.mpm.TMPMPlugin` | دالة |
| `بوريسنمب_بلوجينس_مبم_TMPM_بلوجين_إنشاء` | `puresnmp.plugins.mpm.TMPMPlugin.create` | دالة |
| `بوريسنمب_بلوجينس_مبم_إنشاء` | `puresnmp.plugins.mpm.create` | دالة |
| `بوريسنمب_بلوجينس_مبم_مجرد_ينكودينج_نتيجة` | `puresnmp.plugins.mpm.AbstractEncodingResult` | دالة |
| `بوريسنمب_بلوجينس_مبم_ميساج_بروسيسينج_موديل` | `puresnmp.plugins.mpm.MessageProcessingModel` | دالة |
| `بوريسنمب_بلوجينس_مبم_ميساج_بروسيسينج_موديل_ديكود` | `puresnmp.plugins.mpm.MessageProcessingModel.decode` | دالة |
| `بوريسنمب_بلوجينس_مبم_ميساج_بروسيسينج_موديل_ينكود` | `puresnmp.plugins.mpm.MessageProcessingModel.encode` | دالة |
| `بوريسنمب_بلوجينس_مبم_هل_فاليد_مبم_بلوجين` | `puresnmp.plugins.mpm.is_valid_mpm_plugin` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_تراب_ريسيفير_بروتوكول` | `puresnmp.transport.SNMPTrapReceiverProtocol` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_تراب_ريسيفير_بروتوكول_داتاجرام_ريسيفيد` | `puresnmp.transport.SNMPTrapReceiverProtocol.datagram_received` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_تراب_ريسيفير_بروتوكول_كونيكتيون_ماد` | `puresnmp.transport.SNMPTrapReceiverProtocol.connection_made` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول` | `puresnmp.transport.SNMPClientProtocol` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول_جلب_بيانات` | `puresnmp.transport.SNMPClientProtocol.get_data` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول_خطأ_ريسيفيد` | `puresnmp.transport.SNMPClientProtocol.error_received` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول_داتاجرام_ريسيفيد` | `puresnmp.transport.SNMPClientProtocol.datagram_received` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول_كونيكتيون_لوست` | `puresnmp.transport.SNMPClientProtocol.connection_lost` | دالة |
| `بوريسنمب_ترانسبورت_SNMP_كلينت_بروتوكول_كونيكتيون_ماد` | `puresnmp.transport.SNMPClientProtocol.connection_made` | دالة |
| `بوريسنمب_ترانسبورت_T_سيندير` | `puresnmp.transport.TSender` | دالة |
| `بوريسنمب_ترانسبورت_افتراضي_تراب_هاندلير` | `puresnmp.transport.default_trap_handler` | دالة |
| `بوريسنمب_ترانسبورت_سيند_ودب` | `puresnmp.transport.send_udp` | دالة |
| `بوريسنمب_ترانسبورت_ليستين` | `puresnmp.transport.listen` | دالة |
| `بوريسنمب_ترانسبورت_يندبوينت` | `puresnmp.transport.Endpoint` | دالة |
| `بوريسنمب_تيبيفارس_سوكيت_ريسبونس` | `puresnmp.typevars.SocketResponse` | دالة |
| `بوريسنمب_تيبيفارس_سوكيت_معلومات` | `puresnmp.typevars.SocketInfo` | دالة |
| `بوريسنمب_فاربيند_بي_فار_بيند` | `puresnmp.varbind.PyVarBind` | دالة |
| `بوريسنمب_فاربيند_بي_فار_بيند_فروم_راو` | `puresnmp.varbind.PyVarBind.from_raw` | دالة |
| `بوريسنمب_فاربيند_فار_بيند` | `puresnmp.varbind.VarBind` | دالة |
| `بوريسنمب_كريدينتيالس_V1` | `puresnmp.credentials.V1` | دالة |
| `بوريسنمب_كريدينتيالس_V2C` | `puresnmp.credentials.V2C` | دالة |
| `بوريسنمب_كريدينتيالس_V3` | `puresnmp.credentials.V3` | دالة |
| `بوريسنمب_كريدينتيالس_اوث` | `puresnmp.credentials.Auth` | دالة |
| `بوريسنمب_كريدينتيالس_بريف` | `puresnmp.credentials.Priv` | دالة |
| `بوريسنمب_كريدينتيالس_كريدينتيالس` | `puresnmp.credentials.Credentials` | دالة |
| `بوريسنمب_كومباتيبيليتي_باكاج_فيرسيون` | `puresnmp.compatibility.package_version` | دالة |
| `بوريسنمب_وتيل_T_ديجيستابل` | `puresnmp.util.TDigestable` | دالة |
| `بوريسنمب_وتيل_T_ديجيستابل_انسخ` | `puresnmp.util.TDigestable.copy` | دالة |
| `بوريسنمب_وتيل_T_ديجيستابل_حدّث` | `puresnmp.util.TDigestable.update` | دالة |
| `بوريسنمب_وتيل_T_ديجيستابل_ديجيست` | `puresnmp.util.TDigestable.digest` | دالة |
| `بوريسنمب_وتيل_T_ديجيستابل_هيكسديجيست` | `puresnmp.util.TDigestable.hexdigest` | دالة |
| `بوريسنمب_وتيل_باسورد_إلى_مفتاح` | `puresnmp.util.password_to_key` | دالة |
| `بوريسنمب_وتيل_بولك_نتيجة` | `puresnmp.util.BulkResult` | دالة |
| `بوريسنمب_وتيل_تابليفي` | `puresnmp.util.tablify` | دالة |
| `بوريسنمب_وتيل_تزامن` | `puresnmp.util.sync` | دالة |
| `بوريسنمب_وتيل_تكرار_ناميسباك` | `puresnmp.util.iter_namespace` | دالة |
| `بوريسنمب_وتيل_جلب_ريكويست_يد` | `puresnmp.util.get_request_id` | دالة |
| `بوريسنمب_وتيل_جلب_ونفينيشيد_والك_ويدس` | `puresnmp.util.get_unfinished_walk_oids` | دالة |
| `بوريسنمب_وتيل_جمّع_فاربيندس` | `puresnmp.util.group_varbinds` | دالة |
| `بوريسنمب_وتيل_جينيرات_ينجين_يد_ماك` | `puresnmp.util.generate_engine_id_mac` | دالة |
| `بوريسنمب_وتيل_جينيرات_ينجين_يد_نص` | `puresnmp.util.generate_engine_id_text` | دالة |
| `بوريسنمب_وتيل_جينيرات_ينجين_يد_وكتيتس` | `puresnmp.util.generate_engine_id_octets` | دالة |
| `بوريسنمب_وتيل_جينيرات_ينجين_يد_يب` | `puresnmp.util.generate_engine_id_ip` | دالة |
| `بوريسنمب_وتيل_فاليدات_ريسبونس_يد` | `puresnmp.util.validate_response_id` | دالة |
| `بوريسنمب_وتيل_لوكاليس_مفتاح` | `puresnmp.util.localise_key` | دالة |
| `بوريسنمب_وتيل_والك_رو` | `puresnmp.util.WalkRow` | دالة |
| `بوريسنمب_يكسك_اقرأ_فقط` | `puresnmp.exc.ReadOnly` | دالة |
| `بوريسنمب_يكسك_اوثوريزاتيون_خطأ` | `puresnmp.exc.AuthorizationError` | دالة |
| `بوريسنمب_يكسك_باد_قيمة` | `puresnmp.exc.BadValue` | دالة |
| `بوريسنمب_يكسك_تو_بيج` | `puresnmp.exc.TooBig` | دالة |
| `بوريسنمب_يكسك_تو_كثير_فاربيندس` | `puresnmp.exc.TooManyVarbinds` | دالة |
| `بوريسنمب_يكسك_جين_ير` | `puresnmp.exc.GenErr` | دالة |
| `بوريسنمب_يكسك_خطأ_ريسبونس` | `puresnmp.exc.ErrorResponse` | دالة |
| `بوريسنمب_يكسك_خطأ_ريسبونس_كونستروكت` | `puresnmp.exc.ErrorResponse.construct` | دالة |
| `بوريسنمب_يكسك_ريساورك_ونافيلابل` | `puresnmp.exc.ResourceUnavailable` | دالة |
| `بوريسنمب_يكسك_سنمب_خطأ` | `puresnmp.exc.SnmpError` | دالة |
| `بوريسنمب_يكسك_فاولتي_SNMP_يمبليمينتاتيون` | `puresnmp.exc.FaultySNMPImplementation` | دالة |
| `بوريسنمب_يكسك_كوميت_فيليد` | `puresnmp.exc.CommitFailed` | دالة |
| `بوريسنمب_يكسك_مهلة` | `puresnmp.exc.Timeout` | دالة |
| `بوريسنمب_يكسك_ميسينج_بلوجين` | `puresnmp.exc.MissingPlugin` | دالة |
| `بوريسنمب_يكسك_نو_اكسيس` | `puresnmp.exc.NoAccess` | دالة |
| `بوريسنمب_يكسك_نو_سوتش_OID` | `puresnmp.exc.NoSuchOID` | دالة |
| `بوريسنمب_يكسك_نو_كريتيون` | `puresnmp.exc.NoCreation` | دالة |
| `بوريسنمب_يكسك_نوت_وريتابل` | `puresnmp.exc.NotWritable` | دالة |
| `بوريسنمب_يكسك_نوت_ين_وقت_نافذة` | `puresnmp.exc.NotInTimeWindow` | دالة |
| `بوريسنمب_يكسك_ورونج_طول` | `puresnmp.exc.WrongLength` | دالة |
| `بوريسنمب_يكسك_ورونج_قيمة` | `puresnmp.exc.WrongValue` | دالة |
| `بوريسنمب_يكسك_ورونج_نوع` | `puresnmp.exc.WrongType` | دالة |
| `بوريسنمب_يكسك_ورونج_ينكودينج` | `puresnmp.exc.WrongEncoding` | دالة |
| `بوريسنمب_يكسك_وندو_فيليد` | `puresnmp.exc.UndoFailed` | دالة |
| `بوريسنمب_يكسك_ونكنون_اوث_موديل` | `puresnmp.exc.UnknownAuthModel` | دالة |
| `بوريسنمب_يكسك_ونكنون_بريفاسي_موديل` | `puresnmp.exc.UnknownPrivacyModel` | دالة |
| `بوريسنمب_يكسك_ونكنون_سيكوريتي_موديل` | `puresnmp.exc.UnknownSecurityModel` | دالة |
| `بوريسنمب_يكسك_ونكنون_ميساج_بروسيسينج_موديل` | `puresnmp.exc.UnknownMessageProcessingModel` | دالة |
| `بوريسنمب_يكسك_يمبتي_ميساج` | `puresnmp.exc.EmptyMessage` | دالة |
| `بوريسنمب_يكسك_ينفاليد_ريسبونس_يد` | `puresnmp.exc.InvalidResponseId` | دالة |
| `بوريسنمب_يكسك_ينكونسيستينت_اسم` | `puresnmp.exc.InconsistentName` | دالة |
| `بوريسنمب_يكسك_ينكونسيستينت_قيمة` | `puresnmp.exc.InconsistentValue` | دالة |
| `بوريسنمب_أنواع_جاوج_TAG` | `puresnmp.types.Gauge.TAG` | ثابت |
| `بوريسنمب_أنواع_جاوج_تيبيكلاس` | `puresnmp.types.Gauge.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_جاوج_سيجنيد` | `puresnmp.types.Gauge.SIGNED` | ثابت |
| `بوريسنمب_أنواع_كاونتير_64_TAG` | `puresnmp.types.Counter64.TAG` | ثابت |
| `بوريسنمب_أنواع_كاونتير_64_تيبيكلاس` | `puresnmp.types.Counter64.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_كاونتير_64_سيجنيد` | `puresnmp.types.Counter64.SIGNED` | ثابت |
| `بوريسنمب_أنواع_كاونتير_TAG` | `puresnmp.types.Counter.TAG` | ثابت |
| `بوريسنمب_أنواع_كاونتير_تيبيكلاس` | `puresnmp.types.Counter.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_كاونتير_سيجنيد` | `puresnmp.types.Counter.SIGNED` | ثابت |
| `بوريسنمب_أنواع_نساب_ادريس_TAG` | `puresnmp.types.NsapAddress.TAG` | ثابت |
| `بوريسنمب_أنواع_نساب_ادريس_تيبيكلاس` | `puresnmp.types.NsapAddress.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_وباكوي_TAG` | `puresnmp.types.Opaque.TAG` | ثابت |
| `بوريسنمب_أنواع_وباكوي_تيبيكلاس` | `puresnmp.types.Opaque.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_وقت_تيكس_TAG` | `puresnmp.types.TimeTicks.TAG` | ثابت |
| `بوريسنمب_أنواع_وقت_تيكس_تيبيكلاس` | `puresnmp.types.TimeTicks.TYPECLASS` | ثابت |
| `بوريسنمب_أنواع_وقت_تيكس_سيجنيد` | `puresnmp.types.TimeTicks.SIGNED` | ثابت |
| `بوريسنمب_أنواع_يب_ادريس_TAG` | `puresnmp.types.IpAddress.TAG` | ثابت |
| `بوريسنمب_أنواع_يب_ادريس_تيبيكلاس` | `puresnmp.types.IpAddress.TYPECLASS` | ثابت |
| `بوريسنمب_ابي_بيثونيك_يرورس_صارم` | `puresnmp.api.pythonic.ERRORS_STRICT` | ثابت |
| `بوريسنمب_ابي_راو_افتراضي_ريتريس` | `puresnmp.api.raw.DEFAULT_RETRIES` | ثابت |
| `بوريسنمب_ابي_راو_افتراضي_ليستين_ادريس` | `puresnmp.api.raw.DEFAULT_LISTEN_ADDRESS` | ثابت |
| `بوريسنمب_ابي_راو_افتراضي_مهلة` | `puresnmp.api.raw.DEFAULT_TIMEOUT` | ثابت |
| `بوريسنمب_ابي_راو_يرورس_WARN` | `puresnmp.api.raw.ERRORS_WARN` | ثابت |
| `بوريسنمب_ابي_راو_يرورس_صارم` | `puresnmp.api.raw.ERRORS_STRICT` | ثابت |
| `بوريسنمب_ادت_يندينت_نص` | `puresnmp.adt.INDENT_STRING` | ثابت |
| `بوريسنمب_بدو_MAX_فاربيندس` | `puresnmp.pdu.MAX_VARBINDS` | ثابت |
| `بوريسنمب_بدو_PDU_TAG` | `puresnmp.pdu.PDU.TAG` | ثابت |
| `بوريسنمب_بدو_PDU_تيبيكلاس` | `puresnmp.pdu.PDU.TYPECLASS` | ثابت |
| `بوريسنمب_بدو_بولك_جلب_ريكويست_TAG` | `puresnmp.pdu.BulkGetRequest.TAG` | ثابت |
| `بوريسنمب_بدو_بولك_جلب_ريكويست_تيبيكلاس` | `puresnmp.pdu.BulkGetRequest.TYPECLASS` | ثابت |
| `بوريسنمب_بدو_تراب_TAG` | `puresnmp.pdu.Trap.TAG` | ثابت |
| `بوريسنمب_بدو_جلب_التالي_ريكويست_TAG` | `puresnmp.pdu.GetNextRequest.TAG` | ثابت |
| `بوريسنمب_بدو_جلب_ريسبونس_TAG` | `puresnmp.pdu.GetResponse.TAG` | ثابت |
| `بوريسنمب_بدو_جلب_ريكويست_TAG` | `puresnmp.pdu.GetRequest.TAG` | ثابت |
| `بوريسنمب_بدو_ريبورت_TAG` | `puresnmp.pdu.Report.TAG` | ثابت |
| `بوريسنمب_بدو_ضبط_ريكويست_TAG` | `puresnmp.pdu.SetRequest.TAG` | ثابت |
| `بوريسنمب_بدو_نهاية_من_ميب_عرض_TAG` | `puresnmp.pdu.EndOfMibView.TAG` | ثابت |
| `بوريسنمب_بدو_نهاية_من_ميب_عرض_تيبيكلاس` | `puresnmp.pdu.EndOfMibView.TYPECLASS` | ثابت |
| `بوريسنمب_بدو_نو_سوتش_وبجيكت_TAG` | `puresnmp.pdu.NoSuchObject.TAG` | ثابت |
| `بوريسنمب_بدو_نو_سوتش_وبجيكت_تيبيكلاس` | `puresnmp.pdu.NoSuchObject.TYPECLASS` | ثابت |
| `بوريسنمب_بدو_نو_سوتش_ينستانك_TAG` | `puresnmp.pdu.NoSuchInstance.TAG` | ثابت |
| `بوريسنمب_بدو_نو_سوتش_ينستانك_تيبيكلاس` | `puresnmp.pdu.NoSuchInstance.TYPECLASS` | ثابت |
| `بوريسنمب_بدو_ينفورم_ريكويست_TAG` | `puresnmp.pdu.InformRequest.TAG` | ثابت |
| `بوريسنمب_ترانسبورت_افتراضي_ليستين_ادريس` | `puresnmp.transport.DEFAULT_LISTEN_ADDRESS` | ثابت |
| `بوريسنمب_ترانسبورت_ميساج_MAX_SIZE` | `puresnmp.transport.MESSAGE_MAX_SIZE` | ثابت |
| `بوريسنمب_كونست_MAX_فاربيندس` | `puresnmp.const.MAX_VARBINDS` | ثابت |
| `بوريسنمب_كونست_افتراضي_ريتريس` | `puresnmp.const.DEFAULT_RETRIES` | ثابت |
| `بوريسنمب_كونست_افتراضي_ليستين_ادريس` | `puresnmp.const.DEFAULT_LISTEN_ADDRESS` | ثابت |
| `بوريسنمب_كونست_افتراضي_مهلة` | `puresnmp.const.DEFAULT_TIMEOUT` | ثابت |
| `بوريسنمب_كونست_يرورس_WARN` | `puresnmp.const.ERRORS_WARN` | ثابت |
| `بوريسنمب_كونست_يرورس_صارم` | `puresnmp.const.ERRORS_STRICT` | ثابت |
| `بوريسنمب_يكسك_MAX_فاربيندس` | `puresnmp.exc.MAX_VARBINDS` | ثابت |
| `بوريسنمب_يكسك_اقرأ_فقط_افتراضي_ميساج` | `puresnmp.exc.ReadOnly.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_اقرأ_فقط_يدينتيفير` | `puresnmp.exc.ReadOnly.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_اوثوريزاتيون_خطأ_يدينتيفير` | `puresnmp.exc.AuthorizationError.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_باد_قيمة_افتراضي_ميساج` | `puresnmp.exc.BadValue.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_باد_قيمة_يدينتيفير` | `puresnmp.exc.BadValue.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_تو_بيج_افتراضي_ميساج` | `puresnmp.exc.TooBig.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_تو_بيج_يدينتيفير` | `puresnmp.exc.TooBig.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_جين_ير_افتراضي_ميساج` | `puresnmp.exc.GenErr.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_جين_ير_يدينتيفير` | `puresnmp.exc.GenErr.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_خطأ_ريسبونس_افتراضي_ميساج` | `puresnmp.exc.ErrorResponse.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_خطأ_ريسبونس_يدينتيفير` | `puresnmp.exc.ErrorResponse.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ريساورك_ونافيلابل_يدينتيفير` | `puresnmp.exc.ResourceUnavailable.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_كوميت_فيليد_يدينتيفير` | `puresnmp.exc.CommitFailed.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_نو_اكسيس_افتراضي_ميساج` | `puresnmp.exc.NoAccess.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_نو_اكسيس_يدينتيفير` | `puresnmp.exc.NoAccess.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_نو_سوتش_OID_افتراضي_ميساج` | `puresnmp.exc.NoSuchOID.DEFAULT_MESSAGE` | ثابت |
| `بوريسنمب_يكسك_نو_سوتش_OID_يدينتيفير` | `puresnmp.exc.NoSuchOID.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_نو_كريتيون_يدينتيفير` | `puresnmp.exc.NoCreation.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_نوت_وريتابل_يدينتيفير` | `puresnmp.exc.NotWritable.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ورونج_طول_يدينتيفير` | `puresnmp.exc.WrongLength.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ورونج_قيمة_يدينتيفير` | `puresnmp.exc.WrongValue.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ورونج_نوع_يدينتيفير` | `puresnmp.exc.WrongType.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ورونج_ينكودينج_يدينتيفير` | `puresnmp.exc.WrongEncoding.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_وندو_فيليد_يدينتيفير` | `puresnmp.exc.UndoFailed.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ينكونسيستينت_اسم_يدينتيفير` | `puresnmp.exc.InconsistentName.IDENTIFIER` | ثابت |
| `بوريسنمب_يكسك_ينكونسيستينت_قيمة_يدينتيفير` | `puresnmp.exc.InconsistentValue.IDENTIFIER` | ثابت |
