# Práctica del examen de las Unidades I y II (caso AguaClara)

Aplicaciones Distribuidas (ISR-701), paralelo B, UTEQ, SPA 2026-2027.

Estudiante: Benites Pérez Dariem Alberto.

Es la plantilla de ejemplo de la Pregunta 1 que entregó el docente, respondida como práctica para la clase.

## Cómo compilar

- Compilador: `pdflatex` (se probó con MiKTeX 26.5 en Windows).
- Archivo principal: `Examen_U1_U2_Pregunta1_Plantilla_B.tex`.
- Orden de comandos: se compila dos veces, para que salga bien el «Página X de Y».

```
pdflatex Examen_U1_U2_Pregunta1_Plantilla_B.tex
pdflatex Examen_U1_U2_Pregunta1_Plantilla_B.tex
```

- Dependencias (paquetes de LaTeX): babel con español, inputenc, fontenc, lmodern, microtype, geometry, xcolor, graphicx, booktabs, array, tabularx, enumitem, fancyhdr, lastpage, needspace, tcolorbox, tikz e hyperref. MiKTeX los instala solo la primera vez.
- No usa bibliografía ni imágenes externas: el diagrama del inciso b está hecho con TikZ dentro del mismo archivo.
