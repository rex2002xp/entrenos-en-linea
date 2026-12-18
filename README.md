# Entrenos · planes personales

Sitio estático para publicar planes de entrenamiento individuales en GitHub Pages.

## Qué incluye

- `index.html` → portada con la lista de personas y enlace a cada plan.
- `victor-hugo-cornejo-calderon/index.html` → redirige al plan de Victor.
- `victor-hugo-cornejo-calderon/plan-entrenamiento-victor.html` → plan completo.
- `.nojekyll` → evita que GitHub Pages procese el sitio con Jekyll.
- `robots.txt` → pide a los buscadores que no indexen el sitio.
- `.gitignore` → ignora `.DS_Store`.

Cada persona puede entrar directamente a su plan:

```text
https://TU_USUARIO.github.io/TU_REPO/victor-hugo-cornejo-calderon/
https://TU_USUARIO.github.io/TU_REPO/victor-hugo-cornejo-calderon/plan-entrenamiento-victor.html
```

Si el repositorio se llama `TU_USUARIO.github.io`, quita `TU_REPO/` de las URLs.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub. Puede llamarse `entrenos` (o `TU_USUARIO.github.io`).
2. Sube **todo el contenido de esta carpeta** a la raíz del repositorio, manteniendo las subcarpetas.
3. En GitHub, entra a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`. Guarda.
6. Espera 1-2 minutos. La URL aparecerá en esa misma pantalla.

Esta carpeta ya está inicializada como repositorio git y tiene un commit inicial. Para subirla a GitHub, desde aquí solo falta:

```bash
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

Si copias los archivos a otra carpeta sin `.git`, usa el flujo completo:

```bash
git init -b main
git add .
git commit -m "Planes de entrenamiento"
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Agregar otra persona

1. Crea una carpeta con su nombre, por ejemplo `nombre-apellido/`.
2. Coloca su plan HTML dentro, por ejemplo `nombre-apellido/plan.html`.
3. Crea `nombre-apellido/index.html` con un redirect a su plan. Puedes copiar el de Victor y cambiar el nombre del archivo.
4. En el `index.html` de la raíz, copia el bloque `<a class="card">...</a>` y cambia el nombre, las fechas, la descripción y el `href`.

No hace falta compilar nada: es HTML, CSS y JavaScript estático.

## Probar en local

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000/`. También puedes abrir el `index.html` directamente, aunque algunos enlaces y videos funcionan mejor con el servidor local.

## Privacidad

GitHub Pages publica el sitio de forma **pública**. Un repositorio privado con Pages requiere un plan de pago y, aun así, el sitio suele ser público; no es un sistema de acceso privado.

Los planes incluyen nombre, edad y notas de salud. Asegúrate de tener permiso antes de publicarlos. Se añadieron `robots.txt` y `<meta name="robots" content="noindex, nofollow">` para reducir la indexación en buscadores, pero **no son una medida de seguridad**. Si necesitas privacidad real, usa otro alojamiento con autenticación o comparte los archivos directamente.

Los registros de RPE, hombro y notas se guardan solo en el navegador de cada persona (`localStorage`), no en GitHub.
