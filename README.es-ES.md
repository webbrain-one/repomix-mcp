# Repomix-MCP

[![Go Version](https://img.shields.io/badge/go-1.24-blue.svg)](https://golang.org/doc/go1.24)
[![Coverage](https://img.shields.io/badge/Coverage-0%25-red.svg)](coverage.html)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v2.1.1-blue.svg)](https://github.com/1mm0rt41PC/repomix-mcp/releases)
[![Windows](https://img.shields.io/badge/Windows-Compatible-success.svg)](https://github.com/1mm0rt41PC/repomix-mcp)
[![Linux](https://img.shields.io/badge/Linux-Compatible-success.svg)](https://github.com/1mm0rt41PC/repomix-mcp)

Un servidor MCP y de indexación de repositorios compatible con Context7 para repositorios privados internos. Esta aplicación proporciona la misma funcionalidad que Context7 pero para sus propios repositorios privados, utilizando repomix como el indexador CLI y sirviendo el contenido a través de un servidor MCP (Model Context Protocol).

## Descripción General

Repomix-MCP cierra la brecha entre sus repositorios privados y las herramientas de IA al proporcionar:

- **Indexación de Repositorios**: Indexación automatizada de repositorios locales y remotos utilizando repomix.
- **Compatibilidad con Context7**: Reemplazo directo de Context7 con las mismas herramientas MCP.
- **Caché Eficiente**: Caché basada en BadgerDB para una recuperación rápida de contenido.
- **Soporte de Autenticación**: Claves SSH y tokens para el acceso a repositorios privados.
- **Capacidades de Búsqueda**: Búsqueda semántica en el contenido indexado del repositorio.
- **Configuración Sencilla**: Configuración basada en JSON con valores predeterminados sensatos.

## Características

- 🔄 **Gestión Automática de Repositorios**: Clonar, actualizar y rastrear cambios en los repositorios.
- 🔍 **Búsqueda Inteligente**: Búsqueda basada en contenido con puntuación de relevancia y filtrado.
- 📝 **Procesamiento de Contenido Optimizado**: Utiliza repomix con compresión, eliminación de comentarios y eliminación de líneas vacías para una salida más limpia.
- 🛡️ **Autenticación Segura**: Soporte para claves SSH y tokens de acceso.
- ⚡ **Caché Rápido**: Almacenamiento BadgerDB para una recuperación rápida de contenido.
- 🔌 **Integración MCP**: Protocolo de Contexto de Modelo estándar para compatibilidad con herramientas de IA.
- 📱 **Cliente MCP Independiente**: Cliente de línea de comandos integrado para pruebas e interacción.
- 🎨 **Salida JSON Coloreada**: Resaltado de sintaxis para mejorar la legibilidad.
- 🧠 **Auto-Contenido Inteligente**: Inclusión automática de documentación para resoluciones de coincidencia única.
- 📊 **Registro Exhaustivo**: Registro detallado y reporte de errores.
- 🔧 **Configuración Flexible**: Soporte para múltiples tipos de repositorios y reglas de indexación.
- 🎯 **Análisis Inteligente de Go**: Análisis avanzado de AST de Go con filtrado de exportación configurable (`includeNonExported`).

## Instalación

### Prerrequisitos

- Go 1.24 o posterior
- [Repomix CLI](https://github.com/yamadashy/repomix) instalado y disponible en el PATH
- Git (para operaciones de repositorio)

### Construcción desde el Código Fuente

```bash
git clone <repository-url>
cd repomix-mcp
go mod download
go build -o repomix-mcp ./cmd/repomix-mcp
```

### Instalación de Binario

Descargue el binario más reciente desde la [página de lanzamientos](https://github.com/user/repomix-mcp/releases).

## Inicio Rápido

### 1. Crear Configuración

Genere un archivo de configuración de ejemplo:

```bash
./repomix-mcp config example config.json
```

Edite la configuración para añadir sus repositorios:

```json
{
  "repositories": {
    "my-repo": {
      "type": "remote",
      "url": "git@github.com:org/private-repo.git",
      "auth": {
        "type": "ssh",
        "keyPath": "~/.ssh/id_rsa"
      },
      "indexing": {
        "enabled": true,
        "excludePatterns": ["*.log", "node_modules"],
        "includePatterns": ["*.go", "*.md", "*.json"],
        "includeNonExported": false
      }
    }
  },
  "cache": {
    "path": "~/.repomix-mcp",
    "maxSize": "1GB",
    "ttl": "24h"
  },
  "server": {
    "port": 8080,
    "host": "localhost",
    "logLevel": "info"
  }
}
```

### 2. Validar Instalación

Verifique su configuración y dependencias:

```bash
./repomix-mcp validate -c config.json
```

### 3. Indexar Repositorios

Indexe todos los repositorios configurados:

```bash
./repomix-mcp index -c config.json
```

O indexe un repositorio específico:

```bash
./repomix-mcp index my-repo -c config.json
```

### 4. Iniciar Servidor MCP

Inicie el servidor para proporcionar contenido a las herramientas de IA:

```bash
./repomix-mcp serve -c config.json
```

El servidor estará disponible en `http://localhost:8080/mcp` (o su host/puerto configurado).

## Configuración

### Tipos de Repositorio

#### Repositorio Local
```json
{
  "type": "local",
  "path": "/path/to/local/repo",
  "auth": {"type": "none"}
}
```

#### Repositorio Local con Patrón Glob
```json
{
  "type": "local",
  "path": "C:\\Projects\\*",
  "auth": {"type": "none"}
}
```

**Soporte de Patrones Glob**: Los repositorios locales admiten patrones glob para descubrir e indexar automáticamente múltiples directorios. Cuando se usa un patrón glob como `C:\Projects\*`, la aplicación irá a:

1. Expandir el patrón para encontrar todos los directorios coincidentes.
2. Crear entradas de repositorio separadas para cada directorio descubierto.
3. Indexar cada directorio individualmente con llamadas separadas a repomix.
4. Generar alias únicos basados en los nombres de los directorios.

**Nota**: Los directorios no necesitan ser repositorios git. La aplicación puede indexar cualquier directorio que contenga código, ya sea un repositorio git, una carpeta con múltiples proyectos o simplemente una colección de archivos fuente.

**Patrones Glob Soportados**:
- `*` - Coincide con cualquier secuencia de caracteres (excepto separadores de ruta).
- `?` - Coincide con cualquier carácter único.
- `[]` - Clases de caracteres (ej. `[abc]` coincide con a, b o c).
- `**` - Coincidencia recursiva de directorios.
- `{}` - Alternativas (ej. `{a,b}` coincide con a o b).

**Ejemplos**:
- `C:\Projects\*` - Todos los subdirectorios directos en C:\Projects.
- `~/workspaces/*/*` - Todos los subdirectorios a dos niveles de profundidad en workspaces.
- `C:\Code\{web,api}\*` - Todos los subdirectorios en las carpetas web o api.
- `/home/user/repos/**` - Todos los directorios recursivamente bajo repos.

#### Repositorio Remoto con SSH
```json
{
  "type": "remote",
  "url": "git@github.com:org/repo.git",
  "auth": {
    "type": "ssh",
    "keyPath": "~/.ssh/id_rsa"
  }
}
```

#### Repositorio Remoto con Token
```json
{
  "type": "remote",
  "url": "https://github.com/org/repo.git",
  "auth": {
    "type": "token",
    "token": "your-access-token",
    "username": "your-username"
  }
}
```

### Configuración de Indexación

Controle qué se indexa:

```json
{
  "indexing": {
    "enabled": true,
    "excludePatterns": [
      "*.log", "node_modules", ".git",
      "vendor", "target", "build"
    ],
    "includePatterns": [
      "*.go", "*.js", "*.py", "*.md",
      "*.json", "*.yaml"
    ],
    "maxFileSize": "1MB",
    "includeNonExported": false
  }
}
```

### Configuración de Módulos Go

Configure la recuperación de documentación de módulos Go y el comportamiento de fallback:

```json
{
  "goModule": {
    "enabled": true,
    "tempDirBase": "/tmp/repomix-mcp-gomod",
    "cacheTimeout": "24h",
    "commandTimeout": "30s",
    "maxRetries": 3,
    "maxConcurrent": 5
  }
}
```

#### Opciones de Módulos Go

**`enabled`** (booleano, predeterminado: `true`):
- Habilita el fallback de módulos Go para librerías no encontradas en los repositorios configurados.
- Cuando está habilitado, el sistema puede descargar y documentar automáticamente módulos Go desde internet.
- Útil para resolver dependencias externas de Go y documentación de la librería estándar.

**`tempDirBase`** (string, predeterminado: `/tmp/repomix-mcp-gomod`):
- Directorio base para las descargas temporales de módulos Go.
- El sistema crea subdirectorios aquí para cada módulo Go procesado.
- Debe tener permisos de escritura y espacio en disco suficiente.

**`cacheTimeout`** (string, predeterminado: `24h`):
- Tiempo que se guarda en caché la documentación del módulo Go antes de volver a descargarla.
- Formatos válidos: "1h", "24h", "7d", etc.
- Tiempos más largos reducen el uso de red pero pueden perder actualizaciones.

**`commandTimeout`** (string, predeterminado: `30s`):
- Tiempo de espera para comandos individuales de Go (go mod download, go list, etc.).
- Evita que las operaciones se queden colgadas en redes lentas o módulos grandes.
- Formatos válidos: "10s", "1m", "5m", etc.

**`maxRetries`** (entero, predeterminado: `3`):
- Número máximo de intentos de reintento para operaciones de Go fallidas.
- Ayuda a manejar problemas transitorios de red o indisponibilidad temporal de módulos.
- Establezca en 0 para desactivar los reintentos.

**`maxConcurrent`** (entero, predeterminado: `5`):
- Número máximo de operaciones concurrentes de módulos Go.
- Limita el uso de recursos al procesar múltiples módulos simultáneamente.
- Equilibrio entre rendimiento y consumo de recursos del sistema.

#### Ejemplos de Configuración

**Configuración Conservadora (más lenta pero más fiable):**
```json
{
  "goModule": {
    "enabled": true,
    "tempDirBase": "~/.repomix-mcp/gomod",
    "cacheTimeout": "72h",
    "commandTimeout": "60s",
    "maxRetries": 5,
    "maxConcurrent": 2
  }
}
```

**Configuración Optimizada para Rendimiento:**
```json
{
  "goModule": {
    "enabled": true,
    "tempDirBase": "/tmp/repomix-gomod",
    "cacheTimeout": "12h",
    "commandTimeout": "15s",
    "maxRetries": 2,
    "maxConcurrent": 10
  }
}
```

**Desactivar Fallback de Módulos Go:**
```json
{
  "goModule": {
    "enabled": false
  }
}
```

#### Cómo Funciona el Fallback de Módulos Go

Cuando se solicita una librería a través de las herramientas `resolve-library-id` o `get-library-docs`:

1. **Búsqueda Local**: Primero busca en los repositorios configurados librerías coincidentes.
2. **Detección de Módulo Go**: Si no hay coincidencia local, verifica si la consulta parece una ruta de módulo Go.
3. **Resolución de Módulo**: Descarga y procesa el módulo Go usando `go mod download`.
4. **Generación de Documentación**: Ejecuta repomix en el módulo descargado para generar la documentación.
5. **Caché**: Almacena el resultado en caché para solicitudes futuras.

**Ejemplos de Rutas de Módulos Go:**
- `github.com/sirupsen/logrus`
- `golang.org/x/crypto/ssh`
- `google.golang.org/grpc`
- `github.com/gin-gonic/gin`

#### Consideraciones de Seguridad

**Importante**: El fallback de módulos Go descarga código de internet. Considere estas implicaciones de seguridad:

- **Acceso a la Red**: El servidor necesita acceso a internet para descargar módulos.
- **Uso de Disco**: Los módulos descargados consumen espacio en disco en `tempDirBase`.
- **Ejecución**: Los comandos de Go se ejecutan en el servidor (go mod download, go list).
- **Confianza**: Descargue módulos únicamente de fuentes confiables.

**Prácticas de Seguridad Recomendadas:**
- Use un directorio temporal dedicado con los permisos apropiados.
- Supervise el uso de disco en el directorio temporal.
- Considere ejecutarlo en un entorno sandbox.
- Limpie regularmente los archivos temporales antiguos.
- Use tiempos de caché cortos para módulos actualizados frecuentemente.

### Configuración de Caché

Configure la caché de BadgerDB:

```json
{
  "cache": {
    "path": "~/.repomix-mcp",
    "maxSize": "1GB",
    "ttl": "24h"
  }
}
```

### Configuración del Servidor

Configure el servidor MCP:

```json
{
  "server": {
    "port": 8080,
    "host": "localhost",
    "logLevel": "info"
  }
}
```

## Integración del Servidor MCP

El servidor implementa un servidor Model Context Protocol (MCP) JSON-RPC 2.0 totalmente compatible siguiendo la especificación oficial de MCP.

### Endpoint de MCP

**Endpoint Principal**: `http://localhost:8080/mcp`

Este endpoint implementa el protocolo oficial MCP JSON-RPC 2.0 con inicialización, descubrimiento de herramientas y ejecución de herramientas adecuadas.

### Configuración para Clientes de IA

Añada esto a su configuración de MCP:

```json
{
  "mcpServers": {
    "repomix-mcp": {
      "type": "streamable-http",
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

### Flujo del Protocolo MCP

#### 1. Inicializar
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {},
    "clientInfo": {"name": "client", "version": "1.0"}
  }
}
```

#### 2. Listar Herramientas
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

#### 3. Llamar Herramientas
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "resolve-library-id",
    "arguments": {
      "libraryName": "authentication"
    }
  }
}
```

### Herramientas Disponibles

#### resolve-library-id (Mejorada)

**Herramienta Mejorada**: Resuelve el nombre de una librería general en un ID de repositorio. **Nuevo**: Si se encuentra exactamente una coincidencia, incluye automáticamente el contenido completo de la documentación (solo datos públicos/exportados).

**Comportamiento Inteligente:**
- **Múltiples coincidencias**: Devuelve una lista numerada de IDs de repositorio.
- **Una sola coincidencia**: Devuelve el ID del repositorio + el contenido completo de la documentación.
- **Sin coincidencias**: Devuelve un mensaje de error.

**Esquema de Entrada:**
```json
{
  "type": "object",
  "properties": {
    "libraryName": {
      "type": "string",
      "description": "El nombre de la librería a buscar"
    },
    "tokens": {
      "type": "number",
      "description": "Número máximo de tokens a devolver para el contenido auto-incluido (solo aplica cuando se encuentra exactamente una coincidencia)",
      "default": 10000
    }
  },
  "required": ["libraryName"]
}
```

**Ejemplo de Respuesta (Múltiples Coincidencias):**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Multiple repositories found for 'auth':\n\n1. auth-service\n2. auth-lib\n3. oauth-gateway\n\nUse get-library-docs with one of these IDs to retrieve documentation."
      }
    ],
    "isError": false
  }
}
```

**Ejemplo de Respuesta (Coincidencia Única con Auto-Contenido):**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Repository ID: auth-service\n\n# Repository: auth-service\n\n**Path:** /path/to/auth\n**Last Updated:** 2024-01-31 14:35:00\n\n## File: README.md\n\n# Authentication Service\n\nThis service handles JWT authentication...\n\n## File: main.go\n\npackage main\n\nimport (\n    \"github.com/gin-gonic/gin\"\n)\n\n// StartServer initializes the HTTP server\nfunc StartServer() {\n    // Implementation details...\n}\n\n[Full documentation content continues...]"
      }
    ],
    "isError": false
  }
}
```

#### get-library-docs

Obtiene la documentación de un repositorio utilizando su ID.

**Esquema de Entrada:**
```json
{
  "type": "object",
  "properties": {
    "library-id": {
      "type": "string",
      "description": "ID del repositorio obtenido de resolve-library-id"
    },
    "topic": {
      "type": "string",
      "description": "Centra la documentación en un tema específico"
    },
    "tokens": {
      "type": "number",
      "description": "Número máximo de tokens a devolver",
      "default": 10000
    },
    "includeNonExported": {
      "type": "boolean",
      "description": "Incluye constructos no exportados en proyectos Go (predeterminado: false)",
      "default": false
    }
  },
  "required": ["library-id"]
}
```

**Nueva Función: includeNonExported**

El parámetro `includeNonExported` controla el nivel de detalle en la documentación de proyectos Go:

- **`false` (predeterminado)**: Solo se incluyen los constructos exportados (públicos).
  - Funciones, tipos, variables y constantes que comienzan con letras mayúsculas.
  - Proporciona una documentación de API limpia centrada en las interfaces públicas.
  - Procesamiento más rápido y salida más pequeña.

- **`true`**: Se incluyen todos los constructos (tanto exportados como no exportados).
  - Análisis completo de la base de código, incluyendo implementaciones internas.
  - Útil para revisiones de código, análisis de arquitectura y refactorización.
  - Más exhaustivo pero con una salida más grande.

**Ejemplos de Uso:**

```json
// Documentación de API (solo interfaz pública)
{
  "name": "get-library-docs",
  "arguments": {
    "library-id": "gomod:github.com/sirupsen/logrus",
    "includeNonExported": false,
    "tokens": 8000
  }
}

// Análisis completo de código (todos los constructos)
{
  "name": "get-library-docs",
  "arguments": {
    "library-id": "my-go-project",
    "includeNonExported": true,
    "tokens": 15000
  }
}
```

**Ejemplo de Respuesta:**
```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "# Repository: auth-service\n\n**Path:** /path/to/auth\n\n## File: README.md\n\n..."
      }
    ],
    "isError": false
  }
}
```

### Cumplimiento del Protocolo

- ✅ **JSON-RPC 2.0**: Cumplimiento total con la especificación JSON-RPC 2.0.
- ✅ **MCP 2024-11-05**: Compatible con VS Code y clientes MCP actuales.
- ✅ **Descubrimiento de Herramientas**: Implementación correcta de `tools/list`.
- ✅ **Ejecución de Herramientas**: Implementación compatible de `tools/call`.
- ✅ **Manejo de Errores**: Respuestas de error estándar de JSON-RPC.
- ✅ **Soporte CORS**: Cabeceras de origen cruzado para clientes web.

### Verificación de Salud (Health Check)

**Endpoint**: `GET /health`

Devuelve el estado del servidor e información de capacidades.

## Cliente MCP

Repomix-MCP incluye un **cliente MCP independiente** integrado para pruebas, depuración e interacción directa con servidores MCP. El cliente proporciona una interfaz de línea de comandos completa con salida JSON coloreada y funciones inteligentes.

### Características Clave

- 🎨 **Salida JSON Coloreada**: Resaltado de sintaxis con colores ANSI personalizados (sin dependencias externas).
- 📱 **Operación Independiente**: No requiere archivo de configuración ni BadgerDB; es completamente autónomo.
- 🔗 **Soporte HTTP/HTTPS**: Conéctese a cualquier servidor compatible con MCP.
- 🛠️ **Descubrimiento de Herramientas**: Liste las herramientas disponibles con esquemas detallados.
- ⚡ **Ejecución de Herramientas**: Ejecute herramientas con un análisis flexible de argumentos.
- 📊 **Múltiples Formatos de Salida**: Salidas en JSON, tabla y texto plano.
- 🔍 **Depuración Detallada**: Información detallada de conexión y ejecución.

### Uso del Cliente

#### Comandos Básicos

```bash
# Listar herramientas disponibles desde un servidor local
./repomix-mcp client --mcp-srv 127.0.0.1:8080 --mcp-list

# Listar herramientas desde un servidor HTTPS remoto
./repomix-mcp client --mcp-srv https://server.com:443 --mcp-list --verbose

# Ejecutar una herramienta con argumentos
./repomix-mcp client --mcp-use resolve-library-id --mcp-args="libraryName=golang"

# Ejecutar con límite de tokens personalizado (nueva función)
./repomix-mcp client --mcp-use resolve-library-id --mcp-args="libraryName=gin,tokens=15000"

# Múltiples argumentos
./repomix-mcp client --mcp-use get-library-docs --mcp-args="library-id=my-repo,tokens=5000,topic=authentication"
```

#### Herramienta resolve-library-id Mejorada

La herramienta `resolve-library-id` ahora incluye **inclusión inteligente de auto-contenido**:

- **Múltiples coincidencias**: Devuelve una lista numerada de IDs de repositorio.
- **Una sola coincidencia**: Incluye automáticamente el contenido completo de la documentación (solo público/exportado).
- **Tokens configurables**: Controle el tamaño del contenido con el parámetro `tokens`.
- **Enfoque público/exportado**: Documentación limpia y centrada en la API.

```bash
# Resolución inteligente con auto-contenido
./repomix-mcp client --mcp-use resolve-library-id --mcp-args="libraryName=myapi,tokens=12000"

# Si solo un repositorio coincide con "myapi", obtendrá:
# Repository ID: myapi-v2
#
# # Repository: myapi-v2
# **Path:** /path/to/myapi
# **Last Updated:** 2024-01-31 14:35:00
#
# ## File: README.md
# [Full documentation content here...]
```

#### Formatos de Salida

```bash
# JSON coloreado (predeterminado)
./repomix-mcp client --mcp-list --format json

# Tabla legible para humanos
./repomix-mcp client --mcp-list --format table

# Salida de texto plano
./repomix-mcp client --mcp-list --format raw
```

#### Modo Verbose (Detallado)

```bash
# Información de depuración detallada
./repomix-mcp client --mcp-list --verbose

# La salida incluye:
# MCP CLIENT CONNECTION:
# ------------------------------
# Server: 127.0.0.1:8080
# Status: CONNECTED
#
# [Detailed request/response information]
```

### Configuración del Cliente

El cliente acepta las siguientes banderas de línea de comandos:

| Bandera | Descripción | Predeterminado |
|------|-------------|---------|
| `--mcp-srv` | Dirección del servidor MCP | `127.0.0.1:8080` |
| `--mcp-list` | Listar herramientas disponibles | `false` |
| `--mcp-use` | Nombre de la herramienta a ejecutar | `""` |
| `--mcp-args` | Argumentos de la herramienta (clave=valor,clave2=valor2) | `""` |
| `--format` | Formato de salida (json, table, raw) | `json` |
| `--verbose` | Mostrar información detallada | `false` |

### Resaltado de Sintaxis JSON

El cliente cuenta con **resaltado de sintaxis JSON integrado** sin dependencias externas:

- 🟣 **Morado**: Claves de propiedad (`"name":`)
- 🔷 **Cian**: Valores de cadena (`"resolve-library-id"`)
- 🔵 **Azul**: Números (`4`, `10000`)
- 🟢 **Verde**: Valores `true`
- 🔴 **Rojo**: Valores `false`
- 🟣 **Morado**: Valores `null`
- 🟡 **Amarillo**: Caracteres estructurales `{}`
- ⚪ **Blanco**: Puntuación `:,`

### Flujo de Pruebas del Servidor

Use el cliente para probar su servidor MCP:

```bash
# 1. Inicie su servidor
./repomix-mcp serve -c config.json &

# 2. Pruebe la conexión y liste las herramientas
./repomix-mcp client --mcp-list --verbose

# 3. Pruebe la resolución de herramientas
./repomix-mcp client --mcp-use resolve-library-id --mcp-args="libraryName=test"

# 4. Pruebe la recuperación de documentación
./repomix-mcp client --mcp-use get-library-docs --mcp-args="library-id=your-repo,includeNonExported=true"

# 5. Pruebe con diferentes formatos de salida
./repomix-mcp client --mcp-list --format table
```

### Ejemplos de Uso Avanzado

```bash
# Probar fallback de módulos Go
./repomix-mcp client --mcp-use resolve-library-id --mcp-args="libraryName=github.com/gin-gonic/gin"

# Obtener documentación detallada con constructos no exportados
./repomix-mcp client --mcp-use get-library-docs --mcp-args="library-id=gomod:github.com/sirupsen/logrus,includeNonExported=true,tokens=20000"

# Centrarse en un tema específico
./repomix-mcp client --mcp-use get-library-docs --mcp-args="library-id=my-auth-service,topic=jwt,tokens=8000"

# Probar contra un servidor remoto
./repomix-mcp client --mcp-srv https://api.company.com:9443 --mcp-list --verbose
```

### Solución de Problemas del Cliente

**Conexión Rechazada**:
```bash
# Verifique si el servidor se está ejecutando
curl http://127.0.0.1:8080/health

# Intente con un puerto diferente
./repomix-mcp client --mcp-srv 127.0.0.1:9080 --mcp-list
```

**Problemas de Color**:
```bash
# Si los colores no se muestran correctamente, use el formato raw
./repomix-mcp client --mcp-list --format raw

# O redirija a un archivo para evitar los códigos de color
./repomix-mcp client --mcp-list > output.json
```

**Errores de Autenticación**:
```bash
# Pruebe con el modo verbose para obtener información detallada del error
./repomix-mcp client --mcp-list --verbose
```

## Ejemplos de Uso

### Integración con Herramientas de IA

Use con herramientas de IA que soporten MCP:

```bash
# Con Claude Desktop u otras herramientas compatibles con MCP
# Añada esto a su configuración de MCP:
{
  "servers": {
    "repomix-mcp": {
      "command": "curl",
      "args": [
        "-X", "POST",
        "http://localhost:8080/mcp/resolve-library-id",
        "-H", "Content-Type: application/json",
        "-d", "{\"tool\":\"resolve-library-id\",\"parameters\":{\"libraryName\":\"$LIBRARY\"}}"
      ]
    }
  }
}
```

### Uso de Línea de Comandos

```bash
# Validar configuración
./repomix-mcp validate

# Indexar repositorio específico (expandirá globs automáticamente)
./repomix-mcp index my-api-service

# Indexar todos los repositorios (expande todos los patrones glob)
./repomix-mcp index

# Iniciar servidor en segundo plano
./repomix-mcp serve &

# Generar nuevo ejemplo de configuración
./repomix-mcp config example new-config.json
```

### Ejemplos de Patrones Glob

Cuando configure un repositorio con un patrón glob como este:

```json
{
  "repositories": {
    "my-projects": {
      "type": "local",
      "path": "C:\\Projects\\*"
    }
  }
}
```

Y su estructura de directorios es:
```
C:\Projects\
├── project-a\
├── project-b\
└── project-c\
```

La aplicación automáticamente:
1. **Descubrirá**: Encontrará todos los directorios coincidentes (`project-a`, `project-b`, `project-c`).
2. **Expandirá**: Creará entradas de repositorio separadas (`my-projects-project-a`, `my-projects-project-b`, `my-projects-project-c`).
3. **Indexará**: Ejecutará repomix por separado en cada directorio.
4. **Almacenará**: Guardará cada repositorio por separado para acceso individual vía herramientas MCP.

**Resultado**: Obtendrá 3 llamadas separadas a repomix y 3 repositorios en caché separados, cada uno optimizado e indexado individualmente.

### Indexación Programada

Configure un trabajo cron para actualizaciones regulares:

```bash
# Actualizar repositorios cada hora
0 * * * * /path/to/repomix-mcp index -c /path/to/config.json
```

## Arquitectura

### Componentes

- **Gestor de Configuración**: Maneja la carga y validación de la configuración JSON.
- **Gestor de Repositorios**: Gestiona operaciones de Git (clonar, pull, autenticación).
- **Indexador**: Se integra con el CLI de repomix para la extracción de contenido.
- **Sistema de Caché**: Almacenamiento basado en BadgerDB para el contenido indexado.
- **Motor de Búsqueda**: Búsqueda de contenido con puntuación de relevancia.
- **Servidor MCP**: Servidor HTTP que proporciona herramientas compatibles con Context7.

### Flujo de Datos

1. **Carga de Configuración**: Análisis y validación de la configuración JSON.
2. **Preparación de Repositorios**: Clonar/actualizar repositorios según la configuración.
3. **Indexación de Contenido**: Ejecución de repomix con argumentos optimizados para extraer y estructurar el contenido.
4. **Almacenamiento en Caché**: Guardar el contenido indexado en BadgerDB para una recuperación rápida.
5. **Servicio MCP**: Proporcionar contenido a través de herramientas MCP estandarizadas.
6. **Búsqueda y Recuperación**: Procesar consultas de búsqueda y devolver resultados clasificados.

### Integración de Repomix

La aplicación utiliza repomix con argumentos optimizados para un mejor consumo por parte de la IA:

- `--compress`: Extracción inteligente de código centrada en las firmas esenciales.
- `--remove-comments`: Elimina comentarios para reducir el ruido y el recuento de tokens.
- `--remove-empty-lines`: Elimina líneas vacías para una salida más limpia.
- `--style xml`: Formato XML estructurado para un análisis fiable.

Esto resulta en una salida significativamente más pequeña y limpia, optimizada para el análisis de IA mientras se preserva la estructura y funcionalidad esencial del código.

## Desarrollo

### Estructura del Proyecto

```
repomix-mcp/
├── cmd/repomix-mcp/     # Punto de entrada principal de la aplicación
├── internal/            # Paquetes internos
│   ├── cache/          # Implementación de caché BadgerDB
│   ├── config/         # Gestión de configuración
│   ├── indexer/        # Integración con el CLI de repomix
│   ├── mcp/            # Implementación del servidor MCP
│   ├── mcpclient/      # Implementación del cliente MCP (NUEVO)
│   │   ├── client.go   # Lógica central del cliente
│   │   ├── formatter.go # Resaltado de sintaxis JSON
│   │   └── args.go     # Análisis de argumentos
│   ├── repository/     # Gestión de repositorios Git
│   └── search/         # Motor de búsqueda
├── pkg/types/          # Tipos e interfaces compartidos
├── configs/            # Configuraciones de ejemplo
├── examples/           # Ejemplos de uso y documentación (NUEVO)
└── docs/              # Documentación
```

### Construcción

```bash
go build -o repomix-mcp ./cmd/repomix-mcp
```

### Pruebas

```bash
go test ./...
```

### Contribución

1. Haga un fork del repositorio.
2. Cree una rama para la funcionalidad.
3. Realice sus cambios.
4. Añada pruebas.
5. Envíe un pull request.

## Solución de Problemas

### Problemas Comunes

**"repomix not found in PATH"**
- Instale repomix CLI: `npm install -g repomix`
- Verifique la instalación: `repomix --version`

**"unknown option '--include-empty-directories=false'"**
- Esto indica una versión obsoleta del CLI de repomix.
- Actualice repomix: `npm update -g repomix`
- La aplicación ha sido actualizada para funcionar con las versiones actuales de repomix.

**Fallos de Autenticación**
- Verifique los permisos de la clave SSH: `chmod 600 ~/.ssh/id_rsa`
- Pruebe el acceso Git: `git clone <your-repo-url>`
- Verifique los permisos del token para repositorios privados.

**Errores de Permisos de Caché**
- Asegúrese de que el directorio de caché tenga permisos de escritura.
- Verifique la disponibilidad de espacio en disco.
- Verifique la ruta de la caché en la configuración.

**Falla la indexación de repositorios grandes**
- Aumente `maxFileSize` en la configuración de indexación.
- Añada patrones de exclusión para archivos binarios grandes.
- Considere dividir los repositorios grandes.

### Modo de Depuración

Habilite el registro de depuración:

```json
{
  "server": {
    "logLevel": "debug"
  }
}
```

### Verificación de Salud

Verifique la salud del servidor:

```bash
curl http://localhost:8080/mcp/health
```

### Problemas del Cliente MCP

**Los colores JSON no se muestran correctamente**
- Es posible que la terminal no soporte colores ANSI.
- Use el formato raw: `./repomix-mcp client --mcp-list --format raw`
- O el formato de tabla: `./repomix-mcp client --mcp-list --format table`

**La conexión del cliente falla**
- Verifique que el servidor esté funcionando: `curl http://127.0.0.1:8080/health`
- Verifique la configuración del firewall y los puertos.
- Intente con una dirección de servidor diferente: `--mcp-srv 127.0.0.1:9080`

**Errores de ejecución de herramientas**
- Use el modo verbose para una depuración detallada: `--verbose`
- Verifique el formato de los argumentos: `--mcp-args="clave=valor,clave2=valor2"`
- Verifique el nombre de la herramienta con: `--mcp-list`

**El auto-contenido no aparece**
- La función solo funciona con coincidencias de un solo repositorio.
- Las coincidencias múltiples mostrarán una lista en lugar del contenido.
- Use `get-library-docs` para el contenido de un repositorio específico.

**Problemas de rendimiento con repositorios grandes**
- Reduzca el límite de tokens: `--mcp-args="libraryName=repo,tokens=5000"`
- Use `includeNonExported=false` para un procesamiento más rápido (predeterminado).
- Considere excluir archivos grandes en la configuración del servidor.

## 📄 Licencia

Licenciado bajo la Licencia Apache 2.0. Consulte [LICENSE](LICENSE) para más detalles.

## Soporte

- Cree un "issue" para reportar errores.
- Envíe solicitudes de funciones a través de los issues de GitHub.
- Revise los issues existentes antes de crear uno nuevo.
