# Dars 23 — Cost Function va Gradient Descent (Amaliyot)

Najot Ta'lim Machine Learning kursi, Dars 23 uy vazifasi. 8 ta topshiriqdan iborat bo'lib, cost function tushunchasidan tortib to gradient descent, learning rate va bias (b) parametrini o'z ichiga olgan chiziqli model o'qitishgacha bo'lgan mavzularni mustahkamlaydi.

## Mundarija

**Qism 1. Cost function bilan tanishish**
1. `C(w)` ni qo'lda va kodda hisoblash
2. Grafikka qarab hosila ishorasini aniqlash
3. Yangi ma'lumot uchun cost function

**Qism 2. Gradient va gradient descent**
4. `gradient(w)` funksiyasini yozish
5. Gradient descent loopini ishga tushirish
6. Learning rate bilan solishtirish (juda kichik vs juda katta)

**Qism 3. To'liq o'qitish jarayoni**
7. To'xtash sharti (tolerance) bilan `while` loop
8. Bias (`b`) bilan model — Uzum Market mini-loyihasi (`ŷ = w·x + b`, matplotlib bilan cost egri chizig'i)

## Fayllar

| Fayl | Tavsif |
|---|---|
| `cost_function_practice.ipynb` | Uy vazifasi — barcha 8 topshiriq, javoblar va kod |
| `requirements.txt` | Notebook'ni ishga tushirish uchun zarur kutubxonalar |

## Ishga tushirish

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook cost_function_practice.ipynb
```

## Talab qilinadigan kutubxonalar

- numpy
- matplotlib
- jupyter

## Muallif

Zaxro Madrimova — [github.com/madrimovazaxro](https://github.com/madrimovazaxro)
