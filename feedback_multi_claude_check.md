---
name: Çoklu Claude Oturumu - Başlamadan Sistem Kontrolü
description: Kullanıcı iki farklı bilgisayarda iki ayrı Claude ile aynı projeyi geliştiriyor; başlamadan önce mevcut durumu kontrol et
type: feedback
originSessionId: b61ed246-8d28-4a15-9530-b95739058628
---
Kullanıcı helpdesk projesini iki farklı Claude oturumunda (farklı bilgisayarlar) geliştiriyor. Bir oturumda yapılan değişiklik diğerini bozabiliyor.

**Why:** Birden fazla Claude birbirinden habersiz aynı dosyaları düzenliyor; bir yeri düzeltirken başka bir yeri bozma riski var (örn. server.js'te inventory route'u yorum satırına alınmış).

**How to apply:** Her yeni oturumda, değişiklik yapmadan önce şu kontrolleri yap:
1. `pm2 status` — servis çalışıyor mu?
2. `grep -n "app.use" /home/ithelpdesk/helpdesk/server.js` — tüm route'lar yüklü mü, yorum satırı var mı?
3. `curl -s http://localhost:3000/api/inventory/hardware | head -c 100` — API'ler cevap veriyor mu?
4. Kullanıcıya "Son oturumdan bu yana hangi değişiklikler yapıldı?" diye sor.
