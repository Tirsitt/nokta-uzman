# Nokta Uzman

## EN

Human expert support layer for the Nokta ecosystem.

### Overview

Nokta Uzman is a mobile application prototype built with Expo and React Native. The project extends the Nokta ecosystem by adding a human expert support mechanism for ideas that require deeper evaluation.

While Nokta AI can analyze and structure ideas, some topics such as legal, financial, health, security, and technical systems may require real human judgment. Nokta Uzman introduces an escalation system that routes risky or uncertain ideas to human experts.

### Features

- AI-powered idea review
- Human expert escalation system
- Expert review queue
- Risk-level detection
- Groq API integration
- Fallback review system
- Mobile-first UI
- Expert verdict feedback

### How It Works

1. The user submits an idea.
2. Nokta AI analyzes the idea.
3. The system detects whether expert support is required.
4. Medium/high-risk ideas are added to the expert queue.
5. A human expert reviews the request.
6. The expert verdict is returned to the user chat.

### Technologies

- React Native
- Expo SDK 54
- TypeScript
- Groq API

### Installation

```bash
npm install
npx expo start
```

### Environment Variables

Create a `.env` file in the project root:

```env
EXPO_PUBLIC_GROQ_API_KEY=your_api_key
```

### Purpose

This project was developed as part of the Nokta ecosystem assignment.

The goal is to explore how AI systems and human expertise can work together inside an idea incubation ecosystem.

---

## TR

Nokta ekosistemi için insan uzman destek katmanı.

### Genel Bakış

Nokta Uzman, Expo ve React Native kullanılarak geliştirilmiş bir mobil uygulama prototipidir. Bu proje, Nokta ekosistemine insan uzman desteği ekleyerek fikirlerin daha güvenilir ve gerçekçi şekilde değerlendirilmesini amaçlar.

Nokta AI fikirleri analiz edip yapılandırabilir; ancak hukuk, finans, sağlık, güvenlik ve teknik sistemler gibi bazı alanlarda gerçek insan uzmanlığı gerekebilir. Nokta Uzman, riskli veya belirsiz fikirleri uzman inceleme sürecine yönlendiren bir destek sistemi sunar.

### Özellikler

- Yapay zeka destekli fikir analizi
- İnsan uzman yönlendirme sistemi
- Uzman inceleme kuyruğu
- Risk seviyesi tespiti
- Groq API entegrasyonu
- Fallback değerlendirme sistemi
- Mobil odaklı arayüz
- Uzman görüşü geri bildirimi

### Nasıl Çalışır

1. Kullanıcı fikrini gönderir.
2. Nokta AI fikri analiz eder.
3. Sistem uzman desteği gerekip gerekmediğini belirler.
4. Orta/yüksek riskli fikirler uzman kuyruğuna eklenir.
5. İnsan uzman inceleme yapar.
6. Uzman görüşü kullanıcı sohbetine geri gönderilir.

### Teknolojiler

- React Native
- Expo SDK 54
- TypeScript
- Groq API

### Kurulum

```bash
npm install
npx expo start
```

### Ortam Değişkenleri

Proje ana klasöründe bir `.env` dosyası oluşturun:

```env
EXPO_PUBLIC_GROQ_API_KEY=your_api_key
```

### Amaç

Bu proje, Nokta ekosistemi ödevi kapsamında geliştirilmiştir.

Amaç, yapay zeka sistemleri ile insan uzmanlığının fikir kuluçka ekosistemi içinde birlikte nasıl çalışabileceğini araştırmaktır.