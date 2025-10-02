## 3. Aplicación del algoritmo al proyecto (Eureka)  

**Recordatorio del sistema:**  
**Eureka** es un sistema de recomendación inteligente que se adapta a las características específicas de cada usuario y sugiere automóviles con atributos similares que cumplen sus necesidades particulares.  

**¿Cómo un algoritmo K-NN soluciona parte del problema?**  
El algoritmo K-NN permite calcular la similitud entre vehículos a través de **distancias entre vectores**.  
- Cuando se usa la **distancia euclidiana**, mide qué tan cercanas son las características de dos autos.  
- Cuando se usa la **similitud del coseno**, mide el grado de orientación entre vectores.  

De esta manera, Eureka:  
1. Evalúa atributos de los vehículos (precio, consumo, maletero, etc.).  
2. Compara el perfil del usuario con los autos del dataset.  
3. Devuelve un **top K de vehículos más similares**, ajustando las recomendaciones a las necesidades particulares.  

**Justificación de la elección del algoritmo:**  
Se eligió K-NN porque es:  
- **Adecuado para sistemas de recomendación basados en similitudes.**  
- **Simple y efectivo** para identificar rápidamente los K vehículos más cercanos a las preferencias del usuario.  
- **Flexible**, ya que funciona con distintas medidas de distancia (Euclidiana, Coseno, Manhattan, etc.).  

Esto convierte a K-NN en una **elección práctica y coherente** con los objetivos del proyecto **Eureka**.