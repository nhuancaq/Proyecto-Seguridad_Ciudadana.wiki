<div align="center">

# 🛡️ Sistema de Seguridad Ciudadana — Wiki Oficial

<p>
  <strong>Documentación técnica, arquitectura modular y manuales operativos del sistema</strong>
</p>

<!-- Insignias dinámicas -->
<p>
  <img src="https://img.shields.io/badge/Lenguaje-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Arquitectura-Modular-2EA44F?style=for-the-badge" alt="Modular" />
  <img src="https://img.shields.io/badge/Persistencia-Archivos%20Locales-F39C12?style=for-the-badge" alt="Archivos Locales" />
  <img src="https://img.shields.io/badge/Estado-En%20Desarrollo-blueviolet?style=for-the-badge" alt="Estado" />
</p>

</div>

---

> 💡 **Nota de navegación:** Esta página sirve como índice central. Utiliza las secciones desplegables para explorar los detalles técnicos o navega por las subpáginas desde el menú lateral derecho.

## 📌 1. Visión General del Proyecto

El **Sistema de Seguridad Ciudadana** es una aplicación de consola diseñada para optimizar el registro, seguimiento y consulta de incidencias urbanas. Permite a operadores y ciudadanos gestionar reportes en tiempo real con almacenamiento persistente en disco.

<table>
  <tr>
    <td align="center" width="33%">
      <h3>🚨 Alertas</h3>
      <p>Registro clasificado por tipo de incidencia, nivel de urgencia y zona geográfica.</p>
    </td>
    <td align="center" width="33%">
      <h3>🗂️ Persistencia</h3>
      <p>Lectura y escritura estructurada en archivos locales sin pérdida de información.</p>
    </td>
    <td align="center" width="33%">
      <h3>📊 Consultas</h3>
      <p>Filtrado rápido por estado de atención, distrito o historial de reportes.</p>
    </td>
  </tr>
</table>

---

## 🧩 2. Arquitectura y Módulos (Interactivo)

Haz clic en cada módulo para desplegar su responsabilidad dentro del código:

<details>
  <summary><b>🔐 Módulo 1: Gestión de Usuarios y Roles</b></summary>
  <br>
  <ul>
    <li><b>Control de acceso:</b> Inicio de sesión con validación de credenciales.</li>
    <li><b>Perfiles diferenciados:</b> Permisos específicos para <i>Ciudadano</i> (reportar y consultar estado) y <i>Administrador/Operador</i> (actualizar estados, filtrar y generar reportes).</li>
  </ul>
</details>

<details>
  <summary><b>📝 Módulo 2: Registro y Gestión de Incidencias</b></summary>
  <br>
  <ul>
    <li><b>Captura validada:</b> Ingreso de categoría (robo, emergencia médica, alumbrado, accidente), ubicación exacta y descripción.</li>
    <li><b>Ciclo de vida del reporte:</b> Transición de estados (<code>Pendiente</code> → <code>En Proceso</code> → <code>Atendido</code>).</li>
  </ul>
</details>

<details>
  <summary><b>💾 Módulo 3: Persistencia y Manejo de Archivos</b></summary>
  <br>
  <ul>
    <li><b>Almacenamiento seguro:</b> Serialización y lectura de registros en archivos planos/binarios locales.</li>
    <li><b>Integridad de datos:</b> Generación automática de identificadores únicos (<code>ID</code>) y validación contra archivos vacíos o corruptos.</li>
  </ul>
</details>

---

## 🗄️ 3. Modelo de Datos Principal

| Atributo | Tipo en C++ | Restricción / Formato | Descripción |
| :--- | :---: | :---: | :--- |
| `id` | `int` | Autoincremental | Identificador único del reporte |
| `categoria` | `string` | Catálogo predefinido | Tipo de incidente reportado |
| `ubicacion` | `string` | Texto no vacío | Distrito, sector o referencia |
| `fechaHora` | `string` | `DD/MM/AAAA HH:MM` | Marca temporal del suceso |
| `estado` | `string` | `Pendiente` / `Atendido` | Situación actual de atención |

---

## 📚 4. Mapa de Documentación de la Wiki

| Sección | Contenido | Estado |
| :--- | :--- | :---: |
| **Guía de Compilación** | Comandos `g++`, estructura de carpetas (`src/`, `include/`, `data/`) y ejecución | ✅ Listo |
| **Manual de Usuario** | Capturas de pantalla y flujo paso a paso de los menús | 🔄 En progreso |
| **Diccionario de Archivos** | Estructura interna de los `.txt` / `.dat` y delimitadores usados | 📅 Próximamente |

---

<div align="center">
  <sub>Desarrollado por <b>nhuancaq</b> • Universidad Nacional Jorge Basadre Grohmann (Tacna, Perú)</sub>
</div>