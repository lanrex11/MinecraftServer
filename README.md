# mcfw

-Ejecutar servidor:
```bash
/usr/lib/jvm/java-27-openjdk/bin/java -Dsun.java2d.uiScale=2.0 -Xmx10G -Xms10G -jar server.jar
```
 
Herramienta rápida para gestionar el acceso al puerto desde `nftables` permitiendo o bloqueando IPs concretas.

## Comandos

### Gestionar IPs permitidas

- **Añadir una IP** (el nombre/etiqueta es opcional):
  ```bash
  sudo mcfw add 1.2.3.4 juan
  ```
- **Quitar una IP:**
  ```bash
  sudo mcfw del 1.2.3.4
  ```
- **Ver la lista guardada:**
  ```bash
  sudo mcfw list
  ```

### Estado y control del puerto

- **Ver las reglas cargadas actualmente en `nftables`:**
  ```bash
  sudo mcfw status
  ```
- **Cerrar el puerto para todos:**
  ```bash
  sudo mcfw off
  ```
- **Reabrir el puerto con la lista guardada:**
  ```bash
  sudo mcfw on
  ```
- **Recargar todo desde el archivo** (útil si algo se desajusta):
  ```bash
  sudo mcfw reset
  ```

## Instalación y puesta en marcha

```bash
sudo mkdir -p /etc/mcfw
sudo nano /etc/mcfw/amigos.nft      # contenido: define AMIGOS = { 192.0.2.1 }
sudo nano /usr/local/bin/mcfw       # pega el script
sudo chmod +x /usr/local/bin/mcfw
sudo nft -c -f /etc/nftables.conf   # comprobar sintaxis
sudo systemctl enable --now nftables
```
