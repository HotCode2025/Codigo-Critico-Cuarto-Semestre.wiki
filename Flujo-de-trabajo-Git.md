# Flujo de trabajo con Git

1. **`main` no se toca directo.** Cada integrante trabaja en su propia rama (`ariel...`, `agustina...`, etc.).
2. Antes de empezar y antes de subir: `git pull origin main`.
3. Cada clase tiene su **issue** con la lista de temas, asignado a quien la hace y dentro del **milestone** de su área.
4. Al terminar se sube la rama y se abre un **Pull Request** a `main`; el PR cierra el issue.
5. Cuando un milestone queda completo se cierra y se publica una **release** con su **tag** (`v1.0-<area>`).

```bash
git checkout -b mi_rama
git pull origin main
git add .
git commit -m "feat: Clase 05 - descripción clara"
git push origin mi_rama
```

El detalle completo está en el [README](https://github.com/HotCode2025/Codigo-Critico-Cuarto-Semestre#readme).
