# Identificación, Modelado 3D y Docking Molecular del Receptor Olfativo Or10 de *Bombyx mori*

Ayelen Ordoñez  
Bioinformática Aplicada
16/12/2026

---

## 1. Introducción y Objetivo

Los insectos detectan feromonas en el ambiente mediante receptores olfativos especializados ubicados en sus antenas. En el gusano de seda (*Bombyx mori*), dos feromonas clave en la comunicación química son el **bombykol** y el **bombykal**.

El objetivo de este trabajo fue identificar una secuencia aminoacídica problema de 388 residuos, determinar su función biológica y estructura tridimensional, localizar su bolsillo de unión y comparar mediante *docking* molecular la afinidad e interacciones estructurales del receptor frente a **bombykol** y **bombykal**.

---

## 2. Metodología

1. **Identificación y caracterización de la secuencia problema:**
   * Se realizó una búsqueda de similitud mediante **BLASTp (NCBI)**, identificando que la secuencia corresponde al **receptor olfativo 10** de *Bombyx mori* (`olfactory receptor 10 [Bombyx mori]`, código RefSeq: `NP_001104819.1`, gen *Or-10* / *BmOR25*, respaldo guardado en `Or10_Bombyx_mori.gp`).
   * Se analizó la secuencia en **DeepTMHMM** para predecir su topología y regiones transmembrana.

2. **Modelado 3D y búsqueda del sitio de unión:**
   * Se construyó el modelo tridimensional por homología en **SWISS-MODEL** (`Proteina.pdb`), utilizando como molde un receptor olfativo de *Bombyx mandarina*.
   * El modelo 3D se analizó en **PrankWeb**, identificando la cavidad principal de unión (Pocket 1) centrada en las coordenadas `x = 144.444`, `y = 136.399`, `z = 99.018`.(Archivo .PNG `PrankWeb_2`)

3. **Preparación de ligandos y Docking Molecular:**
   * Se obtuvieron las estructuras 3D de **Bombykol** (*(10E,12Z)-hexadeca-10,12-dien-1-ol*) y **Bombykal** (*(10E,12Z)-hexadeca-10,12-dienal*) en formato `.sdf`, convirtiéndolas a `.pdb` en **PyMOL**.
   * En **AutoDock Tools** se preparó el receptor con hidrógenos polares (`Proteina.pdbqt`), se configuraron ambos ligandos (`bombykol.pdbqt` y `bombykal.pdbqt`) y se definió una *Grid Box* de `22 x 22 x 22 Å` (espaciado `1.000 Å`) centrada en el bolsillo de PrankWeb.
   * Las simulaciones de *docking* se ejecutaron en **AutoDock Vina** desde terminal Ubuntu utilizando los archivos de configuración correspondientes.

4. **Análisis estructural y visualización:**
   * Las conformaciones de mayor afinidad y los residuos circundantes ubicados a menos de 4.0 Ångströms (Å) se inspeccionaron en **PyMOL**.

---

## 3. Resultados

### 3.1. Función biológica y estructura del receptor

De acuerdo con la anotación obtenida en NCBI (`Or10_Bombyx_mori.gp`), el receptor **Or10** es una proteína transmembrana presente en las neuronas sensoriales olfativas de las antenas de *Bombyx mori*, cuya función es **reconocer y unir feromonas volátiles** del entorno para desencadenar, junto con el correceptor Orco, la señalización nerviosa asociada a la respuesta olfativa[cite: 3].

El análisis topológico en **DeepTMHMM** y el modelo generado en **SWISS-MODEL** confirmaron que la proteína está conformada por **7 hélices alfa transmembrana (TM1–TM7)** que delimitan un bolsillo hidrofóbico central donde se alojan los ligandos.

---

### 3.2. Afinidad de unión (AutoDock Vina)

En las simulaciones realizadas con **AutoDock Vina**, ambos ligandos presentaron energías de unión favorables (valores negativos en **kcal/mol**). **Bombykal** (Archivo .txt `log_bombykal`)mostró una mayor afinidad teórica por Or10 (**-6.610 kcal/mol**) frente a **Bombykol** (Archivo .txt `log_bombykol`)(**-6.403 kcal/mol**), además de mantener una conformación más estable en su segundo modo de unión (`RMSD l.b. = 1.806 Å` frente a `3.554 Å`).

---

### 3.3. Residuos en contacto e imágenes del complejo (PyMOL)

Al evaluar los aminoácidos situados a una distancia menor o igual a **4.0 Å** de cada ligando en su mejor conformación (Modo 1), se identificó un núcleo compartido de 18 residuos mayoritariamente hidrofóbicos y aromáticos (`PHE`, `TRP`, `LEU`, `VAL`, `ILE`, `MET`, `TYR`) que estabilizan la cadena carbonada de 16 carbonos:

* **Bombykal (22 residuos en contacto):** `TRP57`, `ASP65`, `MET69`, `PHE130`, `PHE133`, `THR134`, `GLN137`, `TRP138`, `LEU141`, `ARG148`, `LEU150`, `PRO151`, `ASN153`, `GLU154`, `ARG280`, `ALA289`, `GLN290`, `ALA293`, `SER296`, `TYR297`, `VAL299`, `ILE300`.
* **Bombykol (19 residuos en contacto):** `ASP65`, `MET69`, `PHE130`, `PHE133`, `THR134`, `GLN137`, `TRP138`, `LEU141`, `ARG148`, `PRO151`, `PHE152`, `ASN153`, `GLU154`, `ARG280`, `ALA293`, `SER296`, `TYR297`, `VAL299`, `ILE300`.

**Figura 1. Complejo Or10 – Bombykal (-6.610 kcal/mol) en el bolsillo activo:**  
![Docking Bombykal](docking_bombykal.png)

**Figura 2. Complejo Or10 – Bombykol (-6.403 kcal/mol) en el bolsillo activo:**  
![Docking Bombykol](docking_bombykol.png)

---

## 4. Conclusiones

* Mediante el análisis de similitud y topología se determinó que la secuencia problema corresponde al receptor olfativo **Or10** de *Bombyx mori* (`NP_001104819.1`), una proteína compuesta por **7 hélices alfa transmembrana** encargada de la detección de feromonas volátiles[cite: 3].
* Ambos ligandos se acoplaron favorablemente dentro de la cavidad transmembrana de 22 × 22 × 22 Å predicha por PrankWeb, estableciendo múltiples contactos a menos de 4.0 Å con residuos hidrofóbicos y aromáticos del bolsillo.
* **Or10** presentó mayor afinidad teórica por **Bombykal** (-6.610 kcal/mol, 22 residuos en contacto) que por **Bombykol** (-6.403 kcal/mol, 19 residuos en contacto).