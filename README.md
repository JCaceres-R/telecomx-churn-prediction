# 📡 TelecomX — Predicción de Cancelación de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completado-brightgreen)

Proyecto de Data Science enfocado en predecir qué clientes de una empresa de telecomunicaciones tienen mayor probabilidad de cancelar su servicio (**Churn**), utilizando modelos de clasificación supervisada.

---

## 📋 Descripción del Problema

TelecomX enfrenta una tasa de cancelación del **26.5%**. Identificar a los clientes en riesgo *antes* de que se vayan permite actuar con campañas de retención dirigidas, reduciendo el costo de adquisición y protegiendo los ingresos recurrentes.

---

## 🗂️ Estructura del Repositorio

```
telecomx-churn-prediction/
│
├── data/
│   └── telecomx_clean.csv          # Dataset limpio (post Parte 1)
│
├── notebooks/
│   ├── 01_EDA_y_Limpieza.ipynb     # Parte 1: Exploración y limpieza
│   └── 02_Modelado_Churn.ipynb     # Parte 2: Preprocesamiento y modelos
│
├── assets/
│   ├── confusion_matrix_lr.png
│   ├── confusion_matrix_rf.png
│   ├── feature_importance_lr.png
│   └── feature_importance_rf.png
│
├── requirements.txt
└── README.md
```

---

## 🔧 Pipeline del Proyecto

### Fase 1 — Preprocesamiento

| Paso | Técnica | Justificación |
|---|---|---|
| Codificación binaria | `map({'Yes':1, 'No':0})` | Variables con solo 2 categorías |
| Codificación multiclase | `OneHotEncoder(drop='first')` | Evita multicolinealidad (dummy trap) |
| Eliminación de redundancia | Correlación = 1.0 | `Charges_Daily` ≡ `Charges_Monthly` |
| Escalado | `StandardScaler` | Necesario para Regresión Logística |
| Desbalance de clases | `class_weight='balanced'` | 73% No Churn / 27% Churn |

### Fase 2 — Modelado

Se entrenaron dos modelos con distintas arquitecturas:

- **Modelo A:** Regresión Logística — sensible a la escala, requiere estandarización
- **Modelo B:** Random Forest — basado en árboles, no sensible a la escala

División: `70% train / 30% test` con `stratify=y` para mantener la proporción de clases.

---

## 📊 Resultados

| Métrica | Regresión Logística | Random Forest |
|---|---|---|
| **Accuracy** | 73.7% | 78.6% |
| **Recall (Churn)** | **78.8% ✅** | 48.8% ❌ |
| **Precision (Churn)** | 50.3% | 62.4% |
| **Churners detectados** | **442 / 561** | 274 / 561 |
| **Churners perdidos (FN)** | **119** | 287 |

> **Modelo seleccionado: Regresión Logística**
> En un problema de Churn, el error más costoso es no detectar a un cliente que se va (Falso Negativo). Un Recall de 78.8% supera estratégicamente al 48.8% del Random Forest, a pesar de tener menor Accuracy global.

---

## 🔍 Variables más Importantes

### Factores de Riesgo (aumentan el Churn)
| Variable | Evidencia |
|---|---|
| `internet_InternetService_Fiber optic` | Coef. +0.65 / RF 3.5% |
| `account_Contract_Month-to-month` | Coef. +0.52 / RF 10.0% |
| `account_PaperlessBilling` | Coef. +0.40 |

### Factores de Retención (reducen el Churn)
| Variable | Evidencia |
|---|---|
| `customer_tenure` | Coef. -0.75 / RF 23.5% |
| `account_Contract_Two year` | Coef. -0.80 |
| `internet_InternetService_No` | Coef. -0.85 |

---

## 💡 Conclusiones Estratégicas

1. **🔴 Fidelización Temprana** — El riesgo es crítico en los primeros 12 meses. Se recomienda un programa de onboarding intensivo en este período.
2. **🔴 Migración de Contratos** — El contrato mensual es el principal predictor de fuga. Incentivar contratos anuales con descuentos progresivos.
3. **🟠 Revisión de Fibra Óptica** — Mayor tasa de cancelación. Investigar si el problema es calidad, soporte o precio-valor.
4. **🟡 Optimización de Pagos** — Fomentar métodos automáticos sobre el cheque electrónico para reducir fricción en la renovación.
5. **🟢 Segmento VIP** — Clientes con cargos mensuales altos son los más valiosos y los de mayor riesgo. Atención preferencial para este grupo.

---

## ⚙️ Instalación

```bash
git clone https://github.com/tu-usuario/telecomx-churn-prediction.git
cd telecomx-churn-prediction
pip install -r requirements.txt
```

**`requirements.txt`**
```
pandas>=2.0
numpy>=1.24
scikit-learn>=1.3
matplotlib>=3.7
seaborn>=0.12
jupyter
```

---

## 🚀 Uso

```bash
jupyter notebook notebooks/02_Modelado_Churn.ipynb
```

---

## 👤 Autor

Desarrollado como parte del challenge de Data Science — **TelecomX**  
Programa de formación: Oracle Next Education + Alura Latam
