# Güncelleme Akış Diyagramı

```mermaid
flowchart TD
    A([Uygulama açılır]) --> B[Sürüm bilgisini kontrol et]
    B --> C{Yeni sürüm var mı?}
    C -- Hayır --> Z([Bitti])
    C -- Evet --> D[Paketi ve imzayı indir]
    D --> E{İmza geçerli mi?}
    E -- Hayır --> R1[REDDET]
    E -- Evet --> F{Sürüm kurulu sürümden büyük mü?}
    F -- Hayır --> R2[REDDET: rollback]
    F -- Evet --> G[Eski sürümü yedekle]
    G --> H[Yeni sürümü kur]
    H --> I{Kurulum başarılı mı?}
    I -- Evet --> J([Tamam])
    I -- Hayır --> K[Yedekten geri al]
    R1 --> Z
    R2 --> Z
    K --> Z
```
