---
name: Helpdesk Projesi
description: Lokalindeki Ubuntu sunucuda çalışan Node.js/Express helpdesk uygulaması — aktif geliştirme süreci
type: project
originSessionId: b61ed246-8d28-4a15-9530-b95739058628
---
Sunucu: Ubuntu, `/home/ithelpdesk/helpdesk/`, PM2 ile çalışıyor.
Dosya: `/home/ithelpdesk/helpdesk/public/helpdesk.html` (tek dosya frontend)
DB: PostgreSQL, host=localhost, DB=helpdesk, user=helpdeskuser (`psql -h localhost -U helpdeskuser -d helpdesk` — şifre gerekli)
GitHub: Kurulu, push için `cd /home/ithelpdesk/helpdesk && git add -A && git commit -m "..." && git push`
PM2 processleri: `helpdesk` (server.js) + `helpdesk-mail` (mailListener.js)
Admin e-posta: duran.gokpinar@akfel.com.tr

**Why:** Test aşamasında, kullanıcı arayüzü iyileştirmeleri yapılıyor.
**How to apply:** Değişiklikler Python heredoc scriptleri ile yapılıyor. Her iki process'i de restart etmeyi unutma: `pm2 restart helpdesk helpdesk-mail`

## Tamamlanan özellikler
- Mail → ticket pipeline (IMAP/SMTP, imapflow + mailparser)
- Türkçe karakter desteği
- E-posta içinde resim (CID → base64) ve imza temizleme
- 30s otomatik yenileme + 4s chat polling
- Admin şifre değiştirme, departman silme, kullanıcı settings paneli
- Mobil responsive tasarım (hamburger menu, sidebar overlay)
- Donanım tablosu sütun sırası: envanter, ad, kategori, marka/model, seri no, zimmetli, durum, garanti bitiş
- Admin yeni ticket bildirimi: web (tickets.js) + mail (mailListener.js) her ikisinde de
  - **ÖNEMLİ:** mailListener.js değişikliğinin etkili olması için `pm2 restart helpdesk-mail` şart!
- Web ticket → kullanıcıya sendConfirmation maili (tickets.js'de import edildi)
- Mail cevabı → yeni ticket açmak yerine mevcut ticket'a note ekleme
  - mailListener.js: subject'te `TK-XXX` varsa ticket_notes'a INSERT, yeni ticket açılmaz
  - `stripQuotedText(body)` fonksiyonu: `<br>` → `\n`, dash/`Gönderen:` separator'ünden önce keser, HTML taglarını temizler

- Envanter modülü ayrı dosyaya alındı: `/public/inventory.js` (383 satır)
  - Script tag: `<script src="/inventory.js?v=2"></script>` — v=2 cache-busting için şart
  - Statik dosya değişikliklerinde `?v=N` artırılmalı, aksi halde tarayıcı eski sürümü kullanır
- Donanım filtre bar (kategori + durum + arama): `renderHardwareTable()` içinde, `invData.hardware.filter()` ile çalışır
  - DB değerleri: category = "Bilgisayar" / "Dock", status = "Aktif"

## ticket_notes tablosu
- id, ticket_id, user_id (nullable), author_name(150), role(20), content, created_at
