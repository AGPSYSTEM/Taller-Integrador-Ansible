# Evidencias · Taller integrador: Operación automatizada de ESUMER

Evidencias reales obtenidas desde **Ansible Master** (`/home/ubuntu/clase-9`) administrando las tres instancias privadas **Ubuntu 26.04 LTS** desplegadas en AWS con Terraform (`us-east-2`, subnet privada `10.0.2.0/24`).

> **Seguridad:** no se incluyen claves privadas (`.pem`), direcciones públicas de AWS, credenciales ni el archivo real `hosts`.

---

## 1. Diagnóstico inicial (Reto 1)

### 1.1 Configuración activa de Ansible (`ansible --version`)

```text
ansible [core 2.20.1]
  config file = /home/ubuntu/clase-9/ansible.cfg
  configured module search path = ['/home/ubuntu/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  ansible collection location = /home/ubuntu/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.14.4 (main, Aug 20 2026, 10:41:58) [GCC 15.2.0] (/usr/bin/python3)
  jinja version = 3.1.6
  pyyaml version = 6.0.3 (with libyaml v0.2.5)
```

### 1.2 Grafo del inventario (`ansible-inventory -i hosts --graph`)

```text
@all:
  |--@ungrouped:
  |--@servers:
  |  |--server1
  |  |--server2
  |  |--server3
```

### 1.3 Comprobación de conectividad (`ansible servers -i hosts -m ping`)

```text
server3 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.14"
    },
    "changed": false,
    "ping": "pong"
}
server2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.14"
    },
    "changed": false,
    "ping": "pong"
}
server1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.14"
    },
    "changed": false,
    "ping": "pong"
}
```

---

## 2. Validación estática y ejecución del playbook

### 2.1 `--syntax-check` y `--list-hosts`

```text
$ ansible-playbook -i hosts playbooks/reto_integrador.yml --syntax-check

playbook: playbooks/reto_integrador.yml

$ ansible-playbook -i hosts playbooks/reto_integrador.yml --list-hosts

playbook: playbooks/reto_integrador.yml

  play #1 (servers): Taller integrador · Operación automatizada de ESUMER	TAGS: []
    pattern: ['servers']
    hosts (3):
      server1
      server3
      server2
```

### 2.2 Primera ejecución (`ansible-playbook -i hosts playbooks/reto_integrador.yml`)

Evidencia el diagnóstico inicial (`facts`, `app`, `env`), la creación con `loop`, la instalación selectiva con `when`, la ejecución ordenada de handlers (`Validar sintaxis de Apache` → `Recargar Apache`) únicamente en `server1` y `server3`, y la validación HTTP 200 final.

```text
PLAY [Taller integrador · Operación automatizada de ESUMER] ********************

TASK [Gathering Facts] *********************************************************
ok: [server1]
ok: [server3]
ok: [server2]

TASK [Reto 1 | Comprobar conectividad con los servidores mediante ping] ********
ok: [server1]
ok: [server3]
ok: [server2]

TASK [Reto 1 | Mostrar diagnóstico inicial (facts, función y entorno)] *********
ok: [server1] => {
    "msg": "Host: server1 | Hostname SO: ip-10-0-2-226 | Sistema operativo: Ubuntu 26.04 | Función (app): web | Entorno (env): prod"
}
ok: [server2] => {
    "msg": "Host: server2 | Hostname SO: ip-10-0-2-51 | Sistema operativo: Ubuntu 26.04 | Función (app): db | Entorno (env): dev"
}
ok: [server3] => {
    "msg": "Host: server3 | Hostname SO: ip-10-0-2-171 | Sistema operativo: Ubuntu 26.04 | Función (app): web | Entorno (env): dev"
}

TASK [Reto 2 | Crear cuenta de servicio esumer_operator sin login interactivo ni sudo] ***
changed: [server1]
changed: [server2]
changed: [server3]

TASK [Reto 2 | Crear directorio operativo base /opt/esumer-reto] ***************
changed: [server1]
changed: [server2]
changed: [server3]

TASK [Reto 2 | Crear subdirectorios operativos (logs, data, reports) mediante loop] ***
changed: [server1] => (item=logs)
changed: [server2] => (item=logs)
changed: [server3] => (item=logs)
changed: [server1] => (item=data)
changed: [server2] => (item=data)
changed: [server3] => (item=data)
changed: [server1] => (item=reports)
changed: [server2] => (item=reports)
changed: [server3] => (item=reports)

TASK [Reto 3 | Instalar Apache2 en servidores web (app=web)] *******************
skipping: [server2]
changed: [server1]
changed: [server3]

TASK [Reto 3 | Garantizar que el servicio apache2 esté iniciado y habilitado] ***
skipping: [server2]
ok: [server3]
ok: [server1]

TASK [Reto 3 | Instalar MariaDB Server y Client en servidor de base de datos (app=db)] ***
skipping: [server1]
skipping: [server3]
changed: [server2]

TASK [Reto 3 | Garantizar que el servicio mariadb esté iniciado y habilitado] ***
skipping: [server1]
skipping: [server3]
ok: [server2]

TASK [Reto 4 | Publicar /var/www/html/index.html dinámico en servidores web] ***
skipping: [server2]
changed: [server1]
changed: [server3]

TASK [Reto 5 | Mantener línea única de entorno en /etc/esumer-reto.conf] *******
changed: [server1]
changed: [server2]
changed: [server3]

TASK [Reto 5 | Mantener bloque operativo en /etc/esumer-reto.conf con marcadores del taller] ***
changed: [server1]
changed: [server3]
changed: [server2]

TASK [Reto 5 | Desplegar configuración de Apache en servidores web] ************
skipping: [server2]
changed: [server1]
changed: [server3]

TASK [Reto 5 | Habilitar configuración de Apache si aún no está activa] ********
skipping: [server2]
changed: [server1]
changed: [server3]

RUNNING HANDLER [Validar sintaxis de Apache] ***********************************
ok: [server1]
ok: [server3]

RUNNING HANDLER [Recargar Apache] **********************************************
changed: [server1]
changed: [server3]

TASK [Verificación | Comprobar respuesta HTTP 200 en http://127.0.0.1/] ********
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Verificación | Confirmar que el HTML corresponde al host y entorno] ******
ok: [server1] => {
    "changed": false,
    "msg": "Portal HTTP 200 validado en server1 (entorno=prod)."
}
skipping: [server2]
ok: [server3] => {
    "changed": false,
    "msg": "Portal HTTP 200 validado en server3 (entorno=dev)."
}

PLAY RECAP *********************************************************************
server1                    : ok=17   changed=10   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
server2                    : ok=10   changed=6    unreachable=0    failed=0    skipped=7    rescued=0    ignored=0
server3                    : ok=17   changed=10   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
```

### 2.3 Segunda ejecución — Prueba de idempotencia

`changed=0` en los tres servidores; no se duplicaron líneas ni bloques y los handlers de Apache **no** se ejecutaron al no haber cambios de configuración.

```text
PLAY [Taller integrador · Operación automatizada de ESUMER] ********************

TASK [Gathering Facts] *********************************************************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Reto 1 | Comprobar conectividad con los servidores mediante ping] ********
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Reto 1 | Mostrar diagnóstico inicial (facts, función y entorno)] *********
ok: [server1] => {
    "msg": "Host: server1 | Hostname SO: ip-10-0-2-226 | Sistema operativo: Ubuntu 26.04 | Función (app): web | Entorno (env): prod"
}
ok: [server2] => {
    "msg": "Host: server2 | Hostname SO: ip-10-0-2-51 | Sistema operativo: Ubuntu 26.04 | Función (app): db | Entorno (env): dev"
}
ok: [server3] => {
    "msg": "Host: server3 | Hostname SO: ip-10-0-2-171 | Sistema operativo: Ubuntu 26.04 | Función (app): web | Entorno (env): dev"
}

TASK [Reto 2 | Crear cuenta de servicio esumer_operator sin login interactivo ni sudo] ***
ok: [server1]
ok: [server3]
ok: [server2]

TASK [Reto 2 | Crear directorio operativo base /opt/esumer-reto] ***************
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Reto 2 | Crear subdirectorios operativos (logs, data, reports) mediante loop] ***
ok: [server1] => (item=logs)
ok: [server2] => (item=logs)
ok: [server3] => (item=logs)
ok: [server1] => (item=data)
ok: [server2] => (item=data)
ok: [server3] => (item=data)
ok: [server1] => (item=reports)
ok: [server2] => (item=reports)
ok: [server3] => (item=reports)

TASK [Reto 3 | Instalar Apache2 en servidores web (app=web)] *******************
skipping: [server2]
ok: [server3]
ok: [server1]

TASK [Reto 3 | Garantizar que el servicio apache2 esté iniciado y habilitado] ***
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Reto 3 | Instalar MariaDB Server y Client en servidor de base de datos (app=db)] ***
skipping: [server1]
skipping: [server3]
ok: [server2]

TASK [Reto 3 | Garantizar que el servicio mariadb esté iniciado y habilitado] ***
skipping: [server1]
skipping: [server3]
ok: [server2]

TASK [Reto 4 | Publicar /var/www/html/index.html dinámico en servidores web] ***
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Reto 5 | Mantener línea única de entorno en /etc/esumer-reto.conf] *******
ok: [server1]
ok: [server2]
ok: [server3]

TASK [Reto 5 | Mantener bloque operativo en /etc/esumer-reto.conf con marcadores del taller] ***
ok: [server1]
ok: [server3]
ok: [server2]

TASK [Reto 5 | Desplegar configuración de Apache en servidores web] ************
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Reto 5 | Habilitar configuración de Apache si aún no está activa] ********
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Verificación | Comprobar respuesta HTTP 200 en http://127.0.0.1/] ********
skipping: [server2]
ok: [server1]
ok: [server3]

TASK [Verificación | Confirmar que el HTML corresponde al host y entorno] ******
ok: [server1] => {
    "changed": false,
    "msg": "Portal HTTP 200 validado en server1 (entorno=prod)."
}
skipping: [server2]
ok: [server3] => {
    "changed": false,
    "msg": "Portal HTTP 200 validado en server3 (entorno=dev)."
}

PLAY RECAP *********************************************************************
server1                    : ok=15   changed=0    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
server2                    : ok=10   changed=0    unreachable=0    failed=0    skipped=7    rescued=0    ignored=0
server3                    : ok=15   changed=0    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
```

---

## 3. Resultado web (Retos 3, 4 y 5)

### 3.1 Estado y sintaxis del servicio Apache2 (`server1` y `server3`)

```text
$ ansible 'server1:server3' -i hosts -m command -a 'systemctl is-active apache2'
server3 | CHANGED | rc=0 >>
active
server1 | CHANGED | rc=0 >>
active

$ ansible 'server1:server3' -i hosts -m command -a 'systemctl is-enabled apache2'
server1 | CHANGED | rc=0 >>
enabled
server3 | CHANGED | rc=0 >>
enabled

$ ansible 'server1:server3' -i hosts -b -m command -a 'apache2ctl configtest'
server3 | CHANGED | rc=0 >>
Syntax OK
server1 | CHANGED | rc=0 >>
Syntax OK
```

### 3.2 Cabeceras HTTP en `http://127.0.0.1/`

Confirma estado `200 OK`, `Server: Apache` (sin revelar versión ni sistema operativo gracias a `ServerTokens Prod`) y `Content-Type: text/html; charset=UTF-8`:

```text
$ ansible 'server1:server3' -i hosts -m command -a 'curl -sSI http://127.0.0.1/'
server3 | CHANGED | rc=0 >>
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 21:57:44 GMT
Server: Apache
Last-Modified: Thu, 26 Nov 2026 21:57:18 GMT
ETag: "f6b-6613506f33a20"
Accept-Ranges: bytes
Content-Length: 3947
Vary: Accept-Encoding
Content-Type: text/html; charset=UTF-8

server1 | CHANGED | rc=0 >>
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 21:57:44 GMT
Server: Apache
Last-Modified: Thu, 26 Nov 2026 21:57:18 GMT
ETag: "f84-6613506f33553"
Accept-Ranges: bytes
Content-Length: 3972
Vary: Accept-Encoding
Content-Type: text/html; charset=UTF-8
```

### 3.3 Contenido diferenciado generado por la misma plantilla (`curl -sS http://127.0.0.1/`)

Extracto de los elementos renderizados en **`server1` (`prod` — tema carmesí `#b91c1c`)**:

```html
<title>Centro de Estado · ESUMER — server1</title>
...
      --accent: #b91c1c;
      --accent-soft: #fee2e2;
      --accent-text: #7f1d1d;
...
    <header>
      <h1>Centro de Estado · ESUMER</h1>
      <span class="badge">
        Producción (prod)      </span>
    </header>

    <section class="content">
      <p class="notice">
        <strong>Entorno de Producción activo:</strong> este nodo atiende carga productiva y solo debe modificarse mediante despliegues automatizados y validados.
      </p>

      <dl>
        <div class="metric"><dt>Servidor (Inventario)</dt><dd>server1</dd></div>
        <div class="metric"><dt>Hostname del sistema</dt><dd>ip-10-0-2-226</dd></div>
        <div class="metric"><dt>Entorno</dt><dd>Producción (prod)</dd></div>
        <div class="metric"><dt>Función asignada</dt><dd>web</dd></div>
        <div class="metric"><dt>Sistema operativo</dt><dd>Ubuntu 26.04</dd></div>
      </dl>
    </section>

    <footer>
      Esta página fue desplegada automáticamente mediante Ansible utilizando una plantilla Jinja2.
    </footer>
```

Extracto de los elementos renderizados en **`server3` (`dev` — tema verde azulado `#0f766e`)**:

```html
<title>Centro de Estado · ESUMER — server3</title>
...
      --accent: #0f766e;
      --accent-soft: #ccfbf1;
      --accent-text: #115e59;
...
    <header>
      <h1>Centro de Estado · ESUMER</h1>
      <span class="badge">
        Desarrollo (dev)      </span>
    </header>

    <section class="content">
      <p class="notice">
        <strong>Entorno de Desarrollo activo:</strong> este nodo está destinado a pruebas y validación previa antes de pasar a producción.
      </p>

      <dl>
        <div class="metric"><dt>Servidor (Inventario)</dt><dd>server3</dd></div>
        <div class="metric"><dt>Hostname del sistema</dt><dd>ip-10-0-2-171</dd></div>
        <div class="metric"><dt>Entorno</dt><dd>Desarrollo (dev)</dd></div>
        <div class="metric"><dt>Función asignada</dt><dd>web</dd></div>
        <div class="metric"><dt>Sistema operativo</dt><dd>Ubuntu 26.04</dd></div>
      </dl>
    </section>

    <footer>
      Esta página fue desplegada automáticamente mediante Ansible utilizando una plantilla Jinja2.
    </footer>
```

### 3.4 Confirmación de que `server2` no publica el portal web

```text
$ ansible server2 -i hosts -m stat -a 'path=/var/www/html/index.html'
server2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.14"
    },
    "changed": false,
    "stat": {
        "exists": false
    }
}
```

---

## 4. Resultado de base de datos en `server2` (Reto 3)

MariaDB Server y Client instalados, servicio habilitado y activo, escuchando únicamente en `127.0.0.1:3306` dentro de la subnet privada (sin exposición a Internet):

```text
$ ansible server2 -i hosts -m command -a 'dpkg-query -W mariadb-server mariadb-client'
server2 | CHANGED | rc=0 >>
mariadb-client	1:11.8.6-5ubuntu0.1
mariadb-server	1:11.8.6-5ubuntu0.1

$ ansible server2 -i hosts -m command -a 'systemctl is-active mariadb'
server2 | CHANGED | rc=0 >>
active

$ ansible server2 -i hosts -m command -a 'systemctl is-enabled mariadb'
server2 | CHANGED | rc=0 >>
enabled

$ ansible server2 -i hosts -m command -a 'ss -tln'
server2 | CHANGED | rc=0 >>
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      80         127.0.0.1:3306      0.0.0.0:*
LISTEN 0      4096   127.0.0.53%lo:53        0.0.0.0:*
LISTEN 0      4096         0.0.0.0:22        0.0.0.0:*
LISTEN 0      4096      127.0.0.54:53        0.0.0.0:*
LISTEN 0      4096            [::]:22           [::]:*
```

---

## 5. Archivos, usuario de servicio y directorios (Retos 2 y 5)

### 5.1 Cuenta de servicio `esumer_operator` (sin login interactivo ni `sudo`)

```text
$ ansible servers -i hosts -m command -a 'id esumer_operator'
server1 | CHANGED | rc=0 >>
uid=999(esumer_operator) gid=986(esumer_operator) groups=986(esumer_operator)
server3 | CHANGED | rc=0 >>
uid=999(esumer_operator) gid=986(esumer_operator) groups=986(esumer_operator)
server2 | CHANGED | rc=0 >>
uid=999(esumer_operator) gid=986(esumer_operator) groups=986(esumer_operator)

$ ansible servers -i hosts -m command -a 'getent passwd esumer_operator'
server3 | CHANGED | rc=0 >>
esumer_operator:x:999:986:Cuenta de servicio operativa ESUMER:/home/esumer_operator:/usr/sbin/nologin
server2 | CHANGED | rc=0 >>
esumer_operator:x:999:986:Cuenta de servicio operativa ESUMER:/home/esumer_operator:/usr/sbin/nologin
server1 | CHANGED | rc=0 >>
esumer_operator:x:999:986:Cuenta de servicio operativa ESUMER:/home/esumer_operator:/usr/sbin/nologin
```

### 5.2 Estructura `/opt/esumer-reto` y subdirectorios creados con `loop`

```text
$ ansible servers -i hosts -m command -a 'ls -ld /opt/esumer-reto'
server1 | CHANGED | rc=0 >>
drwxr-xr-x 5 esumer_operator esumer_operator 4096 Nov 26 21:56 /opt/esumer-reto
server2 | CHANGED | rc=0 >>
drwxr-xr-x 5 esumer_operator esumer_operator 4096 Nov 26 21:56 /opt/esumer-reto
server3 | CHANGED | rc=0 >>
drwxr-xr-x 5 esumer_operator esumer_operator 4096 Nov 26 21:56 /opt/esumer-reto

$ ansible servers -i hosts -m command -a 'ls -l /opt/esumer-reto'
server1 | CHANGED | rc=0 >>
total 12
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 data
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 logs
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 reports
server3 | CHANGED | rc=0 >>
total 12
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 data
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 logs
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 reports
server2 | CHANGED | rc=0 >>
total 12
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 data
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 logs
drwxr-xr-x 2 esumer_operator esumer_operator 4096 Nov 26 21:56 reports
```

### 5.3 Archivo operativo `/etc/esumer-reto.conf` (`lineinfile` + `blockinfile`)

```text
$ ansible servers -i hosts -m command -a 'cat /etc/esumer-reto.conf'
server1 | CHANGED | rc=0 >>
ENTORNO=prod
# BEGIN ESUMER TALLER INTEGRADOR
HOSTNAME=ip-10-0-2-226
INVENTORY_HOST=server1
FUNCION=web
SISTEMA_OPERATIVO=Ubuntu 26.04
# END ESUMER TALLER INTEGRADOR

server2 | CHANGED | rc=0 >>
ENTORNO=dev
# BEGIN ESUMER TALLER INTEGRADOR
HOSTNAME=ip-10-0-2-51
INVENTORY_HOST=server2
FUNCION=db
SISTEMA_OPERATIVO=Ubuntu 26.04
# END ESUMER TALLER INTEGRADOR

server3 | CHANGED | rc=0 >>
ENTORNO=dev
# BEGIN ESUMER TALLER INTEGRADOR
HOSTNAME=ip-10-0-2-171
INVENTORY_HOST=server3
FUNCION=web
SISTEMA_OPERATIVO=Ubuntu 26.04
# END ESUMER TALLER INTEGRADOR
```

---

## 6. Limpieza final de AWS

Infraestructura de la Clase 9 destruida por completo mediante `terraform plan -destroy` y `terraform destroy`, verificando 0 instancias EC2 y 0 NAT Gateways activos en `us-east-2`:

```text
$ terraform plan -destroy
Plan: 0 to add, 0 to change, 24 to destroy.

$ terraform destroy
...
aws_nat_gateway.main: Destruction complete after 1m12s
aws_route_table_association.public: Destruction complete after 1s
aws_subnet.public: Destruction complete after 0s
aws_eip.nat: Destruction complete after 1s
aws_route_table.public: Destruction complete after 1s
aws_internet_gateway.main: Destruction complete after 1s
aws_vpc.main: Destruction complete after 1s

Destroy complete! Resources: 24 destroyed.
```
