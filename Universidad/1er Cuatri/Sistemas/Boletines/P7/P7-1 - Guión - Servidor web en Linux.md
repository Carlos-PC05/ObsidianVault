---
tags:
  - sistemas
  - universidad
---

# P7-1 — Guión de servidor web en Linux

Enunciado: [[P7-1 - Servidor Web en Linux.pdf|Boletín P7-1]]

Debian 11 aloja las páginas y Windows Server 2016 comprueba el acceso por HTTP. El enunciado menciona Tomcat. El paquete `apache2` que indican los pasos instala Apache HTTP Server.

| Parámetro | Valor |
| --- | --- |
| Iniciales | `cpc` |
| IP de Debian en la red Host-only | `192.168.85.144/24` |
| IP de Windows en la red Host-only, si está libre | `192.168.85.145/24` |
| Máscara de ambas interfaces | `255.255.255.0` |
| Puerto HTTP | `80` |

## 1. Configurar la red

1. Apaga Debian. En VMware, abre **Settings → Add → Network Adapter → Host-only** y conserva el adaptador original.
2. Conecta Windows Server 2016 a la misma red Host-only de VMware y comprueba que la subred sea `192.168.85.0/24`. Si Windows necesita una IP estática en ese adaptador, usa `192.168.85.145` con máscara `255.255.255.0`, siempre que esté libre. Deja vacía la puerta de enlace de los adaptadores Host-only.

En Debian, abre una sesión de root con la **contraseña de root**. Ejecuta los comandos de Debian en esa sesión si `carlos` no tiene permisos de `sudo`.

```bash
su -
```

Comprueba las tarjetas y el nombre de la interfaz nueva:

```bash
lspci | egrep -i --color 'network|ethernet'
ip -br a
```

El boletín también pide `ifconfig -a`. Si el comando no está disponible, instala `net-tools` usando la conexión del adaptador original.

```bash
apt update
apt install net-tools -y
ifconfig -a
```

Edita la configuración persistente:

```bash
nano /etc/network/interfaces
```

Añade este bloque. Si la interfaz nueva se llama `ens37` u otro nombre, sustituye `eth1` tanto en el bloque como en `ifup`. Si la interfaz ya tiene un bloque `iface`, edita ese bloque.

```text
auto eth1
iface eth1 inet static
    address 192.168.85.144
    netmask 255.255.255.0
```

En `nano`, guarda con **Ctrl+O**, **Enter** y sal con **Ctrl+X**. Levanta la interfaz y comprueba que tiene la IP esperada:

```bash
ifup eth1
ip -br a
```

Desde CMD en Windows:

```cmd
ping 192.168.85.144
```

El ping debería responder. Abre `http://192.168.85.144` en el navegador de Windows. Si todavía no hay un servidor web escuchando en el puerto 80, la página no cargará.

## 2. Instalar Apache2 y personalizar la página por defecto

En Debian:

```bash
apt update
apt-get install apache2 -y
systemctl enable --now apache2
systemctl status apache2 --no-pager
```

Comprueba que el servicio aparece como `active (running)` y que `http://192.168.85.144` muestra la página predeterminada de Apache desde Windows.

```bash
nano /var/www/html/index.html
```

Sustituye el contenido por:

```html
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>Servidor Apache</title>
</head>
<body>
    <h1>Servidor web de Carlos Parra Camacho</h1>
    <p>Boletín P7-1 - Administración de Sistemas</p>
</body>
</html>
```

Guarda y recarga `http://192.168.85.144` en Windows para comprobar el cambio.

## 3. Crear el primer sitio web

En Debian, crea la configuración de `cpc.asi.edu`:

```bash
nano /etc/apache2/sites-available/cpc.asi.edu.conf
```

```apache
<VirtualHost *:80>
    ServerName cpc.asi.edu
    DocumentRoot /var/www/cpc
</VirtualHost>
```

Crea el directorio y abre la página:

```bash
mkdir -p /var/www/cpc
nano /var/www/cpc/index.html
```

```html
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>CPC</title>
</head>
<body>
    <h1>Carlos Parra Camacho</h1>
    <p>Bienvenido a cpc.asi.edu</p>
</body>
</html>
```

Comprueba que el sitio aún no figura en `sites-enabled`. Actívalo y recarga Apache solo si la comprobación de sintaxis es correcta:

```bash
ls -l /etc/apache2/sites-enabled
a2ensite cpc.asi.edu.conf
apache2ctl configtest && service apache2 reload
ls -l /etc/apache2/sites-enabled
apache2ctl -S
```

Busca `Syntax OK`, el enlace de `cpc.asi.edu.conf` y el Virtual Host en el puerto 80.

Desde CMD **como administrador** en Windows:

```cmd
notepad C:\Windows\System32\drivers\etc\hosts
```

Añade al archivo `hosts` y guarda:

```text
192.168.85.144 cpc.asi.edu
```

```cmd
ipconfig /flushdns
ping cpc.asi.edu
```

Comprueba que el nombre resuelve a `192.168.85.144` y abre `http://cpc.asi.edu` en el navegador. Debe mostrar el nombre de Carlos y la bienvenida a ese dominio.

## 4. Ejercicio final — Crear el segundo sitio web

En Debian, crea la configuración de `ej-cpc.asi2223.com`:

```bash
nano /etc/apache2/sites-available/ej-cpc.asi2223.com.conf
```

```apache
<VirtualHost *:80>
    ServerName ej-cpc.asi2223.com
    DocumentRoot /var/www/ej-cpc
</VirtualHost>
```

```bash
mkdir -p /var/www/ej-cpc
nano /var/www/ej-cpc/index.html
```

```html
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>Ejercicio P7-1</title>
</head>
<body>
    <h1>Carlos Parra Camacho</h1>
    <p>Ejercicio final del boletín P7-1</p>
    <p>Bienvenido a ej-cpc.asi2223.com</p>
</body>
</html>
```

Comprueba el listado antes y después de activar el sitio:

```bash
ls -l /etc/apache2/sites-enabled
a2ensite ej-cpc.asi2223.com.conf
apache2ctl configtest && service apache2 reload
ls -l /etc/apache2/sites-enabled
apache2ctl -S
```

En Windows, abre de nuevo `hosts` desde CMD **como administrador**:

```cmd
notepad C:\Windows\System32\drivers\etc\hosts
```

Deja una entrada por nombre para poder comprobar ambos sitios:

```text
192.168.85.144 cpc.asi.edu
192.168.85.144 ej-cpc.asi2223.com
```

```cmd
ipconfig /flushdns
ping ej-cpc.asi2223.com
```

Abre `http://ej-cpc.asi2223.com` en Windows y comprueba que aparece el texto del ejercicio final.

## 5. Comprobaciones finales

En Debian:

```bash
ip -br a
cat /etc/network/interfaces
systemctl is-enabled apache2
systemctl status apache2 --no-pager
ss -tlnp 'sport = :80'
apache2ctl configtest
apache2ctl -S
ls -l /etc/apache2/sites-enabled
ls -R /var/www
```

Si `curl` está instalado, puedes comprobar desde Debian que Apache devuelve la página correcta para cada nombre:

```bash
curl -fS -H 'Host: cpc.asi.edu' http://192.168.85.144/
curl -fS -H 'Host: ej-cpc.asi2223.com' http://192.168.85.144/
```

### Lista de verificación

- [ ] Debian tiene dos interfaces configuradas y la segunda tiene `192.168.85.144/24`.
- [ ] Windows Server puede hacer ping a Debian.
- [ ] Apache2 está instalado, activo, habilitado al arrancar y escuchando en el puerto 80.
- [ ] La página predeterminada muestra el texto personalizado.
- [ ] `cpc.asi.edu` sirve la página de `/var/www/cpc`.
- [ ] `ej-cpc.asi2223.com` sirve la página de `/var/www/ej-cpc`.
- [ ] Windows resuelve ambos nombres a `192.168.85.144`.
- [ ] El navegador de Windows abre las tres direcciones y muestra su contenido correspondiente: `http://192.168.85.144`, `http://cpc.asi.edu` y `http://ej-cpc.asi2223.com`.
