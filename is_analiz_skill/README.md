\# 🧠 İş Analiz Skill'i — Claude için Stratejik Danışman Promptu



> McKinsey, Bain, Goldman Sachs, Harvard Business School ve Fortune 500 danışmanlık kalitesinde iş analizi üreten Claude skill dosyası.



---



\## Ne İşe Yarar?



Bu skill dosyasını Claude'a verdiğinizde, Claude bir \*\*stratejik danışmana\*\* dönüşür. Herhangi bir ürün, hizmet veya iş fikri için 6 farklı profesyonel analiz üretir — yatırımcıya sunulabilir formatta, güncel verilerle, somut rakamlarla.



\*\*Kısacası:\*\* Binlerce dolarlık danışmanlık raporunu, doğru prompt ile Claude'dan alabilirsiniz. Bu skill o "doğru prompt"tur.



---



\## 📦 6 Analiz Modülü



| # | Modül | Seviye | Ne Üretir? |

|---|-------|--------|------------|

| 1 | \*\*Pazar Büyüklüğü \& TAM\*\* | McKinsey | TAM/SAM/SOM (dolar bazında), 5 yıllık CAGR, 3 analist raporu karşılaştırması |

| 2 | \*\*Rekabet Analizi\*\* | Bain \& Company | 10 direkt + 5 dolaylı rakip, konumlandırma matrisi, beyaz alan fırsatları |

| 3 | \*\*Müşteri Persona\*\* | Global Tüketici Araştırması | 4 detaylı persona, tetikleyici olaylar, ödeme isteği, önceliklendirme matrisi |

| 4 | \*\*Sektör Trend Analizi\*\* | Goldman Sachs Research | 5 makro güç, 7 mikro trend, yatırım sinyalleri, etki puanlaması (1-10) |

| 5 | \*\*SWOT + Porter'ın 5 Gücü\*\* | Harvard Business School | 7'şer maddelik SWOT, çapraz analiz, Porter puanlaması, sektör çekicilik skoru |

| 6 | \*\*Fiyatlandırma Stratejisi\*\* | Fortune 500 Danışmanlık | Rakip fiyat auditi, 3 kademe tasarımı, 3 gelir senaryosu, psikolojik taktikler |



Her modül \*\*bağımsız çalışır\*\* — hepsini veya sadece ihtiyacınız olanı kullanabilirsiniz.



---



\## 🚀 Nasıl Kullanılır?



\### 1. Skill dosyasını Claude'a verin



`SKILL.md` dosyasını Claude sohbetine yükleyin veya içeriğini yapıştırın.



\### 2. Bilgilerinizi girin



```

Tam analiz paketi çıkar:

\- Ürün: \[ürününüz]

\- Müşteri: \[hedef kitleniz]

\- Bölge: \[hedef pazarınız]

\- Şirket: \[şirketiniz ve konumlandırması]

\- Sektör: \[sektörünüz]

```



\### 3. Tek modül de çalıştırabilirsiniz



```

Modül 2'yi çalıştır — şirket: Olive 811, butik premium zeytinyağı

```



```

Modül 4'ü çalıştır — iş: SaaS proje yönetim aracı, KOBİ pazarı

```



```

Modül 6'yı çalıştır — ürün: el yapımı çikolata, fiyat: 180 TL, maliyet: 45 TL

```



---



\## 💡 Örnek Kullanım Senaryoları



| Senaryo | Hangi Modüller |

|---------|---------------|

| Yatırımcıya pitch hazırlığı | 1 + 2 + 4 |

| Lansman öncesi strateji | 3 + 5 + 6 |

| Yeni pazara giriş kararı | 1 + 4 + 5 |

| Fiyat belirleme | 2 + 3 + 6 |

| Tam iş planı | 1 + 2 + 3 + 4 + 5 + 6 |



---



\## 📋 Her Modülün İhtiyaç Duyduğu Bilgiler



| Bilgi | Modül 1 | Modül 2 | Modül 3 | Modül 4 | Modül 5 | Modül 6 |

|-------|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|

| Ürün | ✅ | | ✅ | | ✅ | ✅ |

| Müşteri | ✅ | | | | | ✅ |

| Bölge | ✅ | | | | | |

| İş ve Konumlandırma | | ✅ | | ✅ | | |

| Sektör | | | ✅ | ✅ | ✅ | |

| Şirket Aşaması | | | | | ✅ | |

| Fiyat | | | | | | ✅ |

| Maliyet | | | | | | ✅ |



---



\## 🎯 Çıktı Formatları



Skill, Claude'un analizi şu formatlarda sunmasını sağlar:



\- \*\*Sohbet içi\*\* — hızlı bakış için

\- \*\*Markdown (.md)\*\* — paylaşım ve dokümantasyon için

\- \*\*Word (.docx)\*\* — profesyonel rapor olarak

\- \*\*PowerPoint (.pptx)\*\* — yatırımcı sunumu olarak

\- \*\*React artifact\*\* — interaktif tablo ve grafikler



---



\## 🔧 Teknik Detaylar



\- \*\*Platform:\*\* Claude (Anthropic) — claude.ai veya API

\- \*\*Model:\*\* Claude Opus 4.6 / Sonnet 4.5 ile en iyi sonuç

\- \*\*Dil:\*\* Varsayılan Türkçe, herhangi bir dilde çalışır

\- \*\*Web search:\*\* Modüller güncel veri için web araması kullanır — Claude'da web search açık olmalı



---



\## 📁 Dosya Yapısı



```

is_analiz_skill/

├── SKILL.md          # Ana skill dosyası (Claude'a verilecek)

└── README.md         # Bu dosya

```



---



\## ⭐ Katkıda Bulunma



Pull request'ler açıktır. Yeni modül önerileri, mevcut modüllere ekleme veya farklı sektör adaptasyonları memnuniyetle karşılanır.



---



\## 📜 Lisans



MIT — Dilediğiniz gibi kullanın, paylaşın, geliştirin.



---



\## 🙏 İlham



Bu skill, stratejik danışmanlık firmalarının kullandığı analiz çerçevelerini Claude ile erişilebilir hale getirmek amacıyla oluşturulmuştur. Temel çerçeveler: McKinsey TAM analizi, Bain rekabet matrisi, Porter'ın 5 gücü, SWOT çapraz analizi ve değer bazlı fiyatlandırma modelleri.



---



\*\*Bir ⭐ bırakmayı unutmayın!\*\*

