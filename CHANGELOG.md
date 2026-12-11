# Changelog

All notable changes to ZYpsilon. Dates are release dates. · [Italiano](#italiano) · [中文](#中文)

## 1.3.4 — 2026-12-11

### Added
- **Move the drawing on the sheet** in axonometry and perspective (also in the Intersection Lab): drag the drawing; dashed guides show its distance in millimetres from the four sides of the frame (steps of 5 mm), double-click puts it back in the centre. In the 3D view the picture plane and the ground plane follow the sheet.
- **Drawing sequence** in every axonometry example, now also for the cone and the cylinder (circumscribed square, diagonals, medians and the eight points of the circle) and with the shadow as the last step.
- **Geometric entities**: a line can lie in **both planes α and β** (it is their line of intersection; its traces are where the traces of the planes meet). Available for r and for s.
- **Examples**: lines of intersection of two planes (general and ⊥ VP, ⊥ HP and ⊥ VP, ⊥ VP and ⊥ LP, general and ⊥ LP), two intersecting lines, a point on a line, a pentagonal prism in general position, a hexagonal prism in reduced cavalier axonometry.

### Changed
- **Crowded letters**: when the point letters are dense they get smaller; if they still overlap they are left out (the point stays).
- **Letters in perspective** follow the same rules as in orthogonal projections and axonometry: they avoid the construction lines and the other labels, and shrink and disappear with the zoom; the same holds for T1, T2…, D1, D2, P, PT and O.
- **Axonometry examples** open in the standard views (the same as the preset buttons).
- **Intersection Lab**: the *Letters* selector appears only when there is a choice (letters of the intersection to show).
- **Geometric entities**: point P, line r and line s share the same *Position* menu and the wording of belonging (*Lies on r*, *Lies in α*, *Lies in α and β*, *Intersects r*, *Parallel to r*).
- **Preview** in the corner: only the plane symbols (VP, HP, LP), so the whole drawing is always visible.
- Terminology reviewed and harmonised in English, Italian and Chinese.
- **Examples menu** revised: 50 configurations; the frontal perspective compositions replace the central ones.

### Fixed
- Changing the length of an edge in the vertex card resizes the solid again (also in the Intersection Lab).

## 1.3.3 — 2026-12-07

### Added
- **Drawing sequence** (button on the drawing sheet, with Back / Next / Play, a step counter and a caption): the construction is shown step by step, in the order in which it is drawn by hand, with the active step highlighted. Available in orthogonal projections (solids with an inclined base, sections with a cutting plane, base cases), in oblique and orthogonal axonometry and in perspective. Cylinder in perspective, cone and the other solids keep their construction as in 1.3.1.
- **Sphere, step by step** in the three projections: Monge (6 steps); oblique axonometry (7 steps, folded meridian plane and parallels, with the triangle on the vanishing direction D∞); orthogonal axonometry (5 steps); perspective (9 steps: horizontal sections with their envelope, squares parallel to the picture plane, and a **profile** that gives the heights of the sections). In perspective the sphere has a single construction (central, with P, D and D′); the frontal and accidental cases coincide.
- **Three-point perspective** (tilted picture plane): the **side profile** is drawn beside the image, turned so that the picture plane is vertical, and the **plan is folded below the ground line**. Heights are carried across from the profile to the traces T1, T2 … and abscissae up from the plan, with the visual rays from O and O′ to the vanishing points. This replaces the two small panels on the left.

### Changed
- **Perspective**: the horizon line is continuous; the distance points D and D′ mark the diagonal of the cube's base both in the perspective and in the folded plan; only the vanishing points used by the lines of the solid are drawn.

### Fixed
- **Intersection Lab** in planometric, reduced planometric and military axonometry: the letters of the curve points in the 3D view were drawn far from the points; they now sit beside them.

## 1.3.2 — 2026-12-05

### Added
- **Intersection Lab**: vertices, edges and faces are selected **in the 3D view only** (not on the sheet), in orthogonal projections, axonometry and perspective; the selection is highlighted at the right place in the 3D view and, as an overlay, in the image.
- **Intersection Lab**: three sliders rotate the solid about the **absolute axes of the scene** (X, Y, Z).
- **Drawing sheet with a format**: zoom and pan (buttons + wheel/drag), as in the sheet without a format.

### Changed
- **Point letters** are always 7 pt on the sheet; the 10 pt / 7 pt button is removed. In the sheet without a format the letters scale with the zoom and are hidden when the drawing becomes too small.
- The *Letters* and *Zoom* buttons no longer overlap in any view (letters above, zoom below).
- The plane titles (PV, PL, PO…) are always placed outside and above the letters of the vertices, never mixed with them.

### Fixed
- Editing the coordinates of a selected vertex moves the object again; at the limit of the allowed region a message explains why the value cannot be reached.
- Intersection Lab: the names of geometric entities (P, r, s, α, β, traces) no longer stay scattered in the 3D view when switching from an entity example to the lab.
- Selection highlights in axonometry and perspective were invisible or misplaced when the picture plane was tilted.

## 1.3.1 — 2026-12-02

### Added
- **Examples menu by topic**: 67 configurations taken from descriptive-geometry textbooks, grouped as *Orthogonal projections*, *Solid compositions*, *Sections*, *Interpenetrations*, *Geometric entities and plane figures*, *Axonometry*, *Perspective* and *Shadows*. All measures are whole centimetres. The menu stays open until it is closed (×, Esc or the button again), so the configurations can be compared one after another; the one on screen is highlighted. Every example opens in the split view, 3D on the left and the drawing sheet on the right.
- **Shadows on the orthogonal-projection sheet, constructed as by hand**: for every vertex the light ray in both projections down to the ground line, with its reference line; the shadow points named Aₒ and Aᵥ; the virtual shadow beyond the ground line (dashed) where the shadow passes from one plane to the other; the light direction r″ r′ next to the ground line. Cone: tangents to the base circle from the shadow of the apex and the separating generators. Sphere: the separating great circle with eight numbered points and their shadows.
- **Sections of cylinder, cone and sphere**: the points used in the construction are numbered 1, 2, 3… in every view and in the folded true shape.
- **Intersection Lab in perspective**: frontal and accidental perspective of compositions of up to four solids (not three-point perspective), with hidden edges seen from the viewpoint.
- **Intersection Lab**: the projecting rays of every vertex of every solid are shown in the 3D view (and the reference lines on the sheet).
- A prism lying on a lateral face keeps its position in frontal and accidental perspective.

### Fixed
- **Projection lines**: two examples of 1.3.0 switched the projection lines off, and they stayed off in every mode; examples no longer change what is shown.
- **Intersection Lab**: the *Orthogonal projections* button under the red heading is back.
- The sheet notice about a construction outside the border has a general text in orthogonal projections and axonometry, and a specific one in perspective.

## 1.3.0 — 2026-12-01

### Added
- **Three families of objects** under the projection types: *Solids*, *Plane figures* and *Geometric entities*.
- **Plane figures**: square, rectangle, triangle, pentagon, hexagon, octagon and circle, in every projection, with measures in centimetres (side, base, diameter). *Isolate segment* shows one side on its own, with the line that contains it, its traces and its three projections; *Back to the figure* (top right of the 3D view) restores the figure.
- **Geometric entities** (orthogonal projections): point P, lines r and s and planes α and β, all defined by their traces. Relations: P free, on r or on s; r free, in α or in β; s free, meeting r, parallel to r, in α or in β. Plane position buttons: general, ⊥ HP, ⊥ VP, ⊥ LP, ∥ HP, ∥ VP, ∥ LP and *Through r and P* (with the auxiliary line a). *What happens* lists the conditions of belonging. The projection planes extend as far as the traces, the entities are named in 3D and their projections stay on the planes when the planes are folded. The drawing fits the sheet by default; *Exact cm* draws it at 1:1, centred, with a notice if it does not fit.
- **Circles in every projection**: in orthogonal projections four lettered points on the diameter perpendicular to the projecting rays (the widest diameter); in axonometry (except planometric and military) eight points — four on the diameters and four on the diagonals of the circumscribed square.
- **Cylinder and cone in perspective, built as by hand.** Each circle is drawn from its circumscribed square, with medians, diagonals and eight points (four on the cross, four on the cross turned 45°). In accidental perspective the square turns with the viewpoint, so that one diameter stays perpendicular to the line from O to the centre; its sides and diagonals have their own traces and vanishing points (F1, F2, Fd, Fd′). In frontal perspective the square stays frontal (P, D, D′). Traces now come only from the square, not from the polygon used to draw the curve.
- **Apparent contour of cylinder and cone**: the two contour generators in orange, named in 3D, and the tangent planes that define them — the line V–O down to V1 on the base plane (cone) or O′ under O (cylinder), the tangents to the base circle and the rays O–K, O–S. On the sheet the tangent points K′ and S′ are constructed with a line perpendicular to the picture plane (vanishing point F3, the principal point) and a line parallel to a side of the square, and a **measuring line** carries the true height of the apex (or of the top base) on a trace. *What happens* explains why the contact is along two lines and not along a circle.
- **Sphere in perspective, built as by hand**: circumscribed cube with one face perpendicular to the line O–centre; three mid-plane squares with medians, diagonals and eight points each; the great circle (blue) and the **contact circle** of the tangent cone from O (orange), built with its own square and both named in 3D; *What happens* gives their distance r²/d. Rays from O reach every constructed point, and only those.
- **Perspective sheet**: the folded plan below the ground line, the traces T1, T2 … with their heights, the visual rays from the folded viewpoint (O) and the principal point; the whole construction is centred on the sheet, with a notice if it does not fit. *Folded plan* switch: when it is off, a **pilot plan** appears top left, with the edges extended to their traces, numbered traces, vanishing points and principal ray. Under every trace on the ground line its **distance from the foot of the principal point** (PT, S) is written, to transfer it from the pilot plan. Three-point perspective: a left panel with the side elevation (picture plane seen edge-on) and the pilot plan.
- **Intersection Lab**: up to four solids (A, B, C, D); *Move together* lock, also for a solid and the cutting plane; click a vertex, an edge midpoint or a face centre and orient that edge or face parallel or perpendicular to a projection plane; numbers on the points of the intersection.
- **Link with QR code**, and an **Examples** menu with ready-made configurations.
- *Letters and numbers* 10 pt / 7 pt: size of the point labels on the sheet (true size in the PDF).

### Changed
- **Frontal and accidental perspective**: the solid's z axis stays vertical — heights parallel to the picture plane and perpendicular to the horizontal plane; only the base turns. The solid tilts only in three-point perspective, where it is the picture plane that tilts (*What tilts* appears only there).
- **Cylinder, cone, sphere and circle** have no rotation about their own axis; the sphere has no orientation at all, so its points always lie on the great circles parallel to the projection planes.
- *Advanced mode* is now called **Composition**.
- Orthogonal projections: an *Orthogonal projections* button under its red heading, like the other families (*General position* in Composition).
- Lighter construction lines and heavier object lines in every drawing.
- Language review of the new texts in English, Italian and Chinese.

### Fixed
- Oblique axonometry: the generators of cylinder and cone now join the right points of the two circles.
- Monge: when the planes are folded, the projections stay on their planes, the solid fades out gradually and the construction lines on HP, VP and LP remain.

## 1.2.3 — 2026-11-23

### Added
- **Search engines and AI assistants**: Italian, English and Chinese landing pages (`/it/`, `/en/`, `/zh/`), `sitemap.xml`, `robots.txt`, `llms.txt`, language alternates (hreflang) and structured data (JSON-LD) on the home page.

### Changed
- **The app now opens on orthogonal projections, "Faces parallel to the planes"** (it used to open on accidental perspective). Links and scenes saved earlier open exactly as before.
- **Cutting plane**: when switched on it appears tilted 30° to the horizontal plane, perpendicular to the vertical plane and rising from left to right as seen from the picture plane. In the free cutting plane (axonometry, perspective) rotation 0° now means exactly this position; scenes saved before 1.2.3 are converted automatically.
- **Horizontal picture plane**: the cutting plane now ends just above the solid instead of extending far beyond it; the black ground line is drawn on the lower edge of the picture plane.
- **Horizontal picture plane**: in the oblique axonometries where the picture plane lies on the horizontal plane (planometric, lowered planometric, military) the horizontal plane (floor and grid) coincides with the picture plane and is no longer drawn; the *Horizontal plane* checkbox is hidden in these views.

## 1.2.2 — 2026-11-23

### Added
- **Drawing sheet** in every mode (ZYpsilon and Intersection Lab). The *Sheet* button chooses A4, A3 or A2, landscape or portrait. All measures (sliders, readouts, distances from the planes) are in **centimetres** and the drawing is 1:1. Orthogonal projections: the sheet is divided in four by the ground line and the LP axis — VP top left, LP top right, HP bottom left (PV · PL · PO in Italian, VP · LP · HP in English, 正立面 · 侧立面 · 水平面 in Chinese); folding the planes shows the sheet with its border (20 mm binding margin on the left, 10 mm elsewhere) in space. Axonometry and perspective: the picture plane is the sheet; in perspective it also shows the ground line, the horizon line, the principal point, the observer's point of view folded onto the horizon and the vanishing points (the distance points for a frontal perspective). In the 3D view the folded projection planes keep their colour; the drawing board (border, axes, plane abbreviations, format) lives only in the sheet space.
- **Lay out** button, next to the sheet-format button. In perspective it centres the whole construction (figure, ground line, horizon, folded station point, vanishing points) without moving the solid; in the other modes it positions the solid so that each view sits in the middle of its quadrant (orthogonal projections) or the image in the middle of the border.
- **Sheet advice instead of automatic scaling**: the drawing is never rescaled automatically. A short notice appears only when something does not fit the border — the solid views (it says how much the measures would have to be reduced, e.g. 1:2 or halved, or which larger sheet would do), the construction lines (folding, horizon, vanishing points, station point), or the drawing is simply not centred (use *Lay out*) — and disappears as soon as everything is inside. It is not printed in PNG/PDF.
- **Measure limits calibrated on A3** (hexagonal prism, side = height, as reference): orthogonal projections 2–15 cm, axonometry 3–14 cm, perspective 5–30 cm.
- **Fixed bottom-centre bar**, always centred (it only moves to the left on very narrow windows): layouts, **Download** (*Image (PNG)* or *PDF*) and **Link**, which moved there from the top right.
- **PDF export**: the page is the chosen sheet format (A3 landscape if none); the ZYpsilon mark and website sit inside the border, bottom right, and are a clickable link that reopens the very drawing in the PDF (same scene, language, sheet format and layout). Scenes (links and Save/Open) now also keep the selected sheet. The PNG carries the same mark.
- **Click a vertex** (orthogonal projections, in ZYpsilon and in the Lab), in space or on its PV/PO/PL images: a card shows its exact distances from the three projection planes in cm and lets you type new values — the solid moves accordingly (in the Lab, the solid the vertex belongs to, or both for points of the intersection curve).
- **Intersection Lab — generatrices**: points of the curve that fall on a face of a solid and not on an edge get their **generic line**, drawn thin, dashed and green (on a pyramid from the apex through the point to the base perimeter, on a prism parallel to the axis from base to base), in the three views, in the 3D view and on the sheet; it follows the *Construction lines* option.
- Touch screens and interactive whiteboards work: one finger rotates, two fingers pan and zoom (already the case; now documented).

### Changed
- **Start language**: the application opens in the browser language — Italian, Chinese, or English for any other language. A language chosen with the selector is remembered; `?lang=it|en|zh` force one (this replaces the 1.2.1 behaviour, always English).
- **Nomenclature of points, checked against textbooks in the three languages**: Italian — every point is a capital letter: space points A, projections A′ (PO), A″ (PV), A‴ (PL), rabatted point (A), images on the picture plane A\*, A\*′, A\*₀ (lower case stays for lines, Greek letters for planes); English and Chinese (GB convention) — space points in capitals, projections in lower case a (H), a′ (V), a″ (W). In Chinese the points are Latin letters A, B, C … (the characters 甲乙丙 are no longer used for points).
- **Line hierarchy on the drawing sheet** (Lab sheet, its 3D view and the standard sheet): construction lines (projectors, arcs, generatrices) are thin, light and continuous; projection outlines are darker and heavier; hidden edges stay dark and dashed.
- **Intersection Lab — centring**: the centre of a solid is the point at half its height on the axis through the centre of its base figure, so a solid no longer shifts when it is rotated about its axis. *Centre the two solids* makes the two centres coincide at the centre of the projection planes.
- **Intersection Lab — starting scene**: a square prism with a horizontal axis (parallel to the ground line, turned 45°) and a vertical hexagonal prism, centres coincident.
- **Intersection Lab — letters**: same format as the standard app (monospace 600, crimson with white halo, small dot, letter next to its point on the outer side of the figure); the same colours and size in the 3D view (space points dark, projections crimson). One yellow and one blue for solids A and B on every control of the left column; the *Centre* button is neutral.
- **Sections of composite solids (the ZYpsilon logo solid)**: when the section is folded onto the projection plane, every sectioned piece is shown in true shape, not only the first one; no letters are drawn on it.
- **Cookie notice**: after *Decline* the application keeps working and a short notice confirms that statistics are off, with a link to change the choice. Without consent no Analytics script is loaded and no request is sent (verified: first visit, decline, accept then decline).
- **Texts**: README (English, Italian, Chinese), the *Licences, use and privacy* page, the page description and the Zenodo/GitHub metadata describe the drawing sheet, PDF export and Intersection Lab.

### Fixed
- **Intersection Lab colours**: in some positions (including the default scene) the visible pieces of a face were computed twice, so the colours of the two solids overlapped and flickered in the images on the projection planes; coplanar faces of the two solids also flickered in the 3D view. Visible pieces are now computed without duplicates and never overlap; on coplanar faces the first solid wins and the two solids are drawn as separate meshes.
- *Lay out* in axonometry and perspective now centres vertically on the border (a unit slip had shifted the figure).

## 1.2.1 — 2026-11-22

### Changed
- The application always opens in English (the browser language is no longer used); `?lang=it` and `?lang=zh` open it in Italian or Chinese.
- The image panel starts collapsed; the starting solid is the cube, and the Intersection Lab starts with a cube (A) and a hexagonal prism (B).
- Chinese interface: points are named 甲, 乙, 丙 … (then 子, 丑 … ) in every projection, in the drawing sheet and in the Intersection Lab; projections are written 甲′ (HP), 甲″ (VP), 甲‴ (LP). The projection planes are named 正立面, 水平面, 侧立面 instead of V, H, W; no Latin "OX" on the ground line.

## 1.2.0 — 2026-11-22

### Added
- **Intersection Lab**: a teaching mode for the interpenetration of two solids by the cutting-plane method. Two solids (A, B) with their own axis, rotation and position; a cutting plane parallel to HP, VP or LP that can be animated; red dots at the crossings of the two section outlines, a node trail, and the curve of interpenetration built point by point in orthogonal projections and axonometry, with lettered points. Sliders accept typed values; *Centre the two solids*; *Colour* mode; the horizontal plane can be hidden.
- **Vanishing line of the light rays** (dashed) through FL and FL′ in the perspective shadow construction.
- Chinese interface for the lab (toggle "相贯实验室", logo tag "实验室"); full English, Italian and Chinese strings for every new control.
- `README.zh.md` (Chinese) and this changelog.

### Changed
- Shadow construction shows only the light rays through the vertices that bound the shadow outline, not every edge.
- Language review of English, Italian and Chinese: terminology, spelling and punctuation, and per-language notation of letters (points, planes, traces).
- In the Intersection Lab, letters that touch are moved apart automatically (a small, bounded shift) and drawn slightly smaller, so every point stays readable.
- `index.html` falls back to `vendor/three.min.js` when cdnjs cannot be reached, so the page also works offline.
- README rewritten in English first, with Italian and Chinese versions; Zenodo and GitHub metadata in English.

## 1.0.0 — 2026-11-20
First public release: Monge projections, orthogonal and oblique axonometry, perspective, shadows, sections, measures, save/open and shareable links, interface in three languages, PolyForm Noncommercial 1.0.0.

---

## Italiano
**1.3.4** — **Spostamento del disegno nel foglio** in assonometria e prospettiva (anche nel laboratorio di compenetrazione), con le guide che danno la distanza in millimetri dai lati della squadratura; nella vista 3D quadro e piano orizzontale seguono il foglio. **Sequenza di disegno** in tutti gli esempi di assonometria, anche per cono e cilindro e con l'ombra. **Enti geometrici**: una retta può appartenere **ad α e a β** (è la loro retta d'intersezione); punto, rette r e s hanno lo stesso menù *Posizione* con i termini dell'appartenenza. Lettere: rimpiccioliscono quando sono fitte e, in prospettiva, seguono le stesse regole di proiezioni ortogonali e assonometria. Selettore *Lettere* del laboratorio solo quando c'è una scelta; anteprima con le sole sigle dei piani; esempi di assonometria nelle viste standard; terminologia rivista nelle tre lingue; menù Esempi rivisto (50 configurazioni, con le rette d'intersezione di due piani, le rette incidenti e il punto su una retta). Corretto: la lunghezza di uno spigolo modificata nella scheda del vertice ridimensiona di nuovo il solido.

**1.3.3** — **Sequenza di disegno** (tasto sul foglio, con Indietro / Avanti / Riproduci, numero del passo e didascalia): la costruzione si vede passo per passo, nell'ordine in cui si disegna a mano, con il passo attivo evidenziato; disponibile nelle proiezioni ortogonali (solidi con base inclinata, sezioni con piano di taglio, casi di base), nelle assonometrie oblique e ortogonali e in prospettiva. **Sfera passo per passo** nelle tre proiezioni: Monge (6 passi), assonometria obliqua (7 passi, piano meridiano ribaltato e paralleli, con il triangolo sulla direzione D∞), assonometria ortogonale (5 passi), prospettiva (9 passi: sezioni orizzontali con inviluppo, quadrati paralleli al quadro e **profilo** per le altezze delle sezioni); in prospettiva la sfera ha una sola costruzione (centrale, con P, D e D′): frontale e accidentale coincidono. **Prospettiva a tre punti di fuga**: il **profilo laterale** sta di fianco all'immagine, ruotato in modo che il quadro sia verticale, e la **pianta è ribaltata sotto la linea di terra**; le quote si portano dal profilo alle tracce T1, T2 … e le ascisse dalla pianta, con le visuali da O e O′ verso i punti di fuga (sostituisce i due piccoli riquadri a sinistra). **Prospettiva**: linea d'orizzonte continua; i punti di distanza D e D′ segnano la diagonale della base del cubo sia in prospettiva sia nella pianta ribaltata; si disegnano solo i punti di fuga usati dalle linee del solido. **Correzione**: nel laboratorio di compenetrazione, in planometrica, planometrica ribassata e militare, le lettere dei punti della curva nello spazio 3D comparivano lontano dai punti.

**1.3.2** — **Laboratorio di compenetrazione**: vertici, spigoli e facce si selezionano **solo nella vista 3D** (in proiezioni ortogonali, assonometria e prospettiva), con l'evidenziazione nel punto giusto; tre cursori ruotano il solido attorno agli **assi assoluti della scena**. **Foglio con formato**: zoom e spostamento come nel foglio senza formato. Lettere sempre a 7 pt (tasto 10/7 eliminato), tasti *Lettere* e *Zoom* non più sovrapposti, titoli dei piani (PV, PL, PO…) sempre sopra le lettere dei vertici. Niente più lettere degli enti geometrici sparse nel 3D passando al laboratorio. Corretta la modifica delle coordinate di un vertice selezionato.

**1.3.1** — Menù **Esempi per tipologia**: 67 configurazioni tratte dai libri di geometria descrittiva (proiezioni ortogonali, composizioni, sezioni, compenetrazioni, enti e figure piane, assonometria, prospettiva, ombre), misure in centimetri interi; il menù resta aperto finché non lo si chiude e ogni esempio si apre in vista divisa, 3D a sinistra e foglio a destra. **Ombre sul foglio delle proiezioni ortogonali costruite come a mano**: raggi in entrambe le proiezioni fino alla linea di terra con il richiamo, punti d'ombra Aₒ e Aᵥ, ombra virtuale tratteggiata dove l'ombra passa da un piano all'altro, direzione della luce r″ r′; cono con le tangenti e le generatrici di separazione, sfera con il cerchio di separazione e otto punti. Sezioni di cilindro, cono e sfera con i punti numerati. **Laboratorio di compenetrazione in prospettiva** centrale e accidentale, con i raggi di proiezione di tutti i vertici nella vista 3D. Corretti: linee di proiezione spente da due esempi della 1.3.0; tasto *Proiezioni ortogonali* nel laboratorio.

**1.3.0** — Tre famiglie di oggetti: *Solidi*, *Figure piane* (quadrato, rettangolo, triangolo, pentagono, esagono, ottagono, cerchio, con *Isola il segmento*) ed *Enti geometrici* (punto, rette e piani definiti dalle tracce, con le condizioni di appartenenza in «Cosa succede» e i tasti di posizione del piano). Circonferenze con 4 punti sul diametro massimo in Monge e 8 punti in assonometria. Cilindro, cono e sfera in prospettiva costruiti come a mano: quadrato circoscritto (che ruota con il punto di vista nell'accidentale, frontale nella frontale) con mediane, diagonali, 8 punti, tracce e fughe; generatrici di contorno con i piani tangenti (V1, O′), costruzione di K′ e S′ e retta di misura delle altezze; sfera con cubo circoscritto, circonferenza massima e circonferenza di contatto. Foglio prospettico con pianta ribaltata o pianta pilota, tracce numerate con la distanza da PT, pannello con alzato laterale nella prospettiva a quadro inclinato. Nella frontale e nell'accidentale l'asse z del solido resta verticale; niente rotazione sul proprio asse per cilindro, cono, sfera e cerchio. Lab di compenetrazione fino a 4 solidi, con lucchetto e orientamento di spigoli e facce. Link con QR code, menu *Esempi*, *Modalità avanzata* rinominata *Composizione*.

**1.2.3** — L'app si apre sulle proiezioni ortogonali «facce parallele ai piani» (i link e le scene salvate si aprono come prima); **piano di taglio**: compare inclinato di 30° rispetto a PO, ortogonale a PV e crescente da sinistra a destra (nel piano libero, rotazione 0° = questa posizione; le scene salvate prima vengono convertite), e nelle assonometrie con quadro orizzontale termina appena sopra il solido; **quadro orizzontale** (planometrica, planometrica ribassata, militare): il piano orizzontale coincide con il quadro e non viene disegnato, la linea di terra è sul bordo basso del quadro; pagine di presentazione in italiano, inglese e cinese, sitemap, `llms.txt` e dati strutturati per i motori di ricerca.

**1.2.2** — Nuovo **foglio da disegno** in tutte le modalità (tasto *Foglio*: A4, A3 o A2, orizzontale o verticale; misure in centimetri, disegno in scala 1:1, squadratura visibile quando si ribaltano i piani), con **Impagina** accanto al formato; il disegno non viene mai ridotto o ingrandito in automatico: un breve avviso compare solo se qualcosa non entra e scompare quando è tutto dentro; limiti delle misure tarati su A3. Barra fissa al centro in basso con **Scarica** (PNG o **PDF** nel formato del foglio, con marchio e sito cliccabili che riaprono proprio quel disegno) e **Link**; le scene conservano il foglio. Clic su un vertice per leggerne e modificarne le distanze da PV, PO e PL. Nel laboratorio: centro del solido a metà altezza sull'asse della base, *Centra* fa coincidere i due centri, scena iniziale con prisma a base quadrata (asse orizzontale) e prisma esagonale verticale, retta generica per i punti sulle facce, un solo giallo e un solo azzurro, **colori dei due solidi corretti** (niente più sovrapposizioni e sfarfallii nelle immagini sui piani e nella vista 3D). Nomenclatura verificata nelle tre lingue (it: A, A′ PO, A″ PV, A‴ PL, (A) ribaltato; en e zh: A nello spazio, a, a′, a″ nelle proiezioni; in cinese i punti sono lettere latine); lingua iniziale = lingua del browser; dopo il rifiuto del consenso l'app resta utilizzabile; sezione dei solidi composti con tutti i pezzi in vera forma; linee di richiamo sottili e chiare, contorni più marcati; testi (README, pagina Licenze/uso/privacy, descrizione) aggiornati.

**1.2.1** — Avvio sempre in inglese, riquadro dell'immagine chiuso, cubo come solido iniziale (anche nel lab, con A cubo e B prisma esagonale); in cinese punti e piani senza lettere latine (甲乙丙…, 正立面/水平面/侧立面).

**1.2.0** — Nuovo *Laboratorio di compenetrazione* (due solidi, piano secante scorrevole e animabile, punti della curva in Monge e assonometria); *retta di fuga dei raggi luminosi* tratteggiata; nelle ombre si disegnano solo i raggi dei vertici che delimitano il contorno; lettere del lab che si toccano si spostano da sole e sono un po' più piccole; revisione linguistica in italiano, inglese e cinese; funzionamento offline di `index.html`; README in inglese, italiano e cinese.

## 中文
**1.3.4** — 在轴测图和透视中可**在图纸上移动图样**（相贯实验室中亦可），虚线标出到图框四边的毫米距离；三维视图中画面和基面随图纸移动。所有轴测示例均有**作图步骤**，圆锥、圆柱及阴影亦然。**几何元素**：直线可**同在 α 与 β 内**（即两平面的交线）；点、直线 r 和 s 使用相同的“位置”菜单和从属关系用语。字母密集时自动缩小；透视中的字母与正投影、轴测图规则一致。相贯实验室的“字母”选择器仅在有可选项时显示；小预览只显示投影面代号；轴测示例采用标准视图；三种语言的术语经过统一；示例菜单修订为 50 个场景（新增两平面交线、相交直线、直线上的点）。修正：在顶点卡片中修改棱长后立体重新按尺寸变化。

**1.3.3** — **作图步骤**（图纸上的按钮，含上一步/下一步/播放、步骤计数和说明）：按手绘顺序逐步显示作图，当前步骤高亮；适用于正投影（底面倾斜的立体、带截平面的截切、基本情形）、斜轴测与正轴测以及透视。**球的作图**在三种投影中分步显示：正投影（6 步）、斜轴测（7 步）、正轴测（5 步）、透视（9 步：水平截面及其包络、平行于画面的正方形，以及给出截面高度的**侧视图**）；透视中球只有一种作法（中心透视，含 P、D、D′）。**三点透视**（画面倾斜）：**侧视图**置于图像一侧并转至画面垂直，**平面图折倒在地平线下方**；高度由侧视图引到迹点 T1、T2 …，横坐标由平面图引上来，并有从 O 和 O′ 到灭点的视线（取代左侧两个小面板）。**透视**：视平线为实线；距离点 D、D′ 在透视图和折倒平面图中都标出立方体底面的对角线；只绘制立体线条用到的灭点。**修正**：相贯实验室中，在平面轴测、降低平面轴测和军事轴测下，三维视图里曲线点的字母远离相应的点。

**1.3.2** — **相贯实验室**：顶点、棱和面仅在三维视图中选取（正投影、轴测图和透视中均可），高亮显示位置正确；三个滑块可绕场景的**绝对坐标轴**旋转立体。**带幅面的图纸**：可缩放和平移，与无幅面图纸相同。字母在图纸上固定为 7 pt（取消 10/7 按钮），“字母”与“缩放”按钮不再重叠，投影面标题（PV、PL、PO……）始终位于顶点字母上方。修复了修改所选顶点坐标无效的问题。

**1.3.1** — **按类型分组的“示例”菜单**：取自画法几何教材的 67 个场景（正投影、立体组合、截切、相贯、几何元素与平面图形、轴测图、透视、阴影），尺寸均为整厘米；菜单在关闭前保持打开，每个示例以分屏打开，左侧三维、右侧图纸。**正投影图纸上按手工作图绘制阴影**：每个顶点的光线在两个投影中画到投影轴并有联系线，影点标为 Aₒ、Aᵥ，阴影由一个投影面转到另一个时以虚线画出虚影，投影轴旁标出光线方向 r″ r′；圆锥有切线和分界素线，球有分界大圆及八个点。圆柱、圆锥、球的截切点按 1、2、3… 编号。**相贯实验室支持平行透视和成角透视，三维视图中显示所有顶点的投射线。** 修正：1.3.0 的两个示例会关闭投影连线；实验室中恢复“正投影”按钮。

**1.3.0** — 三类对象：*立体*、*平面图形*（正方形、长方形、三角形、五边形、六边形、八边形、圆，可*单独显示线段*）和*几何元素*（用迹点、迹线定义的点、直线和平面，“发生了什么”中显示从属条件，并有平面位置按钮）。圆在正投影中取最大直径上的 4 个点，在轴测图中取 8 个点。透视中的圆柱、圆锥和球按手工作图方法绘制：外切正方形（成角透视中随视点旋转，平行透视中保持正面）及其中线、对角线、8 个点、迹点和灭点；轮廓素线及切平面（V1、O′），K′、S′ 的作图和高度量线；球的外切立方体、大圆和切点圆。透视图纸可显示翻折平面图或辅助平面图，迹点编号并标出到 S 的距离；三点透视左侧显示侧立面。平行透视和成角透视中立体的 z 轴保持铅垂；圆柱、圆锥、球和圆不再绕自身轴线旋转。相贯实验室最多 4 个立体，可锁定并调整棱和面的方向。带二维码的链接、*示例*菜单，*高级模式*改名为*组合*。

**1.2.3** — 应用默认以正投影“各面平行于投影面”打开（旧链接和已保存的场景照常打开）；**截平面**：开启时与水平投影面成30°、垂直于正立面并自左向右升高（自由平面中旋转0°即此位置，旧场景自动转换），在画面水平的轴测图中止于立体上方；**水平画面**（平面轴测、降低平面轴测、军事轴测）：水平面与画面重合，不再绘制，地平线位于画面下缘；新增意大利语、英语和中文介绍页、站点地图、`llms.txt` 和结构化数据，便于搜索引擎收录。

**1.2.2** — 新增**图纸**，适用于所有模式（“图纸”按钮：A4、A3 或 A2，横向或纵向；尺寸以厘米计，图样按 1:1；折倒投影面时显示图框），并在幅面按钮旁增加**排版**；图样绝不会自动缩放：只有放不下时才出现简短提示，全部落入图框后即消失；尺寸范围按 A3 标定。底部居中的固定工具条含**下载**（PNG 或按图纸幅面的 **PDF**，其中的标志和网址可点击并重新打开该幅图）和**链接**；场景会保留所选图纸。点击顶点可读取并修改它到 PV、PO、PL 的距离。实验室：立体的中心位于底面轴线的半高处，*居中*使两个中心重合，初始场景为轴线水平的正四棱柱与竖直的正六棱柱，相贯线上落在表面的点带有母线，立体甲/乙各用统一的黄色与蓝色，并**修正了两个立体的颜色**（投影面图像和三维视图中不再重叠、闪烁）。三种语言的符号规范已核对（意大利语：A、A′ 水平、A″ 正立、A‴ 侧立、(A) 折倒；英语和中文：空间点用大写，投影用 a、a′、a″；中文的点使用拉丁字母）；初始语言跟随浏览器；拒绝同意后应用仍可使用；复合立体的剖切显示所有截断块的实形；作图线更细更浅，轮廓线更粗；文本（README、许可/使用/隐私页面、页面描述）已更新。

**1.2.1** — 应用始终以英语打开；图像小窗默认收起；初始立体为立方体（相贯实验室中立体甲为立方体、立体乙为六棱柱）；中文界面中的点和投影面不再使用拉丁字母（甲乙丙……，正立面/水平面/侧立面）。

**1.2.0** — 新增**相贯实验室**（两个立体、可滑动并可动画的截平面、在正投影和轴测图中逐点生成相贯线）；虚线的**光线灭线**；阴影作图只绘出构成阴影轮廓的顶点所引的光线；相贯实验室中相互重叠的字母会自动错开并略微缩小；对英、意、中三种语言做了语言审校；`index.html` 可离线运行；提供英、意、中三种 README。
