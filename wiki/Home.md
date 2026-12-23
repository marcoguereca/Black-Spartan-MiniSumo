# Black Spartan · Mark 3

El ensamble principal permite estudiar cómo se distribuyen la batería, los motores y los sensores bajo una cubierta compacta. La variante Ares aporta otra configuración para comparar el volumen interior.

## Recorrido del CAD

1. Descomprime el [paquete de SolidWorks](../mechanical/Black-Spartan-3-SolidWorks.zip) conservando sus subcarpetas. Consulta el [inventario](../mechanical/parts.txt) si el programa solicita una referencia.
2. Abre `Mark3.SLDASM`. Oculta `Mark3_Tapa` y `Mark3_BaseSuperior` para inspeccionar la base y el espacio previsto para la batería.
3. Compara `Mark3_BaseSensores` con la posición de la placa frontal. En `Mark3_Black Spartan_Ares Mode.SLDASM` revisa las referencias de los componentes separados antes de interpretar su posición.
4. Usa los [STL](../mechanical/stl) para ver piezas individuales. El [DXF](../mechanical/armor.DXF) contiene el perfil de la armadura.

Las imágenes provienen de vistas guardadas. Quedan por verificar la reconstrucción de los dos ensambles en un equipo limpio, las holguras y la escala de corte.

## Qué cambió en la electrónica

La [comparación con Ashura](https://github.com/marcoguereca/Ashura-MiniSumo/blob/main/wiki/Evolucion.md) muestra el cambio en la entrada de batería. [PCB2](../hardware/pcb2) incorpora dos elementos de 3.3 A, un SMBJ7.5A y capacitores de 22 µF y 220 µF. La presencia de estas piezas por sí sola no acredita el comportamiento de las protecciones.

En KiCad 10.0.7, después del relleno de zonas, el [reporte](../hardware/pcb2/checks.csv) señala cinco conexiones pendientes y tres solapes de áreas de montaje. Revisa F2 con U3, C3 con U3 y D1 con C1. También hay 16 errores en el ERC y diferencias entre el esquema y la placa. Los archivos se conservan para revisión, sin Gerbers de producción.

[Volver al proyecto](../README.md)
