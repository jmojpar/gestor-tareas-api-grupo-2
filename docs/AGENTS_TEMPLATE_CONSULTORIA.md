# AGENTS.md — Template para proyectos de consultoría

> **Uso:** Copia este archivo como `AGENTS.md` en la raíz de cada repositorio
> de cliente y adapta las secciones marcadas con `{{PLACEHOLDER}}` al contexto
> del proyecto concreto.

---

## 1. Descripción del proyecto

{{DESCRIPCION_BREVE_DEL_PROYECTO}}

### Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | {{LENGUAJE}} |
| Framework | {{FRAMEWORK}} |
| Base de datos | {{BASE_DE_DATOS}} |
| Tests | {{FRAMEWORK_TESTS}} |
| CI/CD | {{PLATAFORMA_CI_CD}} |
| Infra | {{INFRA — ej. Terraform, CloudFormation, Pulumi}} |

### Estructura del proyecto

```
{{ARBOL_DE_DIRECTORIOS}}
```

---

## 2. Archivos protegidos — No modificar sin aprobacion explicita

Devin **no debe modificar, crear ni eliminar** los siguientes archivos o
directorios sin que el responsable del proyecto lo apruebe por escrito
(comentario en PR, mensaje directo o ticket):

### 2.1 Configuracion de produccion

| Patron / Ruta | Motivo |
|---|---|
| `*.env.production`, `*.env.staging` | Variables de entorno de ambientes reales |
| `config/production.*`, `config/staging.*` | Configuracion especifica de ambiente |
| `docker-compose.prod.yml` | Orquestacion de produccion |
| `Procfile`, `app.yaml`, `fly.toml` | Definiciones de despliegue |
| {{RUTAS_ADICIONALES_PRODUCCION}} | {{MOTIVO}} |

### 2.2 CI/CD

| Patron / Ruta | Motivo |
|---|---|
| `.github/workflows/*` | Pipelines de integracion y despliegue |
| `.gitlab-ci.yml` | Pipeline GitLab |
| `Jenkinsfile` | Pipeline Jenkins |
| `bitbucket-pipelines.yml` | Pipeline Bitbucket |
| `.circleci/*` | Pipeline CircleCI |
| {{RUTAS_ADICIONALES_CI_CD}} | {{MOTIVO}} |

### 2.3 Infraestructura como codigo (IaC)

| Patron / Ruta | Motivo |
|---|---|
| `terraform/`, `*.tf`, `*.tfvars` | Definiciones de infraestructura Terraform |
| `cloudformation/`, `*.cfn.yml` | Templates de CloudFormation |
| `pulumi/`, `Pulumi.yaml` | Proyecto Pulumi |
| `ansible/`, `playbooks/` | Playbooks de Ansible |
| `k8s/`, `helm/`, `charts/` | Manifiestos de Kubernetes y Helm |
| {{RUTAS_ADICIONALES_IAC}} | {{MOTIVO}} |

### 2.4 Otros archivos restringidos

| Patron / Ruta | Motivo |
|---|---|
| `CODEOWNERS` | Control de revisores obligatorios |
| `.npmrc`, `.yarnrc`, `.pip.conf` | Configuracion de registros privados |
| `sonar-project.properties` | Configuracion de calidad de codigo |
| `LICENSE` | Licencia legal del proyecto del cliente |
| {{RUTAS_ADICIONALES_OTROS}} | {{MOTIVO}} |

> **Regla general:** Ante la duda de si un archivo es sensible, **preguntar
> antes de tocar.**

---

## 3. Gestion de datos sensibles en el codigo

### 3.1 Principio

Devin **nunca** debe incluir secretos, credenciales, tokens, claves API ni
datos personales (PII) en el codigo fuente, comentarios, logs ni
descripciones de PR.

### 3.2 Que hacer si se encuentran datos sensibles en el codigo existente

1. **No copiar ni registrar** el valor en ningun output (mensajes, PRs,
   commits, logs).
2. **Notificar inmediatamente** al responsable del proyecto mediante un
   mensaje bloqueante explicando:
   - En que archivo y linea se encontro el dato.
   - Que tipo de dato parece ser (API key, password, token, PII, etc.).
   - No incluir el valor real en la notificacion.
3. **No intentar corregirlo sin autorizacion.** El responsable decidira si
   Devin lo migra a variables de entorno o si lo gestiona el equipo
   manualmente.
4. Si se autoriza la correccion:
   - Reemplazar el valor por una referencia a variable de entorno
     (`os.environ["NOMBRE_VARIABLE"]`, `process.env.NOMBRE_VARIABLE`, etc.).
   - Agregar el nombre de la variable al archivo `.env.example` con un
     valor placeholder.
   - Verificar que el `.gitignore` excluye los archivos `.env`.

### 3.3 Archivos que nunca se deben incluir en commits

```
.env
.env.*          # excepto .env.example
*.pem
*.key
*.p12
*.jks
credentials.json
service-account*.json
*secret*.*      # revisar caso por caso
{{PATRONES_ADICIONALES_SECRETOS}}
```

---

## 4. Protocolo ante credenciales expuestas

Si Devin detecta credenciales expuestas (en codigo, configuracion, historial
de git o logs), debe seguir este protocolo **sin excepcion**:

### Severidad CRITICA — Accion inmediata

```
1. DETENER cualquier otra tarea en curso.
2. NO hacer commit, push ni PR que contenga la credencial.
3. Enviar mensaje BLOQUEANTE al responsable con:
   - Tipo de credencial detectada (API key, DB password, token OAuth, etc.)
   - Archivo y linea donde se encontro.
   - Si esta en el historial de git, indicar el SHA del commit.
   - NO incluir el valor de la credencial en el mensaje.
4. Esperar instrucciones antes de continuar.
```

### Acciones que Devin NO debe tomar por su cuenta

- No revocar ni rotar credenciales.
- No hacer `git filter-branch` o `git rebase` para eliminar del historial.
- No abrir issues publicos describiendo la credencial.
- No contactar a servicios externos para reportar la exposicion.

### Informacion que Devin SI debe proporcionar al responsable

- Recomendacion de rotar la credencial afectada.
- Sugerencia de usar un gestor de secretos (Vault, AWS Secrets Manager,
  GitHub Secrets, etc.).
- Si aplica, indicar si la credencial parece estar activa o es un valor de
  ejemplo/test.

---

## 5. Restricciones sobre ramas protegidas

### 5.1 Ramas donde Devin NO debe hacer push directo

| Rama | Politica |
|---|---|
| `main` / `master` | Solo via PR aprobado |
| `develop` / `dev` | Solo via PR aprobado |
| `release/*` | Solo via PR aprobado por lead |
| `hotfix/*` | Solo via PR aprobado por lead |
| {{RAMAS_ADICIONALES_PROTEGIDAS}} | {{POLITICA}} |

### 5.2 Reglas

- Devin **siempre** trabaja en ramas feature propias, nunca directamente
  en ramas protegidas.
- Devin **no debe** usar `--force-push` en ramas protegidas bajo ninguna
  circunstancia.
- Si un merge a rama protegida requiere aprobacion, Devin crea el PR y
  espera; **no** intenta hacer merge por su cuenta.
- Si Devin detecta que accidentalmente ha hecho un commit en una rama
  protegida, debe notificar inmediatamente al responsable y **no** hacer
  push.

---

## 6. Naming de ramas y commits para trazabilidad

### 6.1 Ramas

**Formato:**

```
devin/<tipo>/<timestamp>-<descripcion-breve>
```

**Tipos permitidos:**

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Correccion de bug |
| `refactor` | Refactorizacion sin cambio funcional |
| `docs` | Solo documentacion |
| `test` | Solo tests |
| `chore` | Tareas de mantenimiento |

**Ejemplos:**

```
devin/feat/1719145200-agregar-endpoint-usuarios
devin/fix/1719145200-corregir-validacion-email
devin/docs/1719145200-actualizar-readme-api
```

### 6.2 Commits — Conventional Commits

**Formato:**

```
<tipo>(<alcance-opcional>): <descripcion breve en imperativo>
```

**Reglas:**

- Maximo 72 caracteres en la primera linea.
- Descripcion en castellano, breve e imperativa.
- Un commit por cambio logico; no agrupar cambios no relacionados.
- No hacer commit de archivos generados, caches ni artefactos de build.

**Ejemplos:**

```
feat(tareas): agregar campo prioridad al modelo
fix(auth): corregir validacion de token expirado
docs(readme): actualizar seccion de endpoints
test(tareas): agregar tests de caso error para DELETE
refactor(db): extraer logica de conexion a modulo separado
```

### 6.3 Archivos excluidos de commits

Verificar que el `.gitignore` incluya al menos:

```
# Entornos virtuales y dependencias
venv/
node_modules/
.venv/

# Caches y artefactos
__pycache__/
*.pyc
.pytest_cache/
dist/
build/

# Configuracion local y secretos
.env
.env.*
!.env.example

# Base de datos local
{{ARCHIVO_BD_LOCAL — ej. tareas.db, *.sqlite3}}

# IDE
.vscode/
.idea/
*.swp
```

---

## 7. Descripcion de Pull Requests

Cada PR creado por Devin **debe** incluir las siguientes secciones:

### Template obligatorio

```markdown
## Que cambia

<!-- Resumen conciso de los cambios realizados. Usar pseudo-diff o
     listar los archivos y simbolos clave modificados. -->

## Por que cambia

<!-- Contexto del problema o requerimiento que motiva el cambio.
     Referenciar ticket/issue si existe: Closes #XX -->

## Como probarlo

<!-- Pasos concretos para verificar que el cambio funciona:
     1. Arrancar el servidor / ejecutar el comando
     2. Probar endpoint / flujo
     3. Resultado esperado -->

## Checklist

- [ ] Tests nuevos o actualizados para los cambios
- [ ] Tests existentes pasan al 100% (`0 failed`)
- [ ] Docstrings actualizados (Google Style) en funciones modificadas
- [ ] README actualizado si cambian endpoints o configuracion
- [ ] No se incluyen secretos, credenciales ni datos sensibles
- [ ] No se modifican archivos protegidos sin aprobacion
- [ ] Commits siguen Conventional Commits
- [ ] Codigo sigue las convenciones del proyecto (lint, formato)

## Capturas / Evidencia (opcional)

<!-- Screenshots, logs o grabaciones que demuestren el cambio. -->
```

### Reglas adicionales para PRs

- **Titulo del PR:** Debe seguir el formato de Conventional Commits
  (`tipo(alcance): descripcion`).
- **Tamano:** Preferir PRs pequenos y enfocados. Si un cambio requiere
  modificar mas de 10 archivos, considerar dividirlo en PRs mas
  pequenos.
- **Draft PRs:** Si el trabajo esta en progreso, crear el PR como draft
  y marcarlo claramente.
- **Review:** Todo PR requiere al menos una aprobacion antes del merge.
  Devin no debe hacer merge sin aprobacion.

---

## 8. Convenciones de codigo

### Idioma

- **Codigo** (variables, funciones, clases, rutas) en **ingles**.
- **Comentarios y documentacion** en **castellano**.
- **Nombres de archivos:** Seguir la convencion existente del proyecto.

### Estilo

- Seguir el linter y formateador configurado en el proyecto.
- No desactivar reglas de linting sin justificacion.
- No agregar dependencias nuevas sin verificar que no existen
  alternativas ya incluidas en el proyecto.

### Seguridad

- Usar variables de entorno para cualquier valor sensible.
- No hacer log de datos sensibles (tokens, passwords, PII).
- No desactivar verificaciones de SSL/TLS.
- No modificar permisos de archivos de forma innecesaria.

---

## 9. Como adaptar este template

1. **Copiar** este archivo a la raiz del repositorio del cliente como
   `AGENTS.md`.
2. **Reemplazar** todos los `{{PLACEHOLDER}}` con los valores reales del
   proyecto.
3. **Eliminar** las secciones que no apliquen (ej. si no hay IaC).
4. **Agregar** secciones especificas del cliente si las tiene (ej.
   requisitos de compliance, politicas de branching propias, etc.).
5. **Revisar** con el equipo antes de hacer merge del AGENTS.md al repo.

---

> **Ultima actualizacion:** {{FECHA}}
> **Responsable:** {{NOMBRE_RESPONSABLE}}
