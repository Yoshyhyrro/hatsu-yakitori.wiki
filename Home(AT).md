# Hatsu Yakitori

**Hatsu Yakitori** ist eine experimentelle Scheme-Bibliothek, die den Schnittpunkt von *Geometrischer Zerlegung*, *Codierungstheorie* und *Kontrollfluss* erforscht.

Sie implementiert eine adaptive algorithmische Frontier, die zwischen den Strategien *DFS (Stack)* und *BFS (Queue)* wechselt – basierend auf der Entropie der Informationsbits des *Golay-Codes*. Diese Logik wird auf die KAK-Graphzerlegung (Cartan) und die Fast-Multipole-Methode (FMM) auf Goppa-Gittern angewendet. Die Kernalgorithmen sind mit **Lean 4** und der Mathlib-Bibliothek formal verifiziert.

## FMM Debian-Paket

Für Linux gibt es jetzt eine separate spin-off Release-Linie mit einem standalone FMM-CLI. Das aktuell veröffentlichte Paket ist `hatsu-fmm_0.0.1_amd64.deb` auf der Release-Seite `fmm-v0.4.1`.

  https://github.com/Yoshyhyrro/hatsu-yakitori/releases/tag/fmm-v0.4.1

Installierte Pfade:

* ausführbare Datei: `/usr/bin/hatsu-fmm`
* Paketnotizen: `/usr/share/doc/hatsu-fmm/README.Debian`

### Schnellstart

```bash
curl -LO https://github.com/Yoshyhyrro/hatsu-yakitori/releases/download/fmm-v0.4.1/hatsu-fmm_0.0.1_amd64.deb
sudo apt install ./hatsu-fmm_0.0.1_amd64.deb
hatsu-fmm --check-env
hatsu-fmm --check
```

### Wichtige Befehle

```bash
hatsu-fmm --help
hatsu-fmm --check-env
hatsu-fmm --list-caps
hatsu-fmm --check
```

`--check-env` prüft Kernel-Import und grundlegende Umgebungswerte.
`--check` führt eine leichte Selbstdiagnose über Konstanten, Gittererzeugung, Hierarchieerzeugung und einen synthetischen FMM-Lauf aus.

Beispielausgabe von `--list-caps`:

```text
INFO[CAPS001]: command-modes=compute,help,check-env,list-caps,dry-run,benchmark,check,explain
INFO[CAPS002]: runtime=CHICKEN Scheme
INFO[CAPS008]: c-abi=not-packaged-in-this-slice
INFO[CAPS009]: input=generated-or-s-expression-file
```

Beispielausgabe von `--check-env`:

```text
INFO[ENV001]: fmm-cli-version=0.1.0
INFO[ENV002]: machine-epsilon=<platform value>
INFO[ENV003]: kernel-import=ok, sample-grid-size=8
INFO[ENV004]: default-near-field-cutoff=0.5
```

Beispielausgabe von `--check`:

```text
INFO[CHECK001]: machine-epsilon is available and positive
INFO[CHECK005]: FMM evaluation returned a numeric complex pair
INFO[CHECK006]: summary passed=5 failed=0
```

### Aktuelle Grenzen

* Laufzeit: `CHICKEN Scheme`
* `--threads` wird akzeptiert, die Ausführung bleibt aber derzeit single-threaded
* `--theta` wird aus Interface-Stabilitätsgründen akzeptiert, der Evaluator nutzt aber weiterhin den eingebauten cutoff
* ohne `--input` fällt das CLI auf ein synthetisches Problem zurück
* ein C ABI wird in diesem Paket nicht ausgeliefert

## Grundlegende Konzepte

Die Bibliothek baut auf drei theoretischen Grundpfeilern auf:

> **Mathematische Vertiefung:** Die formalen Definitionen, Lean-Lemmas und konkreten Orakel-Beispiele hinter diesen drei Konzepten sind im [Mathematical Background](Mathematical-Background) dokumentiert.

### 1. Adaptiver Golay-Frontier

Herkömmliche Graphdurchlauf-Algorithmen legen sich üblicherweise auf eine bestimmte Datenstruktur (Stack oder Queue) fest. Diese Bibliothek führt den `make-adaptive-frontier` ein, der seinen Modus dynamisch anhand des Hamming-Gewichts $\tau$ einer `info-bits`-Ganzzahl auswählt.

Die Umschaltgrenze liegt bei **$\tau = 12$**, was der Dodekad-Codewortklasse entspricht. Die fünf Gewichtsklassen $\{0, 8, 12, 16, 24\}$ sind die einzigen Nicht-Null-Gewichte im erweiterten binären Golay-Code:

| $\tau$ (Golay-Gewicht) | Golay-Klasse | Frontier-Modus | Durchlaufstrategie |
| :--- | :--- | :--- | :--- |
| 0 | Leeres Codewort ($w_0$) | Stack | DFS |
| 8 | Oktade ($w_8$) | Stack | DFS |
| 12 | Dodekad ($w_{12}$) | Queue | BFS |
| 16 | Oktaden-Komplement ($w_{16}$) | Queue | BFS |
| 24 | Volles Trägerset ($w_{24}$) | Queue | BFS |

Diese Grenze ist in Lean 4 formal verifiziert:

```lean
def FrontierMode.ofTau (tau : ℕ) : FrontierMode :=
  if tau < 12 then .stack else .queue
```

Die Grundidee: ein niedriges Hamming-Gewicht steht für niedrige Entropie (dünn besetzte Information) und erfordert eine fokussierte Tiefensuche. Ein hohes Hamming-Gewicht steht für hohe Entropie (dicht besetzte Information) und profitiert von der ebenenweisen Breitensuche.

Die fünf Gewichtsklassen sind im 11-dimensionalen affinen Raum unterscheidbar, mit einem minimalen paarweisen Abstand von $4/3$ (Hida-Eigenwert-Verhältnis bei $p = 3$). Die Orbitgrößen $\{1, 759, 2576, 759, 1\}$ ergeben zusammen $2^{12} = 4096$ Codewörter.

### 2. KAK-Zerlegung (Cartan)

Zu finden in `core/kak_decomposition.scm`.

Implementiert einen ebenenweisen Graphzerlegungs-Algorithmus unter Verwendung von *Cartan-Logarithmusraum-Koeffizienten*.

* **Eingabe:** Adjazenzgraph, Quellknoten und Schranke $B$.
* **Logik:** Verwendet den adaptiven Frontier zur Abstandsausbreitung. Kantengewichte werden bei jedem Zerlegungsschritt mit Cartan-Koeffizienten ($a_k$) skaliert.
* **Ausgabe:** Eine Hash-Tabelle mit kürzesten Abständen, die von der geometrischen „Krümmung" der Zerlegungsebenen beeinflusst werden.

Die Cartan-Koeffizienten auf jeder Zerlegungsebene spielen eine ähnliche Rolle wie die Ordnung der Multipolentwicklung in der FMM — beide steuern die Approximationsgüte bei einem gegebenen geometrischen Maßstab.

### 3. FMM auf dem Goppa-Gitter

Zu finden in `modules/fmm/fmm_on_goppa_grid.scm`.

Eine Implementierung der *Fast-Multipole-Methode* auf einer geometrischen Konfiguration, die als *Goppa-Gitter* bekannt ist (Punkte, die auf dem Einheitskreis der komplexen Ebene verteilt sind). Die Reihenfolge der Zellenauswertung (Nahfeld vs. Fernfeld) wird vom Golay-Frontier gesteuert.

#### Gitterkonstruktion

Das Goppa-Gitter platziert $N$ Punkte gleichmäßig auf dem komplexen Einheitskreis:

$$point_k = e^{2\pi ik/N} = \cos(2\pi k/N) + i \cdot \sin(2\pi k/N)$$

Implementiert als `(cons (cos θ) (sin θ))`-Paare, wobei die gesamte komplexe Arithmetik (`c-add`, `c-sub`, `c-mul`, `c-div`, `c-pow`) über handgeschriebene cons-Paar-Operationen abgewickelt wird. Die Parameter $q$ und $m$ in `make-goppa-grid` sind für eine künftige Goppa-Code-Parametrisierung reserviert.

#### Entscheidung: Nah- oder Fernfeld

Für jede Hierarchiezelle wird der Abstand vom Zielpunkt zum Zellmittelpunkt berechnet und mit dem Zulässigkeitsradius (Standard: 0,5) verglichen:

```scheme
(dist (c-abs (c-sub target-pos level-center)))
(is-near-field (< dist 0.5))
```

Formal ist das Nahfeld-Prädikat definiert als:

```lean
noncomputable def FmmInput.isNearField (input : FmmInput) (cell : FmmCell) : Prop :=
  input.cellDistance cell < input.config.admissibilityRadius
```

Dieses Prädikat steuert die Kernel-Zweigauswahl: Nahfeldzellen verwenden direkte Summation (`directSum`), Fernfeldzellen die Multipolentwicklung (`multipole`). Die Äquivalenz ist maschinell verifiziert:

```lean
step.kernelBranch = .directSum ↔ cellDistance < admissibilityRadius
```

#### Nahfeld-Zweig: Direkte Summation

Für jede Quellindex in der Zelle (ausgenommen das Ziel selbst):

```scheme
val = charge_s / (target-pos - source_pos)
total_potential += val
```

Mathematisch: $\phi_{\text{near}} = \sum_i q_i / (z_{\text{target}} - z_i)$

#### Fernfeld-Zweig: P2M (Partikel zu Multipol)

Das $k$-te Multipolmoment akkumuliert Quellbeiträge:

$$M_k = \sum_i q_i \cdot (z_i - \text{center})^k \quad k = 0, 1, \dots, \text{order}-1$$

Scheme-Implementierung in `p2m-kernel`:

```scheme
(do ((k 0 (+ k 1))) ((= k order))
  (let* ((term-pow (c-pow delta k))
         (term (c-mul q-complex term-pow)))
    (vector-set! M k (c-add (vector-ref M k) term))))
```

Formal verifiziert als `FmmInput.p2mCoeffs` in Lean, mit dem Beweis, dass die Länge des Koeffizientenvektors genau `order` beträgt.

#### Fernfeld-Zweig: M2L (Multipol zu Lokal)

Die lokalen Koeffizienten werden über eine Binomialtranslation berechnet:

$$L_j = \sum_k M_k \cdot (-1)^k \cdot C(j+k, k) / (z_{\text{target}} - z_{\text{center}})^{j+k+1}$$

wobei $C(n,k)$ der Binomialkoeffizient ist. Der Beitrag zum Potential ist der nullte lokale Koeffizient $L[0]$. Formal:

```lean
noncomputable def MultipolePayload.leadingLocalCoeff (payload : MultipolePayload) : Potential :=
  payload.localCoeffs.getD 0 0
```

#### Auswertungsschleife

1. Frontier mit allen Hierarchieebenen initialisieren
2. Solange Frontier nicht leer:
    * Ebene entnehmen (Stack $\to$ LIFO, Queue $\to$ FIFO)
    * Zellmittelpunkt und Abstand zum Ziel berechnen
    * Wenn Nahfeld $\to$ direkte Summation über Zellquellen
    * Wenn Fernfeld $\to$ P2M dann M2L, $L[0]$ akkumulieren

Das Golay-Gewicht von `info-bits` bestimmt, ob die Ebenenweitergabe DFS (niedrige Entropie, tiefste Zellen zuerst) oder BFS (hohe Entropie, ebenenweise Verarbeitung) folgt. Das Gesamtpotential nach jedem Schritt erfüllt:

```lean
updatedState.totalPotential = previousPotential + delta
```

Diese additive Inkrement-Eigenschaft ist für beide Zweige maschinell verifiziert.

## Mathematische Grundlagen

*Dieser Abschnitt gibt einen kompakten Überblick. Die vollständige Herleitung — einschließlich Cartan-Koeffizienten, KAK-Zerlegung, Frontier-Operatoren und P2M/M2L-Pipeline — findet sich im [Mathematical Background](Mathematical-Background).*

### Galois-Höhenfunktion

Die Bibliothek verwendet eine **Galois-Höhenfunktion**, um die Darstellungsdimension auf einer logarithmischen Skala zu messen, normiert auf die $\text{M}_{24}$-Wirkung:

$$h(n) = 8 \cdot \frac{\log(n)}{\log(24)}$$

Wesentliche bewiesene Eigenschaften:

* $h(0) = 0, h(24) = 8$ (= `galoisHeightBound`)
* Monotonie für positive Argumente: $a \le b \to h(a) \le h(b)$
* Nicht-Negativität: $h(n) \ge 0$ für alle $n$
* Beschränktheit: $h(n) \le 8$ für $0 < n \le 24$
* Yang-Baxter-Kompatibilität: $h(\gcd(m,n)) \le \min(h(m), h(n))$

Die logarithmische Skalierung kodiert eine Halbstabilitätsbedingung: Nur Darstellungen mit polynomialem Wachstum (Zykluslänge $\le 24$) liegen im halbstabilen Locus der projektiven torischen Varietät, die mit $\text{M}_{24}$ assoziiert ist.

### Unterscheidbarkeit der Oktaden-Gewichte

Die Standard-Golay-Gewichte $\{0, 8, 12, 16, 24\}$ werden auf Höhenwerte $\{0, 8/3, 4, 16/3, 8\}$ abgebildet. Diese sind im 11-dimensionalen affinen Raum unterscheidbar, mit minimalem paarweisem Abstand:

$$|h(w_1) - h(w_2)| \ge 4/3 \quad \text{für verschiedene Standardgewichte } w_1, w_2$$

Die Schranke $4/3$ ist das **Hida-Eigenwert-Verhältnis**, das aus dem Ariki-Koike-Parameter $r = 3$ hervorgeht (zyklotomische Verzweigung bei $p = 3$, mit $e = 2, f = 4$).

Die Komplementinvolution $w \mapsto 24 - w$ erfüllt:

$$h(w) + h(\text{complement}(w)) = 8$$

Der Dodekad $w_{12} = 12$ ist der einzige Fixpunkt dieser Involution. Die palindromischen Orbitgrößen $\{1, 759, 2576, 759, 1\}$ bestätigen die Symmetrie des Gewichtszählers.

### Bezug zur Codierungstheorie

Das starre Tripel von $\text{M}_{24}$ hat Konjugationsklassen der Ordnungen 2, 3 und 8 mit den Größen 276, 1288 und 759. Die Klasse der Ordnung 8 enthält genau 759 Elemente und stimmt mit der Orbitgröße der Oktade überein. Die Komplementinvolution ist mit der zyklotomischen Verzweigung verträglich: $e_2 \cdot e_3 = 4 \cdot 2 = 8 = \text{galoisHeightBound}$.

## Formale Verifikation

Die Kernalgorithmen sind in **Lean 4** mit der Mathlib-Bibliothek in zwei Dateien formal verifiziert:

### MachineConstants.lean

* `GolayWeight` — induktiver Typ mit fünf Konstruktoren $\{w_0, w_8, w_{12}, w_{16}, w_{24}\}$, `DecidableEq`- und `Fintype`-Instanzen
* `galoisHeight` — logarithmische Höhenfunktion mit Beweisen für Nicht-Negativität, Monotonie und Yang-Baxter-Kompatibilität
* `octadHeight_wellSeparated` — Satz über die minimale Trennschranke $4/3$ durch vollständige Fallunterscheidung in 25 Fällen
* `octad_distinguishability` — Unterscheidbarkeit in $\mathbb{A}^{11}$ übersteigt die numerische Toleranz $1\text{e}-10$
* `affine_embedding_injective` — Injektivität der affinen Einbettung auf Standardgewichten
* `GolayWeight.height_add_complement_height` — Komplementsymmetrie $h(w) + h(S(w)) = 8$
* `GolayWeight.total_codewords` — $1 + 759 + 2576 + 759 + 1 = 2^{12}$ verifiziert mittels `native_decide`

### FMM.lean

* `FmmEvalState.WellFormed` — Zustandsinvariante, die `frontierMode` und `golayWeight` über `pushLevel`- und `popLevel`-Operationen erhält
* `FmmDirectSumUpdate` / `FmmMultipoleUpdate` — zweigspezifische Aktualisierungsrelationen mit Beweisen zum Potentialinkrement
* `FmmExecution` — einheitliche Ausführungsrelation, die beide Zweige abdeckt
* `FmmTransition` — semantische Hülle, die Nah- und Fernfeld-Übergänge mit geometrischen Abstandszeugen unterscheidet
* `initialState_wellFormed` — der Anfangszustand (alle Ebenen ausstehend, Potential null) erfüllt das Korrektheitsprädikat
* `smallOracle_ci_gate` — CI-Schranke für das minimale Fernfeld-Orakel: ein-schrittiger Ablauf erreicht $\text{totalPotential} = 1$
* `smallNearOracle_ci_gate` — CI-Schranke für das minimale Nahfeld-Orakel: Schritt der direkten Summation erreicht $\text{totalPotential} = 1$
* `smallBranchCoverage_ci_gate` — beide CI-Schranken gemeinsam, mit konkreter Zweigabdeckung

Wesentliche verifizierte Implikationen:

```lean
step.kernelBranch = .directSum  ↔  cellDistance < admissibilityRadius
step.kernelBranch = .multipole  ↔  admissibilityRadius ≤ cellDistance
updatedState.totalPotential = step.nextState.totalPotential + delta
```

## Module

### Core

* `kak_decomposition.scm`: Hauptlogik für KAK-apply und Frontier-Verwaltung.
* `golay_frontier.scm`: (Abhängigkeit) Logik zur Berechnung von Entropie/tau aus info-bits.

### Extensions

* `fmm_on_goppa_grid.scm`: Wendet die Kernlogik auf physikalische/mathematische Simulationen an.

### Lean-4-Beweise

* `HatsuYakitori/MachineConstants.lean`: Golay-Gewichtstheorie, Galois-Höhenfunktion, Oktaden-Unterscheidbarkeit.
* `HatsuYakitori/FMM.lean`: FMM-Zustandsmodell, Korrektheit der Zustandsinvariante, Kernel-Zweigkorrektheit.

## Verwendungsbeispiele

### Ausführen einer KAK-Zerlegung

```scheme
(import kak_decomposition)

;; Einen einfachen Graphen definieren
(define my-graph (alist->hash-table '((A . ((B . 1.0) (C . 2.0)))
                                      (B . ((D . 1.0)))
                                      (C . ((D . 5.0)))
                                      (D . ()))))

;; Zerlegung mit Golay-Steuerung ausführen
;; 0 Bits = Niedrige Entropie (τ=0) = Stack-Modus (DFS)
(define-values (dists tau adaptive-front)
  (KAK-apply-golay my-graph '(A) 10.0 5 0))
```

### Ausführen einer FMM-Simulation

```scheme
(import fmm_on_goppa_grid)

;; Demo ausführen, die den Unterschied zwischen
;; niedriger Entropie (DFS) und hoher Entropie (BFS) zeigt
(demo-cartan-fmm)
```

Die Demo erstellt ein Goppa-Gitter mit 64 Punkten (Einheitskreis), organisiert Quellen in vier Hierarchieebenen und wertet das Potential bei Index 0 unter zwei Golay-Konfigurationen aus:

**Durchlauf 1: Niedrige Entropie (Stack/DFS)**
`info-bits = 0` $\to$ $\tau = 0$ $\to$ Stack $\to$ tiefste Ebene wird zuerst verarbeitet

**Durchlauf 2: Hohe Entropie (Queue/BFS)**
`info-bits = #xFFF` $\to$ $\tau = 12$ $\to$ Queue $\to$ ebenenweise Verarbeitung

Beide Durchläufe berechnen dasselbe Gesamtpotential; lediglich die Verarbeitungsreihenfolge unterscheidet sich.

## Abhängigkeiten

Dieses Projekt ist in **Chicken Scheme** geschrieben.

* `srfi-1` (Listen)
* `srfi-69` (Hash-Tabellen)
* `srfi-133` (Vektoren)
* `chicken base/format/sort`

Die Lean-4-Beweise hängen von **Mathlib** ab (insbesondere `Mathlib.Data.Complex.Basic` und `Mathlib.GroupTheory.GroupAction.Iwasawa`).