# mcfw

Herramienta rápida para gestionar el acceso al puerto desde `nftables` permitiendo o bloqueando IPs concretas.

## Comandos

### Gestionar IPs permitidas

* **Añadir una IP** (el nombre/etiqueta es opcional):
  ```bash
  sudo mcfw add 1.2.3.4 juan
  ```
* **Quitar una IP:**
  ```bash
  sudo mcfw del 1.2.3.4
  ```
* **Ver la lista guardada:**
  ```bash
  sudo mcfw list
  ```

### Estado y control del puerto

* **Ver las reglas cargadas actualmente en `nftables`:**
  ```bash
  sudo mcfw status
  ```
* **Cerrar el puerto para todos:**
  ```bash
  sudo mcfw off
  ```
* **Reabrir el puerto con la lista guardada:**
  ```bash
  sudo mcfw on
  ```
* **Recargar todo desde el archivo** (útil si algo se desajusta):
  ```bash
  sudo mcfw reset
  ```
