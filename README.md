# agrupacion-de-estrellas

[Español](#español) · [English](#english)

---

## Español

Análisis de **aprendizaje no supervisado** sobre un conjunto de 240 estrellas para descubrir sus tipos de forma automática. Se comparan tres algoritmos de clustering (K-Means, jerárquico y DBSCAN) y se contrastan los grupos obtenidos con las clases astronómicas conocidas.

### Datos

240 estrellas y 6 variables: `Temperature`, `L` (luminosidad), `R` (radio), `A_M` (magnitud absoluta), `Color` y `Spectral_Class`. Sin valores nulos. Los datos no se incluyen en el repositorio.

### Metodología

1. **Codificación ordinal** de las variables categóricas siguiendo un criterio físico:
   - `Spectral_Class`: de más caliente a más fría (O → B → A → F → G → K → M).
   - `Color`: de más a menos energía (azul → rojo). Antes se **normalizan** las variantes de formato (mayúsculas, guiones, espacios), que hacían que el mismo color apareciera como valores distintos.
2. **Escalado** con `StandardScaler`, para que ninguna variable domine el cálculo de distancias.
3. **PCA a 2 componentes** (explican más del 85 % de la varianza), sobre las que se aplican los algoritmos.
4. **Algoritmos y selección de hiperparámetros:**
   - **K-Means:** método del codo (sugiere K=4) y silhouette (sugiere K=6).
   - **Jerárquico:** comparación de *linkages*, dendrograma e índice silhouette. Se elige `ward` con K=6.
   - **DBSCAN:** `eps` estimado con el gráfico de k-distancia y búsqueda de `eps` y `min_samples` con **DBCV**, la métrica pensada para clustering basado en densidad.
5. **Métricas:** silhouette, Davies-Bouldin y DBCV.

### Resultados

| Método | Clusters | Silhouette | Comentario |
|---|--:|--:|---|
| K-Means (K=6) | 6 | ~0.66 | El más estable |
| Jerárquico (ward, K=6) | 6 | ~0.65 | Resultados casi idénticos; el dendrograma ayuda a decidir K |
| DBSCAN | según búsqueda | el más alto (sin contar ruido) | Deja demasiadas estrellas sin asignar |

Aunque DBSCAN obtiene la mayor puntuación, gran parte de lo que marca como ruido acaba agrupado en los otros dos métodos, y para clasificar estrellas no conviene dejar instancias sin clase. **Pipeline recomendado:** codificación ordinal → `StandardScaler` → PCA (2) → K-Means (K=6).

**Comparación con las clases astronómicas** (enana roja, enana marrón, enana blanca, secuencia principal, supergigante, hipergigante): los clusters no coinciden del todo con la tabla de referencia. Posibles causas: PCA reduce 6 dimensiones a 2 y distorsiona las distancias, las enormes diferencias de escala entre clases (por ejemplo en `L` y `R`) siguen afectando tras el escalado, y 240 instancias son pocas para clases tan distintas.

### Estructura

```
notebooks/
  star_type_clustering.ipynb
requirements.txt
```

### Instalación y uso

```bash
git clone https://github.com/<tu-usuario>/star-type-clustering.git
cd star-type-clustering
pip install -r requirements.txt
pip install git+https://github.com/FelSiq/DBCV
jupyter notebook notebooks/star_type_clustering.ipynb
```

Coloca `stars_data.csv` en la ruta que espera el notebook. Dependencias principales: `pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn` y `dbcv`.

### Aviso

Proyecto académico de tercer curso para la asignatura *Machine Learning* (Universidad Carlos III de Madrid).

### Autoras

Marta Vindel Navas · Paula Martínez Lechón

---

## English

**Unsupervised learning** analysis on a dataset of 240 stars, aiming to discover star types automatically. Three clustering algorithms (K-Means, hierarchical and DBSCAN) are compared, and the resulting groups are contrasted with known astronomical classes.

### Data

240 stars and 6 variables: `Temperature`, `L` (luminosity), `R` (radius), `A_M` (absolute magnitude), `Color` and `Spectral_Class`. No missing values. The data is not included in the repository.

### Methodology

1. **Ordinal encoding** of the categorical variables using a physical criterion:
   - `Spectral_Class`: hottest to coolest (O → B → A → F → G → K → M).
   - `Color`: most to least energetic (blue → red). Formatting variants (case, hyphens, spacing) are **normalised** first, since they made the same colour appear as different values.
2. **Scaling** with `StandardScaler`, so that no variable dominates the distance calculations.
3. **PCA to 2 components** (explaining over 85% of the variance), on which the algorithms are run.
4. **Algorithms and hyperparameter selection:**
   - **K-Means:** elbow method (suggests K=4) and silhouette (suggests K=6).
   - **Hierarchical:** comparison of linkages, dendrogram and silhouette index. `ward` with K=6 is chosen.
   - **DBSCAN:** `eps` estimated with the k-distance plot, then a search over `eps` and `min_samples` using **DBCV**, the metric designed for density-based clustering.
5. **Metrics:** silhouette, Davies-Bouldin and DBCV.

### Results

| Method | Clusters | Silhouette | Comment |
|---|--:|--:|---|
| K-Means (K=6) | 6 | ~0.66 | The most stable |
| Hierarchical (ward, K=6) | 6 | ~0.65 | Almost identical results; the dendrogram helps choose K |
| DBSCAN | from the search | highest (excluding noise) | Leaves too many stars unassigned |

Although DBSCAN gets the highest score, much of what it flags as noise ends up grouped by the other two methods, and when classifying stars it is undesirable to leave instances without a class. **Recommended pipeline:** ordinal encoding → `StandardScaler` → PCA (2) → K-Means (K=6).

**Comparison with astronomical classes** (red dwarf, brown dwarf, white dwarf, main sequence, supergiant, hypergiant): the clusters do not fully match the reference table. Likely causes: PCA squeezes 6 dimensions into 2 and distorts distances, the huge scale differences between classes (e.g. in `L` and `R`) still affect results after scaling, and 240 instances are few for classes this different.

### Structure

```
notebooks/
  star_type_clustering.ipynb
requirements.txt
```

### Installation and usage

```bash
git clone https://github.com/<your-username>/star-type-clustering.git
cd star-type-clustering
pip install -r requirements.txt
pip install git+https://github.com/FelSiq/DBCV
jupyter notebook notebooks/star_type_clustering.ipynb
```

Place `stars_data.csv` at the path the notebook expects. Main dependencies: `pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn` and `dbcv`.

### Disclaimer

Third-year academic project for the *Machine Learning* course at Universidad Carlos III de Madrid.

### Authors

Marta Vindel Navas · Paula Martínez Lechón
