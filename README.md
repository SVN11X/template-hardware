[Read this page in English](README.en.md)

# CHANGE-ME

TODO(owner): Qué hace este proyecto, en una frase que entienda alguien que no conoce el tema.

TODO(owner): Una imagen que muestre el resultado o la idea, con texto alternativo.

## La idea en un minuto

TODO(owner): Una situación real de quien usa este proyecto, el problema que tiene y cómo cambia con él, en tres o cuatro pasos.

## Palabras que vas a encontrar

TODO(owner): Cada término técnico de esta página, explicado en una línea.

## Inicio rápido

TODO(owner): Qué hay que instalar antes, los comandos para copiar y qué aparece cuando funciona.

```bash
# TODO(owner): comando real
```

## Un paso más: qué pasa por dentro

TODO(owner): Las partes principales y cómo se conectan, con una imagen propia y una frase que diga lo mismo.

## Para profundizar

- `docs/how-it-works.md` explica el recorrido completo, cada parte con su ruta y cómo comprobar que funciona. Está en inglés.
- `AGENTS.md` describe las carpetas y las reglas para personas y herramientas de IA. Está en inglés.

## Contribuir

Cuenta un problema o una idea con los formularios de issues de GitHub. Los cambios siguen `AGENTS.md` y `.github/pull_request_template.md`.

## Licencia

CERN-OHL-P-2.0. Lee LICENSE.

<details>
<summary>Estándar del repositorio (SVN11X/standards@v1.32.1, perfil: hardware)</summary>

`AGENTS.md` lo escribe un programa, así que no lo edites a mano. Para volver a crearlo o hacer la revisión en tu equipo:

```bash
pip install pyyaml
git clone --depth 1 --branch v1.32.1 https://github.com/SVN11X/standards .standards
python .standards/scripts/standard.py agents .
python .standards/scripts/standard.py check .
```

</details>
