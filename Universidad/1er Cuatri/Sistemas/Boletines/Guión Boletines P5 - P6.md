# Guion de vídeo · Debian 11

**Administración de Sistemas — P5-1, P6-1 y P6-2**

Objetivo: enseñar las prácticas ya realizadas sin rehacerlas. Ejecuta los comandos de uno en uno, muestra las salidas y lee o adapta las frases marcadas con **DI**.

## P5-1 — Gestión de usuarios y recursos

#### 0. Presentación y sesión de administración

```bash
cat /etc/os-release
hostname
su -
I=cpc
getent passwd | grep -E '(_2223|pepito|jorgito|jaimito|prueba|patodonald)'
```

> **DI:** «Trabajo en Debian 11. Voy a comprobar la gestión de usuarios, las cuotas de disco y las copias de seguridad.»

**Nota:** Antes de grabar: cambia I=cpc por tus iniciales reales, respetando mayúsculas/minúsculas. Mantén esta terminal de root; si usas sudo, puedes entrar con sudo -i. No muestres contraseñas ni /etc/shadow.

#### 1. Creación, directorios home y esqueleto (pasos 1–8)

```bash
getent passwd pepito
passwd -S pepito
ls -ld /home/pepito
useradd --help | grep -E -- '(-m,|-M,)'
ls -la /etc/skel
ls -l /etc/skel/hola /etc/skel/INSTRUCCIONES_ASI.txt
getent passwd jorgito jaimito
ls -ld /home/jorgito /home/jaimito
```

> **DI:** «Con useradd sin -m no se crea el home en esta práctica. Una cuenta sin contraseña utilizable no permite iniciar sesión por contraseña. Con -m se crea el home y se copia /etc/skel, incluidos los archivos ocultos. userdel conserva el home; userdel -r lo elimina.»

**Nota:** Jorgito y Jaimito pueden no aparecer en getent porque ya los eliminaste. Si existe /home/jorgito pero /home/jaimito no, esa es la evidencia esperada. No vuelvas a borrar usuarios.

#### 2. Usuario prueba, grupos y ejercicio 1–2 (pasos 9, 12–13)

```bash
getent passwd prueba
passwd -S prueba
ls -ld /home/prueba
stat -c '%U:%G %a %n' /home/prueba
command -v useradd adduser
getent group migrupo
id patodonald
getent passwd "${I}_2223"
ls -la "/home/${I}_2223"
```

> **DI:** «El usuario prueba tiene su entrada en passwd, contraseña configurada y home. adduser es una herramienta de más alto nivel que useradd. Patodonald tiene migrupo como grupo principal. Mi usuario del ejercicio tiene su home y el fichero INSTRUCCIONES_ASI.txt.»

**Nota:** Si el fichero se añadió a /etc/skel después de crear el usuario, no se copiará retroactivamente. Es la plantilla para los futuros usuarios.

### Shells y procesos

Muestra los cambios de comportamiento de las cuentas y las herramientas de monitorización.

#### 3. Shell restringida y sin acceso (pasos 10–11)

```bash
getent passwd | grep -E ':(/bin/rbash|/usr/sbin/nologin)$'
# Sustituye el nombre por el usuario real con rbash:
su - usuario_rbash
pwd
cd /tmp
exit
# Ahora, el usuario real con nologin:
su - usuario_nologin
```

> **DI:** «rbash limita acciones como cambiar de directorio. nologin impide iniciar una sesión interactiva.»

**Nota:** Usa los nombres de tu listado; no confundas cuentas de servicio con la cuenta de prueba. Si cambiaste la misma cuenta a nologin, rbash ya no quedará en passwd: explica que eran configuraciones sucesivas.

#### 4. Uptime y árbol de procesos (paso 14; ejercicios 3–4)

```bash
uptime
uptime -p
pstree -p | head -n 30
```

> **DI:** «Uptime muestra la hora, tiempo de actividad, usuarios conectados y carga media de 1, 5 y 15 minutos. pstree permite ver procesos padre e hijo; systemd suele ser el proceso PID 1.»

#### 5. Consumo de CPU con el bucle (paso 15)

```bash
cat /tmp/bucle
ls -l /tmp/bucle
top -b -n 1 -o %CPU | head -n 12
timeout -k 2s 8s bash /tmp/bucle &
sleep 1
top -b -n 1 -o %CPU | head -n 12
wait
top -b -n 1 -o %CPU | head -n 12
```

> **DI:** «El script se ejecuta continuamente y ocupa CPU. Al detenerlo, el consumo vuelve a bajar.»

**Nota:** Ejecuta la prueba solo si el script coincide con el del boletín. timeout lo detiene automáticamente; no lo lances sin límite. Si no existe, explica la prueba en lugar de recrearla.

#### 6. Al menos cinco parámetros de top (ejercicio 5)

```bash
top -b -n 1 | head -n 12
top -b -n 2 -d 1 | grep '^top -'
top -b -n 1 -u root | head -n 12
top -b -n 1 -p 1
top -b -n 1 -o %MEM | head -n 12
top -b -n 1 -H | head -n 12
```

> **DI:** «-b activa el modo por lotes; -n limita las iteraciones; -d fija el intervalo; -u filtra por usuario; -p por PID; -o ordena por memoria en este caso; -H muestra hilos.»

---

## P6-1 — Cuotas de disco

### Activación y prueba de cuotas

Primero verifica el montaje y las cuotas de los dos usuarios; luego prueba el límite con archivos temporales.

#### 7. Paquete, montaje y activación (pasos 1–9)

```bash
dpkg -s quota | grep -E '^(Status|Version):'
awk '$2=="/" {print}' /etc/fstab
findmnt -no SOURCE,FSTYPE,OPTIONS /
grep ' / ' /proc/mounts
ls -l /aquota.user /aquota.group
quotaon -pug /
getent passwd user_cuotas_2223 "${I}_quota_2223"
```

> **DI:** «El paquete quota gestiona límites. En fstab activé usrquota y grpquota para la raíz. Los archivos aquota almacenan las cuotas y quotaon -p comprueba que están activas. La configuración persiste tras reiniciar.»

**Nota:** Si tu sistema utiliza cuotas internas del sistema de ficheros, los aquota pueden no existir como archivos visibles. Comprueba el montaje y el estado real. Los comandos originales fueron mount -o remount /, quotacheck -ugm / y quotaon -v /. No los repitas si ya están activas.

#### 8. Límites y reporte (pasos 10–11 y ejercicio)

```bash
repquota -s /
repquota -gs /
quota -v -u user_cuotas_2223
quota -v -u "${I}_quota_2223"
ls -lah /home/user_cuotas_2223 "/home/${I}_quota_2223"
```

> **DI:** «He asignado un límite blando de 5.000 KiB y uno duro de 10.000 KiB a cada usuario. El blando puede superarse temporalmente durante el periodo de gracia; el duro no se puede superar. Repquota muestra el consumo y ambos límites.»

**Nota:** En caso de que quieras enseñar edquota, abre edquota -u usuario y sal del editor sin guardar. Las cifras representan aproximadamente 5 y 10 MiB.

#### 9. Demostración de 3 MiB + 8 MiB (pasos 12–14 y ejercicio)

```bash
U=user_cuotas_2223
su - "$U"
quota -v
d=$(mktemp -d "$HOME/guion-cuota.XXXXXX") || exit
fallocate -l 3M "$d/faimino.txt"
ls -l --block-size=M "$d"
fallocate -l 8M "$d/cansado.txt"
quota -v
rm -f -- "$d/faimino.txt" "$d/cansado.txt"
rmdir -- "$d"
exit
```

> **DI:** «El archivo de 3 MiB entra dentro del límite. Al pedir otros 8 MiB, el total supera el hard limit y el sistema devuelve Disk quota exceeded.»

**Nota:** Antes de probar, revisa el consumo y el periodo de gracia: debe quedar espacio para los 3 MiB. Si ya tienes faimino.txt de 3 MiB, muestra ese archivo y omite la primera creación; intenta solo los 8 MiB en la carpeta temporal. Repite el bloque con U="${I}_quota_2223" en root. Borra únicamente los archivos temporales de esta prueba.

---

## P6-2 — Copias de seguridad

### TAR y CPIO

Verifica los discos de 1 GiB y el contenido de los archivos. No formatees ni escribas sobre dispositivos de bloque.

#### 10. Inventario y copia de /etc/passwd (paso 1)

```bash
lsblk -o NAME,PATH,SIZE,FSTYPE,MOUNTPOINT
tar -tvf /dev/sdb
```

> **DI:** «He añadido una unidad de 1 GiB y guardado /etc/passwd con tar directamente sobre el dispositivo. La opción t lista el contenido; v muestra el detalle y f indica la fuente.»

**Nota:** Usa /dev/sdb solo si confirmas que es el disco del primer tar. El comando original fue tar -cPf /dev/sdb /etc/passwd: c crea; no comprime por sí sola (-z sería gzip).

#### 11. Rutas absolutas y relativas (pasos 2–3)

```bash
ls -la /2223_ejer_6_2_2
tar -tPvf /dev/sdc
T=$(mktemp -d /tmp/guion-tar.XXXXXX)
tar -cPf "$T/absoluta.tar" /2223_ejer_6_2_2
tar -tPvf "$T/absoluta.tar"
tar -cf "$T/relativa.tar" /2223_ejer_6_2_2
tar -tvf "$T/relativa.tar"
mkdir "$T/extraida"
tar -xvf "$T/relativa.tar" -C "$T/extraida"
ls -la "$T/extraida/2223_ejer_6_2_2"
```

> **DI:** «Con -P se conserva la barra inicial y se almacenan rutas absolutas. Sin -P, tar elimina esa barra y las rutas quedan relativas. Así puedo extraer en otro directorio de forma controlada.»

**Nota:** El boletín reutiliza el nombre /dev/sdc en pasos diferentes. Lista el tar del dispositivo solo si sabes cuál conserva esa copia, aunque ahora sea otro nombre. Como la versión relativa reemplazó la absoluta, uso dos archivos temporales para enseñar ambas. No ejecutes tar -xPvf sobre las rutas originales.

#### 12. Copia de archivos recientes con CPIO (paso 4)

```bash
ls -la /2223_ejer_6_2_4
find /2223_ejer_6_2_4 -mtime -60 -print
find / -xdev -type f -name '*.cpio' 2>/dev/null
# Ajusta esta ruta a la copia encontrada:
CPIO=/ruta/2223_ej_6_2_4.cpio
cpio -itv < "$CPIO"
```

> **DI:** «Find selecciona los archivos modificados hace menos de 60 días. Cpio -o crea el archivo de copia a partir de esa lista; -i -t -v permite inspeccionar su contenido sin extraerlo.»

**Nota:** El boletín menciona recientes.cpio y 2223_ej_6_2_4.cpio: usa el nombre real. Se creó con find ... -mtime -60 | cpio -o -F archivo.cpio. Los archivos que eran recientes cuando hiciste la práctica podrían no serlo ahora. Si la copia está en otro sistema de ficheros, búscala allí.

### DUMP y RESTORE

Demuestra el disco ext4, el historial y los backups completo e incremental del directorio /pr.

#### 13. Disco, sistema de ficheros y montaje (paso 5)

```bash
lsblk -f
blkid
awk '$2=="/pr" {print}' /etc/fstab
findmnt -M /pr
df -hT /pr
ls -la /pr
dpkg -s dump | grep -E '^(Status|Version):'
```

> **DI:** «Creé un disco de 1 GiB con ext4, comprobé su sistema de ficheros y lo configuré en fstab para montarlo en /pr. Findmnt y df confirman que el montaje está activo.»

**Nota:** Para explicar el procedimiento inicial: mke2fs -t ext4 formatea, fsck comprueba y mount -a monta las entradas de fstab. No repitas el formateo ni fsck sobre un disco montado.

#### 14. Copias de nivel 0 y 1 e historial (pasos 5–7)

```bash
B=/2223_backup_6_2_5
ls -lh "$B"/copia{0,1}.dump
cat /var/lib/dumpdates
restore tf "$B/copia0.dump"
restore tf "$B/copia1.dump"
```

> **DI:** «Dump 0uf crea una copia completa y actualiza dumpdates. Dump 1uf crea una copia incremental desde la última copia de nivel inferior, aquí la de nivel 0. Con restore tf listo los ficheros de cada copia.»

**Nota:** Si dumpdates está en otra ruta, usa la real (por ejemplo, /etc/dumpdates si existe). Señala qué archivos añadidos o modificados aparecen en el nivel 1. No regeneres las copias, para conservar los originales.

#### 15. Restauración segura y comprobación (paso 8)

```bash
# Directorio vacío, fuera de /pr:
R=$(mktemp -d /tmp/restore-pr.XXXXXX)
(
  cd "$R" || exit 1
  restore -rf "$B/copia0.dump" &&
  restore -rf "$B/copia1.dump" &&
  ls -la
)
diff -qr --exclude=restoresymtable --exclude=lost+found /pr "$R"
```

> **DI:** «Restauro primero el nivel 0 y después el incremental de nivel 1. El directorio recuperado contiene el estado de los archivos en el momento de la última copia.»

**Nota:** La práctica original vaciaba /pr antes de restaurar. Para el vídeo no borres /pr: restaura en una carpeta temporal vacía. Si /pr cambió después del backup, diff puede indicar diferencias legítimas. Restore genera un fichero auxiliar restoresymtable; no lo elimines entre las dos restauraciones.

### Ejercicio final y cierre

Repite la demostración del disco adicional dedicado al ejercicio con tus iniciales.

#### 16. Disco y rutas del ejercicio (repite pasos 5–6)

```bash
M="/ej_6_2_2223_${I}"
B="/backup_ej_6_2_2223_${I}"
lsblk -f
awk -v m="$M" '$2==m {print}' /etc/fstab
findmnt -M "$M"
df -hT "$M"
ls -la "$M"
ls -lh "$B"/copia{0,1}.dump
cat /var/lib/dumpdates
```

> **DI:** «Para el ejercicio he preparado otro disco, con su propio punto de montaje y carpeta de copias. He realizado un backup completo de nivel 0 y otro incremental de nivel 1.»

#### 17. Listado y restauración del ejercicio (repite pasos 7–8)

```bash
restore tf "$B/copia0.dump"
restore tf "$B/copia1.dump"
R=$(mktemp -d /tmp/restore-ej.XXXXXX)
(
  cd "$R" || exit 1
  restore -rf "$B/copia0.dump" &&
  restore -rf "$B/copia1.dump" &&
  ls -la
)
diff -qr --exclude=restoresymtable --exclude=lost+found "$M" "$R"
```

> **DI:** «Compruebo el contenido de los dos backups y recupero primero el completo y luego el incremental. La comparación permite verificar los archivos restaurados sin modificar el directorio original.»

#### 18. Cierre del vídeo

> **DI:** «He comprobado la gestión de usuarios y grupos, las restricciones de sesión y los procesos. También he demostrado la aplicación de cuotas y la realización y restauración de copias de seguridad mediante tar, cpio y dump.»

#### Lista de comprobación antes de terminar

- [ ] P5-1: home, /etc/skel, prueba, grupos, shells, pstree, uptime y siete opciones de top.
- [ ] P6-1: fstab, montaje, estado de cuotas, dos usuarios, límites y prueba controlada.
- [ ] P6-2: dos tar, cpio, disco /pr y disco del ejercicio, dos niveles y restauración.

**Importante:** las salidas dependen de tu máquina virtual. Los comandos están basados en los tres boletines entregados, no en una inspección de la MV. Revisa antes de grabar los usuarios, discos, rutas y nombres de archivos; si un paso anterior eliminó o sustituyó una configuración, explica qué ocurrió sin cambiar la máquina.

Fuentes: P5-1 – Gestión de usuarios y recursos en Linux; P6-1 – Cuotas de disco en Linux; P6-2 – Copias de seguridad en Linux. Administración de Sistemas, UCAM.
