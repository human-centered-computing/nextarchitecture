[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextArchitecture

## NextArchitecture nedir?

NextLife'ın tüm HCC projelerine hizmet veren bağımsız teknik mimari çalışma alanıdır. İncelenmiş mimari kararları, hizmet sınırlarını, veri ve API/olay sözleşmelerini, birlikte çalışabilirliği, teknik riskleri ve gerekçeli tasarım tercihlerini tanımlar.

**Durum:** Özel kuruluş dokümantasyonu çalışma alanı; çalışan servis, konuşlandırılmış ajan, yetki, doğrulanmış proje sonucu veya otomatik kural uygulaması söz konusu değildir.

## Rol ve çalışma standartları

[NextDeveloper](https://github.com/human-centered-computing/nextdeveloper) içindeki **Teknik Mimar** rolü burada yetkilendirilmiş insan, yapay zekâ veya hibrit olarak çalışır. İnsan sorumluluğu, bağımsız inceleme ve insan onayı gereklidir.

- Mimari karar kayıtları (ADR), alternatifler, ödünleşimler ve sürümlü arayüz sözleşmeleri.
- Alan sınırları, bağımlılık diyagramları, veri sahipliği, dayanıklılık ve uyumluluk; gereksiz karmaşıklıktan kaçınma.
- Uygulama kısıtlarını onaylı insan ihtiyacına bağlama; HCTA, NextDesign, NextOpenSource, NextSecurity ve NextDevOps ile koordinasyon.
- Karar gerekçesi, kanıt, kesin sürüm, inceleme sonucu ve çözülmemiş riskler.

NextRoadmap ihtiyaç ve planları, HCTA insan merkezli dönüşümü, NextArchitecture teknik tasarım kayıtlarını yönetir; kaynak kod, onay ve dağıtım ona ait değildir.

## Proje çalışma alanları ve iş akışı

- Her projenin/modülün sabit kimliği ile kökte tek klasör kullanılır. Yetkilendirilmiş çalışma başladığında klasör oluşturulup burada listelenir; sonraki güncellemelerde aynı klasör kullanılır. Yinelenen veya boş proje klasörleri oluşturulmaz.
- Önce onaylı [NextRoadmap](https://github.com/human-centered-computing/nextroadmap) proje analizi ve ilgili HCC politikaları okunur. [Çalışma kayıt şablonu](templates/WORKSPACE.md) kullanılır.
- Kapsam, rol, sorumlu insan, kesin kaynak sürümü, kanıt, karar, kısıtlar, ölçülebilir kabul ve insan faydası, bağımsız inceleme ve gerekli insan onayı kaydedilir. Kapsamı belirli değişiklikler incelenebilir PR'larla sunulur.
- Gizli bilgiler, kişisel veriler ve hassas kanıtlar olağan Git geçmişinde tutulmaz; yetki dahilinde erişim kontrollü kanıta bağlantı verilir. Kendi çalışmasını onaylama, kapsamı sessizce genişletme ve kanıtsız sonuç iddiası yasaktır.

## Projeler

Henüz projeye özel çalışmaya başlanmamıştır.

## Ortak politika

[Mühendislik standartları](https://github.com/human-centered-computing/.github/blob/main/ENGINEERING-STANDARDS.md) · [Yapay zekâ yönetişimi](https://github.com/human-centered-computing/.github/blob/main/AI-GOVERNANCE.md) · [Güvenlik](https://github.com/human-centered-computing/.github/blob/main/SECURITY.md).

İngilizce esas sürümdür. Kök README dosyaları dört dilli standarda uyar. Depo özeldir; gelecekte yayın ve lisanslama uygun inceleme gerektirir. Yayın veya lisans hakkı verildiği anlamına gelmez.
