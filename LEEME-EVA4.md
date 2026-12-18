# Presentación EVA 4 · Portal de Accesos MSC (Grupo G07)

Diapositivas de la EVA 4 de Proyecto Integrado (INACAP), hechas con [Slidev](https://sli.dev)
sobre la [plantilla de presentaciones INACAP de Sabrina Silva](https://github.com/SabrinaSilvaR/Inacap.Template-Presentaciones).
Son 13 diapositivas con animaciones y notas del presentador.

## Abrirla en otro computador

Necesitas Node 22 o superior y pnpm 10 o superior.

```powershell
git clone https://github.com/jesusv1717-cmyk/presentacion-eva4-g07.git
cd presentacion-eva4-g07
pnpm install
pnpm dev
```

Se abre en <http://localhost:3030>.

- Avanzar y retroceder: flechas del teclado o espacio.
- Vista del presentador, con las notas y el cronómetro: <http://localhost:3030/presenter>.
- Pantalla completa: tecla `f`.

Si prefieres no dejar un servidor de desarrollo corriendo, `pnpm build` genera el sitio estático en `dist/`
y `pnpm preview` lo sirve.

## Qué hay en el repositorio

| Ruta | Contenido |
| --- | --- |
| `src/slides.md` | Las 13 diapositivas. Las notas del presentador llevan el guion de cada integrante. |
| `src/components/` | Las animaciones de cada diapositiva (componentes Vue). |
| `src/public/capturas/` | Capturas del portal con datos de prueba. |

El resto es la plantilla original: ver [README.md](README.md) y [BRAND.md](BRAND.md).
