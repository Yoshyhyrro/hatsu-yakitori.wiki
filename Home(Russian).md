# hatsu-yakitori

**HATSU-YAKITORI** (Heart of the Skewer) — это высокопроизводительный фреймворк на Chicken Scheme, исследующий пересечение **численной физики** и **алгебраической теории кодирования**.

Проект предоставляет основу для ограниченных вычислений, переосмысливая метод быстрых мультиполь (FMM) через призму **кодов Гоппа** на алгебраических кривых. Отражая физические потенциалы в виде дивизоров и используя **коды Голэя [24,12]** для управления потоком на основе энтропии, фреймворк предлагает новую интерпретацию адаптивных иерархических вычислений.

## Основная идея: Аналогия Goppa — FMM

Проект реализует строгий математический изоморфизм между классическими алгоритмами N-тел и объектами алгебраической геометрии:

| Физическая концепция (FMM) | Алгебраическая концепция (Goppa/кривая) |
| :--- | :--- |
| **Сетка / пространство** | Точки на алгебраической кривой (дивизоры) |
| **Поле потенциала** | Рациональная функция / дифференциальная форма |
| **Мультипольное разложение** | Ряд Лорана (главные части) в точке |
| **Центр разложения** | Локальный параметр $t$ / смена базиса |
| **Особая точка** | Полюс функции |
| **Адаптивная иерархия** | Степень дивизора / ограничения рода |

## Особенности

- 🧬 **Алгебраический FMM**: перевод мультипольных разложений через локальные параметры на Goppa-сетках.
- 🎛️ **Фронтир, управляемый Голэем**: использование **Hamming-веса ($\tau$)** кодовых слов Голэя для динамического переключения стратегий обхода (DFS vs. BFS) на основе «вычислительной энтропии».
- 🧮 **KAK-декомпозиция**: декомпозиция масштабов для работы с матрицами взаимодействий.
- 📐 **Дискретная геометрия**: кодирование Мортона и гиперкубические графы для проверки SSSP.
- 🎯 **Ограниченная точность (ε-Bounded)**: алгоритмы проектируются с явными границами коррекции ошибок.

## Архитектура

```
hatsu-yakitori/
├── core/
│   ├── golay_frontier.scm       # Golay[24,12] adaptive frontier logic
│   ├── kak_decomposition.scm    # KAK decomposition strategy
│   └── machine_constants.scm    # Fundamental constants & GF(2) arithmetic
├── modules/
│   ├── fmm/
│   │   └── fmm_on_goppa_grid.scm # The Goppa-FMM implementation
│   ├── sssp/                    # Single-Source Shortest Path
│   └── boids/                   # Particle simulation
├── tools/
│   ├── fmm_classroom_rpc.scm    # Self-contained educational near/far RPC demo
│   └── run_fmm_classroom_rpc.scm # Runnable entry point for the classroom demo
├── tests/
│   └── fmm_tests.scm            # Smoke tests (near/far branch coverage)
└── dist-proof/lean4/            # Lean 4 formal proofs
    └── HatsuYakitori/
        ├── FMM.lean              # Proof model of FMM semantics
        └── HopfStructure.lean   # Hopf algebra structure on Golay weights
```

## Основная подсистема: Фронтир, управляемый Голэем

Ядро фреймворка — **Adaptive Frontier**. Вместо жестко заданных эвристик стратегия симуляции определяется свойствами кода Голэя.

- **Низкий вес (τ < 12)**: низкая энтропия/шум → **DFS (стек)** — глубокие, точные локальные корректировки.
- **Высокий вес (τ ≥ 12)**: высокая энтропия → **BFS (очередь)** — глобальные проходы с мультипольным приближением.

### Пример (фрагмент кода)

```scheme
;; Inside cartan-fmm-evaluate
(let loop ()
  ;; Pop next task based on the policy-determined strategy (Stack vs Queue)
  (let-values (((level-idx updated-frontier) (adaptive-frontier-pop frontier)))
    (when level-idx
      (set! frontier updated-frontier)
      
      (let ((cell-indices (vector-ref hierarchy level-idx)))
        (unless (null? cell-indices)
          (let* ((level-center (calculate-geometric-center grid cell-indices))
                 (dist (c-abs (c-sub target-pos level-center)))
                 (is-near-field (< dist 0.5))) ; Proximity threshold
            
            (cond
             ;; Near Field: Direct particle-particle interaction
             ;; Corresponds to residue calculation at poles
             (is-near-field
              (for-each 
               (lambda (src-idx)
                 (unless (= src-idx target-idx)
                   (let* ((src-pos (local-parameter grid src-idx))
                          (diff (c-sub target-pos src-pos))
                          (q (list-ref charges src-idx))
                          (contribution (c-div (cons q 0.0) diff)))
                     (set! total-potential (c-add total-potential contribution)))))
               cell-indices))
             
             ;; Far Field: Algebraic multipole expansion
             ;; P2M: Particle → Multipole (Laurent series coefficients)
             ;; M2L: Multipole → Local (basis translation via binomial transform)
             ;; L2P: Local → Potential (series evaluation)
             (else
              (let ((M (p2m-kernel grid cell-indices 
                                   (map (lambda (x) (list-ref charges x)) cell-indices)
                                   level-center order)))
                (let ((L (m2l-translation M level-center target-pos order)))
                  (set! total-potential (c-add total-potential (vector-ref L 0))))))))
      
      (loop))))
```

## Установка

### Зависимости

- [CHICKEN Scheme 5.x](https://www.call-cc.org/)
- Eggs: `srfi-1`, `srfi-69`, `srfi-95`, `srfi-4`, `srfi-133`
- Опционально: [GHC + cabal-install](https://www.haskell.org/cabal/) для Shake-пайплайна

- Опционально (поддержка HDF5): `h5dump` (пакет `hdf5-tools` на Debian/Ubuntu; заголовочные файлы в `libhdf5-dev`). Правила Shake `hdf5-scan` и опция `--hdf5 FILE` требуют `h5dump`. Установите на Debian/Ubuntu:

```bash
sudo apt install libhdf5-dev hdf5-tools
```

CI релиза также устанавливает эти пакеты на Ubuntu-раннерах (см. `.github/workflows/fmm-deb-release.yml`).

### Сборка из исходников

Проверка сборки без установки:

```bash
chicken-install -n
```

Установка из исходного дерева:

```bash
chicken-install
```

### Windows: заметки

На Windows скрипты сборки/установки выполняются через `cmd.exe`, поэтому в `PATH` должны быть `gcc.exe` и `cp.exe`. Пример рабочей настройки приведён в оригинальном README.

## Быстрый FMM CLI

Для Linux CLI публикуется как отдельная линия релизов `fmm-v*`. Можно установить `.deb` напрямую или добавить APT-репозиторий, развернутый через GitHub Pages.

### APT-репозиторий

(см. оригинальные команды в английской версии)

### Прямая установка `.deb`

(см. оригинальные команды в английской версии)

## Режимы и опции

Основные опции CLI, цели Shake/Proof и использование `--hdf5` описаны в оригинальном README; см. пример запуска проверки SBV:

```bash
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
```

## REPL и примеры

Разделы о `golay_frontier`, `KAK-apply`, `kak_quiver_safety` и примеры использования сохранены из исходного README; кодовые фрагменты оставлены без изменений.

## CI / Формальная верификация

Репозиторий использует GitHub Actions для проверки Lean-артефактов и Smoke-тестов CHICKEN Scheme (см. `lean-fmm-gate` и другие workflow-файлы).

## Почему это полезно

- Формальные и SMT-поддерживаемые проверки: сочетание доказательств в Lean и SBV/SMT-проверок.
- Воспроизводимые эксперименты: `hdf5-scan`, `sbv-so-fmm` и HDF5-примеры позволяют запускать одинаковые проверки локально и в CI.
- Исследования и обучение: модульная структура и демонстрационный RPC облегчают использование в учебных целях.

---

_Примечание_: это автоматический перевод исходного `README.md`. Пожалуйста, проверьте и поправьте технические термины при необходимости перед финальной публикацией.
