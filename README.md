# Growth Origin — Marketplace de plugins

Marketplace interno de Growth Origin para Claude Code / Cowork. Por ahora
contiene un plugin:

- **pre-onboarding-cliente** — prepara la primera reunion de onboarding de un
  cliente nuevo (investigacion marketing 360 + 4 entregables).

---

## Publicar este marketplace (lo hace quien mantiene los plugins)

1. Crear un repositorio en GitHub (privado para uso interno), por ejemplo
   `growth-origin/plugins`.
2. Subir el contenido de esta carpeta tal cual (que en la raiz del repo queden
   `.claude-plugin/marketplace.json` y la carpeta `pre-onboarding-cliente/`):

   ```bash
   cd "growth-origin-plugins"
   git init
   git add .
   git commit -m "Marketplace Growth Origin — pre-onboarding-cliente v0.3.0"
   git branch -M main
   git remote add origin https://github.com/growth-origin/plugins.git
   git push -u origin main
   ```

3. Listo: ya se puede instalar desde GitHub.

> Si el repo es privado, cada persona del equipo necesita acceso al repo en
> GitHub para poder instalarlo.

---

## Instalar el plugin (lo hace cada persona del equipo, una vez)

En Claude Code / Cowork:

```
/plugin marketplace add growth-origin/plugins
/plugin install pre-onboarding-cliente@growth-origin
```

(`growth-origin/plugins` es `owner/repo` de GitHub; `growth-origin` es el nombre
del marketplace definido en `marketplace.json`.)

En Cowork puede hacer falta reiniciar la app para que aparezca.

---

## Recibir actualizaciones

Cuando se publique una version nueva (se sube el cambio al repo con la version
incrementada en el `plugin.json` del plugin), cada persona corre:

```
/plugin update pre-onboarding-cliente
```

Por defecto la actualizacion es **manual** (cada uno corre ese comando). No se
cambia nada en la maquina de nadie sin que lo pidan.

---

## Publicar una version nueva (mantenimiento)

1. Editar los archivos del plugin dentro de `pre-onboarding-cliente/`.
2. Subir el numero de version en `pre-onboarding-cliente/.claude-plugin/plugin.json`
   (ej. `0.3.0` -> `0.4.0`).
3. Commit y push al repo.
4. Avisar al equipo para que corra `/plugin update pre-onboarding-cliente`.

---

## Estructura

```
growth-origin-plugins/
├── .claude-plugin/
│   └── marketplace.json        # define el marketplace y lista los plugins
└── pre-onboarding-cliente/     # el plugin
    ├── .claude-plugin/plugin.json
    ├── README.md
    └── skills/pre-onboarding-cliente/...
```
