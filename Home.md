# #  DevOps Learning - Wiki

##  1. Linux (Base del sistema)

###  ¿Qué es?

Linux es un sistema operativo utilizado principalmente en servidores. Es la base donde se ejecutan aplicaciones, contenedores y servicios en la nube.

---

###  Comandos básicos utilizados

```bash
ls
cd
pwd
```

```bash
touch archivo.txt
rm archivo.txt
mkdir carpeta
```

```bash
whoami
id
chmod
```

---

###  Logs del sistema

Linux almacena registros en:

```bash
/var/log
```

Ejemplo:

```bash
cat /var/log/syslog
```

 Uso:

* Diagnóstico de errores
* Auditoría
* Monitorización

---

###  Conclusión

Linux es la base de cualquier entorno DevOps.

---

##  2. Git (Control de versiones)

###  ¿Qué es?

Git es un sistema de control de versiones que permite gestionar cambios en proyectos y trabajar en equipo.

---

###  Flujo básico

```bash
git init
git add .
git commit -m "mensaje"
git push
```

---

###  Ramas (branch)

```bash
git checkout -b rama
```

Permiten trabajar sin afectar la rama principal.

---

###  Merge

```bash
git merge rama
```

Permite unir cambios entre ramas.

---

###  Conflictos

Ocurren cuando dos ramas modifican la misma línea.

Git muestra:

```text
<<<<<<< HEAD
versión actual
=======
versión nueva
>>>>>>> rama
```

###  Resolución:

* Elegir una versión o combinarlas
* Eliminar los símbolos
* Confirmar con commit

```bash
git add .
git commit -m "Conflicto resuelto"
```

---

###  GitHub

Repositorio remoto para almacenar proyectos:

```bash
git remote add origin URL
git push -u origin master
```

---

###  Conclusión

Git es fundamental para el trabajo en equipo y control de código.

---

##  3. Docker (Contenedores)

###  ¿Qué es?

Docker permite ejecutar aplicaciones en contenedores aislados.

---

###  Ejemplo realizado

```bash
docker run -d -p 8080:80 nginx
```

###  Explicación:

* `docker run` → ejecutar contenedor
* `-d` → segundo plano
* `-p 8080:80` → mapeo de puertos
* `nginx` → servidor web

---

###  Acceso

```
http://localhost:8080
```

---

###  Conclusión

Docker facilita despliegues rápidos y consistentes.

---

##  4. Terraform (Infraestructura como código)

###  ¿Qué es?

Terraform permite crear infraestructura mediante código.

---

###  Archivo principal

```
main.tf
```

---

###  Comandos utilizados

```bash
terraform init
terraform plan
terraform apply
```

###  Función:

* `init` → inicializar entorno
* `plan` → previsualizar cambios
* `apply` → ejecutar configuración

---

###  Conclusión

Terraform automatiza la infraestructura y evita configuraciones manuales.

---

##  5. Azure (Cloud)

###  ¿Qué es?

Azure es la plataforma cloud de Microsoft.

---

###  Uso previsto

* Máquinas virtuales
* Redes
* Servicios web
* Monitorización

---

###  Estado actual

Aún en aprendizaje, se utilizará junto con Terraform.

---

###  Conclusión

Azure permite desplegar infraestructura real en la nube.

---

##  Conclusión general

Stack DevOps trabajado:

```
Linux → base del sistema
Git → control de versiones
Docker → ejecución de aplicaciones
Terraform → automatización
Azure → infraestructura cloud
```

---

##  Próximos pasos

* Integración con GitHub (flujo profesional)
* Uso de ramas en equipo
* Automatización con Terraform en Azure
* Monitorización y logs

