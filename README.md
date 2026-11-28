# 🧬 Predicción de Hospitalización en Pacientes con Biopsia de Próstata

Este proyecto se centra en el **análisis de datos de pacientes que se sometieron a biopsias de próstata**, con el objetivo de **predecir la hospitalización** posterior al procedimiento.  
Se utiliza un enfoque de **Machine Learning** para identificar las características más relevantes asociadas a un mayor riesgo de hospitalización.


## 📂 Estructura del Repositorio
- `BBDD_Hospitalización.xlsx` → datos usados en el análisis (570 pacientes, 20 variables).
- `Taller3.ipynb` → notebook con el análisis y el modelo.
- `README.md` → documentación del proyecto.

## 🔒 Sobre los datos
Los datos están **anonimizados**: no traen nombres, documentos, fechas ni ningún otro dato que identifique
a un paciente. Solo tienen variables clínicas: edad, diabetes, PSA, biopsias previas, antibiótico de la
profilaxis, número de muestras, complicaciones infecciosas, cultivos y días de hospitalización.
Se usaron con fines académicos, dentro de un taller de machine learning.


## 🔎 Contenido del Proyecto
1. **Exploratory Data Analysis (EDA)**  
   - Análisis exploratorio de las características de los pacientes.  
   - Relación de variables clínicas con la hospitalización.  

2. **Preprocesamiento de Datos**  
   - Limpieza de datos.  
   - Conversión de tipos y normalización.  
   - Manejo de valores faltantes.  

3. **Modelado de Datos**  
   - Entrenamiento de un modelo de clasificación con **RandomForestClassifier**.  
   - Ajuste de hiperparámetros y validación.  

4. **Evaluación del Modelo**  
   - Métricas de rendimiento: **precisión, recall, F1-score**.  
   - Interpretación de resultados.  

5. **Conclusiones y Recomendaciones**  
   - Hallazgos sobre factores de riesgo.  
   - Sugerencias para mejorar el modelo y su capacidad predictiva.  


## ⚙️ Instrucciones de Uso
```bash
git clone https://github.com/MiguelGalleg05/biopsia-prostata-analitica-ml.git
cd biopsia-prostata-analitica-ml
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook Taller3.ipynb
```

### 🛠️ Tecnologías utilizadas
Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
Jupyter Notebook
Excel (fuente de datos)

### 📣 Autor
Miguel Gallego Álvarez
✉️ miguelgallego2020@gmail.com
