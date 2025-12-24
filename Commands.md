# Commands & Permissions | Komutlar & İzinler

Complete reference for all DeliveryCore commands and permissions.

DeliveryCore'un tüm komutları ve izinleri için tam referans.

## Player Commands | Oyuncu Komutları

### Delivery GUI | Teslimat GUI

#### Turkish Commands | Türkçe Komutlar
```
/teslimat
/teslimat bilgi
/teslimat top
```

#### English Commands | İngilizce Komutlar
```
/delivery
/delivery info
/delivery top
```

**Description | Açıklama:**
- Opens the main delivery interface | Ana teslimat arayüzünü açar
- `info` - Shows active delivery information | Aktif teslimat bilgilerini gösterir
- `top` - Shows leaderboard | Sıralamayı gösterir

**Permission:** `deliverycore.use`

### Quick Delivery | Hızlı Teslimat

#### Turkish Commands | Türkçe Komutlar
```
/teslim
/teslim <teslimat>
/teslim <teslimat> <miktar>
```

#### English Commands | İngilizce Komutlar
```
/deliver
/deliver <delivery>
/deliver <delivery> <amount>
```

**Description | Açıklama:**
- Quickly delivers items from inventory | Envanterden hızlıca eşya teslim eder
- `<delivery>` - Specific delivery name | Belirli teslimat adı
- `<amount>` - Specific amount to deliver | Teslim edilecek belirli miktar

**Permission:** `deliverycore.deliver`

## Admin Commands | Yönetici Komutları

### Basic Admin Commands | Temel Yönetici Komutları

```
/dc help
/dc version
/dc info
/dc reload
```

**Descriptions | Açıklamalar:**
- `help` - Shows command help | Komut yardımını gösterir
- `version` - Shows plugin version | Eklenti sürümünü gösterir
- `info` - Shows system information | Sistem bilgilerini gösterir
- `reload` - Reloads all configurations | Tüm yapılandırmaları yeniden yükler

**Permission:** `deliverycore.admin`

### Event Management | Etkinlik Yönetimi

```
/dc list
/dc status [name]
/dc start <name> [duration] [winners]
/dc stop <name>
/dc top [name]
```

**Descriptions | Açıklamalar:**
- `list` - Lists all deliveries | Tüm teslimatları listeler
- `status` - Shows event status | Etkinlik durumunu gösterir
- `start` - Starts an event manually | Etkinliği manuel başlatır
- `stop` - Stops an active event | Aktif etkinliği durdurur
- `top` - Shows leaderboard for event | Etkinlik sıralamasını gösterir

**Permission:** `deliverycore.admin`

### Category Management | Kategori Yönetimi

```
/dc categories
/dc categories reload
```

**Descriptions | Açıklamalar:**
- `categories` - Lists all categories | Tüm kategorileri listeler
- `categories reload` - Reloads category configuration | Kategori yapılandırmasını yeniden yükler

**Permission:** `deliverycore.admin`

## Command Examples | Komut Örnekleri

### Starting Events | Etkinlik Başlatma

```bash
# Start with default settings | Varsayılan ayarlarla başlat
/dc start gunluk

# Start with custom duration | Özel süre ile başlat
/dc start gunluk 2h

# Start with custom duration and winners | Özel süre ve kazanan ile başlat
/dc start gunluk 2h30m 5

# Start with winners only | Sadece kazanan ile başlat
/dc start gunluk default 3
```

### Duration Formats | Süre Formatları

```
1h        # 1 hour | 1 saat
30m       # 30 minutes | 30 dakika
2h30m     # 2 hours 30 minutes | 2 saat 30 dakika
90m       # 90 minutes | 90 dakika
default   # Use config duration | Yapılandırma süresini kullan
```

### Delivery Commands | Teslimat Komutları

```bash
# Quick deliver all items | Tüm eşyaları hızlı teslim et
/teslim

# Deliver to specific event | Belirli etkinliğe teslim et
/teslim gunluk

# Deliver specific amount | Belirli miktar teslim et
/teslim gunluk 64
```

## Permissions | İzinler

### Player Permissions | Oyuncu İzinleri

```yaml
deliverycore.use:
  description: Use delivery GUI | Teslimat GUI kullanma
  default: true

deliverycore.deliver:
  description: Deliver items | Eşya teslim etme
  default: true

deliverycore.deliver.auto:
  description: Use auto delivery | Otomatik teslimat kullanma
  default: true

deliverycore.deliver.chest:
  description: Use chest delivery | Sandık teslimatı kullanma
  default: true
```

### Admin Permissions | Yönetici İzinleri

```yaml
deliverycore.admin:
  description: All admin commands | Tüm yönetici komutları
  default: op
  children:
    deliverycore.admin.reload: true
    deliverycore.admin.start: true
    deliverycore.admin.stop: true
    deliverycore.admin.list: true
    deliverycore.admin.status: true

deliverycore.admin.reload:
  description: Reload configuration | Yapılandırma yenileme
  default: op

deliverycore.admin.start:
  description: Start events | Etkinlik başlatma
  default: op

deliverycore.admin.stop:
  description: Stop events | Etkinlik durdurma
  default: op

deliverycore.admin.list:
  description: List deliveries | Teslimat listeleme
  default: op

deliverycore.admin.status:
  description: View status | Durum görüntüleme
  default: op
```

### Bypass Permissions | Bypass İzinleri

```yaml
deliverycore.bypass:
  description: All bypass permissions | Tüm bypass izinleri
  default: op
  children:
    deliverycore.bypass.cooldown: true
    deliverycore.bypass.limit: true
    deliverycore.bypass.protection: true

deliverycore.bypass.cooldown:
  description: Bypass delivery cooldown | Teslimat bekleme süresini atla
  default: op

deliverycore.bypass.limit:
  description: Bypass delivery limits | Teslimat limitlerini atla
  default: op

deliverycore.bypass.protection:
  description: Bypass protection plugins | Koruma eklentilerini atla
  default: op
```

### Wildcard Permissions | Joker İzinler

```yaml
deliverycore.*:
  description: All DeliveryCore permissions | Tüm DeliveryCore izinleri
  default: op
  children:
    deliverycore.admin: true
    deliverycore.use: true
    deliverycore.deliver: true
    deliverycore.bypass: true
```

## Permission Setup Examples | İzin Kurulum Örnekleri

### LuckPerms Examples | LuckPerms Örnekleri

```bash
# Give basic player permissions | Temel oyuncu izinlerini ver
/lp group default permission set deliverycore.use true
/lp group default permission set deliverycore.deliver true

# Give admin permissions | Yönetici izinlerini ver
/lp group admin permission set deliverycore.admin true

# Give specific user bypass | Belirli kullanıcıya bypass ver
/lp user PlayerName permission set deliverycore.bypass.protection true
```

### PermissionsEx Examples | PermissionsEx Örnekleri

```bash
# Basic permissions | Temel izinler
/pex group default add deliverycore.use
/pex group default add deliverycore.deliver

# Admin permissions | Yönetici izinleri
/pex group admin add deliverycore.admin

# All permissions | Tüm izinler
/pex group owner add deliverycore.*
```

## Command Aliases | Komut Takma Adları

### Built-in Aliases | Yerleşik Takma Adlar

```yaml
deliverycore: [dc]
teslimat: [tm]
delivery: [deliver, deliverymenu, dm]
teslim: []
deliver: [del]
```

### Custom Aliases | Özel Takma Adlar

You can add custom aliases in your server's `commands.yml`:

Sunucunuzun `commands.yml` dosyasında özel takma adlar ekleyebilirsiniz:

```yaml
aliases:
  t: teslimat
  d: delivery
  ts: teslim
  dl: deliver
```

## Tab Completion | Sekme Tamamlama

DeliveryCore supports tab completion for:

DeliveryCore şunlar için sekme tamamlamayı destekler:

- Command names | Komut adları
- Delivery names | Teslimat adları
- Duration formats | Süre formatları
- Player names | Oyuncu adları

## Command Cooldowns | Komut Bekleme Süreleri

Some commands have built-in cooldowns:

Bazı komutların yerleşik bekleme süreleri vardır:

- `/teslim` - 3 seconds | 3 saniye
- `/deliver` - 3 seconds | 3 saniye
- GUI interactions - 1 second | GUI etkileşimleri - 1 saniye

**Bypass:** `deliverycore.bypass.cooldown`

## Error Messages | Hata Mesajları

Common error messages and solutions:

Yaygın hata mesajları ve çözümleri:

**"You don't have permission"**
- Check if player has required permission
- Verify permission plugin is working

**"No active delivery event"**
- Start an event with `/dc start <name>`
- Check if events are enabled in config

**"Invalid delivery name"**
- Use `/dc list` to see available deliveries
- Check spelling and case sensitivity

**"Event already running"**
- Use `/dc status` to check current events
- Stop existing event with `/dc stop <name>`

## Next Steps | Sonraki Adımlar

- [Configuration Guide](Configuration)
- [Setting up Deliveries](Deliveries)
- [Troubleshooting](Troubleshooting)