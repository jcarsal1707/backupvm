# BackupVM

Copias de seguridad automáticas y cifradas para servidores, hechas con Python y [restic](https://restic.net/), con avisos por Telegram.

> 🚧 **En desarrollo.** Construyo el proyecto por fases y actualizo este documento conforme avanzo. Lo que aún no está hecho aparece sin marcar en la hoja de ruta.

## Por qué existe

Quise recuperar el proyecto final de mi Grado Superior y encontré cuatro versiones distintas en mi ordenador: tres incompletas, todas mal nombradas y ninguna con copia de seguridad.

Era un proyecto sobre copias de seguridad, y no tenía copia de seguridad. Así que decidí rehacerlo desde cero, con tecnologías más recientes y con control de versiones desde el primer día.

## Versión 1: qué hará

- Copias incrementales y cifradas con restic
- Ejecución programada, sin intervención manual
- Una segunda copia en otro disco
- Avisos por Telegram cuando una copia termina o falla
- Restauraciones probadas y cronometradas

## Laboratorio de pruebas

El sistema se probará sobre una pequeña empresa simulada con máquinas virtuales:

| Máquina | Función |
| --- | --- |
| Windows Server | Active Directory, DNS y DHCP |
| Windows cliente | Equipo de usuario unido al dominio |
| Linux | Servidor de archivos |

Las incidencias del laboratorio se registrarán en GLPI.

## Pruebas de restauración

Una copia que no se ha restaurado no está probada. Aquí irán los resultados reales:

| Prueba | Tiempo | Resultado |
| --- | --- | --- |
| Recuperar un archivo borrado | Pendiente | Pendiente |
| Recuperar una carpeta compartida | Pendiente | Pendiente |
| Recuperar un servidor completo | Pendiente | Pendiente |

## Hoja de ruta

### Versión 1

- [x] Fase 0: preparación del entorno
- [ ] Fase 1: primer backup con Python y restic
- [ ] Fase 2: laboratorio con Windows Server, cliente y Linux
- [ ] Fase 3: programador automático y segunda copia
- [ ] Fase 4: avisos por Telegram
- [ ] Fase 5: pruebas de restauración
- [ ] Fase 6: incidencias en GLPI y documentación

### Versión 2

- [ ] Base de datos y API
- [ ] Panel web con tareas, servidores e historial
- [ ] Diagnóstico de errores con IA
- [ ] Asistente por Telegram: «¿cómo fueron las copias de anoche?»
- [ ] Buscador de archivos por significado
- [ ] Despliegue en un servidor propio

## Memoria del proyecto

El diario de desarrollo, con las decisiones, los errores y lo aprendido, está en [`memoria/`](memoria/).

## Autor

**Jaime Carrillo Salido**, Técnico Superior en ASIR y estudiante de Ingeniería Informática.
[LinkedIn](https://www.linkedin.com/in/jaime-carrillo-salido-95191738a)
