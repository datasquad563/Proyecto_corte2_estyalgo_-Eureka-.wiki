## 4. Aplicación práctica del algoritmo

### Ejemplo de entrada (usuario)
Tipo de vehículo: Sedán  
Combustible: Gasolina  
Consumo: 11 km/L  
Precio: 15.000 – 24.000 USD  
Maletero: 350 L  
Pesos (atributos: [consumo, precio, maletero]): [0.6, 2.5, 1.6]  
k = 2

<img width="621" height="690" alt="image" src="https://github.com/user-attachments/assets/90294d13-06eb-4d34-b9e1-61e0db708f7d" />


## Proceso interno (flujo de K-NN)

### 1. Filtrado inicial (O(n))
Se eliminan los autos que no cumplen tipo y combustible.

### 2. Normalización (O(m · d))
Escalado de atributos numéricos (consumo, precio, maletero) a [0, 1].

### 3. Construcción de vectores (O(d) + O(m · d))
Vector de usuario (normalizado y ponderado) y vectores de cada vehículo.

### 4. Entrenamiento / indexado (O(m · d))
Almacenamiento de los vectores listos para comparación.

### 5. Cálculo de vecinos más cercanos (O(m · d + m · log k))
Cálculo de distancia o similitud entre el vector usuario y cada vector de auto; 
mantenimiento de la estructura para obtener los k mejores.

### 6. Ordenamiento final por similitud (O(k · log k))
Ordenar los k vecinos por puntaje y devolver el top.

---

### Nota sobre pesos
Los pesos `[0.6, 2.5, 1.6]` se aplican a los atributos normalizados antes de calcular la distancia/similitud, 
para reflejar la importancia relativa de cada atributo.

---

## Complejidad algorítmica (detallada)

| Paso                     | Complejidad          |
|--------------------------|----------------------|
| Filtrado inicial         | O(n)                 |
| Normalización            | O(m · d)             |
| Construcción de vectores | O(d) + O(m · d)      |
| Entrenamiento / indexado | O(m · d)             |
| Vecinos más cercanos     | O(m · d + m · log k) |
| Ordenamiento             | O(k · log k)         |

**Resultado total (sumando pasos):**

O(n) + O(m·d) + O(m·d) + O(m·d) + O(m·d + m·log k) + O(k·log k)

---

### Simplificaciones útiles
- **Caso general:** `O(n) + O(m·d) + O(m·log k)`  
- **Caso específico (dataset con 15 autos):** `O(15) ≈ O(1)` — prácticamente constante en este POC.  

> A medida que la base de datos escala, la porción dominante crece de forma aproximadamente lineal/logarítmica según la implementación de búsqueda de vecinos.

---

## Salidas (ejemplo del sistema Eureka)
El sistema recomienda los vehículos más similares a las preferencias del usuario.

