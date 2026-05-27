# Matematihkalaš Duogaš

## Motiva: Morton Jorgga rájes Lie-joavkuide

### Morton Jorgga go Hierarkalaš Guorahallama

**Morton jorgga** (Z-eatnagoahtun-kåavŧje) lea eaktagiella-täppeme kåavŧje, mii sadja olggolašvuođa maŋŋebealde maŋŋel ovtta geažes:

```
  y
  3 | 12 13 14 15
  2 |  8  9 10 11
  1 |  4  5  6  7
  0 |  0  1  2  3
    +-------------> x
```

Koardináttat leat ceakcu-barggu maŋŋel:
- $(x, y) = (2, 3)$ → `x = 10₂, y = 11₂` → Morton = `1101₂ = 13`

### Maŋŋel Morton Jorgga Mielddisbuođa Lie-Struktuurii

Morton jogga soamežideapmi:
1. **Hierarkalaš binaara-čeakcu-struktuura** (kvadraatčeakcu/oktačeakcu)
2. Juohke tahkos $k$, eakta lea guorahallama $2^k \times 2^k$ selliin
3. Tahko-tahko-siirren = **guoǧa-jurddašan-barggan** $x \mapsto 2x$

Koardináttat $(x_k, y_k)$ tahkos $k$ asahit eatnagálgi:

$$
(x_{k+1}, y_{k+1}) = 2 \cdot (x_k, y_k) + (\delta_x, \delta_y)
$$

Dás lea **eanetlogu-guoǧa-jurddašan-joavkku** dievva:

$$
g = \begin{pmatrix} 2 & 0 & \delta_x \\ 0 & 2 & \delta_y \\ 0 & 0 & 1 \end{pmatrix}
$$

### Eatnalogu-joavkkuide rájes KAK-Guorahallama-guolui

Dát eatnalogu-guoǧa-jurddašan-joavkku $\mathrm{Aff}(2)$ duođasta **Iwasawa guorahallama** $G = KAN$:

$$
\begin{pmatrix} 2 & 0 & \delta_x \\ 0 & 2 & \delta_y \\ 0 & 0 & 1 \end{pmatrix}
= \underbrace{\begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix}}_{K}
\underbrace{\begin{pmatrix} e^{a} & 0 & 0 \\ 0 & e^{a} & 0 \\ 0 & 0 & 1 \end{pmatrix}}_{A}
\underbrace{\begin{pmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{pmatrix}}_{N}
$$

gos:
- $K$: girkken (maŋŋeba-direkšuvnna)
- $A$: guoǧa-jurddašeapmi (hoavva hierarkalaš tahko-spiira $k$ maŋŋel $a = k \ln 2$)
- $N$: siirren (bárggejeažes geažes)

### Eanetlogu Geažes Bargagii

Mii kode-lohkos:
- **Cartan-koefišieanttat** $a_k = \exp(k \ln B / n)$ leat Morton-hierarka-tahkuide jorgga-spiirran
- **Golay-koadat** dieđihit $K$ oassi (maŋŋeba-strategiija-válljen)
- **Joavkkeguorahallama** maŋŋeba-barggan $N$ oassi (bárggejeažes-siirren)

Jid: **Morton jorgga = KAK-guorahallama-ovdal**

Guohton duođa lea dás: mii čoargi "hierarkalaš dieđuid-struktuura" lea aktan Lie-teoriija-duogalašvuođa eaktagielemielddisbuođa.

---

## Searvemielddisbuođa-guorahallama-dahkken

### Frontiera-státa-spiira go Module

Maŋŋet $\mathcal{S}$ **frontiera-státa-spiira** sidjiide bargga spiiras. Maŋŋet $\mathcal{S}$ ii dás maiddá dieđu-gihca, muhto struktureramaš spiira masa lea **tahko-sierahallan-spiirrat**:

$$
\mathcal{S} \simeq \bigoplus_{k=0}^{n} V_k
$$

gos juohke $V_k$ duođasta státa-spiira guorahallama-tahkos $k$. Dát oarragielemielddisbuođa goaba hierarkalaš struktuura KAK guorahallama maŋŋel.

### Semigruoppa Dievva ja Frontiera-Bargagat

Frontiera-ođastusmekanisma jährrata **semigruoppa dievva**:

$$
\mathcal{F} \subset \mathrm{End}(\mathcal{S})
$$

gos $\mathcal{F}$ lea maŋŋeba-oassat juohke frontiera-bargagii (bidja, viedjje, heajja). Concretely, maŋŋet:

- **Bidja-bargagi** $\pi: \mathcal{S} \times \mathcal{N} \to \mathcal{S}$, gos $\mathcal{N}$ lea nođa-spiira
- **Viedjje-bargagi** $\rho: \mathcal{S} \to \mathcal{N} \times \mathcal{S}$
- **Heajja-bargagi** $\mathrm{R}: \mathcal{S} \times \mathcal{E} \to \mathcal{S}$, gos $\mathcal{E}$ duođasta giera-heajjamit

Dát bargagat dieđihit šearbamielddisbuođa seakta maŋŋel semigruoppa-struktuura bargga.

### Golay-Dieđihan-Vahačoahkkin

Golay $[24, 12]$ koaguhaš duođasta **dieđihan-paramettar**:

$$
\tau = \frac{w_H(\text{codeword})}{24} \in [0, 1]
$$

gos $w_H$ duođasta Hamming-maŋŋel. Dát paramettar $\tau$ jährrata **jođa-boažoš-diedda-heammaš** guoktelohkun frontiera-esehallama guorahallamaide:

$$
\mathcal{F}_\tau = (1 - \hat{\tau}) \cdot \mathcal{F}_{\text{stack}} + \hat{\tau} \cdot \mathcal{F}_{\text{queue}}
$$

gos $\hat{\tau}$ lea normalizaretuvvon maŋŋel. Guoktelohkun eatnalogut:

- **$\tau \approx 0$ (uhca entropia)**: Stack-vuođa DFS joavkkeguorahallama, maŋŋeba-gielemielddisbuođa (heaŋga-barggan)
- **$\tau \approx 1$ (maŋŋeba entropia)**: Queue-vuođa BFS joavkkeguorahallama, maŋŋeba-gierdá (geažes-barggan)

Dát diedda-heammaš ii leat maiddá heurihkalaš—duođasta **baskkis-vahačoahkkin** esehallama-spiiras frontiera-dievvaide.

### KAK Guorahallama ja Cartan-Maŋŋelit

KAK guorahallama $G = KAK$ searvea-maŋŋeba-Lie-joavkkus duođasta **Cartan-koefišieanttat** $a_k \in \mathfrak{a}$, gos $\mathfrak{a}$ lea Cartan-searvea-algebra. Mii bargga-spiiras:

$$
a_k = \exp\left(\frac{k \ln B}{n}\right), \quad k = 0, 1, \ldots, n
$$

Dát koefišieanttat jährrata **guoǧa-jurddašan dievva** juohke tahko-spiirrahe:

$$
A \curvearrowright V_k, \quad v \mapsto e^{a_k} v
$$

Guoǧa-jurddašeapmi koadá **maŋŋeba-skalala-jođamit**: gierak tahkos $k$ leat fuddagaš geažes-ođastusa maŋŋel maŋŋelit máŋŋel $a_k$.

### Joavkkeguorahallama Jorgga go Searvemielddisbuođa

Guohton duođa lea dás: **joavkkeguorahallama jorgga ieža lei searvemielddisbuođa** dieđihan-algebra. Formálalaš, maŋŋet jährrata kåavŧje:

$$
\Phi: \{0,1\}^{12} \to \mathrm{Rep}(\mathcal{F})
$$

gos $\{0,1\}^{12}$ lea Golay-dieđihan-spiira ja $\mathrm{Rep}(\mathcal{F})$ lea frontiera-searvemielddisbuođa-kategoriija. Šearbamielddisbuođa:

$$
\text{Golay koaguhaš} \longrightarrow \tau \longrightarrow \text{Frontiera-moavda} \longrightarrow \text{Joavkkeguorahallama jorgga}
$$

jährrata **searvemielddisbuođa-árvvan joavkkeguorahallama-strategiija**, gos:

$$
\text{Joavkkeguorahallama jorgga} \in \mathrm{Rep}(A \rtimes \mathcal{F})
$$

Dás $A$ duođasta Cartan guoǧa-jurddašan-dievva ja $\mathcal{F}$ frontiera-semigruoppa, maŋŋebadahkamin semi-direkšan struktuuran.

### Lie-Algebra-Maŋŋel Dieđihan

Lie algebra $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{a} \oplus \mathfrak{k}$ duođasta **maŋŋel-spiira-guorahallama** $\mathfrak{a}$-maŋŋel. Juohke frontiera-státa $s \in V_k$ maŋŋeba maŋŋel:

$$
\lambda_k = k \cdot \alpha
$$

gos $\alpha$ lea fuohtatagat maŋŋel. Cartan dievva de searbamielddisbuođa dás oarragielemielddisbuođa:

$$
A \cdot s \in V_k \implies \|A \cdot s\| = e^{\langle \lambda_k, a \rangle} \|s\|
$$

Dás jährrata jođamit **geometralašvuođa searvea-skaala** skaalaide, mielddisbuođa maŋŋeba-sievenat Dynkin-ligaid.

### Kategoriija-Vahačoahkkin

Kategoriija-vahačoahkkin maŋŋel, maŋŋet hukseme funktor:

$$
\mathcal{T}: \mathbf{Golay} \to \mathbf{Rep}(\mathcal{F})
$$

gos:
- $\mathbf{Golay}$ lea Golay-koadat-kategoriija Hamming-gierdá-morfismaiguin
- $\mathbf{Rep}(\mathcal{F})$ lea frontiera-searvemielddisbuođa-kategoriija

Dás funktor lea **jurddašan maiddá ii täielit**: eaktot koavat seammá Hamming-maŋŋelguin jährrat isomorfa joavkkeguorahallama-strategiijat, muhto jođahus ii dás galbba leat.

### Duogaš: Searvemielddisbuođa-Teorija-Ođastus

Dát fagasduođa searbamielddisbuođa golmma vahačoahkkima:

1. **Algebralaš**: Frontiera-bargagat jährrat semigruoppa searbea-spiirraid maŋŋel
2. **Geometralaš**: Cartan guorahallama duođasta logaritmalaš guoǧa-jurddašeapmi tahkuide
3. **Dieđuhan-teorija**: Golay koadat dieđihit interpolašuvnna ekstremalalaš searvemielddisbuođaide

Joavkkeguorahallama bargagi jáhrata **searvemielddisbuođa-dieđihan-jođamit** $\mathcal{S}$ maŋŋel, Lie-algebra-maŋŋelit muŋŋel jođamit-vahvaleabpiid ja dieđuhan-teorija-parametrat válljen jođamit-suorggus.

---

## Formálalaš FMM Státa-Modealla

*Dás gaibba almmagiella-fagas vieres konkrehta типa-teorija-modealla FMM.lean files. Buohccet máŋŋebealgat dás gaippa direkten inductiija-typaide ja -struktuuraide dás files.*

### Álggos Maŋŋebealdagat

FMM ođastus bargá guoktelohkun primitiiva kompleksa typaide:

$$
\texttt{GoppaPoint} = \mathbb{C}, \qquad \texttt{Potential} = \mathbb{C}.
$$

Nođat Goppa-ramiid maŋŋel lea kompleksa koardináttat; potentiiálat (oakkonda ja dan guorahallama geažes
leat kompleksa vahvaleabpet.

### Nođa-Joavkkeguorahallama ja Eanetlogu-Struktuurra

Modealla jährrata **joavkkeguorahallama-struktuurra** joavkkeguorahallama-tahkaide. Hiernodagat dás strukturan:

- **Root-tahkoguorahallama**: hierarchical deavdistus buozain-čeakkáid $\ell \in \{0, 1, \ldots, n\}$
- **Nođa-geometriija**: boazu $B$ (šearbema-joavkkeguorahallama), raadius $r_\star$ (eaktan-logu-joavkkeguorahallama), ja heardi $z_j$ (joavkkeguorahallama-koordináttat)

Juohke tahko $\ell$ duođasta joavkkeguorahallama nođaide $N_\ell = \lceil B^{\ell+1} \rceil$ (diskretiziera maŋŋeba-skaala).

### Potentiála-Dieđihan-Struktuura

Deaivvi potentiála $\phi(z)$ lee:

$$
\phi(z) = \phi_{\text{near}} + \phi_{\text{far}}
$$

gos:
- $\phi_{\text{near}}$ lea joavkkeguorahallama gierdá (direkta vahvaleappi) läpedieđut
- $\phi_{\text{far}}$ lea joavkkeguorahallama jieža (multipola-vahvaleappi) läpedieđut

### Multipola-Luggu-Struktuurra

Multipola-lugut $M_p$ (pole-jähjga $p$) lea:

$$
M_p^{(\ell, c)} = \sum_{j \in \text{nođat}(\ell, c)} q_j (z_j - z_c)^p
$$

gos $z_c$ lea boazu-gasku ja $q_j$ lea oakkonda nođas $j$.

### Lokala-Paneele-Lohkun-Luggut

Lokala paneele-lohkun lugut $L_p$ (pole-jähjga $p$) lea:

$$
L_p^{(\ell, c)} = \sum_{k=p}^{\infty} \binom{k}{p} \frac{M_p^{(\ell', c')}}{(z_T - z_{c'})^{k+1}}
$$

gos $(z_T - z_{c'})$ lea gierdá vahven ja gieržža vahven.

---

## Konkrehta Orahallama Vahačoakin

Lean module `FMM.lean` gaskkusta guoktelohkun **minimaalaš orahallama** maŋŋebadahkamin masine-čeakcu guorjeldupmi guoktelohkun kernel-tahkuide. Dás maiddá válddelohkui konkrehta-barggain gierdá fagasduođa.

### Jieža-Boazu Orahallama (`smallOracle`)

**Deavdit.** Rami $= [1, 2] \subset \mathbb{C}$, ovta boazu oakkonda-tahkogis $0$, oakkonda $q_0 = 1$, $q_1 = 0$, deaivve-tahkogis $1$ (ii, $z_T = 2$). Barggain: $p = 1$, $r_\star = 1/2$, Golay-maŋŋel $w_0$ (jid $\tau = 0 < 12$, frontiera = stack).

**Geometralaš čeakcu.** Boazu-gasku lea $z_0 = 1$, ja $d = |z_T - z_0| = 1 \geq r_\star = 1/2$, jid boazu lea **jieža-boazu**.

**P2M.** Maŋŋel $p = 1$ ja $\delta = z_0 - z_0 = 0$:

$$
M_0 = q_0 \cdot (z_0 - z_0)^0 = 1.
$$

**M2L.** Maŋŋel $z_T - z_0 = 1$:

$$
L_0 = \frac{(-1)^0 \binom{0}{0}}{(z_T - z_0)^1} M_0 = \frac{1}{1} \cdot 1 = 1.
$$

**Jahte.** $\phi = 0 + L_0 = 1$, čeakcu Lean theorem `smallOracle_execution_totalPotential` maŋŋel:

$$
\texttt{smallOracleUpdatedState}.\texttt{totalPotential} = 1.
$$

### Gierdá-Boazu Orahallama (`smallNearOracle`)

**Deavdit.** Seammá rami ja oakkonda, muhto $r_\star = 2$, jid $d = 1 < r_\star$: **gierdá-boazu**.

**Direkta vahvaleappi.**

$$
\phi_{\text{near}} = \frac{q_0}{z_T - z_0} = \frac{1}{2 - 1} = 1.
$$

**Jahte.** $\phi = 0 + 1 = 1$, čeakcu Lean theorem `smallNearOracle_execution_totalPotential` maŋŋel:

$$
\texttt{smallNearOracleUpdatedState}.\texttt{totalPotential} = 1.
$$

### CI Gate

Guoktelohkun orahallama lea šearbama ovta Lean theorem `smallBranchCoverage_ci_gate`,
maŋŋel juođaha gierdá ja jieža orahallama bargga guorjeldupmi ja vahaca potentiála $1$.

Dás gate bargá juohke dieđastastuđ ja suokčá regressiijat gierdá/jieža-suorggus logic,
P2M/M2L pipelinnen, ja potentiála-searbamielddisbuođa-logalašvuođa seaktas.

---

## Šearbamielddisbuođat Klasihkalaš Teoriijii

### Suhta Jergga-Systemii

Guorahallama-tahkot $\{V_k\}$ luoibaš hukseme **jergga-spiirrii** Cartan guorahallama. Cartan koefišieanttat $a_k$ leat rolla **jergga-maŋŋelit**, dieđihin mahte vahvalaš juohke tahkot maŋŋeba joavkkeguorahallama-jorgga.

Klasihkalaš Lie teorija jergga $\alpha \in \Phi$ dieđihit:

$$
[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] \subseteq \mathfrak{g}_{\alpha+\beta}
$$

Seammá vahtas, mii frontiera-bargagat dieđihit:

$$
\pi_k \circ \pi_\ell \subseteq \pi_{k+\ell} \quad (\text{mod šearbamielddisbuođa-seaktat})
$$

Weyl-joavkku dievva permuteret jergga; seammá vahtas, eaktot Golay koadat permuteret joavkkeguorahallama-strategiijat vahtas searbamielddisbuođa-struktuurra searvamielddisbuođa.

### Hausdorff Gierdá ja Metrihkalaš Geometriija

Logaritmalaš gierdá guorahallama-tahkuide duođasta **Hausdorff gierdá** vahačoahkkima metrihkalaš spiirraid. Guoktelohkun kompakt-spiirraid $A, B \subset \mathcal{M}$, Hausdorff gierdá lea:

$$
d_H(A, B) = \max\left( \sup_{a \in A} d(a, B), \sup_{b \in B} d(b, A) \right)
$$

Mii Cartan koefišieanttat $a_k$ duođast approksimaašuvnna-hierarka:

$$
d_H(V_k, V_{k+1}) \approx a_{k+1} - a_k = a_k(e^{\ln B / n} - 1)
$$

Dás geometralaš struktuura searbamielddisbuođa **metrihkalaš topologiija** státa-spiira, maŋŋeba tahkot resoluret vahca gierdá.

### Fast Multipola Method (FMM) Analogiija

Maŋŋeba-tahko-struktuura parallela **FMM hierarka**:

- **Gierdá-dievvat** (direkta logu) vahca skalaide hukseme maŋŋeba $k$ árvvat
- **Jieža-dievvat** (multipola-vahvaleappi) jieža skalaide hukseme maŋŋeba $k$ árvvat

Golay dieđihan muŋŋe **siiret-raadius** dás regiimaide:

$$
r_{\text{siiret}} \sim \frac{1}{\tau} \cdot r_{\text{boazu}}
$$

Maŋŋeba entropia ($\tau \to 1$) loavvá joavkkeguorahallama (jieža-dominansa), vahtas uhca entropia ($\tau \to 0$) loavvá gierdá-vahvaleappi (gierdá-dominansa).

Formála modealla dás pinnastuvvo konkrehta šresholda $\tau = 12$ (`FrontierMode.ofTau`), jid
abstrakt "siiret-raadius" formula jáhrata decidable prediktahan $\texttt{GolayWeight}$.

---

## Barggalaš Duođa

### Algoritma-Komplekšiija

Searvemielddisbuođa-teorija-struktuura čeakču barggalaš komplekšiija. Joavkkugis $n$ nođaguin ja $m$ gieraguin:

- **Spiira-komplekšiija**: $O(n)$ frontiera-státa searbamielddisbuođa tahkuide
- **Maŋŋel tahko**: $O(m \cdot \log B)$ gierdá-heajjamit
- **Goallat maŋŋel**: $O(m \cdot \log B \cdot \text{sievaldat})$, gos sievaldat dieđihit $\tau$

Golay koaguhaš jährrata **konstanta-faktor-geažes** (koaguhaš 12 bihttat) muhto duođasta eksponentiála strategiija-spiira: $2^{12} = 4096$ oktavuođa joavkkeguorahallama-moavdat.

### Searbamielddisbuođa ja Čeakčamielddisbuođa

Cartan guoǧa-jurddašeapmi searbamielddisbuođa **numbaralaš searbamielddisbuođa** skaala guorahallamaide. Jährrata kondisašuvnna-numbari:

$$
\kappa_k = \frac{a_n}{a_k} = B^{(n-k)/n}
$$

Maŋŋel $B$ válljen guorahallamii (typalaš $B \approx 2$–$10$), maŋŋet searbamielddisbuođa:

$$
\kappa_k \leq B \quad \forall k
$$

Dás čeakču oabbá jođamit-jođamit, searbamielddisbuođa gierdá-estimátat jähttet vahva maiddá maŋŋeba heajjamit.

### Adoptiviteapmi ja Searvea-Tunen

Golay-dieđihan-interpolašuvnna duođasta **adaptiva algoritma-dievva**:

- Uhca-entropia vahta-logut vahvalet **exploitashuvnna** (rápida konvergenša vahvaleabpi bidja)
- Maŋŋeba-entropia vahta-logut vahvalet **jođamit** (joavkkaguorahallama čeakčamielddisbuođa-spiira)

Dás jährrata **searvea-tunen-mekanisma**: algoritma automatihkalaš ođastu strategiija vahta-logu siseargumeahtun struktuuran, koadastuvvo Golay-maŋŋelaguin.

---

## Maŋŋebadahkamin Direkšuvnnat

### Quantum Analogiijat

Searvemielddisbuođa-teorija-fagasduođa duođasta luoibaš **quantum-ođastahusat**:

$$
\mathcal{S}_{\text{quantum}} = \mathcal{H}_1 \otimes \mathcal{H}_2 \otimes \cdots \otimes \mathcal{H}_n
$$

gos juohke $\mathcal{H}_k$ lea Hilbert-spiira. Golay dieđihan maŋŋel dás maiddá **quantum joavkkeguorahallama-strategiijat** unitaara operašuvnnat $\mathrm{SU}(d)$.

### Maŋŋeba Kategoriijat

Searbealmolašuvnna semigruoppa-jagiin **maŋŋeba kategoriijaide** (2-kategoriijat, $\infty$-kategoriijat) maŋŋel vahta **meta-tahko dieđihan**: ii maiddá joavkkeguorahallama jorgga válljen, muhta válljen strategiijat válljen strategiijaide.

### Masine-Oahppun Šearbamielddisbuođa

Golay koaguhaš jährrata **latenta-spiira** joavkkeguorahallama-strategiijaide. Dát spiira maŋŋel maŋŋebadahkama:

- **Reinforcement oahppun**: optimizeret $\tau$ válljen vahta-logu karakteristiikkaheadjaiguin
- **Meta-oahppun**: oahpput kåavŧje vahta-logu gierdá optimála Golay koadaiguin
- **Neural arhitehtuura jođa**: geažes Golay-maŋŋelit dieđihan neađđa-topologiija jođama

---

## Válljagat

1. **Lie Joavkut ja Algebraat**: Humphreys, J. E. (1972). *Introduction to Lie Algebras and Representation Theory*
2. **Koadat-Teorija**: MacWilliams, F. J., & Sloane, N. J. A. (1977). *The Theory of Error-Correcting Codes*
3. **Barggalaš Geometriija**: de Berg, M., et al. (2008). *Computational Geometry: Algorithms and Applications*
4. **Fast Multipola Methods**: Greengard, L., & Rokhlin, V. (1987). "A Fast Algorithm for Particle Simulations"
5. **Eakta-Täppeme Kåavŧjat**: Sagan, H. (1994). *Space-Filling Curves*
6. **Geometralaš Algebra**: Doran, C. J. L., & Lasenby, A. N. (2003). *Geometric Algebra for Physicists*. Cambridge University Press. — Čeakču spinor ja rotor vahačoahkka $\mathrm{SU}(2)$ ja $\mathrm{SO}(n)$ dievvaide maŋŋel $K$ oassi KAK guorahallama, ja duođasta koordinátta-várralaš vahačoahkka maŋŋeba-vector graderinne parallela tahko-sierrahallama-guorahallama $\mathcal{S} \simeq \bigoplus_k V_k$.
7. **Lean 4 / Mathlib**: Lean FRO (2024). *Lean 4 Theorem Prover and Mathlib4*

---

**Dokumeantta Stáda**: Draft v1.2
**Maŋŋebadahkamin**: 2026-05-24
**Lisenša**: CC BY-SA 4.0
