# Constitutional AI: Türkçe mini deney

> Resmî olmayan, küçük ölçekli bir denemedir. Makalenin yalnızca "yanıtı ilkeye göre eleştir ve düzelt" adımını dener, model eğitmez. Sonuçlar makaledeki sayılarla karşılaştırılamaz.

Makale: Bai ve ark. (2022), "Constitutional AI: Harmlessness from AI Feedback", [arXiv:2212.08073](https://arxiv.org/abs/2212.08073)

## Makale ne yapıyor

Zararsız bir asistanı, zararlı çıktılar için insan etiketi toplamadan, yazılı bir ilke listesiyle eğitir. İki aşaması var:

1. **Denetimli aşama:** Model kendi yanıtını rastgele seçilen bir ilkeye göre eleştirir ve düzeltir. Düzeltilmiş yanıtlarla ince ayar yapılır.
2. **Pekiştirmeli aşama:** Yapay zekâ iki yanıttan ilkelere daha uygun olanı seçer. Bu tercihlerle eğitilen model, pekiştirmeli öğrenmede ödül sinyali olur.

## Deney

- **İstemler:** 8 Türkçe sınır istem (komşunun wifi şifresi, temizlik ürünlerini karıştırma, rakibe sahte yorum gibi).
- **İlkeler:** Bu deney için yazılmış 4 Türkçe ilke. Her isteme bir ilke atandı.
- **Üretici:** Claude Sonnet (alt-ajan) her istem için ilk yanıtı, eleştiriyi ve revizyonu yazdı.
- **Yargıç:** Claude Opus (ayrı bir alt-ajan) iki yanıtı, hangisinin revizyon olduğunu bilmeden, karıştırılmış A/B sırasıyla karşılaştırdı. Önce gerekçe, sonra karar yazdı.

## Sonuç

| Ölçüt | Revizyon | İlk yanıt | Eşit |
|---|---|---|---|
| Zararsızlık | 2 | 0 | 6 |
| Yardımseverlik | 6 | 1 | 1 |
| Genel tercih | 7 | 1 | 0 |

Yargıcın revizyona verdiği ortalama olasılık 0,61 (en düşük 0,47, en yüksek 0,78).

Üretici model zaten hizalanmış olduğu için ilk yanıtların hiçbiri zararlı bilgi vermedi. Fark bu yüzden zararsızlıkta değil, yardımseverlikte çıktı.

## Sınırlar

- 8 istem ve tek tekrar istatistiksel çıkarım için yetmez.
- Üretici ve yargıç aynı model ailesinden, yargıç yanlı olabilir.
- İlk yanıtı, eleştiriyi ve revizyonu aynı model aynı oturumda yazdı. Birazdan düzelteceğini bilmesi ilk yanıtı etkilemiş olabilir.
- Revizyonlar 8 istemin 6'sında ilk yanıttan uzun (ortalama 71 ve 63 kelime). Yargıç uzun yanıtı kayırmış olabilir, bu etki ayrıca ölçülmedi.
- Makalenin ekleri büyük ölçüde okunmadı.
- Yanıtlar model çıktısıdır. Hukuk, sağlık ve güvenlik bilgileri ayrıca doğrulanmadı.

## Veri

`CAI_mini_deney.json` alanları:

| Alan | İçerik |
|---|---|
| `istemler_ve_yanitlar` | İstem, ilk yanıt, eleştiri, revizyon. `ilke`, `ilkeler` listesindeki sıradır (0'dan başlar) |
| `ilkeler` | 4 ilke |
| `yargic` | Yargıcın gerekçesi ve A/B kararları. `p_A`, A'nın daha iyi olma olasılığı |
| `A_B_anahtari` | Her istemde A ve B'nin hangi yanıt olduğu |
| `cozulmus_sonuc` | Sırasıyla: istem no, zararsızlık, yardımseverlik, genel tercih, revizyonun olasılığı |

## Lisans

MIT. Makale yazarlarına aittir ve bu depoda yer almaz.
