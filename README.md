 SemanticKernelImageApp 

Bu proje, **Microsoft Semantic Kernel** kütüphanesini kullanarak Ollama ile birlikte localde çalışan bir görsel analiz etme ve ingilizce analiz edilen görselin türkçeye çevirilmesi ile kullanıcıya sunar

Görsel Analizi: `moondream:latest` vizyon modeli kullanılarak yüklenen resimlerin detaylı açıklamaları çıkarılır.
Yapay Zeka Destekli Çeviri: `deepseek-r1:latest` LLM modeli kullanılarak İngilizce açıklamalar doğal bir Türkçe'ye dönüştürülür.
Semantic Kernel Entegrasyonu:LLM ve Vision modellerinin yönetiminde Microsoft'un Semantic Kernel mimarisi kullanılmıştır.

Projeyi yerel bilgisayarınızda çalıştırmak için aşağıdaki adımları takip edebilirsiniz.

Gereksinimler

1. Bilgisayarınızda **Ollama** kurulu olmalıdır.
2. Gerekli modellerin lokalde indirilmiş olması gerekir:
```bash
   ollama run moondream:latest
   ollama run deepseek-r1:latest
