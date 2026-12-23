# Ta'lim yangiliklari avto-post

Har 30 daqiqada (07:00–22:30, Toshkent) manbalarni tekshiradi. Maktab, o'quvchi, talaba va ustozlarga oid
yangilik chiqsa, Gemini uni kanal uslubida o'zbekcha (lotin) qayta yozadi va rasm bilan
@islom_aka_blog kanaliga joylaydi (heshtegsiz). Manbada rasm bo'lmasa, Openverse'dan erkin litsenziyali rasm tanlanadi; topilmasa post rasmsiz chiqadi. Bir tekshiruvda ko'pi bilan 2 ta, kuniga 12 ta post.

- Manbalar: `sources.json`
- Secrets: `BOT_TOKEN`, `GEMINI_API_KEY`, `OWNER_CHAT_ID`
- Bot: alohida yangi bot (avto-post botidan boshqa). U @islom_aka_blog kanalida admin bo'lishi va "Post messages" huquqi yoqilgan bo'lishi kerak. `BOT_TOKEN` shu yangi botniki.
- Qo'lda ishga tushirilsa (Run workflow) post kanalga emas, sinov sifatida sizga keladi.
- Birinchi rejali ishga tushishda mavjud xabarlar faqat belgilanadi, keyin chiqqanlari joylanadi.
