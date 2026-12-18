# agrupacion-de-estrellas

Análisis de **aprendizaje no supervisado** sobre un conjunto de 240 estrellas para descubrir sus tipos de forma automática. Se comparan tres algoritmos de clustering (K-Means, jerárquico y DBSCAN) y se contrastan los grupos obtenidos con las clases astronómicas conocidas.

### Datos

240 estrellas y 6 variables: `Temperature`, `L` (luminosidad), `R` (radio), `A_M` (magnitud absoluta), `Color` y `Spectral_Class`. Sin valores nulos. 
Los datos no se incluyen en el repositorio. Para reproducir el análisis hay que disponer de un CSV con las mismas columnas (`Temperature`, `L`, `R`, `A_M`, `Color`, `Spectral_Class`).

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

| Método | Clusters | Silhouette | % ruido | DBCV |
|---|--:|--:|--:|--:|
| K-Means (K=6) | 6 | 0,664 | 0 | n/a |
| Jerárquico (ward, K=6) | 6 | 0,659 | 0 | n/a |
| DBSCAN (`eps`=0,5, `min_samples`=5) | 4 | 0,677* | 9,6 % (23 estrellas) | 0,835 |
 
**Por qué no se elige DBSCAN.** Aunque obtiene el silhouette más alto, encuentra 4 grupos frente a las 6 clases astronómicas conocidas y deja 23 estrellas sin asignar. Gran parte de lo que marca como ruido acaba agrupado en K-Means y en el jerárquico, y para clasificar estrellas no conviene dejar instancias sin clase. K-Means y el jerárquico dan resultados casi idénticos; el dendrograma de este último es útil para decidir K.
 
**Pipeline recomendado:** codificación ordinal → `StandardScaler` → PCA (2) → K-Means (K=6), con silhouette 0,664.

**Comparación con las clases astronómicas** (enana roja, enana marrón, enana blanca, secuencia principal, supergigante, hipergigante): los clusters no coinciden del todo con la tabla de referencia. Posibles causas: PCA reduce 6 dimensiones a 2 y distorsiona las distancias, las enormes diferencias de escala entre clases (por ejemplo en `L` y `R`) siguen afectando tras el escalado, y 240 instancias son pocas para clases tan distintas.

### Estructura

```
clustering_tipos_estrella.ipynb
requirements.txt
README.md
```

### Instalación y uso

```bash
# Clonar repositorio
pip install -r requirements.txt
jupyter notebook clustering_tipos_estrella.ipynb
```

Coloca `stars_data.csv` en la misma carpeta que el notebook. Dependencias principales: `pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn` y `dbcv`. El notebook fija la semilla (`SEED = 42`) para que los resultados sean reproducibles.

### Aviso

Proyecto académico de tercer curso para la asignatura *Machine Learning* (Universidad Carlos III de Madrid).

### Autoras

Marta Vindel Navas · Paula Martínez Lechón
