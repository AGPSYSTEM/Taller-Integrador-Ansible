# Taller integrador · Misión: Operación automatizada de ESUMER

Solución automatizada con **Ansible** para preparar, configurar y verificar los tres servidores Ubuntu de la Clase 9 utilizando un único inventario, condiciones `when`, bucles `loop`, plantillas Jinja2, módulos idempotentes (`lineinfile`/`blockinfile`) y *handlers* con validación previa de sintaxis.

## 1. Arquitectura y variables de inventario

La solución administra los tres nodos privados desplegados con Terraform desde **Ansible Master** (`/home/ubuntu/clase-9`):

| Host      | `app` | `env`  | Función esperada           | Servicios gestionados             |
| --------- | ----- | ------ | -------------------------- | --------------------------------- |
| `server1` | `web` | `prod` | Servidor web de producción | `apache2` (activo y habilitado)   |
| `server2` | `db`  | `dev`  | Servidor de base de datos  | `mariadb` (activo y habilitado)   |
| `server3` | `web` | `dev`  | Servidor web de desarrollo | `apache2` (activo y habilitado)   |

> **Seguridad de red:** MariaDB se ejecuta en `server2` dentro de la subnet privada (`10.0.2.0/24`) y **no** expone el puerto `3306` a Internet. Las comprobaciones HTTP de `server1` y `server3` se realizan internamente contra `http://127.0.0.1/`.

## 2. Estructura del repositorio

```text
.
├── .gitignore
├── README.md
├── ansible.cfg
├── hosts.example
├── evidencias/
│   └── EVIDENCIAS.md
└── playbooks/
    ├── reto_integrador.yml
    └── templates/
        ├── apache-reto.conf.j2
        └── index.html.j2
```

> **Seguridad de credenciales e inventario:** este repositorio incluye únicamente `hosts.example` con IP ficticias. El archivo `hosts` real y cualquier clave privada (`.pem`) están excluidos mediante `.gitignore` y deben permanecer exclusivamente en **Ansible Master**.

## 3. Preparación en Ansible Master

### 3.1 Transferir archivos sin afectar laboratorios anteriores

Desde tu computador local (en la carpeta de este repositorio), copia solo los archivos nuevos hacia `/home/ubuntu/clase-9` en **Ansible Master**:

```bash
# Asegúrate de que exista playbooks/templates en la master
ssh -i esumer-linux-key.pem ubuntu@MASTER_PUBLIC_IP "mkdir -p /home/ubuntu/clase-9/playbooks/templates"

# Transferir el playbook y las plantillas (sin tocar archivos previos de la clase 9)
scp -i esumer-linux-key.pem \
  playbooks/reto_integrador.yml \
  ubuntu@MASTER_PUBLIC_IP:/home/ubuntu/clase-9/playbooks/reto_integrador.yml

scp -i esumer-linux-key.pem \
  playbooks/templates/index.html.j2 \
  playbooks/templates/apache-reto.conf.j2 \
  ubuntu@MASTER_PUBLIC_IP:/home/ubuntu/clase-9/playbooks/templates/
```

### 3.2 Preparar el inventario real (`hosts`)

1. En tu computador local, dentro de la carpeta del proyecto Terraform de la Clase 9, obtén las IP privadas reales:

   ```bash
   terraform output servers_private_ips
   ```

2. Conéctate a **Ansible Master** como usuario `ubuntu` y verifica `/home/ubuntu/clase-9/hosts`:

   ```bash
   ssh -i esumer-linux-key.pem ubuntu@MASTER_PUBLIC_IP
   cd /home/ubuntu/clase-9
   ```

3. Si aún no existe `hosts` o necesitas confirmar las variables `env` y `app`, toma como base `hosts.example` y reemplaza **únicamente** las IP ficticias por las IP privadas reales:

   ```ini
   [servers]
   server1 ansible_host=<IP_PRIVADA_REAL_SERVER1> env=prod app=web
   server2 ansible_host=<IP_PRIVADA_REAL_SERVER2> env=dev app=db
   server3 ansible_host=<IP_PRIVADA_REAL_SERVER3> env=dev app=web
   ```

4. Confirma que `ansible.cfg` apunta a `/home/ubuntu/clase-9/hosts`, usa `remote_user = ubuntu`, `private_key_file = /home/ubuntu/clase-9/esumer-private-servers-key.pem` y mantiene `host_key_checking = True`.

## 4. Qué implementa `playbooks/reto_integrador.yml`

- **Reto 1 · Inventario y diagnóstico inicial:** comprueba conectividad con `ansible.builtin.ping`, recopila *facts* (`distribution`, `distribution_version`, `hostname`) y muestra con `ansible.builtin.debug` la función (`app`), entorno (`env`) y sistema operativo de cada servidor.
- **Reto 2 · Preparación común con bucles:** crea la cuenta de servicio `esumer_operator` (`shell: /usr/sbin/nologin`, `system: true`, `create_home: false`, sin grupos suplementarios ni `sudo`, sin contraseñas en texto plano), crea `/opt/esumer-reto` y genera `logs`, `data` y `reports` en una sola tarea usando `loop`, definiendo explícitamente `owner`, `group` y `mode`.
- **Reto 3 · Instalación y administración de servicios:** instala y habilita `apache2` donde `app == 'web'` (`server1`, `server3`) y `mariadb-server` + `mariadb-client` con el servicio `mariadb` donde `app == 'db'` (`server2`), sin duplicar playbooks.
- **Reto 4 · Portal web dinámico con Jinja2:** publica `/var/www/html/index.html` solo en `app == 'web'` a partir de una única plantilla (`playbooks/templates/index.html.j2`) que diferencia visualmente **Producción** (acento carmesí) de **Desarrollo** (acento verde azulado). Esta tarea **no** notifica ningún handler, ya que cambiar un archivo HTML no requiere reiniciar Apache.
- **Reto 5 · Archivos de configuración y handlers:**
  - Mantiene la línea única `ENTORNO=<env>` en `/etc/esumer-reto.conf` mediante `lineinfile` con `regexp: "^ENTORNO="`.
  - Mantiene el bloque informativo con marcadores `# {mark} ESUMER TALLER INTEGRADOR` mediante `blockinfile`.
  - Despliega `playbooks/templates/apache-reto.conf.j2` en `/etc/apache2/conf-available/zz-esumer-reto.conf` (prefijo `zz-` para cargarse después de `security.conf` y hacer efectivas `ServerTokens Prod` y `ServerSignature Off`), la habilita con `a2enconf` usando `creates` y notifica el evento `Aplicar configuración de Apache`.
  - Los handlers escuchan ese evento en orden: primero validan la sintaxis con `apache2ctl configtest` (`changed_when: false`) y, solo si la sintaxis es válida, recargan Apache con `state: reloaded`.
- **Verificación automática final:** vacía handlers pendientes (`meta: flush_handlers`) y verifica con `uri` + `assert` que `http://127.0.0.1/` devuelva HTTP `200` y contenga el título, `inventory_hostname`, distribución/versión, entorno correcto y referencia a Ansible.

## 5. Comandos de prueba, ejecución y verificación

Ejecuta todo desde `/home/ubuntu/clase-9` en **Ansible Master**:

```bash
cd /home/ubuntu/clase-9

# 1. Diagnóstico del inventario y conectividad
ansible-inventory -i hosts --graph
ansible-inventory -i hosts --list
ansible servers -i hosts -m ping

# 2. Validación estática
ansible-playbook -i hosts playbooks/reto_integrador.yml --syntax-check
ansible-playbook -i hosts playbooks/reto_integrador.yml --list-hosts

# 3. Primera ejecución del playbook (aplica configuración y dispara handlers en web)
ansible-playbook -i hosts playbooks/reto_integrador.yml

# 4. Segunda ejecución (comprueba idempotencia: changed=0 y sin recargas de Apache)
ansible-playbook -i hosts playbooks/reto_integrador.yml

# 5. Comprobar servicios activos y habilitados
ansible 'server1:server3' -i hosts -m command -a 'systemctl is-active apache2'
ansible 'server1:server3' -i hosts -m command -a 'systemctl is-enabled apache2'
ansible server2 -i hosts -m command -a 'systemctl is-active mariadb'
ansible server2 -i hosts -m command -a 'systemctl is-enabled mariadb'
ansible server2 -i hosts -m command -a 'dpkg-query -W mariadb-server mariadb-client'

# 6. Verificar portal web en server1 y server3 (HTTP 200, cabeceras y contenido)
ansible 'server1:server3' -i hosts -m uri -a 'url=http://127.0.0.1/ status_code=200'
ansible 'server1:server3' -i hosts -m command -a 'curl -sSI http://127.0.0.1/'
ansible 'server1:server3' -i hosts -m command -a 'curl -sS http://127.0.0.1/'

# Confirmar que server2 NO tiene el portal web desplegado (exists: false)
ansible server2 -i hosts -m stat -a 'path=/var/www/html/index.html'

# 7. Verificar configuración operativa, usuario de servicio y directorios
ansible servers -i hosts -m command -a 'cat /etc/esumer-reto.conf'
ansible servers -i hosts -m command -a 'id esumer_operator'
ansible servers -i hosts -m command -a 'getent passwd esumer_operator'
ansible servers -i hosts -m command -a 'ls -ld /opt/esumer-reto'
ansible servers -i hosts -m command -a 'ls -l /opt/esumer-reto'

# 8. Verificar sintaxis de Apache en los servidores web
ansible 'server1:server3' -i hosts -b -m command -a 'apache2ctl configtest'
```

Guarda las salidas reales obtenidas en [`evidencias/EVIDENCIAS.md`](evidencias/EVIDENCIAS.md) (y tus capturas de pantalla en la carpeta `evidencias/`).

## 6. Reflexión y preguntas de cierre

1. **¿Por qué administrar los tres servidores desde un mismo inventario con `app` y `env` en lugar de crear un playbook por máquina?**
   Porque separa los *datos* (inventario) de la *lógica* (playbook). Las variables `app` (función del servidor) y `env` (entorno) son independientes; las condiciones `when` aplican solo las tareas correspondientes a cada rol, eliminando código duplicado y evitando desviaciones de configuración (*configuration drift*) entre servidores con la misma función.

2. **¿Qué ventaja aporta `loop` frente a copiar tres tareas `file` para `logs`, `data` y `reports`?**
   Centraliza la definición de propietario, grupo y permisos en un solo punto. Si mañana se necesita un cuarto subdirectorio (por ejemplo `backups`), basta con añadir un elemento a la lista `esumer_subdirs` sin repetir bloques YAML ni arriesgar inconsistencias de permisos.

3. **¿Cuál es la diferencia práctica entre `template`, `lineinfile` y `blockinfile`?**
   - `template` genera y controla el archivo completo a partir de Jinja2 (ideal para `index.html` y `zz-esumer-reto.conf`).
   - `lineinfile` administra una única línea localizada por expresión regular (`^ENTORNO=`) sin sobrescribir el resto del archivo.
   - `blockinfile` gestiona un conjunto delimitado de líneas usando marcadores (`BEGIN`/`END`), garantizando actualizaciones limpias sin duplicados en ejecuciones sucesivas.

4. **¿Por qué actualizar `/var/www/html/index.html` no debe disparar un handler de reinicio de Apache, mientras que cambiar `zz-esumer-reto.conf` sí requiere validarlo y recargarlo?**
   Apache lee el contenido estático HTML en cada petición HTTP, por lo que modificar `index.html` surte efecto de inmediato sin tocar el demonio. En cambio, las directivas en `/etc/apache2/conf-available/` solo se leen al iniciar o recargar el servicio; asociar `notify` únicamente a cambios de configuración —y validar primero con `apache2ctl configtest` antes de `reloaded`— evita caídas por configuraciones inválidas y elimina reinicios innecesarios.

5. **¿Cómo se comprueba la idempotencia en este taller?**
   Al ejecutar `ansible-playbook -i hosts playbooks/reto_integrador.yml` por segunda vez sin modificar el inventario ni las plantillas, el resumen reporta `changed=0` en los tres hosts: no se duplican líneas ni bloques en `/etc/esumer-reto.conf`, no se recrean usuarios ni carpetas y los handlers de Apache no se ejecutan.

6. **¿Por qué los archivos `.pem`, el inventario real `hosts` y el puerto `3306` de MariaDB no deben exponerse públicamente?**
   - Subir claves privadas `.pem` o direcciones internas reales a un repositorio público compromete el acceso a la infraestructura.
   - Mantener los tres servidores en una subnet privada (con salida únicamente vía NAT Gateway) y sin abrir el puerto `3306` en el Security Group reduce la superficie de ataque y protege la base de datos frente a accesos no autorizados desde Internet.

## 7. Limpieza final de AWS

Una vez ejecutado el taller y guardadas todas las evidencias, regresa a tu **computador local**, entra a la carpeta de Terraform de la Clase 9, verifica que estás en la cuenta y región correctas, y destruye todos los recursos:

```bash
terraform plan -destroy
terraform destroy
```

Confirma en la consola de AWS que se eliminaron:
- Las **4 instancias EC2** (`Ansible Master`, `server1`, `server2`, `server3`).
- El **NAT Gateway** y su **Elastic IP** asociada (principales generadores de costo por hora).
- La **VPC**, subnets, Internet Gateway, tablas de rutas y Security Groups del laboratorio.
