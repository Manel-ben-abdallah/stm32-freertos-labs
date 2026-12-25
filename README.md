# FreeRTOS on STM32 — labs

![Embedded C](https://img.shields.io/badge/-Embedded_C-3b5bdb?style=flat) ![FreeRTOS](https://img.shields.io/badge/-FreeRTOS-3b5bdb?style=flat) ![CMSIS-RTOS](https://img.shields.io/badge/-CMSIS_RTOS-3b5bdb?style=flat) ![STM32CubeIDE](https://img.shields.io/badge/-STM32CubeIDE-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — ENISo coursework, 2025

From bare-metal LED blinking to FreeRTOS tasks, queues, mutexes and semaphores on an STM32F407.

### Problem
Learn real-time scheduling and safe resource sharing on a microcontroller.

### Architecture
![architecture](docs/architecture.svg?v=1a392997)

`Bare metal` → `FreeRTOS tasks` → `Queues` → `Mutex` → `Semaphores`

### My contribution
- One STM32CubeIDE project per lab (STM32F407 Discovery)
- Task creation and priorities, inter-task queues
- Mutual exclusion with mutexes, synchronisation with semaphores

### Tech stack
`Embedded C` · `FreeRTOS` · `CMSIS-RTOS` · `STM32CubeIDE`

### Repository content
- `01-bare-metal-led/`
- `02-rtos-tasks/`
- `03-queues/`
- `04-mutex/`
- `05-semaphores/`

---

## 🇫🇷 Version française

### FreeRTOS sur STM32 — travaux pratiques

**Contexte** — Travaux pratiques ENISo, 2025

Du clignotement de LED en bare-metal aux tâches, files, mutex et sémaphores FreeRTOS sur STM32F407.

### Problème
Apprendre l'ordonnancement temps réel et le partage sûr des ressources sur microcontrôleur.

### Architecture
![architecture](docs/architecture.svg?v=1a392997)

`Bare metal` → `FreeRTOS tasks` → `Queues` → `Mutex` → `Semaphores`

### Ma contribution
- Un projet STM32CubeIDE par TP (STM32F407 Discovery)
- Création de tâches et priorités, files entre tâches
- Exclusion mutuelle par mutex, synchronisation par sémaphores

### Technologies
`Embedded C` · `FreeRTOS` · `CMSIS-RTOS` · `STM32CubeIDE`

### Contenu du dépôt
- `01-bare-metal-led/`
- `02-rtos-tasks/`
- `03-queues/`
- `04-mutex/`
- `05-semaphores/`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
