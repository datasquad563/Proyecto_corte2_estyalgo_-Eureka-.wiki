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

<html>
<body>
<!--StartFragment--><h3 data-start="700" data-end="735">Proceso interno (flujo de K-NN)</h3>
<ol data-start="736" data-end="1508">
<li data-start="736" data-end="832">
<p data-start="739" data-end="768"><strong data-start="739" data-end="759">Filtrado inicial</strong> (O(n))</p>
<ul data-start="772" data-end="832">
<li data-start="772" data-end="832">
<p data-start="774" data-end="832">Se eliminan los autos que no cumplen tipo y combustible.</p>
</li>
</ul>
</li>
<li data-start="833" data-end="943">
<p data-start="836" data-end="866"><strong data-start="836" data-end="853">Normalización</strong> (O(m · d))</p>
<ul data-start="870" data-end="943">
<li data-start="870" data-end="943">
<p data-start="872" data-end="943">Escalado de atributos numéricos (consumo, precio, maletero) a [0, 1].</p>
</li>
</ul>
</li>
<li data-start="944" data-end="1075">
<p data-start="947" data-end="995"><strong data-start="947" data-end="975">Construcción de vectores</strong> (O(d) + O(m · d))</p>
<ul data-start="999" data-end="1075">
<li data-start="999" data-end="1075">
<p data-start="1001" data-end="1075">Vector de usuario (normalizado y ponderado) y vectores de cada vehículo.</p>
</li>
</ul>
</li>
<li data-start="1076" data-end="1183">
<p data-start="1079" data-end="1120"><strong data-start="1079" data-end="1107">Entrenamiento / indexado</strong> (O(m · d))</p>
<ul data-start="1124" data-end="1183">
<li data-start="1124" data-end="1183">
<p data-start="1126" data-end="1183">Almacenamiento de los vectores listos para comparación.</p>
</li>
</ul>
</li>
<li data-start="1184" data-end="1393">
<p data-start="1187" data-end="1247"><strong data-start="1187" data-end="1222">Cálculo de vecinos más cercanos</strong> (O(m · d + m · log k))</p>
<ul data-start="1251" data-end="1393">
<li data-start="1251" data-end="1393">
<p data-start="1253" data-end="1393">Cálculo de distancia o similitud entre el vector usuario y cada vector de auto; mantenimiento de la estructura para obtener los k mejores.</p>
</li>
</ul>
</li>
<li data-start="1394" data-end="1508">
<p data-start="1397" data-end="1450"><strong data-start="1397" data-end="1433">Ordenamiento final por similitud</strong> (O(k · log k))</p>
<ul data-start="1454" data-end="1508">
<li data-start="1454" data-end="1508">
<p data-start="1456" data-end="1508">Ordenar los k vecinos por puntaje y devolver el top.</p>
</li>
</ul>
</li>
</ol>
<blockquote data-start="1510" data-end="1699">
<p data-start="1512" data-end="1699"><strong data-start="1512" data-end="1533">Nota sobre pesos:</strong> los pesos <code data-start="1544" data-end="1561">[0.6, 2.5, 1.6]</code> se aplican a los atributos normalizados antes de calcular la distancia/similitud, para reflejar la importancia relativa de cada atributo.</p>
</blockquote>
<h3 data-start="1701" data-end="1740">Complejidad algorítmica (detallada)</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Paso | Complejidad
-- | --
Filtrado inicial | O(n)
Normalización | O(m · d)
Construcción de vectores | O(d) + O(m · d)
Entrenamiento / indexado | O(m · d)
Vecinos más cercanos | O(m · d + m · log k)
Ordenamiento | O(k · log k)

</div></div><!--EndFragment-->
</body>
</html>