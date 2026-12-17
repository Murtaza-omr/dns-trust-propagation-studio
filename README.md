# 🧭 استوديو ثقة وانتشار DNS | DNS Trust & Propagation Studio

**المبرمج مرتضى · Programmer Mortada**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open-brightgreen)](https://murtaza-omr.github.io/dns-trust-propagation-studio/) [![Stars](https://img.shields.io/github/stars/Murtaza-omr/dns-trust-propagation-studio?style=flat-square&color=yellow)](https://github.com/Murtaza-omr/dns-trust-propagation-studio)

🔗 **المعاينة Live Preview:** https://murtaza-omr.github.io/dns-trust-propagation-studio/
📦 **المستودع Repository:** https://github.com/Murtaza-omr/dns-trust-propagation-studio

## بالعربي
أداة أمن سيبراني دفاعية حقيقية تفحص إعداد DNS لأي نطاق حياً عبر ثلاثة محلّلات DNS-over-HTTPS عامة (Cloudflare 1.1.1.1 وGoogle 8.8.8.8 وDNS.SB): اتساق الانتشار لكل نوع سجل (A/AAAA/NS/MX/TXT/CAA/SOA/DS/DNSKEY/HTTPS)، تحقق DNSSEC بعلم AD، وجود CAA، عدد خوادم NS وتنوّع مزوّديها، تحليل TTL، زمن استجابة مقاس فعلياً، ودرجة ثقة شفافة بخصومات مفسَّرة — مع لوحة تحكم حية ومصفوفة انتشار ورسم بياني وسجل فحوصات محلي وتصدير JSON/CSV ومساعد صابونة AI. مثل أدوات DNSChecker/IntoDNS الأمريكية/الأوروبية، بالعربي والإنجليزي. دفاعي وتحليلي فقط: لا اختراق ولا طلب كلمات مرور.

### طريقة الاستخدام
1. افتح رابط المعاينة وأدخل نطاقاً (مثل `example.com`) أو اضغط أحد الأمثلة الجاهزة.
2. اترك أنواع السجلات مختارة (أو خصّصها) واضغط «افحص الآن» — تُرسل 30 استعلاماً حياً بالتوازي.
3. اقرأ لوحة التحكم: درجة الثقة، اتساق الانتشار، DNSSEC، CAA، خوادم NS، زمن الاستجابة.
4. راجع مصفوفة الانتشار والنتائج المفسَّرة، وابحث/صفِّ السجلات، وصدّر JSON أو CSV.
5. اسأل صابونة AI (الكرة الحمراء) عن نتيجتك أو عن DNSSEC وCAA والانتشار.

## English
A real defensive cybersecurity tool that checks any domain's DNS setup live across three public DNS-over-HTTPS resolvers (Cloudflare 1.1.1.1, Google 8.8.8.8, DNS.SB): propagation agreement per record type (A/AAAA/NS/MX/TXT/CAA/SOA/DS/DNSKEY/HTTPS), DNSSEC validation via the AD flag, CAA presence, NS count and provider diversity, TTL analysis, actually-measured latency, and a transparent trust score with explained deductions — with a live dashboard, propagation matrix, chart, local scan history, JSON/CSV export and the Sabouna AI assistant. Like US/European DNSChecker/IntoDNS tools, in Arabic and English. Defensive and analytical only: no hacking, no password requests.

### How to use
1. Open the live preview and enter a domain (e.g. `example.com`) or tap a preset chip.
2. Leave record types selected (or customize) and press “Scan now” — 30 live queries run in parallel.
3. Read the dashboard: trust score, propagation agreement, DNSSEC, CAA, NS servers, latency.
4. Review the propagation matrix and explained findings, search/filter records, export JSON or CSV.
5. Ask Sabouna AI (the red ball) about your result or about DNSSEC, CAA and propagation.

## ملاحظة صادقة | Honest note
الفحص من منظور محلّلات عامة، لا نقل منطقة (AXFR) ولا استعلام مباشر للخادم الموثوق؛ اختلاف TTL بين المحلّلات طبيعي. سجل الفحوصات يُحفظ محلياً على جهازك فقط.
This is a public-resolver viewpoint, not a zone transfer (AXFR) or direct authoritative query; TTL differences between resolvers are normal. Scan history is stored locally on your device only.

**الاعتماد Credit:** المبرمج مرتضى · Programmer Mortada

**كلمات بحث Keywords:** DNS propagation checker, DNSSEC validator, CAA checker, DNS trust score, DoH, فحص انتشار DNS, أمن DNS, المبرمج مرتضى
