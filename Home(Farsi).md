# hatsu-yakitori

**HATSU-YAKITORI** (قلب سیخ) یک فریم‌ورک Chicken Scheme با کارایی بالا است که تقاطع **فیزیک عددی** و **نظریه کدگذاری جبری** را بررسی می‌کند.

این فریم‌ورک یک پایه اصلی برای محاسبات کران‌دار فراهم می‌کند و این کار را از طریق بازتفسیر روش چندقطبی سریع (FMM) از دریچه **کدهای گوپا** روی منحنی‌های جبری انجام می‌دهد. با نگاشت پتانسیل‌های فیزیکی به دیوایزورها و استفاده از کدهای **Golay[24,12]** برای کنترل جریان مبتنی بر آنتروپی، این فریم‌ورک رویکردی نوین برای محاسبات سلسله‌مراتبی تطبیقی ارائه می‌دهد.

## فلسفه اصلی: قیاس Goppa-FMM

این پروژه یک ایزومورفیسم ریاضی دقیق بین الگوریتم‌های کلاسیک N-جسمی و کدهای هندسه جبری پیاده‌سازی می‌کند:

| مفهوم فیزیکی (FMM) | مفهوم جبری (Goppa/منحنی) |
| :--- | :--- |
| **شبکه / فضا** | نقاط روی یک منحنی جبری (دیوایزورها) |
| **میدان پتانسیل** | تابع گویا / فرم دیفرانسیلی |
| **بسط چندقطبی** | سری لوران (اجزای اصلی) در یک نقطه |
| **مرکز بسط** | پارامتر موضعی $t$ / تغییر پایه |
| **تکینگی** | قطب یک تابع |
| **سلسله‌مراتب تطبیقی** | درجه دیوایزور / قیود جنس |

## ویژگی‌ها

- 🧬 **FMM جبری**: استخراج مجدد بسط‌های چندقطبی با استفاده از پارامترهای موضعی روی شبکه‌های گوپا.
- 🎛️ **مرزهای هدایت‌شده توسط Golay**: از **وزن هامینگ ($\tau$)** کدواژه‌های Golay برای تغییر پویای راهبردهای پیمایش (DFS در مقابل BFS) بر اساس «آنتروپی محاسباتی» استفاده می‌کند.
- 🧮 **تجزیه KAK**: تجزیه مقیاس لگاریتمی برای مدیریت ماتریس‌های برهم‌کنش.
- 📐 **هندسه متناهی**: کدگذاری مورتون و گراف‌های هایپرکیوب برای اعتبارسنجی SSSP.
- 🎯 **دقت کران‌دار ε**: الگوریتم‌هایی طراحی‌شده با کران‌های تصحیح خطای صریح.

## معماری

```
hatsu-yakitori/
├── core/
│   ├── golay_frontier.scm       # منطق مرز تطبیقی Golay[24,12]
│   ├── kak_decomposition.scm    # راهبرد تجزیه KAK
│   └── machine_constants.scm    # ثابت‌های پایه و حساب GF(2)
├── modules/
│   ├── fmm/
│   │   └── fmm_on_goppa_grid.scm # پیاده‌سازی Goppa-FMM
│   ├── sssp/                    # کوتاه‌ترین مسیر تک‌منبعی
│   └── boids/                   # شبیه‌سازی ذرات
├── tools/
│   ├── fmm_classroom_rpc.scm    # نمونه آموزشی مستقل near/far RPC
│   └── run_fmm_classroom_rpc.scm # نقطه ورودی اجرایی برای نمونه آموزشی
├── tests/
│   └── fmm_tests.scm            # تست‌های دود (پوشش شاخه near/far)
└── dist-proof/lean4/            # اثبات‌های رسمی Lean 4
    └── HatsuYakitori/
        ├── FMM.lean              # مدل اثبات معناشناسی FMM
        └── HopfStructure.lean   # ساختار جبر هاپف روی وزن‌های Golay
```

## برجستگی پیاده‌سازی: مرز کنترل‌شده توسط Golay

هسته فریم‌ورک **مرز تطبیقی** است. به جای استفاده از اکتشافی‌های کدنویسی‌شده، راهبرد شبیه‌سازی توسط خواص کد Golay تعیین می‌شود.

- **وزن کم (τ < 12)**: نشان‌دهنده آنتروپی/نویز پایین است → حالت **DFS (پشته)** برای تصحیحات موضعی عمیق و دقیق.
- **وزن زیاد (τ ≥ 12)**: نشان‌دهنده آنتروپی بالا است → حالت **BFS (صف)** برای پوشش‌های چندقطبی سراسری.

### قطعه کد (`modules/fmm/fmm_on_goppa_grid.scm`)

حلقه برهم‌کنش، کنترل جریان را به خط‌مشی مرز واگذار می‌کند:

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
                  (set! total-potential (c-add total-potential (vector-ref L 0))))))))))
      
      (loop))))
```

### نکات کلیدی

1. **مرز ترتیب پیمایش را مدیریت می‌کند**: پشته (LIFO) برای DFS، صف (FIFO) برای BFS
2. **آستانه هندسه‌محور**: `is-near-field` محاسبه مستقیم در مقابل چندقطبی را تعیین می‌کند
3. **تفسیر جبری**:
   - میدان نزدیک = جمع گسسته (قطب‌ها روی منحنی)
   - میدان دور = بسط لوران (پایه پارامتر موضعی)
4. **تطبیق خودکار**: وزن Golay یعنی τ تعادل بین اکتشاف و بهره‌برداری را کنترل می‌کند


## نصب

### پیش‌نیازها

- [CHICKEN Scheme 5.x](https://www.call-cc.org/)
- بسته‌ها (Eggs): `srfi-1`، `srfi-69`، `srfi-95`، `srfi-4`، `srfi-133`
- اختیاری: [GHC + cabal-install](https://www.haskell.org/cabal/) برای خط لوله ساخت مبتنی بر Shake

- اختیاری (پشتیبانی HDF5): `h5dump` (ارائه‌شده توسط بسته `hdf5-tools`
  در Debian/Ubuntu؛ هدرهای توسعه از `libhdf5-dev`). قوانین HDF5 در Shake (`hdf5-scan`) و گزینه `--hdf5 FILE` مورد استفاده توسط جریان‌های proof/SBV نیاز به `h5dump` دارند. در Debian/Ubuntu با این دستور نصب کنید:

```bash
sudo apt install libhdf5-dev hdf5-tools
```

CI انتشار نیز این بسته‌ها را نصب می‌کند تا اجراهای فعال‌شده با HDF5 روی runner‌های مبتنی بر Ubuntu موفق شوند (به [.github/workflows/fmm-deb-release.yml](.github/workflows/fmm-deb-release.yml#L82-L88) مراجعه کنید).

ماژول‌های عمومی اصلی که توسط این بسته (egg) در معرض دید قرار می‌گیرند:

- `machine_constants` — ثابت‌های عددی، ابزارهای بیتی، کمک‌توابع ارتفاع گالوا
- `golay_frontier` — کنترل مرز Golay[24,12] با ثابت‌های مستخرج از Lean
- `kak_decomposition` — هسته پیمایش KAK و پوشش کوتاه‌ترین مسیر کنترل‌شده توسط Golay
- `kak_quiver_safety` — طبقه‌بندی کیور، منطق فاز پائولی، و ثابت‌های DirectedBanachQuiver
- `kak_physics_core` — هسته به‌روزرسانی شبکه Yee مورد استفاده در حلقه فیزیک ایمن کیور

### ساخت از یک Checkout سورس

برای اعتبارسنجی اینکه بسته از checkout فعلی بدون نصب آن ساخته می‌شود:

```bash
chicken-install -n
```

برای نصب از checkout در مخزن CHICKEN پیکربندی‌شده شما:

```bash
chicken-install
```

### یادداشت‌های ویندوز

در ویندوز، اسکریپت‌های نصب/ساخت تولیدشده از طریق `cmd.exe` اجرا می‌شوند، بنابراین `PATH` زمان اجرا باید شامل باینری‌های `gcc.exe` و `cp.exe` واقعی باشد. تنظیم زیر برای این مخزن کار می‌کند:

```powershell
$env:Path = 'C:\msys64\ucrt64\bin;C:\msys64\usr\bin;C:\tools\chicken\bin;' + $env:Path
$env:CHICKEN_INSTALL_REPOSITORY = "$env:LOCALAPPDATA\chicken-user-repo\11"
$env:CHICKEN_REPOSITORY_PATH = "$env:LOCALAPPDATA\chicken-user-repo\11;C:\tools\chicken\lib\chicken\11"

chicken-install srfi-1 srfi-69 srfi-95 srfi-4 srfi-133 records
chicken-install -n
```

## رابط خط فرمان سریع FMM

برای لینوکس، FMM CLI مستقل به عنوان یک خط انتشار `fmm-v*` جداگانه نیز منتشر می‌شود. می‌توانید یک `.deb` منفرد از GitHub Releases نصب کنید یا مخزن APT پشتیبانی‌شده توسط GitHub Pages را اضافه کنید. این README مسیر کوتاه را نگه می‌دارد؛ ویکی توضیحات طولانی‌تر را ارائه می‌دهد.

### مخزن APT

```bash
curl -fsSL https://yoshyhyrro.github.io/hatsu-yakitori/public.asc \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg >/dev/null

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg] https://yoshyhyrro.github.io/hatsu-yakitori stable main" \
  | sudo tee /etc/apt/sources.list.d/hatsu-yakitori.list >/dev/null

sudo apt update
sudo apt install hatsu-fmm
```

کلید امضای مخزن در `gh-pages/public.asc` منتشر شده و در `https://yoshyhyrro.github.io/hatsu-yakitori/public.asc` آینه‌سازی شده است.

### نصب مستقیم .deb

```bash
curl -LO https://github.com/Yoshyhyrro/hatsu-yakitori/releases/latest/download/hatsu-fmm_0.0.1_amd64.deb
sudo apt install ./hatsu-fmm_0.0.1_amd64.deb

hatsu-fmm --check-env
hatsu-fmm --check
hatsu-fmm --list-caps
```

این URL عمداً از `releases/latest/download` استفاده می‌کند تا دستور آخرین تگ `fmm-v*` را بدون ویرایش دستی دنبال کند.

### اجراهای رایج

```bash
hatsu-fmm --help
hatsu-fmm --dry-run --grid-size 1000000 -p 12
hatsu-fmm --input examples/fmm/sample_problem.scm --benchmark --iterations 5
hatsu-fmm --benchmark --grid-size 4096 --iterations 5
```

### حالت‌ها

| حالت | عملکرد | کاربرد معمول |
| :--- | :--- | :--- |
| `--help` | استفاده از CLI و مثال‌ها را چاپ می‌کند | یادآوری سریع سوییچ‌ها |
| `--check-env` | وارد کردن هسته را تأیید و ثابت‌های ماشین را گزارش می‌دهد | اولین دستور پس از نصب یا تغییر محیط |
| `--check` | یک بررسی سبک اجرا می‌کند (ثابت‌ها، تولید شبکه و سلسله‌مراتب، یک ارزیابی مصنوعی) | تست دود روی یک ماشین تازه یا CI runner |
| `--list-caps` | سطح قابلیت بسته‌بندی‌شده را چاپ می‌کند | تأیید اینکه این برش انتشار چه چیزی شامل می‌شود |
| `--dry-run` | گزینه‌ها را تجزیه و ارزیابی برنامه‌ریزی‌شده را بدون بار کاری کامل گزارش می‌دهد | بررسی صحت یک اجرای بزرگ قبل از اجرای آن |
| `--benchmark` | ارزیابی را برای زمان‌بندی تکرار می‌کند | مقایسه اندازه‌های شبکه، مرتبه‌های چندقطبی، یا فایل‌های ورودی |
| `--explain TOPIC` | توضیحی برای یک موضوع زمان اجرا یا محدودیت شناخته‌شده چاپ می‌کند | بررسی یک کد یا رفتار گزارش‌شده |

#### اهداف Shake / Proof

برخی از وظایف تأیید و داده به عنوان اهداف جعلی Shake در معرض قرار می‌گیرند (از طریق `cabal run shake -- <target>` یا `stack exec shake -- <target>` اجرا می‌شوند). مثال‌های قابل توجه:

- `hdf5-scan`: فایل‌های HDF5 (مثلاً `examples/fmm/*.h5`) را بررسی و `build/hdf5/<name>.json` حاوی خروجی هدر `h5dump -H` تولید می‌کند.
- `sbv-so-fmm`: یک مشخصات SBV برای هارنس اثبات FMM تولید و بررسی پشتیبانی‌شده توسط SMT را اجرا می‌کند. این هدف هنگام اجرای تأیید نیاز به یک حل‌کننده SMT (`z3`، `cvc5`، و غیره) در `PATH` دارد.

برای ارسال یک مجموعه داده HDF5 به برنامه SBV، `--hdf5 <file>` را قبل از نام هدف وارد کنید. مثال:

```bash
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
```

### گزینه‌های اصلی

| گزینه | معنی | پیش‌فرض / یادداشت |
| :--- | :--- | :--- |
| `-p`، `--precision INT` | هدف دقت نگاشت‌شده به مرتبه چندقطبی مؤثر (بر هزینه محاسباتی تأثیر می‌گذارد) | `8` |
| `--order INT` | لغو صریح مرتبه چندقطبی (نگاشت `--precision` را لغو می‌کند) | `8` |
| `-t`، `--threads INT` | تعداد کارگر درخواستی | بهترین تلاش؛ برخی پلتفرم‌ها یا هسته‌ها در حال حاضر به `1` بازگشت می‌کنند |
| `--theta FLOAT` | راهنمای پذیرش برای جداسازی near/far | رابط پذیرفته‌شده؛ این ساخت به طور پیش‌فرض از آستانه `0.5` استفاده می‌کند |
| `--input PATH` | یک فرم مسئله Scheme را از یک فایل می‌خواند | اگر حذف شود، CLI یک مسئله مصنوعی تولید می‌کند |
| `--grid-size INT` | تعداد ذرات برای ورودی تولیدشده (هنگام تولید مسائل مصنوعی) | `64` |
| `--target-index INT` | ایندکس ذره هدف داخل شبکه تولیدشده | `0` |
| `--hdf5 FILE` | یک فایل ورودی HDF5 برای ارسال به اهداف proof/SBV ارائه می‌دهد؛ همچنین توسط قانون Shake `hdf5-scan` برای تولید هدرهای JSON استفاده می‌شود | هیچ |
| `--frontier-bits INT` | بیت‌های مرز کنترل‌شده توسط Golay برای انتخاب رفتار پیمایش | `0` |
| `--iterations INT` | تعداد تکرار در حالت benchmark | `3` |

فایل `--input` باید دقیقاً یک فرم Scheme سطح بالا با `(grid ...)` و اختیاراً `(charges ...)`، `(sources ...)`، و `(hierarchy ...)` داشته باشد. یک نمونه کاری در [examples/fmm/sample_problem.scm](examples/fmm/sample_problem.scm) گنجانده شده است.

## استفاده از REPL

### ۱. مرز Golay و ثابت‌های Lean

ماژول `golay_frontier` نقطه ورودی اصلی برای پیمایش کنترل‌شده توسط Golay است. این ماژول اکنون کلاس‌های وزن مستخرج از Lean `{0, 8, 12, 16, 24}` و پروفایل آنتی‌تون Non-Happus `(20 10 0)` را اجبار می‌کند.

```scheme
(import golay_frontier)

(define cfg (make-adaptive-frontier #x123))

(print-golay-info cfg)
(print-galois-interpretation cfg)

(list (adaptive-frontier-mode cfg)
      (adaptive-frontier-tau cfg)
      (frontier-respects-witt-symmetry? cfg)
      (golay-valid-weight? (adaptive-frontier-tau cfg))
      (profile-strictly-antitone? non-happus-dim-profile))
```

استفاده معمول:

- `make-adaptive-frontier` بر اساس کلمه کد گوپا، `stack` یا `queue` را انتخاب می‌کند
- `frontier-respects-witt-symmetry?` ثابت‌های مستخرج از Lean مورد استفاده در پیاده‌سازی فعلی را بررسی می‌کند
- `print-galois-interpretation` کلاس مدار M24 مربوطه و تفسیر ارتفاع را چاپ می‌کند

### ۲. کوتاه‌ترین مسیر KAK با کنترل Golay

`KAK-apply` یک جدول هش یا یک لیست انجمنی را به عنوان گراف می‌پذیرد. `KAK-apply-golay` آن را با انتخاب راهبرد هدایت‌شده توسط Golay می‌پوشاند.

```scheme
(import kak_decomposition srfi-69)

(define city-graph
  '((downtown (station . 2.5) (park . 1.8))
    (station  (airport . 15.0) (harbor . 8.5))
    (park     (harbor . 4.0))
    (harbor   (airport . 3.0))
    (airport)))

(define-values (distances frontier-config tau)
  (KAK-apply-golay city-graph '(downtown) 100.0 8 #b101010101010))

(printf "mode=~a tau=~a airport=~a~%"
        (adaptive-frontier-mode frontier-config)
        tau
        (hash-table-ref distances 'airport))
```

از `KAK-apply` زمانی استفاده کنید که حالت پیمایش از قبل مشخص است، و از `KAK-apply-golay` زمانی که می‌خواهید کلمه کد بین رفتار DFS-مانند و BFS-مانند تصمیم بگیرد.

### ۳. ایمنی کیور و ثابت‌های DirectedBanachQuiver

ماژول `kak_quiver_safety` اکنون ساختارهای اصلی از `DirectedBanachQuiver.lean` را منعکس می‌کند.

```scheme
(import kak_quiver_safety)

(list (bsd-vertex-height-bound 'padic)
      (height->bsd-vertex 4.0)
      (quiver-banach-adjunction? 'affine-dual)
      (bsd-arrow-pauli-phase 'recover)
      (arrow-fv-role 'project-selmer)
      (discrete-picard-condition? '(recover project-selmer tensor-bang)))

(call-with-values
  (lambda () (pauli-conj-weight 3.0 1.0 3))
  list)
```

این موارد را در اختیار شما قرار می‌دهد:

- `bsd-vertex-height-bound` — ارتفاع‌های متعارف برای `leech`، `padic`، `affine-dual`، `selmer`
- `height->bsd-vertex` — گسسته‌سازی به نزدیک‌ترین رأس BSD
- `quiver-banach-adjunction?` — هویت رفت‌وبرگشت از قضیه الحاق Lean
- `discrete-picard-condition?` — بررسی سطح فاز متناظر با `recover + project_selmer ≡ tensor_bang (mod 4)`

### ۴. حلقه فیزیک ایمن کیور

برای گام‌برداری شبکه Yee، `kak_physics_core` را با `kak_quiver_safety` ترکیب کنید:

```scheme
(import kak_physics_core kak_quiver_safety)

(define grid (make-yee-grid 8 8 0.01 1.0 1.0 1.0))
(define ctx  (make-quiver-context 4 'queue))

(define (graph-fn node)
  (case node
    ((0) '((1 . 1.0) (2 . 1.0)))
    ((1) '((3 . 1.0)))
    ((2) '((3 . 1.0)))
    (else '())))

(kak-apply-quiver-safe graph-fn grid '(0) ctx)
```

پیاده‌سازی فعلی محافظه‌کارانه است: مناطق غیر-Dynkin-A برای ایمنی به مسیر به‌روزرسانی میدان سراسری بازگشت می‌کنند.

## گردش‌کار Shake / Cabal

اگر از خط لوله ساخت Haskell به جای egg مستقیم استفاده می‌کنید:

```bash
cabal build
cabal run shake -- fmm
cabal run shake -- --module=fmm test
cabal run shake -- clean
```

همچنین می‌توانید خروجی‌های ساخت محلی مورد استفاده در گردش‌کار تاریخی را پر کنید:

```bash
cabal run shake -- witt
```

مثال‌های اضافی Shake (HDF5)

```bash
# تولید dump‌های هدر JSON از فایل‌های HDF5 در مخزن (مثلاً examples/fmm)
cabal run shake -- hdf5-scan

# اجرای اثبات SBV با یک فایل HDF5 داده‌شده (فایل به برنامه SBV تولیدشده ارسال می‌شود)
# مثال: استفاده از HDF5 نمونه موجود در این مخزن
cabal run shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
# یا با stack
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
```

خروجی‌ها / رفتار مورد انتظار:

- فایل‌های خروجی: `build/hdf5/<name>.json` — حاوی خروجی هدر `h5dump -H` برای `data/<name>.h5`.
- اگر `h5dump` در دسترس نباشد یا خطا بدهد، قانون Shake stderr را چاپ و شکست می‌خورد؛ `hdf5-tools` را در Debian/Ubuntu نصب کنید.

## نمونه آموزشی: یک درخواست، یک پاسخ

ماژول `tools/fmm_classroom_rpc.scm` یک نمایش آموزشی حداقلی و بدون وابستگی از تصمیم near/far که FMM را هدایت می‌کند ارائه می‌دهد.

```scheme
;; اجرای نمونه تعاملی:
csi -s tools/run_fmm_classroom_rpc.scm
```

خروجی:
```
=== Tiny FMM Classroom RPC Demo ===

Case 1: near field
Server response: ((status . ok) (mode . near) (potential . 12.0) ...)
Explanation: near: target is close, so we add each source one by one.

Case 2: far field
Server response: ((status . ok) (mode . far) (potential . 1.09...) ...)
Explanation: far: target is far away, so we replace the group by one cluster.
```

این ماژول مستقل است (نیازی به egg‌های کامپایل‌شده ندارد) و برای خوانایی توسط مبتدیان طراحی شده است. یک تابع `handle-request` ساده را در معرض می‌گذارد که ساختار یک سرویس به سبک gRPC را منعکس می‌کند: یک نقشه درخواست ارسال کنید، یک نقشه پاسخ دریافت کنید.

## CI / تأیید رسمی

این مخزن از GitHub Actions برای دو بررسی مکمل استفاده می‌کند:

| گردش‌کار | آنچه بررسی می‌کند |
| :--- | :--- |
| **Lean FMM Gate** (`lean-fmm-gate.yml`) | `HatsuYakitori.FMM` و `HatsuYakitori.HopfStructure` را در Lean 4 می‌سازد |
| **FMM Scheme smoke test** (همان گردش‌کار) | `csi -s tests/fmm_tests.scm` را روی Ubuntu با CHICKEN اجرا می‌کند |

دروازه Lean، در سطح نوع، ثابت می‌کند که هر دو شاخه میدان دور (چندقطبی) و میدان نزدیک (جمع مستقیم) FMM پتانسیل را به درستی به‌روزرسانی می‌کنند. این اثبات‌ها در `dist-proof/lean4/HatsuYakitori/FMM.lean` قرار دارند.

## چرا از این استفاده کنیم؟

این پروژه برای پژوهش، تأیید بازتولیدپذیر، و آموزش طراحی شده است. یک فرمول‌بندی جبری آزمایشی از روش چندقطبی سریع را با یک خط لوله تأیید مبتنی بر Shake ترکیب می‌کند تا بتوانید هم عدد را نمونه‌سازی کنید و هم بررسی‌های رسمی را اجرا کنید.

- **بررسی‌های رسمی و پشتیبانی‌شده توسط SMT**: اثبات‌های Lean برای ثابت‌های اصلی با تأیید SBV/SMT (از طریق اهداف Shake) برای خواص قابل اجرا و یکپارچگی مشخصات عددی تکمیل می‌شوند.
- **آزمایش‌های بازتولیدپذیر**: `hdf5-scan`، `sbv-so-fmm`، و نمونه‌های HDF5 گنجانده‌شده به شما اجازه می‌دهند همان معیارها و بررسی‌ها را به صورت محلی یا روی CI اجرا کنید.
- **FMM جبری**: نمایش شبکه Goppa پایه‌های چندقطبی جایگزین، عملگرهای ترجمه، و فرصت‌هایی برای بررسی طرح‌های مرزی دوره‌ای/بیضوی را نشان می‌دهد.
- **دوستانه برای پژوهش + آموزش**: egg‌های CHICKEN ماژولار و یک نمونه RPC آموزشی کوچک ایده‌های اصلی را برای سخنرانی‌ها و تمرین‌های آزمایشگاهی قابل دسترس می‌سازند.
- **کنترل عملی**: خط‌مشی‌های مرز هدایت‌شده توسط Golay یک دکمه قابل تفسیر برای رفتار پیمایش و اکتشاف کران‌دار از طریق لایه KAK فراهم می‌کنند.

توجه: یکپارچه‌سازی HDF5 برای ارسال مجموعه داده‌های واقعی به جریان proof/verification در نظر گرفته شده است. از `--hdf5 <file>` برای ارسال یک مجموعه داده به اهداف SBV استفاده کنید یا `hdf5-scan` را برای تولید dump‌های هدر JSON برای بررسی اجرا کنید.

## یادداشت‌های کارایی

- بهترین عملکرد برای گراف‌ها یا شبکه‌هایی با محلی‌بودن سلسله‌مراتبی
- `B` در `KAK-apply` و `KAK-apply-golay` در حال حاضر یک پارامتر کران است، اما پیاده‌سازی ساده‌شده از کنترل مرز بیشتر از هرس متریک استفاده می‌کند
- `max-steps` معمولاً برای اجراهای اکتشافی در بازه `5` تا `10` قرار می‌گیرد
- `kak-apply-quiver-safe` در حال حاضر هنگامی که نوع کیور به وضوح Dynkin-A نیست، صحت را بر تخصصی‌سازی موضعی تهاجمی ترجیح می‌دهد

## جهت‌گیری آینده

- گسترش نمونه RPC آموزشی برای پذیرش JSON از stdin، که منطق near/far را از هر زبانی به عنوان یک تمرین یادگیری قابل فراخوانی می‌کند.
- گسترش `make-goppa-grid` از دایره واحد (جنس $g=0$) به **منحنی‌های بیضوی** (جنس $g=1$) برای مدیریت **شرایط مرزی دوره‌ای (PBC)** از طریق توابع Weierstrass $\wp$، که یک جایگزین جبری یکپارچه برای جمع‌بندی Ewald ارائه می‌دهد.
- اصلاح ماژول‌های Lean غیرمرتبط (`WittFoundation`، `HidaArikiKoikeNotes`) برای فعال‌سازی CI اثبات کتابخانه کامل.
