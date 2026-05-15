---
name: feedback-architecture
description: "Helpdesk projesinde mimari prensip — mevcut yapıyı koru, ihtiyaç doğdukça modülerleştir"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: b61ed246-8d28-4a15-9530-b95739058628
---

Her yeni çalışmaya başlamadan önce bu kuralı hatırla ve uygula:

1. **Mevcut çalışan koda dokunma** — çalışan şeyi yeniden yazmak her zaman risk taşır
2. **Refactor değil, extend** — yeni özellik eklerken mevcut yapıyı bozmadan genişlet
3. **İhtiyaç doğdukça modülerleştir** — yeni bir şey eklenirken doğal olarak ayrı modüle alınabiliyorsa (yeni route dosyası, yeni mail fonksiyonu vb.) direkt modüler yaz
4. **helpdesk.html tek dosya kalsın** — zorunlu olmadıkça parçalama; büyürse CSS/JS ayrı dosyaya taşınabilir ama şimdilik dokunma

**Why:** Uygulama ilerleyen bir aşamada, yapının bozulması kritik sorunlara yol açabilir. Kullanıcı bunu açıkça istedi.

**How to apply:** Her çalışma oturumunun başında "mevcut yapıyı koruyorum, sadece genişletiyorum" zihniyetiyle başla. Büyük refactor önerileri sunma.
