# MyBarTrack (carpeta y repo: DrinkTrack)

App iOS 16+ (SwiftUI, CoreData, Swift Charts) para registrar consumiciones y gasto, con widget, app de Apple Watch y complicación. Español e inglés.

## Comandos

```bash
xcodegen generate
xcodebuild -project MyBarTrack.xcodeproj -scheme MyBarTrack -destination 'platform=iOS Simulator,name=iPhone 17e' build
xcodebuild test -project MyBarTrack.xcodeproj -scheme MyBarTrack -destination 'platform=iOS Simulator,name=iPhone 17e'
# un solo test: añadir -only-testing:DrinkTrackTests/<Clase>/<metodo>
```

## Arquitectura

- El código de la app está en `MIConsumoBar/` (nombre antiguo) y los tests en `MIConsumoBarTests/` (target `DrinkTrackTests`).
- CoreData solo a través de `CoreDataManager.shared`; modelo `MiConsumoBar.xcdatamodeld`.
- `Shared/` lleva lo común con widget y reloj (`WidgetSnapshot`, `Watch/`).
- Exportar/importar: JSON con fechas ISO8601 (`DrinkTrackExportTypes.swift`).

## Reglas del proyecto

- `MyBarTrack.xcodeproj` se genera: editar `project.yml`.
- Los contadores son históricos: persisten hasta que el usuario los reinicia.
- Textos de interfaz en `Localizable.xcstrings`, con claves tipo `total_hoy`, en los dos idiomas.
- Analítica (PostHog EU) solo con consentimiento; nunca enviar nombres, precios ni importes.
- Probar exportar e importar tras tocar el modelo de datos.
- Claves en `Secrets.xcconfig` (no se versiona).

## Más información

- `Docs/WATCH.md`: antes de tocar reloj o complicación.
- `Docs/ANALYTICS.md`: antes de añadir eventos.
