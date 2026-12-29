# MAT 222 — Linear Algebra (Ders Bilgileri)

- **Kurum:** Akdeniz Üniversitesi, Mühendislik Fakültesi, Bilgisayar Mühendisliği (İngilizce)
- **Ders Kodu / Adı:** MAT 222 — Linear Algebra
- **Sınıf / Dönem:** 2. Sınıf · 4. Yarıyıl (Bahar) · Zorunlu
- **Kredi / AKTS:** 4 + 0 · 4 Kredi · 5 AKTS
- **Dersi Veren (2025 Bahar slaytları):** Doç. Dr. Murat Karaçayır (Matematik Bölümü)
- **Koordinatör / Bilgi Paketi:** Prof. Dr. Melih Günay · Prof. Dr. Mehmet Cenkci ([Resmî Ders Bilgi Paketi PDF](resources/syllabus-mat-222.pdf))
- **Etkileşimli Platform:** [akdenizos.org/lec/mat-222/](https://akdenizos.org/lec/mat-222/)

## Değerlendirme (2025 Bahar)

| Bileşen | Ağırlık | Not |
|---|---|---|
| Ara Sınav (Midterm) | %25 – %30 | Hafta 1–7 konuları (doğrusal sistemler, matris tersleme, LU, determinant, vektör uzayları, lineer dönüşümler) |
| Ödevler (Assignments) | %20 – %30 | 2 ödev (15% + 15%; bireysel veya 2–3 kişilik grup, Python/hesaplama destekli) |
| Final Sınavı (Final) | %40 – %45 | Hafta 8–12 ağırlıklı (özdeğerler, köşegenleştirme, iç çarpım, Gram-Schmidt, en küçük kareler, gradyan azalma, Markov, LP/Simplex) |

## Haftalık Ders Planı (2025 Bahar — Murat Karaçayır Slaytları)

| Hafta | Konular | Slaytlar |
|---|---|---|
| 1 | Doğrusal denklemler, geometrik yorum, matrisler, vektörler ve doğrusal birleşimler | [W1-1](resources/slides/2025-spring/week-01-1-linear-systems.pdf), [W1-2](resources/slides/2025-spring/week-01-2-matrices-vectors.pdf) |
| 2 | Artırılmış matris, elemanter satır işlemleri, Gauss yok etme, echelon form, homojen sistemler | [W2-1](resources/slides/2025-spring/week-02-1-gaussian-elimination.pdf), [W2-2](resources/slides/2025-spring/week-02-2-echelon-homogeneous.pdf) |
| 3 | Rank, pivot/serbest değişkenler, RREF, Gauss-Jordan, matris çarpımı, ters matris, Hill Cipher | [W3-1](resources/slides/2025-spring/week-03-1-rref-gauss-jordan.pdf), [W3-2](resources/slides/2025-spring/week-03-2-matrix-inverse.pdf) |
| 4 | Elemanter matrisler, $A=LU$ ve $PA=LU$ ayrıştırması, determinantın temel özellikleri, kofaktör açılımı | [W4-1](resources/slides/2025-spring/week-04-1-lu-decomposition.pdf), [W4-2](resources/slides/2025-spring/week-04-2-determinants.pdf) |
| 5 | Satır indirgemeyle determinant, Cramer Kuralı, kısmi/ölçekli pivotlama, vektör uzayları ve alt uzaylar, Span, $C(A)$, $R(A)$ | [W5-1](resources/slides/2025-spring/week-05-1-cramer-pivoting.pdf), [W5-2](resources/slides/2025-spring/week-05-2-vector-spaces-subspaces.pdf) |
| 6 | Lineer bağımsızlık, baz ve boyut, $P_2$ polinom uzayı, koordinatlar, sıfır uzayı $N(A)$, $\text{rank}(A)+\text{nullity}(A)=n$, baza tamamlama | [W6-1](resources/slides/2025-spring/week-06-1-independence-dimension.pdf), [W6-2](resources/slides/2025-spring/week-06-2-basis-nullspace-rank.pdf), [W6-3](resources/slides/2025-spring/week-06-3-basis-extension-applications.pdf) |
| 7 | Lineer dönüşümler, standart matris, baz değişim matrisi, bileşke, $\mathbb{R}^2$ geometrik dönüşümleri (shear, rotation, projection) | [W7](resources/slides/2025-spring/week-07-linear-transformations.pdf) |
| 8 | Özdeğerler ve özvektörler, karakteristik polinom, özuzay, karmaşık özdeğerler, köşegenleştirme $A=PDP^{-1}$, matris kuvvetleri ve yineleme bağıntıları | [W8-1](resources/slides/2025-spring/week-08-1-eigenvalues-eigenvectors.pdf), [W8-2](resources/slides/2025-spring/week-08-2-diagonalization-powers.pdf), [W8-3](resources/slides/2025-spring/week-08-3-recurrence-relations.pdf) |
| 9 | Norm, iç çarpım, birim vektör, açı, diklik, dik izdüşüm, dik tümleyen $V^\perp$, en yakın nokta | [W9](resources/slides/2025-spring/week-09-inner-product-projection.pdf) |
| 10 | Ortogonal/ortonormal baz, Gram-Schmidt dikleştirme, Fourier serisi, En Küçük Kareler (normal denklemler, regresyon doğrusu/parabolü), $QR$ ayrıştırması | [W10-1](resources/slides/2025-spring/week-10-1-gram-schmidt-orthogonality.pdf), [W10-2](resources/slides/2025-spring/week-10-2-least-squares-qr.pdf) |
| 11 | Gradyan azalma (Gradient Descent) ve lineer regresyon, iteratif doğrusal sistem çözücüleri (Jacobi, Gauss-Seidel, köşegen baskınlık) | [W11-1](resources/slides/2025-spring/week-11-1-gradient-descent.pdf), [W11-2](resources/slides/2025-spring/week-11-2-iterative-methods.pdf) |
| 12 | Markov süreçleri, stokastik matris, kararlı durum (steady-state), Google PageRank, Doğrusal Programlama (LP) ve Simplex yöntemi | [W12-1](resources/slides/2025-spring/week-12-1-markov-processes.pdf), [W12-2](resources/slides/2025-spring/week-12-2-linear-programming-simplex.pdf) |

## Ders Kaynakları ve Kitaplar

- **David C. Lay, Steven R. Lay, Judi J. McDonald** — *Linear Algebra and Its Applications*, 5th Edition, Pearson, 2016 ([Kitap](resources/books/lay-linear-algebra-5th-ed.pdf) · [Çözüm Kılavuzu](resources/books/lay-linear-algebra-5th-ed-solutions.pdf))
- **Gilbert Strang** — *Introduction to Linear Algebra*, 6th Edition, Wellesley-Cambridge Press, 2023 ([Kitap](resources/books/strang-introduction-to-linear-algebra-6th-ed.pdf))
- **Jim Hefferon** — *Linear Algebra*, 4th Edition, 2020
- **B. Kolman & D. R. Hill** — *Uygulamalı Lineer Cebir* (ders bilgi paketi kaynağı)
- **Ek Bölüm Notları:** `resources/notes/linear-chapters/` (Chapter 1–7) ve öğrenci notu (`resources/notes/efes-notes/week-1.md`)

## Sınav Terimleri Sözlüğü (EN ↔ TR)

- **Augmented matrix** — Artırılmış matris
- **Row Echelon Form (REF) / RREF** — Satır basamak / indirgenmiş satır basamak formu
- **Leading / Free variable** — Pivot (öncü) / serbest değişken
- **Consistent / Inconsistent** — Tutarlı / tutarsız sistem
- **Invertible (Nonsingular) / Singular** — Terslenebilir / tekil matris
- **Span / Linearly independent** — Germe (ürettiği uzay) / lineer bağımsız
- **Column space $C(A)$ / Null space $N(A)$** — Sütun uzayı / sıfır uzayı
- **Rank & Nullity** — Rank ve sıfırlık ($\text{rank}(A) + \text{nullity}(A) = n$)
- **Eigenvalue / Eigenvector / Eigenspace** — Özdeğer / özvektör / özuzay
- **Diagonalization** — Köşegenleştirme ($A = PDP^{-1}$)
- **Orthogonal projection / Complement** — Dik izdüşüm / dik tümleyen ($V^\perp$)
- **Least Squares / Normal Equations** — En küçük kareler / normal denklemler ($A^T A \hat{x} = A^T b$)
- **Stochastic matrix / Steady-state** — Stokastik (geçiş) matrisi / kararlı durum vektörü
- **Slack variable / Basic Feasible Solution (BFS)** — Gevşeklik değişkeni / temel uygun çözüm
