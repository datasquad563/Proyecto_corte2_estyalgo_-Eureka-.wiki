# 📘 Recomendador de Vehículos con k-NN (Similitud del Coseno)

## 1. Contexto del algoritmo  

**Nombre del algoritmo:**  
*k-Nearest Neighbors (k-NN) con medida de similitud del coseno*  

**Explicación breve:**  
El algoritmo k-NN es un método de clasificación y recomendación que busca los **k elementos más cercanos** a un punto de referencia comparando sus características.  
En este proyecto se usa para encontrar los **vehículos más parecidos** a lo que busca el comprador, considerando atributos como: **consumo, precio y maletero**.  

**Cómo funciona en pocas palabras:**  
1. El usuario ingresa sus preferencias (ejemplo: SUV, gasolina, consumo mínimo 12 km/L, precio máximo 30.000 USD, maletero mínimo 500 L).  
2. Se normalizan los atributos numéricos para que estén en la misma escala.  
3. Se construye un vector con los criterios del usuario.  
4. Se calcula la **similitud del coseno** entre el vector del usuario y cada vehículo en la base de datos.  
5. Se ordenan los resultados de mayor a menor similitud.  
6. Se devuelven los **k autos con mejor puntaje**.  

**Complejidad temporal y espacial:**  

| Aspecto      | Complejidad |
|--------------|-------------|
| Cálculo de similitud | `O(n·d)` donde *n* = autos, *d* = atributos (aquí d=3). |
| Ordenamiento | `O(n log n)` |
| **Total temporal** | `O(n log n)` (dominado por el ordenamiento) |
| Espacial     | `O(n)` (base de datos + vectores + puntajes) |

---