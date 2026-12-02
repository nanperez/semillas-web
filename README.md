# Colorímetro de Semillas

Herramienta didáctica de procesamiento de imágenes de semillas. Permite cargar una fotografía a color, explorarla en los canales RGB y HSV, separar la semilla del fondo y extraer características de color (promedio, desviación estándar, mediana, entropía, colores dominantes, índices, tamaño y forma) para construir una tabla de caracterización exportable a CSV.

Todo funciona en el navegador: las fotografías no se suben a ningún servidor.

## Archivos

- `index.html`: la aplicación completa (HTML, CSS y JavaScript en un solo archivo).
- `.nojekyll`: indica a GitHub Pages que publique los archivos tal cual.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `colorimetro-semillas`).
2. Sube `index.html`, `.nojekyll` y este `README.md` a la raíz del repositorio
   (botón **Add file → Upload files**, o con git).
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment → Source** elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
6. Después de uno o dos minutos la página estará en:
   `https://<tu-usuario>.github.io/colorimetro-semillas/`

### Con git

```bash
git init
git add index.html .nojekyll README.md
git commit -m "Colorímetro de Semillas"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/colorimetro-semillas.git
git push -u origin main
```

## Notas

- Las fuentes se cargan desde Google Fonts; sin internet se usan fuentes del sistema y todo sigue funcionando.
- La tabla de caracterización se guarda en el navegador de cada usuario (localStorage). Para conservarla, cópiala como CSV.
- Para insertarla dentro de otra página (Google Sites, Moodle, etc.) usa un iframe:

```html
<iframe src="https://<tu-usuario>.github.io/colorimetro-semillas/" width="100%" height="900" style="border:0"></iframe>
```
