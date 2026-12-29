# Zona 1 — preparación del mapa real

Estado: preparación de datos; todavía no integrada en el juego.

## Fuente y alcance
- Fuente: exportación GeoJSON facilitada para Alquerías (Murcia).
- Recorte de revisión: rectángulo provisional en EPSG:25830 (ETRS89 / UTM 30N).
- Extensión provisional: E 671800–673150, N 4208500–4210000.
- Esta ventana no es un límite administrativo oficial ni una delimitación catastral.

## Inventario del recorte de revisión
- 306 huellas de edificios.
- 179 elementos con etiqueta highway.
- 18 elementos waterway.
- 12 elementos leisure.
- 9 elementos natural.
- 167 elementos landuse.
- Longitud de líneas viarias auditadas: aproximadamente 24,7 km.

Los recuentos de etiquetas pueden solaparse. Las intersecciones geométricas de líneas son candidatos, no cruces viales confirmados. Hay que resolver conectividad, puentes, túneles y niveles antes de generar la red de circulación.

## Reglas de integración previstas
1. Conservar las geometrías originales y sus etiquetas OSM.
2. Transformar coordenadas UTM a un sistema local del mundo 3D con un origen documentado.
3. Generar calzadas desde líneas highway y anchuras aproximadas por categoría.
4. Generar edificios desde polígonos building; como el conjunto no aporta alturas suficientes, asignar alturas visuales estimadas y no presentarlas como alturas catastrales.
5. Tratar waterway y bridge como capas separadas y revisar cruces antes de crear puentes.
6. Validar conectividad y continuidad visual antes de conectar el nuevo escenario a las mecánicas del taxi.

## Protección del proyecto
El trabajo se mantiene en la rama `osm-zona1-preparacion`. No modifica `main`, el juego publicado ni la copia de seguridad. La integración final requiere el GeoJSON recortado y una comprobación visual en navegador.
