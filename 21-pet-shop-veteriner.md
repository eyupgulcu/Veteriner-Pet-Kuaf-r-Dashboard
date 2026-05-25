# 21 — Pet Shop & Veteriner Klinik Yönetim Sistemi

> Pet shop ürün satışı + veteriner randevu + evcil hayvan sağlık kartı + aşı hatırlatma. B2B veya B2C.

## Proje Özeti

Pet shop veya veteriner kliniği için **ürün + hizmet + sağlık kartı** birleşik platform. Sahip profilinden evcil hayvanının aşı geçmişini, alerjilerini, beslenme notlarını görür. Pet shop ürün satışı (mama, kum, aksesuar), veteriner randevusu, aşı hatırlatma, ev tesliamlı mama aboneliği.

## Hedef Müşteri

- Pet shop + mini klinik karma
- Veteriner (solo praktisyen veya 2-5 kişilik)
- Acı nokta: Aşı takvimi kaos, müşteri tekrar gelmeyi unutuyor, mama sipariş WhatsApp kaos

## Fiyat Modeli

- Kurulum: **$700-$1,100**
- Aylık: **$120-$200**

## Teknoloji Yığını

Next.js 16, Clerk, Neon+Drizzle, Stripe (sipariş + subscription), WhatsApp, R2 (pet foto).

## .env

```
KLINIK_NAME=Dostlar Vet
VACCINATION_SCHEDULE_JSON={...}
```

## Veritabanı Şeması

```typescript
export const owners = pgTable("owners", {
  id: uuid("id").defaultRandom().primaryKey(),
  clerkId: text("clerk_id").unique(),
  name: text("name").notNull(),
  phone: text("phone").notNull().unique(),
  email: text("email"),
  address: text("address"),
});

export const pets = pgTable("pets", {
  id: uuid("id").defaultRandom().primaryKey(),
  ownerId: uuid("owner_id").references(() => owners.id),
  name: text("name").notNull(),
  species: text("species", { enum: ["kedi", "kopek", "kus", "balik", "tavsan", "diger"] }),
  breed: text("breed"),
  birthDate: date("birth_date"),
  weight: numeric("weight"),
  gender: text("gender"),
  chipId: text("chip_id"),
  photoKey: text("photo_key"),
  allergies: text("allergies"),
  medications: text("medications"),
  sterilized: boolean("sterilized"),
});

export const vaccinations = pgTable("vaccinations", {
  id: uuid("id").defaultRandom().primaryKey(),
  petId: uuid("pet_id").references(() => pets.id),
  type: text("type").notNull(), // karma, kuduz, parainfluenza
  givenAt: date("given_at"),
  nextDueAt: date("next_due_at"),
  vetName: text("vet_name"),
  batchNo: text("batch_no"),
});

export const appointments = pgTable("appointments", {
  id: uuid("id").defaultRandom().primaryKey(),
  petId: uuid("pet_id").references(() => pets.id),
  type: text("type", { enum: ["asi", "muayene", "ameliyat", "kontrol", "tirnak-kesim"] }),
  scheduledAt: timestamp("scheduled_at"),
  vetId: uuid("vet_id"),
  status: text("status", { enum: ["rezerve", "geldi", "gelmedi", "iptal"] }).default("rezerve"),
  notes: text("notes"),
  diagnosis: text("diagnosis"),
  prescription: jsonb("prescription").$type<{ name: string; dose: string; duration: string }[]>(),
});

export const products = pgTable("products", {
  id: uuid("id").defaultRandom().primaryKey(),
  sku: text("sku").unique().notNull(),
  name: text("name").notNull(),
  category: text("category"),
  species: text("species"),
  brand: text("brand"),
  price: integer("price"),
  stock: integer("stock").default(0),
  photoKey: text("photo_key"),
});

export const orders = pgTable("orders", {
  id: uuid("id").defaultRandom().primaryKey(),
  ownerId: uuid("owner_id").references(() => owners.id),
  items: jsonb("items").$type<{ sku: string; qty: number; price: number }[]>(),
  total: integer("total"),
  deliveryType: text("delivery_type", { enum: ["magazadan-al", "kargo"] }),
  status: text("status", { enum: ["yeni", "hazirlanıyor", "yolda", "teslim"] }).default("yeni"),
  stripeSessionId: text("stripe_session_id"),
  createdAt: timestamp("created_at").defaultNow(),
});
```

## Sayfa Yapısı

```
app/
├── page.tsx                          # Hero + ürünler + hizmetler
├── magaza/page.tsx                   # Ürün listesi (kategori + tür filtre)
├── urun/[sku]/page.tsx
├── hizmet/page.tsx                   # Randevu tipi seç
├── randevu/yeni/page.tsx
├── sahip/
│   ├── page.tsx                      # Evcillerim + yaklaşan aşı
│   ├── evcil/[id]/page.tsx           # Sağlık kartı + geçmiş
│   ├── sepet/page.tsx
│   └── siparis/page.tsx
├── panel/
│   ├── page.tsx                      # Bugün randevu + yaklaşan aşılar
│   ├── evcil/[id]/page.tsx           # Muayene giriş
│   ├── urun/page.tsx                 # Stok + fiyat
│   └── asilar/page.tsx               # Toplu aşı hatırlatma
└── api/
    ├── randevu/route.ts
    ├── asi/plan/[petId]/route.ts     # Tür + yaş → aşı takvimi
    ├── hatirlat/asi/route.ts         # Cron
    └── stripe/webhook/route.ts
```

## Kritik İş Akışları

### 1. Evcil kayıt + otomatik aşı takvimi
- Sahip evcil ekliyor: türe + yaşa göre `/api/asi/plan` standart aşı programını döndürür
- "Son yapılan aşı" input'u ile sonrakilerin tarihleri otomatik planlanır
- `vaccinations.nextDueAt` doluluyor

### 2. Aşı hatırlatma
- Cron her sabah 07:00: nextDueAt - 14 gün, 7 gün, 1 gün → WhatsApp
- "Fındık'ın kuduz aşısı 7 gün sonra. Randevu: [link]"

### 3. Ürün sipariş + mama aboneliği
- Sepet + Stripe
- Mama "subscribe & save" → 4 haftada bir otomatik sevkiyat (Stripe subscription)
- Abonelikte %10 indirim

### 4. Muayene + reçete
- Vet panelden hastayı görür, ağrı/teşhis/reçete girer
- Reçete PDF + sahibe WhatsApp
- 15 gün sonra "kontrol muayenesi" otomatik reminder

## AI Prompt (Sağlık Tavsiyesi)

```
Sahip pet için soru soruyor: "{{question}}"
Pet: {{pet.species}}, {{pet.breed}}, {{pet.age}}, alerjiler: {{pet.allergies}}

3-4 cümle yanıt yaz. Türkçe, güvenlik odaklı. Ciddi belirti varsa "veterinere gelin" de. Genel tavsiyeler ver ama teşhis koyma. Gerekirse randevu linki gönder: [/randevu/yeni]
```

## n8n Workflow'ları

1. **Aşı Hatırlatma** — cron + otomatik WhatsApp
2. **Doğum Günü** — pet doğum günü → sahibe "Fındık 3 yaşında, %20 indirimli bakım paketi"
3. **Mama Bitmek Üzere** — subscription dönmeden 7 gün önce "Mama yeterli mi?"
4. **Ameliyat Sonrası Kontrol** — ameliyattan 7 ve 14 gün sonra reminder

## Kabul Kriterleri

- [ ] Evcil türe+yaşa göre otomatik aşı programı oluşturur
- [ ] Aşı hatırlatma cron'u 14/7/1 gün öncesi WhatsApp
- [ ] Mama aboneliği Stripe subscription ile işliyor
- [ ] Vet muayenede reçete girip sahibe yolluyor
- [ ] Ürün sepet + Stripe checkout standart

## Satış Senaryosu

"Kaç müşteriniz var? 300 mü? Her birinin 1-2 evcili, yılda 2-4 aşı. Yani yıllık 900-2.400 aşı takvim. Bunun kaçını sahipleri unutuyor? %30'u mu? 300 unutulmuş aşı = 300 kaçırılmış hasta ziyareti = 300 × ₺400 = ₺120.000 kaybeden ciro. Sistem WhatsApp ile unutmalarını imkansız yapar. $900 kurulum, aylık $180. 10 kurtarılmış aşı aylık kira demek."
