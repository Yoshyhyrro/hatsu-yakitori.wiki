hatsu-yakitoriHATSU-YAKITORI (Srdce špízu) je vysoce výkonný framework v jazyce Chicken Scheme, který zkoumá průsečík numerické fyziky a teorie algebraického kódování.Poskytuje základní platformu pro ohraničené výpočty (bounded computation) reinterpretací rychlé multipólové metody (Fast Multipole Method - FMM) optikou Goppových kódů na algebraických křivkách. Mapováním fyzikálních potenciálů na divizory a využitím kódů Golay[24,12] pro řízení toku na základě entropie nabízí tento framework nový přístup k adaptivním hierarchickým výpočtům.Základní filozofie: Analogie Goppa-FMM (Core Philosophy: The Goppa-FMM Analogy)Tento projekt implementuje rigorózní matematický izomorfismus mezi klasickými algoritmy N-částic (N-body algorithms) a kódy z algebraické geometrie:Fyzikální koncept (FMM)Algebraický koncept (Goppa/křivka)Mřížka / Prostor (Grid / Space)Body na algebraické křivce (Divizory)Potenciálové pole (Potential Field)Racionální funkce / Diferenciální formaMultipólový rozvoj (Multipole Expansion)Laurentova řada (Hlavní části) v boděStřed rozvoje (Expansion Center)Lokální parametr $t$ / Změna bázeSingularita (Singularity)Pól funkceAdaptivní hierarchie (Adaptive Hierarchy)Stupeň divizoru / Omezení rodu (Genus)Funkce (Features)🧬 Algebraická FMM: Odvození multipólových rozvojů pomocí lokálních parametrů na Goppových mřížkách.🎛️ Hranice řízené Golayovým kódem (Golay-Driven Frontiers): Využívá Hammingovu váhu ($\tau$) kódových slov Golayova kódu k dynamickému přepínání strategií procházení (DFS vs. BFS) na základě "výpočetní entropie".🧮 KAK rozklad (KAK Decomposition): Strategie rozkladu v logaritmickém měřítku pro zpracování interakčních matic.📐 Konečná geometrie (Finite Geometry): Mortonovo kódování a grafy hyperkrychlí pro validaci SSSP (Single-Source Shortest Path).🎯 ε-Ohraničená přesnost (ε-Bounded Precision): Algoritmy navržené s explicitními mezemi korekce chyb.Architektura (Architecture)hatsu-yakitori/
├── core/
│   ├── golay_frontier.scm       # adaptivní hraniční logika Golay[24,12]
│   ├── kak_decomposition.scm    # strategie KAK rozkladu
│   └── machine_constants.scm    # základní konstanty & aritmetika GF(2)
├── modules/
│   ├── fmm/
│   │   └── fmm_on_goppa_grid.scm # Implementace Goppa-FMM
│   ├── sssp/                    # Nejkratší cesta z jednoho zdroje (Single-Source Shortest Path)
│   └── boids/                   # Simulace částic
├── tools/
│   ├── fmm_classroom_rpc.scm    # Samostatné výukové demo blízkého/vzdáleného RPC
│   └── run_fmm_classroom_rpc.scm # Spustitelný vstupní bod pro výukové demo
├── tests/
│   └── fmm_tests.scm            # Smoke testy (pokrytí větví near/far)
└── dist-proof/lean4/            # Formální důkazy Lean 4
    └── HatsuYakitori/
        ├── FMM.lean              # Model důkazu sémantiky FMM
        └── HopfStructure.lean   # Struktura Hopfovy algebry na Golayových vahách
Implementační zajímavost: Hranice řízená Golayovým kódem (Implementation Highlight: Golay-Controlled Frontier)Jádrem frameworku je Adaptivní hranice (Adaptive Frontier). Místo pevně zakódovaných heuristik je simulační strategie diktována vlastnostmi Golayova kódu.Nízká váha (τ < 12): Znamená nízkou entropii/šum → režim DFS (Zásobník - Stack) pro hluboké, přesné lokální korekce.Vysoká váha (τ ≥ 12): Znamená vysokou entropii → režim BFS (Fronta - Queue) pro globální, na multipólech založené průchody.Ukázka kódu (Code Excerpt) (modules/fmm/fmm_on_goppa_grid.scm)Interakční smyčka deleguje řízení toku na politiku hranice:;; Uvnitř cartan-fmm-evaluate
(let loop ()
  ;; Vyzvedne další úlohu na základě strategie určené politikou (Zásobník vs. Fronta)
  (let-values (((level-idx updated-frontier) (adaptive-frontier-pop frontier)))
    (when level-idx
      (set! frontier updated-frontier)
      
      (let ((cell-indices (vector-ref hierarchy level-idx)))
        (unless (null? cell-indices)
          (let* ((level-center (calculate-geometric-center grid cell-indices))
                 (dist (c-abs (c-sub target-pos level-center)))
                 (is-near-field (< dist 0.5))) ; Prahová hodnota blízkosti
            
            (cond
             ;; Blízké pole (Near Field): Přímá interakce částice-částice
             ;; Odpovídá výpočtu rezidua v pólech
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
             
             ;; Vzdálené pole (Far Field): Algebraický multipólový rozvoj
             ;; P2M: Částice → Multipól (koeficienty Laurentovy řady)
             ;; M2L: Multipól → Lokální (translace báze přes binomickou transformaci)
             ;; L2P: Lokální → Potenciál (vyhodnocení řady)
             (else
              (let ((M (p2m-kernel grid cell-indices 
                                   (map (lambda (x) (list-ref charges x)) cell-indices)
                                   level-center order)))
                (let ((L (m2l-translation M level-center target-pos order)))
                  (set! total-potential (c-add total-potential (vector-ref L 0))))))))))
      
      (loop))))
Klíčové body (Key Points)Hranice spravuje pořadí procházení: Zásobník (LIFO) pro DFS, Fronta (FIFO) pro BFSOmezení řízené geometrií: is-near-field určuje přímý vs. multipólový výpočetAlgebraická interpretace:Blízké pole = diskrétní součet (póly na křivce)Vzdálené pole = Laurentův rozvoj (báze lokálních parametrů)Automatická adaptace: Golayova váha τ řídí rovnováhu mezi průzkumem a těžbou (exploration/exploitation)Instalace (Installation)Předpoklady (Prerequisites)CHICKEN Scheme 5.xEggs: srfi-1, srfi-69, srfi-95, srfi-4, srfi-133Volitelné: GHC + cabal-install pro sestavovací pipeline založenou na ShakeVolitelné (podpora HDF5): h5dump (poskytováno balíčkem hdf5-tools na Debian/Ubuntu; vývojářské hlavičky z libhdf5-dev). Pravidla Shake HDF5 (hdf5-scan) a volba --hdf5 SOUBOR používaná toky proof/SBV vyžadují h5dump. Na Debian/Ubuntu nainstalujte pomocí:sudo apt install libhdf5-dev hdf5-tools
Vydávací CI také instaluje tyto balíčky, takže běhy s povoleným HDF5 úspěšně proběhnou na runnerech založených na Ubuntu (viz .github/workflows/fmm-deb-release.yml).Hlavní veřejné moduly vystavené tímto eggem (balíčkem) jsou:machine_constants — číselné konstanty, bitové utility, pomocné funkce pro Galoisovy výškygolay_frontier — řízení hranice Golay[24,12] s invarianty odvozenými z Leankak_decomposition — jádro průchodu KAK a obal pro nejkratší cestu řízený Golayovým kódemkak_quiver_safety — klasifikace toulců (quiver classification), logika Pauliho fáze a invarianty DirectedBanachQuiverkak_physics_core — aktualizační jádro Yeeho mřížky (Yee-grid) používané fyzikální smyčkou bezpečnou vůči toulcům (quiver-safe)Sestavení ze zdrojového repozitáře (Build From a Source Checkout)Pro ověření, že se egg sestaví z aktuálního repozitáře bez jeho instalace:chicken-install -n
Pro instalaci z repozitáře do vašeho nakonfigurovaného repozitáře CHICKEN:chicken-install
Poznámky pro Windows (Windows Notes)Na Windows jsou generované instalační/sestavovací skripty spouštěny přes cmd.exe, takže běhová proměnná PATH musí obsahovat skutečné binární soubory gcc.exe a cp.exe. Je známo, že následující nastavení funguje s tímto repozitářem:$env:Path = 'C:\msys64\ucrt64\bin;C:\msys64\usr\bin;C:\tools\chicken\bin;' + $env:Path
$env:CHICKEN_INSTALL_REPOSITORY = "$env:LOCALAPPDATA\chicken-user-repo\11"
$env:CHICKEN_REPOSITORY_PATH = "$env:LOCALAPPDATA\chicken-user-repo\11;C:\tools\chicken\lib\chicken\11"

chicken-install srfi-1 srfi-69 srfi-95 srfi-4 srfi-133 records
chicken-install -n
Rychlé FMM CLI (Quick FMM CLI)Pro Linux je samostatné FMM CLI také publikováno jako oddělená řada vydání fmm-v*. Můžete buď nainstalovat jeden balíček .deb z GitHub Releases, nebo přidat repozitář APT podporovaný GitHub Pages. Toto README udržuje krátkou cestu; wiki obsahuje delší návod.Repozitář APT (APT Repository)curl -fsSL [https://yoshyhyrro.github.io/hatsu-yakitori/public.asc](https://yoshyhyrro.github.io/hatsu-yakitori/public.asc) \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg >/dev/null

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg] [https://yoshyhyrro.github.io/hatsu-yakitori](https://yoshyhyrro.github.io/hatsu-yakitori) stable main" \
  | sudo tee /etc/apt/sources.list.d/hatsu-yakitori.list >/dev/null

sudo apt update
sudo apt install hatsu-fmm
Podpisový klíč repozitáře je publikován na gh-pages/public.asc a zrcadlen na https://yoshyhyrro.github.io/hatsu-yakitori/public.asc.Přímá instalace .deb (Direct .deb Install)curl -LO [https://github.com/Yoshyhyrro/hatsu-yakitori/releases/latest/download/hatsu-fmm_0.0.1_amd64.deb](https://github.com/Yoshyhyrro/hatsu-yakitori/releases/latest/download/hatsu-fmm_0.0.1_amd64.deb)
sudo apt install ./hatsu-fmm_0.0.1_amd64.deb

hatsu-fmm --check-env
hatsu-fmm --check
hatsu-fmm --list-caps
Tato adresa URL záměrně používá releases/latest/download, takže příkaz sleduje nejnovější značku fmm-v* bez ručních úprav.Běžná spuštění (Common Runs)hatsu-fmm --help
hatsu-fmm --dry-run --grid-size 1000000 -p 12
hatsu-fmm --input examples/fmm/sample_problem.scm --benchmark --iterations 5
hatsu-fmm --benchmark --grid-size 4096 --iterations 5
Režimy (Modes)Režim (Mode)Co to dělá (What it does)Typické použití (Typical use)--helpVypíše použití CLI a příkladyRychlé připomenutí přepínačů--check-envOvěří import jádra a nahlásí konstanty strojePrvní příkaz po instalaci nebo po změnách prostředí--checkSpustí lehkou sebekontrolu (konstanty, generování mřížky a hierarchie, jedno syntetické vyhodnocení)Smoke test na novém stroji nebo CI runneru--list-capsVypíše povrch zabalených schopností (capability surface)Potvrzení, co tento výřez vydání zahrnuje--dry-runZpracuje volby a nahlásí plánované vyhodnocení bez plné zátěžeKontrola příčetnosti (Sanity-check) velkého běhu před jeho provedením--benchmarkOpakuje vyhodnocení pro měření časuPorovnání velikostí mřížky, multipólových řádů nebo vstupních souborů--explain TEMAVypíše vysvětlení pro známé běhové téma nebo omezeníZkoumání nahlášeného kódu nebo chováníCíle Shake / Důkazů (Shake / Proof targets)Některé verifikační a datové úlohy jsou vystaveny jako phony cíle Shake (spouštěné přes cabal run shake -- <cíl> nebo stack exec shake -- <cíl>). Pozoruhodné příklady:hdf5-scan: zkontroluje soubory HDF5 (např. examples/fmm/*.h5) a vytvoří build/hdf5/<název>.json obsahující výstup hlavičky h5dump -H.sbv-so-fmm: vygeneruje specifikaci SBV pro testovací prostředí důkazu FMM a spustí kontrolu podloženou SMT. Tento cíl vyžaduje řešič SMT (z3, cvc5 atd.) v PATH, když běží ověřování.Pro předání datové sady HDF5 do programu SBV použijte --hdf5 <soubor> před názvem cíle. Příklad:stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
Hlavní volby (Main Options)Volba (Option)Význam (Meaning)Výchozí / poznámka (Default / note)-p, --precision INTCílová přesnost mapovaná na efektivní multipólový řád (ovlivňuje výpočetní náročnost)8--order INTExplicitní přepsání multipólového řádu (přepisuje mapování --precision)8-t, --threads INTPožadovaný počet vláken pracovníků (workers)Best-effort; některé platformy nebo jádra se aktuálně vrací k 1--theta FLOATNápověda přípustnosti pro oddělení blízkého/vzdáleného poleRozhraní akceptováno; toto sestavení používá výchozí limit (cutoff) 0.5--input PATHPřečte jeden problém ve formátu Scheme ze souboruPokud je vynecháno, CLI vygeneruje syntetický problém--grid-size INTPočet částic pro generovaný vstup (při generování syntetických problémů)64--target-index INTCílový index částice uvnitř generované mřížky0--hdf5 FILEPoskytne vstupní soubor HDF5 pro předání do cílů proof/SBV; také ho používá pravidlo Shake hdf5-scan pro vytvoření hlaviček JSONžádný--frontier-bits INTBity hranice řízené Golayovým kódem použité k výběru chování procházení0--iterations INTPočet opakování v režimu benchmarku3Vstupní soubor --input musí obsahovat přesně jeden prvek Scheme nejvyšší úrovně s (grid ...) a volitelně (charges ...), (sources ...) a (hierarchy ...). Fungující vzorek je zahrnut v examples/fmm/sample_problem.scm.Použití v REPL (REPL Usage)1. Golayova hranice a Lean invarianty (Golay Frontier and Lean Invariants)Modul golay_frontier je hlavním vstupním bodem pro procházení řízené Golayovým kódem. Nyní vynucuje třídy vah odvozené z Leanu {0, 8, 12, 16, 24} a antimonotónní (antitone) profil Non-Happus (20 10 0).(import golay_frontier)

(define cfg (make-adaptive-frontier #x123))

(print-golay-info cfg)
(print-galois-interpretation cfg)

(list (adaptive-frontier-mode cfg)
      (adaptive-frontier-tau cfg)
      (frontier-respects-witt-symmetry? cfg)
      (golay-valid-weight? (adaptive-frontier-tau cfg))
      (profile-strictly-antitone? non-happus-dim-profile))
Typické použití:make-adaptive-frontier vybírá stack (zásobník) nebo queue (frontu) ze zakódovaného Golayova slovafrontier-respects-witt-symmetry? kontroluje invarianty odvozené z Leanu použité v aktuální implementaciprint-galois-interpretation vytiskne odpovídající třídu orbitu M24 a interpretaci výšky2. Nejkratší cesta KAK s Golayovým řízením (KAK Shortest Path With Golay Control)KAK-apply přijímá jako graf buď hash tabulku, nebo asociační seznam. KAK-apply-golay to obaluje výběrem strategie řízeným Golayovým kódem.(import kak_decomposition srfi-69)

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
Použijte KAK-apply, když je režim procházení znám předem, a KAK-apply-golay, když chcete, aby kódové slovo rozhodlo mezi chováním podobným DFS a BFS.3. Bezpečnost toulců a invarianty DirectedBanachQuiver (Quiver Safety and DirectedBanachQuiver Invariants)Modul kak_quiver_safety nyní odráží základní konstrukce z DirectedBanachQuiver.lean.(import kak_quiver_safety)

(list (bsd-vertex-height-bound 'padic)
      (height->bsd-vertex 4.0)
      (quiver-banach-adjunction? 'affine-dual)
      (bsd-arrow-pauli-phase 'recover)
      (arrow-fv-role 'project-selmer)
      (discrete-picard-condition? '(recover project-selmer tensor-bang)))

(call-with-values
  (lambda () (pauli-conj-weight 3.0 1.0 3))
  list)
To vám dává:bsd-vertex-height-bound — kanonické výšky pro leech, padic, affine-dual, selmerheight->bsd-vertex — diskretizace zpět k nejbližšímu vrcholu BSDquiver-banach-adjunction? — identita zpáteční cesty (round-trip) z věty o adjunkci v Leanudiscrete-picard-condition? — kontrola na úrovni fází odpovídající recover + project_selmer ≡ tensor_bang (mod 4)4. Fyzikální smyčka bezpečná vůči toulcům (Quiver-Safe Physics Loop)Pro krokování Yeeho mřížky zkombinujte kak_physics_core s kak_quiver_safety:(import kak_physics_core kak_quiver_safety)

(define grid (make-yee-grid 8 8 0.01 1.0 1.0 1.0))
(define ctx  (make-quiver-context 4 'queue))

(define (graph-fn node)
  (case node
    ((0) '((1 . 1.0) (2 . 1.0)))
    ((1) '((3 . 1.0)))
    ((2) '((3 . 1.0)))
    (else '())))

(kak-apply-quiver-safe graph-fn grid '(0) ctx)
Aktuální implementace je konzervativní: regiony, které nejsou Dynkin-A, se z bezpečnostních důvodů vracejí zpět na cestu aktualizace globálního pole.Pracovní postup Shake / Cabal (Shake / Cabal Workflow)Pokud používáte sestavovací pipeline Haskell místo eggu přímo:cabal build
cabal run shake -- fmm
cabal run shake -- --module=fmm test
cabal run shake -- clean
Můžete také naplnit lokální výstupy sestavení používané historickým pracovním postupem:cabal run shake -- witt
Další příklady Shake (HDF5)# Vygeneruje výpisy hlaviček JSON ze souborů HDF5 v repozitáři (např. examples/fmm)
cabal run shake -- hdf5-scan

# Spustí důkaz SBV s daným souborem HDF5 (soubor je předán generovanému programu SBV)
# Příklad: použití zahrnutého vzorku HDF5 z tohoto repozitáře
cabal run shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
# nebo pomocí stack
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
Očekávané výstupy / chování:Výstupní soubory: build/hdf5/<název>.json — obsahuje výstup hlavičky h5dump -H pro data/<název>.h5.Pokud h5dump chybí nebo selže, pravidlo Shake vytiskne stderr a selže; nainstalujte hdf5-tools na Debian/Ubuntu.Výukové demo v učebně: Jeden požadavek, jedna odpověď (Classroom Demo: One Request, One Response)Modul tools/fmm_classroom_rpc.scm poskytuje minimální, na závislostech nezávislou vzdělávací demonstraci rozhodování "blízko vs. daleko", které řídí FMM.;; Spustit interaktivní demo:
csi -s tools/run_fmm_classroom_rpc.scm
Výstup:=== Tiny FMM Classroom RPC Demo ===

Case 1: near field
Server response: ((status . ok) (mode . near) (potential . 12.0) ...)
Explanation: near: target is close, so we add each source one by one.

Case 2: far field
Server response: ((status . ok) (mode . far) (potential . 1.09...) ...)
Explanation: far: target is far away, so we replace the group by one cluster.
Modul je samostatný (nejsou potřeba žádné kompilované eggs) a je navržen tak, aby byl čitelný pro začátečníky. Exponuje jednoduchou funkci handle-request, která zrcadlí strukturu služby ve stylu gRPC: odešli mapu požadavku, přijmi mapu odpovědi.CI / Formální verifikace (CI / Formal Verification)Repozitář používá GitHub Actions pro dvě doplňující se kontroly:Pracovní postup (Workflow)Co kontroluje (What it checks)Lean FMM Gate (lean-fmm-gate.yml)Sestaví HatsuYakitori.FMM a HatsuYakitori.HopfStructure v Leanu 4FMM Scheme smoke test (stejný pracovní postup)Spustí csi -s tests/fmm_tests.scm na Ubuntu pomocí CHICKENLean gate na úrovni typů dokazuje, že jak větev vzdáleného pole (multipól), tak větev blízkého pole (přímý součet) FMM správně aktualizují potenciál. Tyto důkazy se nacházejí v dist-proof/lean4/HatsuYakitori/FMM.lean.Proč to používat? (Why Use This?)Tento projekt je navržen pro výzkum, reprodukovatelnou verifikaci a výuku. Kombinuje experimentální algebraickou formulaci rychlé multipólové metody s verifikační pipeline založenou na Shake, abyste mohli jak prototypovat numeriku, tak provádět formální kontroly.Formální kontroly a kontroly podložené SMT: Lean důkazy pro klíčové invarianty jsou doplněny SBV/SMT verifikací (přes cíle Shake) pro vlastnosti spustitelných souborů a konzistenci numerických specifikací.Reprodukovatelné experimenty: hdf5-scan, sbv-so-fmm a zahrnuté vzorky HDF5 vám umožňují spouštět stejné benchmarky a kontroly lokálně nebo na CI.Algebraická FMM: Reprezentace na Goppově mřížce vystavuje alternativní multipólové báze, translační operátory a příležitosti k prozkoumání periodických/eliptických hraničních schémat.Vhodné pro výzkum a výuku: Modulární CHICKEN eggs a malé výukové demo RPC zpřístupňují hlavní myšlenky pro přednášky a laboratorní cvičení.Praktická kontrola: Hraniční politiky řízené Golayovým kódem poskytují interpretovatelný ovladač pro chování při procházení a ohraničený průzkum přes vrstvu KAK.Poznámka: Integrace HDF5 je určena pro předávání skutečných datových sad do toku důkazu/verifikace. Použijte --hdf5 <soubor> k předání datové sady cílům SBV nebo spusťte hdf5-scan pro vytvoření výpisů JSON hlaviček k inspekci.Poznámky k výkonu (Performance Notes)Nejvhodnější pro grafy nebo mřížky s hierarchickou lokalitouB v KAK-apply a KAK-apply-golay je aktuálně parametr meze, ale zjednodušená implementace používá řízení hranice více než metrické prořezávání (metric pruning)max-steps obvykle končí v rozsahu 5 až 10 pro průzkumné běhykak-apply-quiver-safe aktuálně upřednostňuje správnost před agresivní lokální specializací, když typ toulce není zjevně Dynkin-ABudoucí směřování (Future Direction)Rozšířit výukové demo RPC o přijímání JSON přes stdin, čímž se logika blízko/daleko stane volatelnou z jakéhokoli jazyka jako učební cvičení.Rozšířit make-goppa-grid z jednotkové kružnice (rod $g=0$) na eliptické křivky (Elliptic Curves) (rod $g=1$) za účelem zpracování periodických okrajových podmínek (PBC) přes Weierstrassovy $\wp$-funkce, což poskytne jednotnou algebraickou alternativu k Ewaldově sumaci.Opravit nesouvisející Lean moduly (WittFoundation, HidaArikiKoikeNotes), aby bylo možné provádět CI důkazy celé knihovny.
