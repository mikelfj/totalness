# totalness

Aplicación web interactiva para calcular el **grado de comparación** y el **grado de totalidad** (*degree of totalness*) entre vectores de [0,1]ⁿ. Sigue el capítulo 4 de:

> Ferrero-Jaurrieta, M., Horanská, Ľ., Lafuente, J., Mesiar, R., Dimuro, G. P., Takáč, Z., Gómez, M., Fernández, J., & Bustince, H. (2023). Degree of totalness: How to choose the best admissible permutation for vector fuzzy integration. *Fuzzy Sets and Systems, 466*, 108461. https://doi.org/10.1016/j.fss.2022.12.017

🔗 **Demo:** `https://TU_USUARIO.github.io/totalness/`

## Qué hace

Elige una función de disimilitud restringida δ (Def. 2.5, Prop. 4.8) y una negación N no llenante y no anulante. Con ellas:

1. **Grado de comparación (Def. 4.1, Teorema 4.5).** Dados dos vectores x e y, calcula
   `cd(x, y) = N( max_j max{0, sgn(x_j − y_j) · δ(x_j, y_j)} )`
   y muestra el cálculo paso a paso. Los vectores se pueden escribir o arrastrar.
2. **Diagrama de Hasse y grado de totalidad (Def. 3.2, Def. 4.2).** Dados varios vectores, dibuja el diagrama de Hasse del orden parcial ≤_V. Además, enumera las permutaciones admisibles y calcula
   `dt(σ) = (cd(x_σ(1), x_σ(2)), …, cd(x_σ(k−1), x_σ(k)))`.
3. **Ordenación de permutaciones (Sec. 4.3).** Con una secuencia M̃ = (M₁, …, M_p) de funciones de agregación, ordena las permutaciones de forma lexicográfica (Def. 4.13) y marca las mejores, que son las maximales.

Se han comprobado los resultados con los Ejemplos 4.6, 4.12 y 5.3 del artículo.

## Publicarlo en GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio público llamado `totalness`: **Add file → Upload files → Commit changes**.
2. Ve a **Settings → Pages → Build and deployment**. Elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
3. En 1–2 minutos estará en `https://TU_USUARIO.github.io/totalness/`.

Todo se ejecuta en el navegador, en un único `index.html` sin dependencias. Solo la fuente Literata se carga de Google Fonts.

## Ficheros

| Fichero | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa |
| `.nojekyll` | Indica a GitHub Pages que sirva los ficheros tal cual |
| `CITATION.cff` | Hace que GitHub muestre el botón **Cite this repository** con la referencia del artículo |

## Cómo citar

```bibtex
@article{FerreroJaurrieta2023totalness,
  title   = {Degree of totalness: How to choose the best admissible permutation for vector fuzzy integration},
  author  = {Ferrero-Jaurrieta, Mikel and Horansk{\'a}, {\v{L}}ubom{\'i}ra and Lafuente, Julio and Mesiar, Radko and Dimuro, Gra{\c{c}}aliz Pereira and Tak{\'a}{\v{c}}, Zdenko and G{\'o}mez, Marisol and Fern{\'a}ndez, Javier and Bustince, Humberto},
  journal = {Fuzzy Sets and Systems},
  volume  = {466},
  pages   = {108461},
  year    = {2023},
  doi     = {10.1016/j.fss.2022.12.017}
}
```
