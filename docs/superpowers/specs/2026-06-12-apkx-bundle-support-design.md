# Soporte de bundles de split APKs (.apkx / .xapk / .apks / .apkm)

Fecha: 2026-06-12

## Problema

Al descargar un `.apkx` (formato contenedor de APKCombo y similares) la herramienta no
puede abrirlo: es un ZIP que contiene varios APKs (`base.apk` + `split_config.*.apk`
para idiomas, densidades y arquitecturas, y a veces `.obb`). `apktool` no puede
decodificar un set de splits directamente; primero hay que fusionar los splits en un
único APK universal.

## Objetivo

Permitir trabajar con bundles directamente: cuando el usuario selecciona un bundle como
fuente de decode, fusionarlo automáticamente a un único APK y decodificar ese resultado.

## Decisiones

- **Herramienta de merge:** `APKEditor.jar` (REAndroid/APKEditor, Apache-2.0). Es Java,
  un único jar, encaja con el JRE ya bundled y su comando `m` acepta
  `.apkx/.xapk/.apks/.apkm`/zip directamente.
- **UX:** auto-merge dentro del flujo de Decode (no pestaña dedicada).

## Diseño

### 1. APKEditor como herramienta bundled
- Añadir `apkeditor` a `DEFAULT_TOOLS` y `BUNDLED_TOOLS` →
  `tools/apkeditor/APKEditor.jar`, resuelto vía `resolve_tool`.
- `scripts/download_tools.sh`: descargar el jar de release de REAndroid/APKEditor a
  `tools/apkeditor/APKEditor.jar`.
- Helper `apkeditor_merge_command(settings, input, output)` →
  `[java, -jar, APKEditor.jar, m, -i <input>, -o <output>, -f]`.

### 2. Detección de bundle
- `is_split_bundle(path)`:
  - extensión en `{.apkx, .xapk, .apks, .apkm}`, **o**
  - fallback: abrir como zip y comprobar que contiene `base.apk` y al menos un
    `split_*.apk` / `*.apk` adicional (cubre `.zip` ambiguos).
- Best-effort: si `zipfile` falla, decidir solo por extensión.

### 3. Auto-merge en Decode
- `run_command(label, command, cwd=None, on_success=None)`: nuevo parámetro opcional
  `on_success`, invocado vía `GLib.idle_add` cuando el proceso termina con exit 0.
- `on_decompile`: si `dec_apk` es bundle, construir comando de merge a
  `<nombre>-merged.apk` (junto al original) y lanzar `run_command(..., on_success=lambda:
  <decode real sobre el merged>)`. Si no es bundle, decode directo como hasta ahora.
- Reutilizar `<nombre>-merged.apk` si ya existe, salvo que `dec_force` (overwrite) esté
  activo.
- `on_decompile_apk_selected`: si la selección es bundle, derivar el nombre de salida por
  defecto del `-merged` (`MyApp-merged_src`) y avisar en el log de que se fusionará al
  decodificar.

### 4. Detalles de UI / consistencia
- Selector de Decode: añadir un `FileFilter` "APK / bundles" que incluya las extensiones
  de bundle (el diálogo ya acepta cualquier archivo; el filtro es solo visibilidad).
- Comprobación de disponibilidad/versión de herramientas: incluir `apkeditor`.

## Fuera de alcance
- Los `.obb` que a veces vienen dentro de un `.xapk` (son datos, no se decodifican): se
  dejan tal cual; solo se fusiona el set de APKs.
- Pestaña/sección de merge manual independiente.

## Errores
- Si falta `APKEditor.jar`: mensaje claro pidiendo ejecutar `scripts/download_tools.sh`.
- Si el merge falla (exit ≠ 0): no se lanza el decode; el fallo se reporta en el log.
