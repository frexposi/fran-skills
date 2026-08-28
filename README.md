# fran-skills

Skills para [Claude Code](https://claude.com/claude-code).

Cada skill vive en `skills/<nombre>/SKILL.md`.

## Skills

| Skill | Qué hace |
|---|---|
| [`micro-replies`](skills/micro-replies) | Pone presupuesto de caracteres a las respuestas: 280 en modo micro, 140 en modo pico. |

## Instalación

Clona el repo y enlaza la skill que quieras en tu carpeta de skills:

```sh
git clone git@github.com:frexposi/fran-skills.git
ln -s "$PWD/fran-skills/skills/micro-replies" ~/.claude/skills/micro-replies
```

El enlace simbólico deja la skill viva: un `git pull` la actualiza sin volver a
copiar nada.

Para una sola máquina y sin seguir el repo, copiar también vale:

```sh
cp -r skills/micro-replies ~/.claude/skills/
```
