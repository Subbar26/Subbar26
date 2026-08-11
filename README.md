# Jesús David Ramírez Celis

**Ingeniero de Sistemas · Desarrollo Backend**
Universidad Industrial de Santander · Bucaramanga, Colombia

Ingeniero de Sistemas orientado al desarrollo backend con Java y Spring Boot.
Experiencia en el diseño e implementación de APIs REST y microservicios mediante
arquitecturas modulares y hexagonales, aplicando DDD-lite, principios SOLID y Clean
Code. Manejo de bases de datos relacionales, pruebas automatizadas, Docker e
integración continua con GitHub Actions. Experiencia adicional en mantenimiento y
reingeniería de sistemas legados en producción, aportando correcciones y mejoras
dentro de equipos de desarrollo colaborativo.

## 🌐 Contacto

[![Correo](https://img.shields.io/badge/Correo-davidramcel1408%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:davidramcel1408@gmail.com)

---

## 💼 Trabajo destacado

### Reingeniería de la plataforma COMA — Trabajo de grado
Plataforma web institucional de la Universidad Industrial de Santander, **en
producción**. Java con JSP y Servlets sobre Tomcat 9, MySQL, más de 3.700 commits
y 40 colaboradores.

El sistema cargaba el árbol de menús completo en la sesión de cada usuario y
resolvía el control de acceso archivo por archivo. Rediseñé el almacenamiento
hacia gestores centralizados en memoria y moví toda la autorización a un filtro de
servlet con denegación por defecto.

| Métrica | Antes | Después |
|---|---|---|
| Heap total | 1,40 GB | **69 MB** — 95,2 % menos |
| Memoria por sesión | 289,59 KB | **12,45 KB** — 95,7 % menos |
| Objetos vivos | 47,4 M | **1,1 M** |
| Latencia de autenticación | el servidor caía bajo carga | **16–28 ms** |

También corregí el agotamiento del pool de conexiones que tumbaba el servidor bajo
carga moderada, y verifiqué el nuevo control de acceso contra **OWASP ASVS**.

**Herramientas construidas para el grupo de investigación:**
- **SISIFO** — Entorno de pruebas de rendimiento y memoria. Despliega la plataforma
  y su base de datos en contenedores Docker aislados, una pareja por rama, y
  compara dos versiones bajo la misma carga en siete niveles de concurrencia.
- **cachama** — Construye el grafo de dependencias entre servicios. Además del
  inventario, reveló servicios muertos que nunca se retiraron.
- **coma-tests** — Suite de pruebas end-to-end automatizadas de los flujos
  principales, incluida la verificación de que el control de acceso no rompe el
  acceso legítimo.

### MegaCerámica — Aplicación en producción
[megaceramica.co](https://megaceramica.co) · Astro 5 · Supabase · Cloudinary · Vercel

Catálogo y panel de administración para un cliente real. Arquitectura híbrida:
catálogo público estático para máximo rendimiento, panel de administración en SSR.
Incluye un flujo de publicación selectiva que compara tablas de trabajo contra
tablas públicas, y un generador automático de imágenes de producto con Sharp.

### Grupo CALUMET — Desarrollo sobre sistemas legados
Miembro activo resolviendo issues de la plataforma COMA dentro de un equipo de más
de 40 personas: flujo por issues, rama por incidencia, pull requests y revisión de
código. Corregí una vulnerabilidad XSS, duplicidad de registros en los buscadores
públicos y la rutina de inicio de sesión.

---

## 🛠️ Stack

**Backend** Java · Spring Boot · APIs REST · Microservicios · Arquitectura hexagonal · DDD-lite · SOLID
**Frontend** TypeScript · JavaScript · React · Astro · Tailwind CSS
**Datos** PostgreSQL · MySQL · Supabase
**DevOps** Docker · GitHub Actions · Vercel · Tomcat
**Calidad** Pruebas automatizadas · Pruebas de carga · E2E · Perfilado de memoria · OWASP ASVS
**Proceso** SCRUM con Jira · UML · Git · Clean Code

---

# 📊 Estadísticas

![](https://github-readme-stats.vercel.app/api?username=JRamirez1401&theme=graywhite&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=JRamirez1401&theme=graywhite&hide_border=false&include_all_commits=true&count_private=true&layout=compact)
