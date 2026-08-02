# Osmon hisoblagich

Brauzerda ishlaydigan hisoblagich. Butun mantiq — leksik tahlil, ifoda tahlilchisi va interfeys — [Osmon](https://osmon.dev) dasturlash tilida yozilgan.

![Osmon hisoblagich](assets/screenshot.png)

## Nima bor

- **Haqiqiy ifoda tahlilchisi.** `eval` ishlatilmaydi. Tokenizer va rekursiv-tushuvchi parser amallar ustuvorligini, qavslarni va unar minusni o'zi hisoblaydi: `2+3*4 = 14`, `(2+3)*4 = 20`, `2*-3 = -6`.
- **Aniq xatoliklar.** `1/0` → *Nolga bo'lib bo'lmaydi*, `(1+2` → *Qavs yopilmagan*.
- **Jonli natija.** Ifoda to'g'ri bo'lishi bilan ekran ostidagi ufq chizig'i yonadi va natija ko'rinadi — `=` bosishdan oldin.
- **Klaviatura.** `0-9 . ( ) + - * / %`, `Enter`, `Backspace`, `Esc`.
- **Tasma.** Oxirgi 14 ta hisob saqlanadi; qayta ishlatish uchun ustiga bosing.
- **Suzuvchi nuqta tuzatilgan.** `0.1+0.2 = 0.3`.

<img src="assets/screenshot-xato.png" width="420" alt="Xatolik holati">

## Ishga tushirish

```bash
git clone https://github.com/ismoilovdevml/osmon-lang.git
cd osmon-lang
python3 -m http.server 8000
```

So'ng <http://localhost:8000> ni oching.

> Osmon fayli `fetch` orqali yuklanadi, shuning uchun `index.html` ni to'g'ridan-to'g'ri ochish emas, HTTP server kerak.

## Tuzilishi

```text
index.html              — belgilash (markup)
assets/style.css        — uslublar
src/calculator.osmon    — butun mantiq, Osmon tilida
osmon/osmonscript.js    — Osmonscript ish vaqti (brauzerda transpilyatsiya qiladi)
```

`osmonscript.js` sahifadagi `<script type="text/x-osmonscript">` teglarini topadi, manbani JavaScriptga o'giradi va ishga tushiradi. Ya'ni qurish (build) bosqichi yo'q.

## Grammatika

```text
qoshuv    -> kopaytuv (("+" | "-") kopaytuv)*
kopaytuv  -> birlamchi (("*" | "/" | "%") birlamchi)*
birlamchi -> ("-" | "+") birlamchi | son | "(" qoshuv ")"
```

Har bir qoida — [`src/calculator.osmon`](src/calculator.osmon) dagi bitta funksiya:

```js
funksiya kopaytuv() {
    joy chap = birlamchi();
    qachonki (joriy() != nol va joriy().qiy == "*") {
        joyi = joyi + 1;
        chap = chap * birlamchi();
    }
    qaytar chap;
}
```

## Osmon tili

O'zbekcha sintaksisli dasturlash tili: `funksiya`, `agar`/`unda`, `qachonki`, `joy`, `qaytar`, `urin`/`tut`.

[Sayt](https://osmon.dev) · [Wiki](https://wiki.osmon.dev) · [VSCode kengaytmasi](https://marketplace.visualstudio.com/items?itemName=osmon.osmon)

O'rnatish:

```bash
# macOS / Linux
curl -fsSL https://sh.osmon.dev/install.sh | sh

# Windows (PowerShell)
iwr https://sh.osmon.dev/install.ps1 -useb | iex
```

Til [Xinux jamiyati](https://xinux.uz) tomonidan ishlab chiqilgan. Osmonscript ish vaqti MIT litsenziyasi ostida.
