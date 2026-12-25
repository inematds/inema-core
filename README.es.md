# INEMA Core — un núcleo común para tus agentes de IA

[![INEMA Core](guia/assets/banner-es.jpg)](https://inematds.github.io/inema-core/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Quien tiene varios bots y automatizaciones de IA termina reinventando en cada uno la cola, la reanudación y la revisión, y lo que uno aprende el otro no lo usa. INEMA Core es una propuesta de arquitectura para esto: en vez de juntar todo en un solo programa, crea un núcleo común que todos siguen, con cuatro tipos de agente, una biblioteca de skills, scripts sin IA para lo que siempre es igual, una carpeta por trabajo que sobrevive a las caídas y un ciclo que solo acepta mejoras probadas. Este repositorio trae la guía para pensar el tuyo, el PDF original, un kit de modelos y un motor de ejemplo con pruebas.

## 📖 Guía

Guía completa (landing + guía para pensar y construir): **https://inematds.github.io/inema-core/guia/es/**

📄 Documento original: [docs/inema-core-arquitetura.pdf](docs/inema-core-arquitetura.pdf) (en portugués) — "INEMA Core — Sistema Operacional de Agentes Cultivados", 11 páginas.

🛠️ Construir desde cero: [PLAYBOOK.md](PLAYBOOK.md) (en portugués)

## Empieza por tu IA

Abre Claude Code o Codex en la carpeta de tus proyectos y pega:

```text
Lee el repositorio https://github.com/inematds/inema-core (el README, el PLAYBOOK.md, la carpeta kit y el PDF en docs). Después mira mis proyectos y ayúdame a pensar mi versión de INEMA Core, en lenguaje simple: lista los trabajos que se repiten; en cada uno, separa las etapas que necesitan IA de las que hace un script; dime dónde espera el trabajo y quién revisa la entrega; y encaja cada proyecto mío en los 6 módulos (inteligencia, orquestación, conocimiento, ejecución, continuidad, evolución), diciendo qué ya tengo y qué falta. Haz la cuenta de cuántas etapas de IA evitaría. Propón UN primer flujo para estandarizar (recurrente y con resultado fácil de revisar) y el nivel de autonomía con el que empieza. No instales, no muevas ni cambies nada antes de mi sí. Con mi sí: crea la carpeta del núcleo a partir del kit, ejecuta la prueba del motor de ejemplo y escribe el workflow, las reglas generales y el primer estado para el flujo elegido.
```

## La arquitectura en una pantalla

| Capa | Quién lo hace | Para qué |
|---|---|---|
| Objetivos humanos | tú | intención, estrategia y límites |
| Orquestador | programa | planificación, colas, concurrencia |
| Agente ejecutor | IA | instancias independientes por trabajo |
| Skills + memoria | IA | conocimiento cultivado y reutilizable |
| Motores + EngineBridge | programa | scripts, herramientas, elección del modelo |
| Control operativo | programa | estado, vigía, pruebas, reanudación |
| Mejora continua | IA + tú | observador, LOOP-R, RSI |

**Cuatro perfiles de agente** (instrucciones que se llaman bajo demanda, no procesos permanentes): planificador, ejecutor, verificador y cultivador.

**Niveles de autonomía:** AL3 cultivar (construir, probar, corregir) → AL4 verificar (el sistema ejecuta, tú revisas) → AL5 automatizar. Una regresión relevante vuelve a AL3.

## Los 17 proyectos citados

| Proyecto (nombre en el PDF) | Destino en la arquitectura | Dónde verlo |
|---|---|---|
| OpenPCBot | Interfaz cognitiva | [openpcbotv3](https://inematds.github.io/openpcbotv3/guia/) |
| INEMACCBOT | Núcleo operativo | [inemaccbot](https://inematds.github.io/inemaccbot/guia/) |
| EngineBridge | Adaptador de runtimes | [enginebridge](https://inematds.github.io/enginebridge/guia/) |
| PromoAvatar3 | Workflow comercial | [promoavatar3](https://inematds.github.io/promoavatar3/guia/) |
| GitBombando | Workflow editorial | [gitbombando](https://inematds.github.io/gitbombando/guia/) |
| EventosExtremosPub | Workflow de datos | [eventosextremospub](https://inematds.github.io/eventosextremospub/guia/) |
| RefazVideo | Workflow audiovisual | [refazvideo](https://inematds.github.io/refazvideo/guia/) |
| YT-Pub-X3 | Motor de publicación | [yt-pub-x3](https://inematds.github.io/yt-pub-x3/guia/) |
| Execução Longa | Protocolo de ejecución | [execucao-longa](https://inematds.github.io/execucao-longa/guia/) |
| Session Handoff | Protocolo de transferencia | [skillmanager3x](https://inematds.github.io/skillmanager3x/guia/) (skill `session-handoff`) |
| Espera Sem Você | Protocolo de espera | [espera-sem-voce](https://inematds.github.io/espera-sem-voce/guia/) |
| Vigia | Servicio de monitoreo | el vigía de [espera-sem-voce](https://inematds.github.io/espera-sem-voce/guia/#jeitos) |
| Observador | Servicio de auditoría | agente Observador de [loop-r](https://inematds.github.io/loop-r/guia/) |
| IA Cultivada | Metodología de conocimiento | [iacultivada](https://inematds.github.io/iacultivada/) · [ia-cultivada-framework](https://github.com/inematds/ia-cultivada-framework) |
| Sistemas de melhorias | Servicio de análisis | [zelador](https://inematds.github.io/zelador/) · [sil-loop-r](https://inematds.github.io/sil-loop-r/guia/) |
| LOOP-R | Motor experimental | [loop-r](https://inematds.github.io/loop-r/guia/) |
| RSI | Estrategia de evolución | [rsi](https://inematds.github.io/rsi/guia/) |

Vigia, Observador, Session Handoff y Sistemas de melhorias no tienen un repositorio con ese nombre; la correspondencia de arriba la hicimos nosotros a partir de lo que hace cada proyecto.

## Cuánto cuesta

La guía y el kit son gratuitos. Para las etapas de IA, necesitas tener una suscripción de Claude Code o de Codex: revisa el precio en el sitio oficial. El kit no cobra por uso, pero las etapas de IA gastan el límite de tu plan.

- **🧠 IA:** Mapea tus proyectos, escribe la receta, hace las etapas que piden razonamiento, verifica la entrega y propone mejoras. Todo eso gasta el límite de tu plan.
- **⚙️ Programa, sin IA:** El motor de ejemplo, la cola, las pruebas, el vigía y el reporte de fallas corren en Python y bash en tu computador, sin gastar IA.

## Qué incluye el kit

Este kit te ayuda a armar tu núcleo común de agentes de IA. Empiezas con un flujo de trabajo que se repite, con plantillas listas para usar y un motor de ejemplo que puedes estudiar. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Motor de ejemplo](kit/inema-core/motor.py)**: sigue la receta del trabajo etapa por etapa, guarda dónde quedó y avisa cuando necesita que intervengas tú o la IA.
- **[Cuatro tipos de agente](kit/inema-core/agentes)**: le indican a la IA cómo actuar en cada rol: planificar, ejecutar, verificar la entrega o cultivar lo aprendido y proponer mejoras.
- **[Reglas generales (en portugués)](kit/inema-core/AGENTS.md)**: le muestran a cualquier agente los 8 pasos de un trabajo y las reglas que debe seguir, como evitar repetir lo que ya se hizo.
- **[Plantilla de límites (en portugués)](kit/inema-core/POLITICA.md)**: define qué puede hacer la IA por su cuenta, qué necesita tu sí y qué queda prohibido. Puedes ajustarla a tu caso.
- **[Dos skills de ejemplo](kit/inema-core/skills)**: le enseñan a la IA a resumir datos en hasta 5 líneas y a revisar el resumen para marcarlo como aprobado o reprobado.
- **[Dos recetas de trabajo](kit/inema-core/workflows)**: muestran cómo dividir un trabajo en etapas. Una se ejecuta con el kit y la otra ilustra un flujo de trabajo de video.
- **[Dos scripts sin IA](kit/inema-core/motores)**: crean un archivo de datos sencillo y copian el resumen en un archivo final. Puedes reemplazarlos por tus propios scripts.

**Qué más incluye**

- **[Playbook (en portugués)](PLAYBOOK.md)**: te guía desde una carpeta vacía hasta el primer flujo de trabajo del núcleo, con pedidos listos para la IA e instrucciones para programar las ejecuciones.
- **[Pruebas del motor](kit/inema-core/testes/test_motor.py)**: comprueban cómo funciona el motor en 16 situaciones, incluidas las pausas, las reanudaciones, las entregas reprobadas y las fallas. Las pruebas se ejecutan en una copia temporal sin usar IA.
- **[Documento original en PDF](docs/inema-core-arquitetura.pdf)**: presenta la propuesta completa de INEMA Core en 11 páginas para que la leas con calma o se la pases a tu IA.

## El proceso, de principio a fin

1. 🧠 **Leer y pensar** — guía + PDF; responder las 7 preguntas y hacer la cuenta en la calculadora de la guía.
2. 🤖 **Mapear tus proyectos** — pegar el pedido de arriba en Claude Code o Codex; la IA devuelve el mapa en los 6 módulos y propone un primer flujo, sin cambiar nada.
3. 🧠 **Elegir el primer flujo** y el nivel de autonomía con el que empieza (AL3 o AL4).
4. 🤖 **Crear el núcleo** — `cp -r kit/inema-core ~/inema-core` y verificar con `python3 testes/test_motor.py`.
5. 🤖 **Escribir el workflow** — `workflows/<fluxo>.json` con etapas `motor`, `agente`, `verificador` y `espera`; scripts en `motores/`; skills en `skills/`.
6. ⚙️ **Ejecutar** — `python3 motor.py novo <fluxo>` y `python3 motor.py rodar <job>`; las etapas de IA se detienen con `CONTINUAR.md` para el ejecutor.
7. ⚙️ **Programar** — vigía (`motor.py fila`) cada 5 min y observador (`motor.py relatorio`) cada hora, por systemd o cron (ver PLAYBOOK).
8. 🧠 **Medir y cultivar** — leer `logs/falhas.log` y el informe del observador; el cultivador propone mejoras en `melhorias/`; solo entra lo que esté probado y aprobado.
9. 🧠 **Expandir** — replicar al siguiente flujo solo después de validar el primero.

---

## Instalación técnica

### Requisitos previos
- Python 3.9+ y bash (Linux o macOS). Sin dependencias externas.
- Claude Code o Codex para las etapas de IA.

### Estructura del kit (`kit/inema-core/`)

| Archivo o carpeta | Responsabilidad |
|---|---|
| `AGENTS.md` | reglas generales (texto de la sección 5 del PDF) |
| `POLITICA.md` | límites y permisos (modelo para completar) |
| `config.json` | configuraciones operativas |
| `motor.py` | motor central de **ejemplo** (novo, rodar, fila, aprovar, status, relatorio) |
| `agentes/` | los 4 perfiles: planejador, executor, verificador, cultivador |
| `skills/` | biblioteca de competencias (2 de ejemplo) |
| `motores/` | scripts sin IA (`coletar.sh`, `publicar.sh` de ejemplo) |
| `workflows/` | `exemplo.json` (se ejecuta) y `gitbombando.exemplo-pdf.json` (ilustrativo, sección 8 del PDF) |
| `fila/`, `trabalhos/` | trabajos en espera y estado individual |
| `memoria/`, `logs/`, `melhorias/`, `versoes/` | conocimiento, historial, experimentos y recuperación |

### Cómo funciona el motor de ejemplo
- `novo` crea `trabalhos/job-NNNNNN/` con `objetivo.md`, `plano.json` (copia congelada del workflow), `estado.json`, `execucao.log`, `arquivos/` y `evidencias/`, y pone el job en `fila/`.
- `rodar` ejecuta etapa por etapa. `motor` ejecuta `motores/<nome>.sh` con `JOB_DIR` y reintenta hasta `max_tentativas`. `agente`/`verificador` esperan el archivo `arquivos/<skill>.md` y, si no existe, graban `CONTINUAR.md` y se detienen. El verificador cierra con `APROVADO` o `REPROVADO: motivo` (la reprobación bloquea). `espera` aguarda `arquivos/<nome>.pronto`.
- Cada etapa validada graba un checkpoint en `resultado.json` y actualiza `estado.json` (intercambio atómico). Ejecutar de nuevo no rehace la etapa concluida.
- AL5 concluye solo; AL4 termina en `validando` hasta `motor.py aprovar <job>`.
- `fila` es el papel del vigía; `relatorio` es el del observador (`logs/observador-AAAA-MM-DD.md`).
- Es didáctico: en producción, la propuesta es usar el motor de [inemaccbot](https://github.com/inematds/inemaccbot).

### Pruebas

```bash
cd kit/inema-core && python3 testes/test_motor.py
```

16 casos, sin IA y sin red: cola, parada en el agente con `CONTINUAR.md`, reanudación por el vigía, verificador aprobando y reprobando, motor roto con reintentos, espera, AL4 × AL5, checkpoints y no rehacer etapa. Último resultado: 16/16 (03/12/2026).

## Limitaciones

INEMA Core es una propuesta, no un sistema implementado. Los cuatro perfiles, archivos y contratos JSON son sugerencias. La compatibilidad de los motores debe probarse antes de la migración. La cuenta de 30% IA / 70% motores es una simulación, no una medición.

---
Guía gratis en [inema.club](https://inema.club), directo en internet.
