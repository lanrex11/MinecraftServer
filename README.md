## Flujo rápido de Git

### 1. Descargar cambios remotos
Descarga y fusiona en local cuando haya más commits en GitHub que en tu copia actual.
```bash
git pull
```

### 2. Guardar cambios en local
Prepara todos los archivos modificados y crea un commit con un mensaje descriptivo.
```bash
git add --all
git commit -m "Mensaje"
```

### 3. Subir cambios a GitHub
Envía los commits locales al repositorio remoto.
```bash
git push
```

---

# mcfw

Herramienta rápida para gestionar el acceso al puerto desde `nftables`, permitiendo o bloqueando IPs concretas.

### Ejecutar servidor
```bash
/usr/lib/jvm/java-27-openjdk/bin/java -Xmx4G -Xms4G -jar server.jar
```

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
