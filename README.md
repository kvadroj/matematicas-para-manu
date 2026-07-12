# Matemáticas para Manu

Aplicación web de práctica de Matemática para 7° básico, alineada con los Objetivos de Aprendizaje del Currículum Nacional (Mineduc) y con la prueba de síntesis del primer semestre. Cubre seis temas: secuencias, notación algebraica, ecuaciones, valor posicional y orden, fracciones/decimales/porcentajes, y suma y resta de decimales.

## Qué incluye

- **Aprende**: teoría esencial de cada tema, con errores frecuentes y ejemplos.
- **Práctica**: ejercicios generados al azar (infinitos) con solución explicada paso a paso.
- **Juego rápido**: 10 preguntas mezcladas.
- **Prueba simulada**: 23 preguntas y 50 puntos, con la misma estructura de la prueba real; cronómetro opcional, corrección al final y nota referencial.
- **Progreso**: aciertos, rachas, medallas e historial (se guarda en el navegador con localStorage).

La app es un único `index.html` sin dependencias: funciona sin conexión una vez cargada y no envía datos a ningún servidor.

## Estructura

```
index.html        → la aplicación completa
manifest.json     → permite «Agregar a pantalla de inicio» en el teléfono
icons/            → íconos de la app
vercel.json       → configuración mínima de Vercel
```

## Cómo publicarla (GitHub + Vercel)

1. **Crear el repositorio en GitHub**: en [github.com/new](https://github.com/new), crea un repo vacío (por ejemplo `matematicas-para-manu`), sin README ni .gitignore (ya vienen aquí).

2. **Subir este código** (desde esta carpeta, en Terminal):
   ```bash
   git remote add origin https://github.com/TU_USUARIO/matematicas-para-manu.git
   git push -u origin main
   ```
   El commit inicial ya está hecho.

3. **Conectar Vercel**: en [vercel.com](https://vercel.com) → *Add New… → Project* → importa el repositorio → Framework Preset: **Other** → *Deploy* (sin build command ni configuración extra: es un sitio estático).

4. Listo: Vercel entrega una URL del tipo `matematicas-para-manu.vercel.app`. Cada `git push` a `main` actualiza el sitio automáticamente.

### Alternativa sin GitHub

Con la CLI de Vercel: `npm i -g vercel` y luego `vercel` dentro de esta carpeta.

## Personalización

- **Banner**: si agregas una imagen llamada `banner-manu.png` en la raíz (junto a `index.html`) y haces push, la app la mostrará en lugar del banner vectorial.
- **En el teléfono**: al abrir la URL, usa «Agregar a pantalla de inicio» para que quede como una app.

## Nota sobre el progreso

El avance se guarda en el navegador de cada dispositivo (localStorage). Si Manu practica en el computador y en el teléfono, cada uno lleva su propio registro.
