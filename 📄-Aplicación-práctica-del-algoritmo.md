## 4. Aplicación práctica del algoritmo

### Ejemplo de entrada (usuario)
```text
Tipo de vehículo: Sedán  
Combustible: Gasolina  
Consumo: 11 km/L  
Precio: 15.000 – 24.000 USD  
Maletero: 350 L  
Pesos (atributos: [consumo, precio, maletero]): [0.6, 2.5, 1.6]  
k = 2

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
