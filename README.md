# MAT 222 — Linear Algebra

Akdeniz Üniversitesi, Mühendislik Fakültesi, Bilgisayar Mühendisliği (İngilizce)  
2. Sınıf · Zorunlu ders (4 Kredi · 5 AKTS) · **2025 Bahar Slaytları:** Doç. Dr. Murat Karaçayır

**Etkileşimli dersler, adım adım simülasyonlar ve çıkmış sorular:** [akdenizos.org/lec/mat-222/](https://akdenizos.org/lec/mat-222/)

## Ders Planı ve Etkileşimli Konular

| # | Konu | Dönem | Etkileşimli Ders | Slaytlar |
|---|---|---|---|---|
| 1 | Doğrusal Sistemler, Gauss ve Gauss-Jordan Yok Etme | Vize | [akdenizos.org/lec/mat-222/?konu=linear-systems-and-gauss](https://akdenizos.org/lec/mat-222/?konu=linear-systems-and-gauss) | [W1](resources/slides/2025-spring/week-01-1-linear-systems.pdf) · [W2](resources/slides/2025-spring/week-02-1-gaussian-elimination.pdf) · [W3](resources/slides/2025-spring/week-03-1-rref-gauss-jordan.pdf) |
| 2 | Matris Tersleme, Elemanter Matrisler ve LU Ayrıştırması | Vize | [akdenizos.org/lec/mat-222/?konu=matrix-inverse-and-lu](https://akdenizos.org/lec/mat-222/?konu=matrix-inverse-and-lu) | [W3-2](resources/slides/2025-spring/week-03-2-matrix-inverse.pdf) · [W4-1](resources/slides/2025-spring/week-04-1-lu-decomposition.pdf) |
| 3 | Determinantlar, Kofaktör Açılımı, Cramer ve Pivotlama | Vize | [akdenizos.org/lec/mat-222/?konu=determinants-and-cramer](https://akdenizos.org/lec/mat-222/?konu=determinants-and-cramer) | [W4-2](resources/slides/2025-spring/week-04-2-determinants.pdf) · [W5-1](resources/slides/2025-spring/week-05-1-cramer-pivoting.pdf) |
| 4 | Vektör Uzayları, Alt Uzaylar, Baz, Boyut ve Rank-Nullity | Vize | [akdenizos.org/lec/mat-222/?konu=vector-spaces-and-basis](https://akdenizos.org/lec/mat-222/?konu=vector-spaces-and-basis) | [W5-2](resources/slides/2025-spring/week-05-2-vector-spaces-subspaces.pdf) · [W6](resources/slides/2025-spring/week-06-2-basis-nullspace-rank.pdf) |
| 5 | Lineer Dönüşümler, Matris Temsili ve Baz Değişimi | Vize | [akdenizos.org/lec/mat-222/?konu=linear-transformations](https://akdenizos.org/lec/mat-222/?konu=linear-transformations) | [W7](resources/slides/2025-spring/week-07-linear-transformations.pdf) |
| 6 | Özdeğerler, Özvektörler ve Köşegenleştirme | Final | [akdenizos.org/lec/mat-222/?konu=eigenvalues-and-diagonalization](https://akdenizos.org/lec/mat-222/?konu=eigenvalues-and-diagonalization) | [W8-1](resources/slides/2025-spring/week-08-1-eigenvalues-eigenvectors.pdf) · [W8-2](resources/slides/2025-spring/week-08-2-diagonalization-powers.pdf) · [W8-3](resources/slides/2025-spring/week-08-3-recurrence-relations.pdf) |
| 7 | İç Çarpım, Dik İzdüşüm ve Gram-Schmidt Süreci | Final | [akdenizos.org/lec/mat-222/?konu=inner-product-and-orthogonality](https://akdenizos.org/lec/mat-222/?konu=inner-product-and-orthogonality) | [W9](resources/slides/2025-spring/week-09-inner-product-projection.pdf) · [W10-1](resources/slides/2025-spring/week-10-1-gram-schmidt-orthogonality.pdf) |
| 8 | En Küçük Kareler, QR Ayrıştırması ve Gradyan Azalma | Final | [akdenizos.org/lec/mat-222/?konu=least-squares-qr-and-gradient-descent](https://akdenizos.org/lec/mat-222/?konu=least-squares-qr-and-gradient-descent) | [W10-2](resources/slides/2025-spring/week-10-2-least-squares-qr.pdf) · [W11-1](resources/slides/2025-spring/week-11-1-gradient-descent.pdf) |
| 9 | İteratif Yöntemler, Markov Süreçleri ve Simplex | Final | [akdenizos.org/lec/mat-222/?konu=iterative-markov-and-simplex](https://akdenizos.org/lec/mat-222/?konu=iterative-markov-and-simplex) | [W11-2](resources/slides/2025-spring/week-11-2-iterative-methods.pdf) · [W12-1](resources/slides/2025-spring/week-12-1-markov-processes.pdf) · [W12-2](resources/slides/2025-spring/week-12-2-linear-programming-simplex.pdf) |

## Sınav Arşivi ve Ödevler

- **Soru Bankası ve Çıkmışlar:** [exams/README.md](exams/README.md) · [akdenizos.org/lec/mat-222/?sorular](https://akdenizos.org/lec/mat-222/?sorular) (2023–2025 Vize, Final, Bütünleme, EEM 110 sınavları ve çözümlü soru bankası)
- **Ödevler:** [Assignment 1 (Yineleme & Dinamik Sistemler)](assignments/assignment-1/mat-222-assignment-1.pdf) · [Assignment 2 (QR & Gradyan Azalma)](assignments/assignment-2/mat-222-assignment-2.pdf)
- **Ders Bilgileri ve Kaynaklar:** [course-info.md](course-info.md)

## Klasör Düzeni (AkdenizOS Course Standard v2)

```text
README.md        Bu sayfa
course-info.md   Ders bilgileri, değerlendirme, haftalık plan ve sözlük
course.json      akdenizos.org/lec/mat-222/ manifest dosyası
search.json      Otomatik üretilen arama dizini
lessons/         9 etkileşimli Türkçe HTML ders (Lab.stepper + çıkmış sorular)
exams/           Tek birleşik questions.json, archive/ (2023-2025 sınav PDF/fotoğrafları)
assignments/     MAT 222 ödev soruları ve öğrenci çözümleri
resources/       2025 Bahar slaytları, ders kitapları, Python kodları ve ders notları
```
