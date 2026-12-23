# Banco de ejercicios de C++ Tutor

Ejercicios extra que la app descarga cuando hay internet. Cada cambio se valida
automáticamente: si un ejercicio no compila o su solución no pasa sus propias pruebas,
no se publica.

## Agregar ejercicios

1. Crea o edita un paquete en `ejercicios/<id>.yaml`:

   ```yaml
   id: fundamentos-extra-2        # igual que el nombre del archivo
   unit: 01-fundamentos           # unidad del temario donde aparece
   title: Fundamentos — práctica extra 2
   version: 1                     # súbela cuando cambies el paquete
   exercises:
     - id: banco-...              # los ids SIEMPRE empiezan con "banco-"
       type: mcq | predict_output | fill_blank | order_lines | fix_bug | write_code
       ...                        # mismo formato que content/units/*/exercises.yaml de la app
   ```

2. Pruébalo en tu computadora (necesita Node y g++):

   ```
   node tools/bank-tool.mjs build
   ```

   Con `--no-compile` solo revisa el formato.

3. Haz commit y push a `main`. GitHub Actions lo valida y lo publica en GitHub Pages.

## Primera vez

1. Crea un repositorio público en GitHub (por ejemplo `cpp-tutor-banco`) y sube esta carpeta.
2. En el repositorio: **Settings → Pages → Source: GitHub Actions**.
3. Al terminar la primera publicación, el banco queda en
   `https://<tu-usuario>.github.io/cpp-tutor-banco/manifest.json`.
4. Pon esa dirección en la app: **Ajustes → Banco de ejercicios** (o en `DEFAULT_BANK_URL`,
   en `src/shared/bank.ts`, para que venga configurada de fábrica).

## Actualizar la herramienta

`tools/bank-tool.mjs` se genera desde la app con `npm run bank:tool`
(sale en `out/bank-tool/bank-tool.mjs`). Cópiala aquí cuando cambie el formato de los ejercicios.
