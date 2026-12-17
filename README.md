# Simulador de demanda hídrica — cuenca del río Aconcagua

Herramienta interactiva de comunicación sobre la demanda de agua de la fruticultura
en la cuenca del río Aconcagua, Chile. Permite explorar la evapotranspiración observada
de toda la cuenca y sus usos del suelo año a año entre 2014 y 2024, y ajustar la
superficie de cultivo perenne y las proporciones entre especies para ver el volumen
consumido por cultivo y frente al caudal ecológico del valle.

Construido sobre evapotranspiración real (ETa) estimada con el algoritmo SAFER a
partir de imágenes Landsat y forzamiento ERA5-Land, publicada y revisada por pares.
**Ninguna cifra de la página fue estimada para el simulador**: todas provienen de los
archivos de resultados del artículo y de las bases de datos citadas abajo.

**Artículo:** Santarosa, L. V., & Silva, C. O. F. (2026). Assessment of structural
water stress in semi-arid agricultural basins using high-resolution evapotranspiration
mapping. *Ecohydrology & Hydrobiology*, 26(4), 100843. DOI
[10.1016/j.ecohyd.2026.100843](https://doi.org/10.1016/j.ecohyd.2026.100843)

El archivo [`CITATION.cff`](CITATION.cff) lleva la misma referencia en formato
legible por máquina; GitHub la ofrece en el botón «Cite this repository».

**Bases de datos**

Santarosa, L. V., & Silva, C. O. F. (2026). *High-resolution actual evapotranspiration
dataset for the Aconcagua River Basin, Chile (SAFER / Landsat / ERA5-Land, 2014–2024)*
[Conjunto de datos]. Zenodo.
<https://doi.org/10.5281/zenodo.18603158> (CC BY 4.0)

Dirección General de Aguas. (s. f.). *Información hidrométrica y de caudales*
[Conjunto de datos]. Ministerio de Obras Públicas, Chile. <https://dga.mop.gob.cl/>

Oficina de Estudios y Políticas Agrarias, & Centro de Información de Recursos
Naturales. (s. f.). *Catastro frutícola CIREN-Odepa* [Conjunto de datos]. Ministerio
de Agricultura, Chile.
<https://www.odepa.gob.cl/estadisticas-del-sector/catastros-fruticolas>

La página abre con estas mismas referencias en APA, antes de cualquier control, y con
la nota que delimita qué es y qué no es la herramienta.

---

## Qué muestra

El hallazgo que estructura la herramienta está en los propios datos: **lo que evapora
cada hectárea de frutal casi no se mueve** aunque la precipitación varíe por un factor
de 4,7 entre el año más seco (2021, 121 mm) y el más húmedo (2024, 565 mm). Lo que se
duplica es la parte que debe venir del riego.

| Año | Precipitación | ETa por hectárea | Requerimiento neto | Déficit de caudal ecológico (Romeral) |
|---|---:|---:|---:|---:|
| 2024 | 565 mm | 929 mm | **364 mm** | 0 hm³ |
| 2023 | 347 mm | 889 mm | 542 mm | 13 hm³ |
| 2019 | 160 mm | 868 mm | 707 mm | **85 hm³** |
| 2021 | 121 mm | 865 mm | **744 mm** | 47 hm³ |

Eso es el estrés estructural del título del artículo: el riego absorbe la
variabilidad climática, y el caudal ecológico paga la diferencia.

**Por hectárea y no en volumen de cuenca, a propósito.** Aunque el simulador usa la
superficie perenne observada año a año por MapBiomas Chile (clase 36), la figura de
apertura se queda en intensidad (mm/ha) porque es la que aísla el hallazgo sin mezclar
demanda por hectárea con cambios de cobertura —incluyendo la caída de 2021–2022, que
podría deberse a reclasificación entre cultivo perenne y anual—. Los volúmenes en hm³
aparecen en las pestañas de balance observado y de escenarios, donde la superficie se
declara explícitamente.

## Cómo funciona

Contabilidad transparente, no un modelo hidrológico:

```
V_i = superficie_i (ha) × ETa_i (mm/año) × 10        → m³
V_neto = Σ superficie_i × max(ETa_i − P, 0) × 10     → m³
```

`1 ha × 1 mm = 10 m³`. El resultado se muestra en hm³ (= Mm³).

### Las palancas y su fuerza real

Tomando 2021 como referencia (el año más seco, consumo 285 hm³):

| Palanca | Efecto sobre el consumo |
|---|---:|
| Banda de incertidumbre del método | **−80 / +122 hm³** |
| Año seco frente a año húmedo | +125 hm³ de requerimiento neto |
| Reducir 10 % la superficie regada | −28 hm³ |
| Pasar el palto de 35,5 % a 10 % del área | −11 hm³ |

La sustitución de especies es una palanca débil: la diferencia de ETa entre el
cultivo que más consume y el que menos (150 a 195 mm/año según el año) es del mismo
orden que la variabilidad espacial dentro de cada cultivo (±110 a ±140 mm). La
herramienta lo dice explícitamente cuando usted mueve esos controles.

Nótese que la banda de incertidumbre es más ancha que cualquiera de las palancas.
Eso no invalida la comparación entre escenarios, por la razón del apartado
siguiente, pero sí impide leer el volumen absoluto como una cifra cerrada.

### Por qué las cifras relativas son más fiables que las absolutas

La incertidumbre publicada (−28 %/+43 %, remuestreo Monte Carlo del par de
coeficientes del algoritmo) afecta el **volumen absoluto**. No afecta igual a la
**razón entre dos escenarios**, porque ambos se calculan con los mismos
coeficientes: si solo cambia la superficie, el cambio porcentual es aritmético y
exacto. El simulador distingue los dos casos en cada veredicto.

## Decisiones de diseño que afectan la honestidad del resultado

- **Proporciones, no superficies absolutas.** El catastro frutícola es una *muestra*
  (32.928 ha, un 4,5 % de las 733.381 ha de la cuenca), no el universo productivo.
  Las dos fuentes disponibles difieren un 11 % en el total pero coinciden dentro de
  3 puntos porcentuales en las proporciones. Trabajar en proporciones hace el
  resultado inmune a esa elección.
- **Mismos colores entre barras y mapa.** En la pestaña de balance, los tres usos
  principales (vegetación natural, cultivo anual y cultivo perenne) conservan orden y
  color fijos entre años, tanto en las barras de evapotranspiración como en el mapa
  anual de MapBiomas. El mapa se sirve como PNG transparente con bordes nítidos y el
  contorno de la cuenca se dibuja en SVG para adaptarse al tema claro y oscuro.
- **Yuxtaposición, no causalidad.** El consumo agrícola y el déficit de caudal
  ecológico se muestran juntos y en las mismas unidades, pero la herramienta no
  afirma que uno cause el otro: el caudal también depende de la nieve, del agua
  subterránea, de los embalses y de extracciones no agrícolas.

## Tres pestañas, tres preguntas

| | |
|---|---|
| **1 · Explicación** | De dónde salen las cifras y qué significan. El gráfico de intensidad, en milímetros por hectárea, que aísla el hallazgo del artículo. |
| **2 · Balance de la cuenca** | Lo observado: la evapotranspiración de **toda** la cuenca repartida por uso del suelo (tres usos principales y resto), el mapa anual de ETa de la cuenca (SAFER), el mapa complementario de usos de MapBiomas con cambios interanuales (ganancia de área natural o agrícola) y el hidrograma mensual de cabecera (Chacabuquito) y valle (Romeral) frente al umbral ecológico de referencia. Aquí no hay escenario. |
| **3 · Escenarios** | Lo contrafactual: mueva la superficie perenne y su reparto entre especies, y compare con lo que de verdad hubo. |

La pestaña viaja en el enlace (`#t=balance&y=2021`), de modo que se puede
enlazar una vista concreta.

## Alcance: la cuenca entera, por el lado de la evapotranspiración

La página ya no contabiliza solo los frutales. Cruzando la clasificación anual
de MapBiomas con los rasters de ETa del artículo, **el 100 % de la cuenca queda
repartido** —729.781 ha con dato, el 99,5 % del límite oficial— y cada clase
lleva su ETa medido, no supuesto.

| Uso del suelo (2021) | Superficie | ETa | Volumen |
|---|---:|---:|---:|
| Vegetación natural | 371.283 ha | 420 mm | 1.558 hm³ |
| Cultivo perenne | 49.943 | **852** | 426 |
| Cultivo anual (19 + 21) | 36.984 | **704** | 260 |
| Otros usos y suelo desnudo | 271.571 | 155 | 422 |
| **Total** | **729.781** | | **2.666** |

La agricultura son ~26 % de la evapotranspiración de la cuenca sobre ~12 % de
su superficie.

**Lo que esto no es: un balance hídrico.** Reparte la evapotranspiración
observada; no resuelve almacenamiento, escorrentía ni recarga, y la
precipitación sigue siendo un único valor medio de cuenca por año, que incluye
la cordillera. La razón ET/precipitación compara dos observaciones; no cierra una
ecuación. El caudal de Romeral se muestra como referencia observada, no como el
otro lado de un balance.

**Y aun así la razón dice algo.** Va de **0,73 en 2024**, el año más húmedo, a
**3,02 en 2021**, el más seco: ese año la cuenca evapotranspiró tres veces su
precipitación anual, y la diferencia salió de la nieve, del subsuelo y de los embalses.
Mientras la precipitación varía en un factor 3,5 entre años (1.169 a 4.126 hm³), la
evapotranspiración apenas se mueve (2.631 a 3.132 hm³, ±9 %). Esa rigidez es el
estrés estructural del título del artículo, visto a escala de cuenca.


## Limitaciones

- No es un modelo hidrológico: no resuelve balance de masa, no enruta caudales y no
  predice disponibilidad futura.
- `ETa − P` es una aproximación de primera orden al requerimiento neto de riego. No
  descuenta escorrentía, intercepción ni el desfase temporal entre precipitación y demanda,
  y no considera el agua almacenada en el suelo.
- Los valores de ETa por cultivo se observaron bajo el manejo y en las ubicaciones
  actuales. Mover un cultivo a donde hoy hay otro no reproduciría exactamente el
  mismo ETa.
- La superficie perenne de MapBiomas a 30 m arrastra comisión y omisión reales
  contra zonas urbanas, suelo desnudo y cultivo temporal en un valle estrecho y en
  mosaico. La **tendencia** es más fiable que el valor absoluto.
- El producto mensual de la versión 1 del conjunto de datos diverge del diario en
  meses sin escena Landsat. Este simulador usa los totales anuales, que no están
  afectados por ese defecto.

## Serie anual de superficie y usos del suelo (MapBiomas Chile)

**El dato.** MapBiomas Chile, Colección 3 (1996–2025), Landsat 30 m, asset público
`projects/mapbiomas-chile/assets/LULC/COLLECTION-03/CLASSIFICATIONS/FINAL/classification-final/classification-final-4`,
recortado al límite oficial de la cuenca (`ACG.shp`) y ponderado por latitud (`cos(lat)`).

En la Colección 3 la agricultura ya no va agrupada en la antigua clase 18: se separa en
**cultivo perenne** (clase 36: huertos y viñedos), **cultivo temporal** (clase 19),
**mosaico de usos** (clase 21) y **pastura** (clase 15). La superficie base de los
escenarios toma directamente la clase 36 año a año (49.017 a 52.932 ha); del catastro
frutícola CIREN-Odepa solo se conservan las proporciones relativas entre especies, porque
MapBiomas no distingue palto de uva de mesa. En la pestaña 2, los usos se agrupan en
vegetación natural (3, 12, 63, 66), cultivo anual (19 + 21), cultivo perenne (36) y
otros usos y suelo desnudo, con el mismo código de colores en las barras y en el mapa.

Los guiones `05` y `07` requieren Earth Engine; `08`, `09` y `03` trabajan desde la caché
local y los archivos versionados.

## Estructura

```
index.html                     la aplicación completa, sin dependencias
data/datos.js                  todos los datos, ya empaquetados (generado)
assets/eta_2014.png … eta_2024.png         mapas anuales de ETa real de toda la cuenca
assets/usos_2014.png … usos_2024.png       mapas anuales de usos del suelo de MapBiomas
assets/cambios_2015.png … cambios_2024.png cambio de uso año a año
assets/social.png              vista previa al compartir el enlace
CITATION.cff                   cómo citar, legible por máquina
```

Ocho archivos y treinta y tres imágenes. **Este repositorio es la pieza de
divulgación, no el análisis.** El procesamiento que produce `datos.js` y los
mapas —descarga de MapBiomas por Earth Engine, cruce con los rasters de ETa,
agregación por clase de uso— no se publica aquí. Su trazabilidad está en el
artículo y en el conjunto de datos de Zenodo, ambos citados arriba, que son las
fuentes que cualquiera necesita para rehacer o auditar las cifras.

### Un solo archivo, a propósito

`index.html` lleva dentro el CSS y el JavaScript en lugar de repartirlos en
`css/` y `js/`. No es descuido: así la página funciona sin servidor, sin red y sin
instalar nada, descargando el repositorio como zip y haciendo doble clic. Para una
herramienta de divulgación que puede acabar en un aula sin internet, eso vale más
que la convención.

### Ver la página

Abra `index.html` directamente en el navegador, o sírvala:

```
python -m http.server 8000
```

Los datos van en un `.js` y no en un `.json` precisamente para que abrir el archivo
con doble clic funcione: desde `file://` el navegador bloquea `fetch()` de archivos
locales, pero `<script src>` sí carga.

## Publicación

La página es estática: GitHub Pages la sirve tal cual, sin compilar nada. En
*Settings → Pages* basta elegir la rama y la raíz.

Si el repositorio cambia de nombre o de cuenta, hay que actualizar a mano las URL
absolutas de `index.html` (`canonical`, `og:url`, `og:image`): las meta tags de
vista previa no admiten rutas relativas, y una URL vieja deja el enlace sin imagen
al compartirlo.

### Enlaces a un escenario concreto

El estado va en el fragmento de la URL, de modo que se puede enviar un escenario y
no el simulador en blanco. El botón «Copiar enlace» lo hace por usted.

```
#y=2021&a=100                              año 2021, superficie actual
#y=2024&a=140&p=10,30,20,20,20             2024, +40 % de superficie, otra mezcla
```

`y` es el año, `a` el porcentaje de la superficie actual (10 a 200) y `p` las
proporciones por cultivo en el orden de la tabla, que se normalizan a 100 %. Si la
composición es la actual, `p` se omite. Un enlace con escenario abre directamente el
panel.

## Licencia

Código bajo [MIT](LICENSE). Datos y textos bajo
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), citando el artículo.

Caudales y umbrales de caudal ecológico: Dirección General de Aguas (DGA), Chile.
Superficies frutícolas: catastro frutícola ODEPA/CIREN, según se cita en el artículo.
