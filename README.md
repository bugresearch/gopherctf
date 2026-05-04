# 🦦 GopherCTF

**GopherCTF**, modern siber güvenlik yarışmaları (CTF) için geliştirilmiş, yüksek performanslı, ölçeklenebilir ve açık kaynaklı bir platformdur. Go (Golang) dilinin gücüyle yazılmış olup, özellikle **Proxmox** ve **Docker** tabanlı altyapı yönetimini doğrudan platform içerisinden yapmanıza olanak tanır.

![GopherCTF Logo](https://via.placeholder.com/800x200?text=GopherCTF+Logo) ## 🌟 Neden GopherCTF?

Geleneksel CTF platformları genellikle statik sorulara odaklanır. GopherCTF ise **altyapı orkestrasyonunu** merkeze alır:

- **Hız & Performans:** Go (Fiber) altyapısı sayesinde binlerce katılımcıda sıfır gecikme.
- **Native Proxmox Desteği:** Final aşamaları için her takıma saniyeler içinde izole sanal makineler (VM) klonlayın.
- **Dinamik Docker Soruları:** Her kullanıcıya özel, süreli ve izole container instance'ları.
- **Gelişmiş Puanlama:** Çözülme sayısına göre otomatik azalan (Dynamic Scoring) puan sistemi.
- **Kullanıcı Dostu:** Takımlar için kendi makinelerini tek tıkla resetleme imkanı.

## 🏗️ Sistem Mimarisi

GopherCTF, ağır iş yüklerini ana sunucuyu yormadan yönetmek için bir **Worker-Queue** yapısı kullanır.



## 🛠️ Teknoloji Yığını

- **Backend:** Go 1.22+ (Fiber Framework)
- **Database:** PostgreSQL (Kalıcı Veri), Redis (Kuyruk & Cache)
- **Altyapı:** Docker SDK, Proxmox API (proxmoxer)
- **Frontend:** React + Tailwind CSS (Vite)

## 📦 Kurulum

Projeyi Docker Compose kullanarak hızlıca test edebilirsiniz:

1. **Repoyu klonlayın:**
   ```bash
   git clone [https://github.com/bugresearch/gopherctf.git](https://github.com/bugresearch/gopherctf.git)
   cd gopherctf