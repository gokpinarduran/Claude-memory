---
name: Helpdesk Envanter Bekleyen Görevler
description: Envanter modülü toplu donanım ekleme - kullanıcının kendi Excel'i ile import
type: project
originSessionId: b61ed246-8d28-4a15-9530-b95739058628
---
Tamamlanan son işler (2026-05-12):
- Envanter expiry badge: süresi dolanlar dahil, donanım hariç, sarı/turuncu/kırmızı renkler
- Sözleşme formu: "Sozlesme Sahibi" → "Sözleşme No", "Firma Adı" → "Sözleşme Sahibi"
- Toplu donanım ekleme: backend `/api/inventory/hardware/bulk` route eklendi, frontend modal + JS hazır

**Bekleyen görev:** Toplu ekleme Excel import — kullanıcının kendi Excel dosyası var, sütun başlıklarını öğrenip otomatik mapping yapılacak.

**Why:** Kullanıcının mevcut Excel formatını desteklemek için sütun eşleştirme gerekiyor.

**How to apply:** Kullanıcı yarın Excel sütun başlıklarını paylaşacak; `parseHwExcel()` fonksiyonunda sütun indexleri yerine header ismine göre mapping yapılacak.
