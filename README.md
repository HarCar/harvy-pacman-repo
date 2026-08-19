# harvy-pacman-repo

Repositorio y publicación binaria para los paquetes construidos desde las
recetas de `harvy-arch-packages`.

El repositorio está preparado para `x86_64`. Los paquetes, sus firmas y la
base de datos firmada se publicarán como assets de un GitHub Release. No se
guardan como blobs normales de Git porque los paquetes superan el límite de
tamaño de archivos de GitHub.

Los archivos actuales en `x86_64/` ya están firmados con la clave dedicada de
este repositorio. La clave pública está disponible en
`harvy-packages-public.asc`. Antes de configurar pacman, hay que verificar que
su huella coincida con:

```text
86FC FF26 FD3A 5569 0A5D B1DE 617F F4F6 B559 D151
```

La clave privada nunca debe publicarse.

La clave GPG se crea una sola vez en la máquina de construcción. Por cada
nueva versión de Chrome o VS Code se reutiliza la misma clave para firmar el
nuevo paquete y la nueva base de datos. No se genera una clave nueva por cada
actualización.

Con el flujo manual, cada actualización requiere:

1. Construir y firmar el paquete desde `harvy-arch-packages`.
2. Copiar el paquete firmado a `x86_64/`.
3. Regenerar y firmar la base de datos con `repo-add`.
4. Probar y publicar los archivos actualizados.

Pacman no descubre nuevas versiones del proveedor por sí mismo. `pacman -Syu`
solamente instala una versión nueva después de que haya sido construida y
publicada aquí.

For the final repository configuration:

```ini
[harvy]
SigLevel = Required DatabaseOptional
Server = https://github.com/USER/harvy-pacman-repo/releases/download/current
```
