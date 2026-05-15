---
name: Helpdesk Envanter Modülü
description: Helpdesk uygulamasına eklenecek envanter takip modülü — donanım, yazılım/lisans, bakım sözleşmeleri; 2026-05-01 başlanacak
type: project
originSessionId: b61ed246-8d28-4a15-9530-b95739058628
---
Admin-only envanter modülü — sidebar'a "Envanter" nav item (admin-only), içinde 3 sekme.

**Why:** IT varlıklarını ve sözleşmeleri merkezi takip etmek; ticket sistemiyle şimdilik bağlantı yok.
**How to apply:** Yeni DB tabloları + Node.js API endpoint'leri + helpdesk.html'e yeni panel. Yarın (2026-05-01) başlanacak.

## Uygulama sırası
1. PostgreSQL'de 3 tablo oluşturma
2. Node.js API endpoint'leri (routes/inventory.js veya tickets.js'e ekleme)
3. Frontend panel — 3 sekmeli, 30 gün uyarı renkleriyle

## Sekme 1: Donanım
Tablo: `hardware_inventory`
- id, asset_tag (benzersiz envanter no), name
- category (bilgisayar/monitör/yazıcı/sunucu/network/tablet/telefon/diğer)
- brand, model, serial_number
- status (aktif/depoda/arızalı/hurda)
- location (serbest metin), assigned_to (serbest metin)
- purchase_date, warranty_end_date, last_maintenance_date
- notes, created_at, updated_at

**Uyarı:** warranty_end_date'e 30 gün veya daha az kaldıysa kırmızı/sarı göster

## Sekme 2: Yazılım / Lisans
Tablo: `software_inventory`
- id, name, vendor, version
- license_type (tekli/çoklu/abonelik)
- license_key, seat_count
- purchase_date, expiry_date
- status (aktif/süresi dolmuş)
- notes, created_at, updated_at

**Uyarı:** expiry_date'e 30 gün veya daha az kaldıysa kırmızı/sarı göster

## Sekme 3: Bakım Sözleşmeleri
Tablo: `maintenance_contracts`
- id, contract_number (sözleşme no, unique)
- company_name (firma adı), service_description
- contact_name, contact_phone, contact_email
- contract_start_date, contract_end_date, renewal_date
- cost (sözleşme bedeli)
- status (aktif/süresi dolmuş/iptal)
- notes, created_at, updated_at

**Uyarı:** contract_end_date'e 30 gün veya daha az kaldıysa kırmızı/sarı göster

## 30 gün uyarı mekanizması
- DB trigger değil, Node.js scheduled job (PM2 zaten çalışıyor)
- Panel her açıldığında backend'den expiry kontrolü yapılır
- Sorgu: `WHERE expiry_date < CURRENT_DATE + INTERVAL '30 days'`
- Frontend: 30 gün kala sarı, geçmiş kırmızı badge/satır rengi

## Genel kurallar
- Tüm sekmeler sadece admin görür (kullanıcılar görmez)
- Zimmetli kişi (assigned_to) serbest metin, kullanıcı listesinden seçim yok
- Tek dosya frontend yapısına uygun (helpdesk.html içine)
