# Guide — Add a course document

How to add (or move) a document in a Nalanda course. Registered in
`docs/standards/integration-guides.md`; born with WP2 (#63). Decisions behind
this design: ADR-0002 (ids, graph + index), ADR-0003 (MDX), ADR-0012 (pipeline),
ADR-0013 (presentation).

## When to use

You are writing course material: a new sección/presentación, an exercise page,
any content unit. No app code is involved — everything happens under `content/`.

**If the document is a class of the Estructuras de Datos or Estructuras de
Datos Avanzadas unit, or of the graphs unit after them (#354), read
[`teach-a-data-structure.md`](teach-a-data-structure.md) BEFORE drafting.** It
fixes the shape — the acts and the four questions they answer, the TDA card,
the invariant list, the cost table with its invariant column, the closing
trade — that this guide only
supplies the mechanics for, and meeting it at the pre-PR checklist is meeting
it too late.

**If the class is about an algorithm** — the graph traversals, the shortest
paths, the minimum spanning tree — **read
[`teach-an-algorithm.md`](teach-an-algorithm.md) before drafting**: each
algorithm is one arc in the same six beats.

## Worked example

The seed course `content/courses/sample-course/` exercises most of the authoring
surface — but not all of it since #135. Three capabilities have **no worked example
in `content/` today**: markdown image syntax (`![alt](./x.svg)`), an unplated
`<Mosaic>`, and `<CodeEditor variant="read">`. All three are still supported and
still documented below; the `/catalog` page for each is the reference, and a unit
test is their only guard.

```
content/courses/sample-course/
├── 01-bienvenida.mdx          # presentation: explicit — the opening class, cut by hand; <Split>, <Mosaic>, <CodeEditor>, maths
├── caja-negra.svg             # an asset sits beside the document that uses it
├── costo-busqueda.svg
├── costo-en-dolares.svg
├── heap.svg
├── viajante.svg
├── logos/                     # …in a subfolder once there are several
│   └── google.svg, java.svg, … (22, with a README recording provenance)
├── 04-planificacion.mdx       # presentation: none     — book-only; <SheetEmbed> around the live plan
├── evaluaciones/              # one document per evaluation, the "Evaluaciones" group of index.yaml
│   ├── control-1.mdx          # presentation: none     — <PdfEmbed> (pauta) + <SheetEmbed> (notas), §6h
│   └── solemne-1.mdx          # presentation: none     — the same, with the grades on a Publicar-en-la-web link (§6g, ADR-0087)
├── notas/                     # the "Notas" group of index.yaml
│   └── notas-del-curso.mdx    # presentation: none     — <SheetEmbed> around the whole course's grades, §6h
├── ensayos/                   # practice exams, the "Ensayos" group of index.yaml; their pauta is published on purpose, before the control
│   └── ensayo-control-4.mdx   # presentation: none     — <PdfEmbed> (pauta), §6h
├── 06-java-desde-cpp.mdx      # presentation: explicit — uses <SideBySide>, plus a markdown ##
├── 07-java-tipos-y-flujo.mdx  # presentation: explicit — uses <Exercise> + <CodeEditor>, plus two markdown ##
├── 08-referencias-null-igualdad.mdx  # presentation: explicit — uses <PredictOutput> + <StepShow>/<MemoryVisual> + <Exercise> + <CodeEditor>
├── 09-arrays-y-funciones.mdx  # presentation: explicit — uses <RecursionTree> + <Exercise> + <CodeEditor>
├── 10-objetos.mdx             # presentation: explicit — uses <Mermaid> (the only worked example) + <PredictOutput> + <Exercise> + <CodeEditor>
├── 11-genericos-y-orden.mdx   # presentation: explicit — uses <PredictOutput> + <Exercise> + <CodeEditor>, questions: per-section
├── 11-complejidad-de-hilbert-al-big-o.mdx  # presentation: explicit — <ComplexityCounter> (all four modes incl. "abstract") + <ComplexityExercise> + <ComplexityHierarchy> + <MathPlot> + <Benchmark> + <VideoEmbed> + <Figure float=…> + <Question> with <Explanation>
├── eniac.jpg, gödel.jpg, hilbert.jpg, turing.jpg, turing-machine.gif, von-neumann.gif, von-neumann-architecture.svg   # assets for chapter 11
├── 13-complejidad-espacial.mdx  # presentation: explicit — <ComplexityCounter mode="space"> + <ComplexityExercise mode="space"|"cases"> + <Question> with <Explanation>
├── 14-complejidad-recursion.mdx # presentation: explicit — <ComplexityCounter mode="recursion"> + <CallStack> + <HanoiPlayground> + <RecursionTree> + <FibMemoSteps> + <FibTabSteps> + <FibIterSteps> + <Math> + <ComplexityExercise> + <Question> with <Explanation>
├── lifo-stack.svg, frame-anatomy.svg  # assets for chapter 14
├── 15-diseno-algoritmos-divide-y-venceras.mdx      # presentation: explicit — <DivideCombineTree> (5 recipes) + <BinarySearchOnArray> + <MaxSubarrayViz> + <ClosestPairViz> + <KaratsubaViz> + <StepShow>
├── 15-diseno-algoritmos-divide-y-venceras.archive.txt  # sibling archive of superseded slides (see "Archiving slides" below)
├── divide-y-conquista-patron.svg, max-subarray-*.svg   # assets for chapter 15
├── 16-diseno-algoritmos-ordenamiento.mdx           # presentation: explicit, questions: pool — <SortStepper> (bubble/selection/insertion/merge/quick) + <MergeStepper> + <PartitionStepper> + <DivideCombineTree> + <DecisionTreeSort> + <PresentationWide> + <Exercise> with the new `solution` fence
├── 17-edd-introduccion.mdx    # presentation: explicit, questions: pool — <StepShow> (ten steppers, hand-written inline SVG frames) + <Figure>
├── 18-edd-listas-enlazadas.mdx  # presentation: explicit, questions: pool — <SequenceStepper> ×13 (the worked case) + <Exercise> ×5 with the `solution` fence
├── 19-edd-stack-queue.mdx     # presentation: explicit, questions: pool (13) — <SequenceStepper> ×8 over BOTH families (dynamic-array + singly) + <StepShow> ×7 + <Exercise> ×4 + 20 standalone inline SVG figures + a file-local <Paso> frame component + two TDA cards
├── 20-edd-priority-queue-heap.mdx  # presentation: explicit, questions: pool (16) — <SequenceStepper eda="heap-max"> ×4 + <StepShow> ×3 + <Exercise> ×4 (three worked on slides, one posed) + <PresentationWide> ×3 + 23 file-local figure components and LIST_COLORS (§6e-quater) + a TDA card (the fifth copy)
├── 21-edd-arboles-i.mdx       # presentation: explicit, questions: pool (19) — opens the Estructuras de Datos Avanzadas unit, ahead of chapter 20 in index.yaml; <SequenceStepper eda="binary-tree"> ×5 (its worked case, ADR-0083) + <StepShow> ×12 + <SideBySide> ×3 + <Exercise> ×5 (three worked, each on its slide — the widest level's and the calculator's in a scrolling window, being longer than 32 lines — and two posed) + <PresentationWide> ×18 + <BinaryPicture> ×162, <NodeGraph> ×2 and <OrderRule> ×6 (the content components #322 promoted from it, §6e-quinquies) + five file-local figure components (HierarchyPicture, TreeMemory, BinaryMemory, TokenRow, StackRow); the search tree moved to Árboles II (#322)
├── 22-edd-arboles-ii.mdx      # presentation: explicit, questions: pool (20, each with one correct alternative, approved two at a time, closed at the AVL's insertion) — the second class of the Estructuras de Datos Avanzadas unit, after edd-arboles-i in index.yaml and closing toward edd-priority-queue-heap: a growing set from the sorted array to the search tree, its operations, the unbalance, the rotations, the AVL tree and the other trees; <SequenceStepper> ×18 (bst ×9, every operation in the theory-cases-code-cost order and its code public over private, avl ×8 — the avl recipe's worked case, ADR-0086 —, dynamic-array — the binary search, its worked case, ADR-0074 §Amended by #322) + <BinaryPicture> ×177 (§6e-quinquies, triangles for the generic rotation, splits for the binary search's decisions) + <NodeGraph> ×2 + <OrderRule> + <PresentationWide> ×9 + <StepShow> ×3 (the iterator's whole class in one, `beside` its drawing on the slide) + <Exercise> ×6 (three worked, each with its program on a slide — the iterator's and the intersection's in a scrolling window —, and three posed, book-only) + eight file-local figure components (SortedRow, OrderSides, and the exercises' ValueBox, StackColumn, PendingStack, PendingStrip, CrossStrip, AnswerRow: the iterator's pending stack in the stack class's idiom, and the hand runs of the iterator and the intersection drawn one column per state, as the heap class's TopKStrip)
├── 23-edd-tablas-hash.mdx     # presentation: explicit, questions: pool (20, each with one correct alternative: 12 in the first half up to the division method, and 8 on chaining and resizing; linear probing, the worst case and the closing have none, by the professor's decision, so a control over only those is refused) — after chapter 20 in index.yaml, the hash table as a structure with no TDA card: the problem of searching without comparing, the functions (definition, range, surjective, injective, bijective), the hash function and its requirements, how to calculate one (division with Horner in base 256, multiplication with the golden ratio), chaining, resizing, linear probing, the worst case (keys chosen to collide, lists that become trees, universal hashing) and beyond the tables (hash functions elsewhere, the order the scatter does not keep); keys of any type (hashCode and equals) and Java's own tables wait for the Set and Map class; <SequenceStepper eda="hash-chaining"> ×7 (two of them programs, one growing the table with `grow`) and eda="hash-probing" ×5 (one of them a program, one growing the table; their worked case, ADR-0084; one value per walk, every operation in the operation-cases-code-cost order and its code public, the other cases drawn) + <StepShow> ×1 + <BinaryPicture> ×1 + <PresentationWide> ×1 + eleven file-local figure components (Lockers, Distribution, Universe, ArrowDiagram, FreeChoices, Throws, UniformFan, Yardstick, RangeBand, HornerStep, AddCosts) and the content components <StepBoxes> and <ChainTable>, promoted from here when Set y Map wanted them (#353)
├── 24-edd-set-map.mdx         # presentation: explicit, questions: pool (22, each with one correct alternative, approved two at a time and closed at grouping with a Map; HashSet alone, TreeSet alone and HashMap y TreeMap alone carry fewer than four, and the opening, the exercises and the closing none, so a control over only those is refused) — the last class of Estructuras de Datos Avanzadas, after edd-tablas-hash in index.yaml, whose closing wiki-links it: one thread, a voting registry of RUTs; the Set TDA (the registry, the idea of a set with its notation, and four real-life sets before the card; card, rules), its two implementations (the chaining table and the AVL tree, what each pays and cannot do) and when each, the order questions born from the registry's list published by RUT, Set in Java, then HashSet complete before TreeSet: HashSet over Java's own types (what the table asks of an element — a hash function and an equality — and that String, Integer and Character already bring equals and hashCode); a «Diseñar una clave» act, each idea followed by its Java — the RUT as text counted twice, the Rut class failing in a HashSet, equals, a hashCode built step by step (the contract, a constant first try, which base to choose, the stretch of results each RUT number takes with base 10 and with base 31, why Java uses 31 for text), the same RUT in the same position, the key that changes, then any class: the voting tables that closed, what identifies an element, a voting table's equals and hashCode (with its formula) and the tables in a HashSet, the recipe and its check, the general formula as a sum of powers of 31 and in Horner form, the number of each field type, when the number overflows (a negative hashCode, Math.floorMod), a key made of other keys (a poll worker: a Rut and a table), Objects.hash for both, and the errors in equals and hashCode split by what they cause; then a «TreeSet y el orden de una clave» act on the same path — TreeSet with its O(log N) guarantee, the red-black tree Java actually uses (its three colour rules drawn on the registry's tree, and a table against the AVL: height, rotations, who uses it; the drawings stay AVL because searching and the inorder are the same), its traversal and order questions, what the tree asks of an element (an order, compareTo), Java's types bringing compareTo; the RUT's text order, the Rut failing in a TreeSet, what is asked of an order (the compareTo contract as three numbered requirements, consistency with equals the third) and what breaking each does, a first try comparing only the number (a HashSet keeps 2 where the TreeSet keeps 1), the cascade compareTo, the RUTs in a TreeSet, a key that changes inside a tree; then any class — the order of a key as the dictionary's order field by field, the voting table's and the poll worker's compareTo, a Comparator passed to the constructor for a second order, and the errors in compareTo split by what they cause, the Map TDA (the registry ending on a dictionary, a dictionary as a function drawn as arrows from keys to values, four real-life dictionaries closing on the TDA's name before the card; card, rules, a Set of keys whose value no search looks at, the two implementations and their costs) with Map in Java (its three differences from the card), the keys the Set already taught to build, then HashMap complete before TreeMap: HashMap, traversing by keys, values and pairs (where the sentence §2 of teach-a-data-structure.md owes «colección» lives: a Map is not a Java Collection), and its traversal order; TreeMap, its traversal by key, and its order questions in their Key and Entry versions; then the uses common to both, over the registry already built: counting the voters of each table (the idea drawn as the registry chained to the count, then its Java: the two cases with containsKey, then getOrDefault) and grouping each table's RUTs (the idea with its result drawn as each table's list, then its Java, the get-null-put pattern), and what is left to study (the exact variants; the probabilistic slide was cut in the review, and the class keeps its trade in the slide on choosing a hash table or a tree by order); two TDA cards (the sixth and seventh copies, #305) + <StepShow> ×5 + <Exercise> ×9 (four worked, each with its program on a slide, the last of them exam-shaped — the enrollments of a semester, whose Section key the student designs, its walk split by method because the class does not fit beside its drawing; two solved in the book only, the statement and the program that solves it — the grades grouped by student, which the Map's grouping slides already walk, and the Rut's equals and hashCode, which the key act already builds; and three posed, book-only, one of them a date class whose compareTo the student writes) + <PresentationWide> ×4 + <StepBoxes> ×4 and <ChainTable size="rut"> ×10 (the content components, promoted from Tablas Hash, #353) + fourteen file-local figure components (ArrowMap, for a dictionary as a function, and chained to a second one for the count; GroupMap, for a dictionary whose values are lists, also each frame of the enrollments' walk and the grades of the exercise solved in the book; KeySet, the set as the contract sees it, and KeyTree, for RUTs too wide for <BinaryPicture>; BandLine, for why the base is 31; RutRow, SeenStrip, SeenFrame, TimeLine, AgendaColumn, PriceRow, WindowStrip, WindowFrame and EnrollStrip for the exercises) and the three pieces they are drawn with (Frame, ChipRow and PriceCells), zero <SequenceStepper>
├── 25-grafos-introduccion.mdx  # presentation: explicit, questions: pool (16, each with one correct alternative, approved one by one; Königsberg, the history, and Caminos or Tipos por arista alone carry fewer than four) — opens the Grafos unit, after edd-set-map in index.yaml, and is its first class, from the problem to the types of graphs; the unit's structure class, where teach-a-data-structure.md applies, is class 2 (#363). Three acts open it: the problem posed whole (the city — the file-local KonigsbergMap draws one frame at three stages: city, land and water, graph —, the city-to-graph evolution in three panels ending on the word «grafo», and the walk tried as a <PenTrace keepTrying> that searches without ever saying there is no walk, ending on what an order of bridges is and why trying them all is no way out); the words, one definition per slide with one drawing or a yes/no pair side by side, gathered by theme before the result that uses them as algs4 §4.1, Kleinberg and Tardos §3.1 and Rosen ch. 10 do — «Las partes de un grafo» on Königsberg (the vertices as the set V; the edges, Königsberg's {A, D} beside a one-way edge, named arco and written (A, D) — the class says arco for every directed edge from there on, as the theory does; «Conjuntos y tuplas», the nomenclature the class's maths reads with — a set in braces, unordered and without repeats, {A, D} = {D, A}, against a tuple in parentheses, ordered, (A, D) ≠ (D, A) — and the edge written {A, D}, abbreviated AD as Diestel does; what a graph is, G = (V, E) with V and E sets, shown on a small graph without and with direction, E written in full ({{A, B}, …} and {(A, B), …}) and abbreviated; parallel edges then make E repeat, so it stops being a set — the maths stated, the drawing leading —, shape, isomorphic graphs, neighbours, parallel edges, degree) and «Caminos y ciclos» (paths with their length, simple paths, cycles, simple cycles, connected graphs; algs4's definitions, epic #354); and Euler's answer with no definition inside, in his own order (Königsberg's question restated in the new words, a path that uses every edge; each pass through a vertex spends two of its edges, shown as pieces of a walk (passing, starting, ending, starting and passing again), so such a path leaves at most two odd vertices; Königsberg answered at once, four odd vertices being the reason that discards every order without trying one; only then the name, Eulerian path and cycle — length |E| —, given after Euler as the hinge from Königsberg to any graph, the one name the story gives itself; then when there is one: the handshake lemma in three steps showing a single odd vertex never remains, the graph that has to be connected (two triangles apart, then joined by one edge and walked), Euler's rule — necessity his, 1736, sufficiency Hierholzer's, 1873 — closed by asking about one and two more bridges, answered with the degrees by two <PenTrace solvable>). Then the Eulerian-path problem in general (a problem stated as input, question and answer, with its cost, about E steps against E! orders; the one-stroke game as one case of it: three <PenTrace figure solvable>, the star, the house, the envelope; each figure's graph with the rule's verdict; the rubbish truck on its own slide, walked; reducing a problem to another, the mapping of the walk, the figure and the truck in one table, isomorphic graphs named as its most direct form); from the walk to a theory (the origin of graphs, Euler's 1736 paper, a file-local Milestones timeline to 1998; graphs today in six situations; why study them, naming P versus NP and the Millennium Prize through finding, deciding and checking an answer, a sudoku as the example); «Tipos de grafos», the second block of words, in two parts each slide opening on its definition and drawing two or three real examples — by kind of edge (undirected, directed with in- and out-degree, weighted, self-loops, simple graphs against multigraphs (Königsberg) and pseudographs (dominoes)) and by the shape of the graph (complete with |E| = n(n − 1)/2 counted in two steps, dense and sparse against that maximum, connected as a short reminder with Chiloé, strongly and weakly connected for directed graphs, trees without a root, rooted trees with the same tree rooted twice, DAGs, sources and sinks, planar as one of the many other types) — closed by a table of the question each type answers; the Graph TDA, its two structures and their variants and costs moved to class 2 (`26-grafos-tda-modelado.mdx`, #363) with modelling, the implicit graphs and the worked exercises; a book-only Lo que sigue. <NodeGraph> throughout (arrows, weights centred on their edge, parallel edges, self-loops, walks numbered by step, notes, pills: #356), <PenTrace> ×6, and two file-local figures (KonigsbergMap, Milestones); it ends on the types of graphs and «Lo que sigue»; Hamiltonian cycles and the four colours moved to the closing class, P y NP (#360), as the first of its look-alike pairs, with no exercises: they depend on modelling
├── 26-grafos-tda-modelado.mdx  # presentation: explicit, questions: pool (15, each with one correct alternative, approved one by one; they measure graphs, not Java, and the TDA act alone and the exercises carry fewer than four) — class 2 of the Grafos unit, the unit's structure class (teach-a-data-structure.md applies): the Graph TDA (a card, the eighth copy, #305) and its rules for undirected, directed and weighted graphs, the adjacency matrix and the adjacency lists written from one script, their comparison (one cost table; dense against sparse), modelling (one question — who hears a rumour — through vertices, edges, direction and weight; the size rules), five worked exercises on the graph-exercise protocol (write-an-exercise.md §A graph exercise: the protocol) and three posed, and a closing on implicit graphs; every listing quoted from its `.code/` folder (ADR-0091, §5i): <SourceFile> ×23 + <StepShow> ×23 (all `codeSrc`; `program`/`helper` listings over the method, `<Step under>` for what the program holds, `beside` with `ratio`) + <Exercise> ×8 + <PresentationWide> ×11 + <NodeGraph> throughout + nine file-local figure components and helpers (InputLines and OutputBox, an exercise's input and output; valueTone; AdjMatrix and AdjLists, the two structures, AdjLists drawing each weighted entry as its `Edge`; ArrayRows, named rows of indexed cells; Pair, two pictures side by side wrapping by the width of their column; MazeGrid and GridCells, the maze and a grid's cells); the neighbour walks and the in-degree slide wait in the archive for #357
├── 26-grafos-tda-modelado.code/   # the Java its listings quote (§5i, ADR-0091): Graph, the two structures and their variants, Graphs, Main — one subfolder per exercise (amigos/, celebridad/, ciudad/, laberinto/, candado/), each with its Solution.java
├── 26-grafos-tda-modelado.archive.txt  # slides moved out verbatim, one headed block each: the situations that went to the classes answering them (the street map to #359, the curriculum and the ferryman to #357); the walks over every neighbour and the in-degree slide (for #357, with the two Graphs methods they quote); and slides the class superseded — the seed's questions table and modelling slide, the edge-list and names-to-numbers slides, the joint memory slide, the implicit-graph slides, the airline and single-stroke exercises and the first «Sugerir amigos», the set-per-vertex NameGraph slide
├── 25-grafos-introduccion.mdx  # presentation: explicit, questions: pool (16, each with one correct alternative, approved one by one; Königsberg, the history, and Caminos or Tipos por arista alone carry fewer than four) — opens the Grafos unit, after edd-set-map in index.yaml, and is its first class, from the problem to the types of graphs; the unit's structure class, where teach-a-data-structure.md applies, is class 2 (#363). Three acts open it: the problem posed whole (the city — the file-local KonigsbergMap draws one frame at three stages: city, land and water, graph —, the city-to-graph evolution in three panels ending on the word «grafo», and the walk tried as a <PenTrace keepTrying> that searches without ever saying there is no walk, ending on what an order of bridges is and why trying them all is no way out); the words, one definition per slide with one drawing or a yes/no pair side by side, gathered by theme before the result that uses them as algs4 §4.1, Kleinberg and Tardos §3.1 and Rosen ch. 10 do — «Las partes de un grafo» on Königsberg (the vertices as the set V; the edges, Königsberg's {A, D} beside a one-way edge, named arco and written (A, D) — the class says arco for every directed edge from there on, as the theory does; «Conjuntos y tuplas», the nomenclature the class's maths reads with — a set in braces, unordered and without repeats, {A, D} = {D, A}, against a tuple in parentheses, ordered, (A, D) ≠ (D, A) — and the edge written {A, D}, abbreviated AD as Diestel does; what a graph is, G = (V, E) with V and E sets, shown on a small graph without and with direction, E written in full ({{A, B}, …} and {(A, B), …}) and abbreviated; parallel edges then make E repeat, so it stops being a set — the maths stated, the drawing leading —, shape, isomorphic graphs, neighbours, parallel edges, degree) and «Caminos y ciclos» (paths with their length, simple paths, cycles, simple cycles, connected graphs; algs4's definitions, epic #354); and Euler's answer with no definition inside, in his own order (Königsberg's question restated in the new words, a path that uses every edge; each pass through a vertex spends two of its edges, shown as pieces of a walk (passing, starting, ending, starting and passing again), so such a path leaves at most two odd vertices; Königsberg answered at once, four odd vertices being the reason that discards every order without trying one; only then the name, Eulerian path and cycle — length |E| —, given after Euler as the hinge from Königsberg to any graph, the one name the story gives itself; then when there is one: the handshake lemma in three steps showing a single odd vertex never remains, the graph that has to be connected (two triangles apart, then joined by one edge and walked), Euler's rule — necessity his, 1736, sufficiency Hierholzer's, 1873 — closed by asking about one and two more bridges, answered with the degrees by two <PenTrace solvable>). Then the Eulerian-path problem in general (a problem stated as input, question and answer, with its cost, about E steps against E! orders; the one-stroke game as one case of it: three <PenTrace figure solvable>, the star, the house, the envelope; each figure's graph with the rule's verdict; the rubbish truck on its own slide, walked; reducing a problem to another, the mapping of the walk, the figure and the truck in one table, isomorphic graphs named as its most direct form); from the walk to a theory (the origin of graphs, Euler's 1736 paper, a file-local Milestones timeline to 1998; graphs today in six situations; why study them, naming P versus NP and the Millennium Prize through finding, deciding and checking an answer, a sudoku as the example); «Tipos de grafos», the second block of words, in two parts each slide opening on its definition and drawing two or three real examples — by kind of edge (undirected, directed with in- and out-degree, weighted, self-loops, simple graphs against multigraphs (Königsberg) and pseudographs (dominoes)) and by the shape of the graph (complete with |E| = n(n − 1)/2 counted in two steps, dense and sparse against that maximum, connected as a short reminder with Chiloé, strongly and weakly connected for directed graphs, trees without a root, rooted trees with the same tree rooted twice, DAGs, sources and sinks, planar as one of the many other types) — closed by a table of the question each type answers; modelling, the implicit graphs and the worked exercises moved to the next class (#357); the Graph TDA, its two structures and their variants and costs moved to class 2 (`26-grafos-tda-modelado.mdx`, #363) with modelling, the implicit graphs and the worked exercises; a book-only Lo que sigue. <NodeGraph> throughout (arrows, weights centred on their edge, parallel edges, self-loops, walks numbered by step, notes, pills: #356), <PenTrace> ×6, and two file-local figures (KonigsbergMap, Milestones); it ends on the types of graphs and «Lo que sigue»; Hamiltonian cycles and the four colours moved to the closing class, P y NP (#360), as the first of its look-alike pairs, with no exercises: they depend on modelling
├── 27-grafos-recorridos.mdx  # presentation: explicit, questions: none (the bank is its own WP after the merge) — class 3 of the Grafos unit (#357), after grafos-tda-modelado in index.yaml, rewritten on its plan v2 (2026-11-12). Two arcs in this first PR, DFS → BFS, each with one template: a problem on a given graph → why what the student knows does not reach (a drawn counterexample) → the algorithm (rule, why it works, code, walk, cost) → the solution → a second problem on an implicit graph (an explicit one for Kahn) → what it cannot answer. DFS as a template that each problem fills with its own search (Miguel's review, 2026-11-12/13), from a power network (the tree's preorder loops, skipping the parent loops on a cycle, marking fixes it; the template recursive and with a Stack, before or after the neighbours; what stays dark; the paint bucket), then connected components (one search per piece, `id` in the group colours) and the maze, its implicit graph introduced in full (the cells numbered r · C + c, the four directions with DR4 and DC4, free walked one condition at a time) and solved with the Stack version only: MazeReach answers whether the exit is reached, MazeExit leaves Teseo's thread in prev, path reads it back as (r, c) pairs, the cost counted in cells, and the path against the shortest; BFS as the stack template with a queue (rebuilt with Miguel, 2026-11-13: visited, prev and path reused; marking on enqueue argued on a triangle; the queue's invariant), first on the maze's shortest way out (MazeShortest, no dist), then on class 2's friends at how many hops (FriendDistance, dist and no prev), the six degrees of separation told as Karinthy's bet and Milgram's letters, and the shortest path in other contexts; then the paint bucket shown spreading by layers (<FloodFill>, no code: drawing programs fill by spans), and a fire with several foci as the arc's third problem (all foci in the queue at once, the last cell out is the answer, walked one dequeue per step); closed by the question an order of prerequisites asks; The third arc, Kahn's topological order from class 1's malla, and «Más allá» (reverse postorder, strongly connected components) left this first PR and come back in a second one (branch feat/issue-357-orden-topologico). A table of the named problems it raised, and a book-only Lo que sigue on weights, which opens the shortest-paths class. <GraphWalk> (ADR-0092) plays every walk; code in `27-grafos-recorridos.code/`, each program run on a JDK 21; file-local figures Maze, CellIndex, Compass, QueueTimeline, Calls, LineOrder and class 2's OutputBox, Pair and ArrayRows, copied while #363 was open and still to be promoted
├── tda-eda-invariante.svg, arreglo-memoria.svg, arreglo-alocacion.svg, arreglo-invariante-valido.svg, arreglo-invariantes.svg, regla-del-cuarto.svg, costo-acumulado.svg   # assets for chapter 17
└── index.yaml                 # the ordered teaching path
```

Note the file names carry an ordering prefix but the **ids don't** — identity is
the frontmatter `id`, never the path. v0.1 supports exactly ONE course directory
(enforced at app startup); multi-course arrives with a later WP.

## Step-by-step

1. **Create the `.mdx` file** anywhere under `content/courses/<slug>/`. The
   folder/file layout is serialization only — organize freely, moves/renames
   never break links or routes as long as the id stays.

2. **Frontmatter** (required, YAML between `---` fences at the very top):

   ```mdx
   ---
   id: java-desde-cpp # kebab-case, UNIQUE across the whole content/ tree
   title: Java desde C++ # shown in the TOC, prev/next, and lookups
   presentation: explicit # auto | explicit | none — declare it, always
   questions: per-section # per-section | pool | none — declare it, always
   ---
   ```

   `questions` declares what this document owes the entrance controls (#139),
   and like `presentation` it is optional in the schema and required in
   practice. `per-section` means every section carries at least one question,
   with deliberate gaps declared in `NO_QUESTION`
   (`apps/web/src/content/architecture.test.ts` — one of the three exceptions
   listed in `repository-structure.md` §`content/`, where writing content means
   editing a file under `src/`)
   **with their reason**; `pool` means a set of questions and no per-section
   expectation, and it must not be empty — an empty pool says exactly what
   `none` says; `none` means deliberately none, and it is the honest value for a
   document whose questions are not written yet.

   **A `none` carries a one-line MDX comment saying WHICH none it is** — a
   decision, or a not-yet — and for a not-yet, who owes the bank and when.
   The value is honest either way, and the word alone cannot tell the two
   apart: `04-planificacion.mdx` means "this document is a spreadsheet, it
   teaches nothing to ask about", which is a decision and stays one.
   **No document in the tree is a documented not-yet today** — #294 and then
   #304 were each going to be the example, and each stopped being one when it
   shipped `pool` in the same PR (thirteen questions, then sixteen), which is
   the better outcome and leaves the half of this rule that covers a not-yet
   without a worked case. The timing both followed: the bank is written once
   the slide-by-slide review has closed the material, so no question is drafted
   against a slide that is still changing — in the same PR when that happens
   before merge, and otherwise as `none` with a not-yet comment naming the WP
   that owes it.
   `14-complejidad-recursion.mdx` declares
   `none` with no comment, and a reader cannot tell which of the two it is —
   which is the case this rule exists to stop repeating (#294 review).

   The point is to force a decision, not to force writing. A rule demanding one
   question per section produces filler for a section that teaches nothing of
   its own, and filler measures noise and then lands in a real control. Which
   sections those are is a judgement with its own rules — see
   [`write-control-questions.md`](write-control-questions.md) §When a section
   owes nothing, and when one owes two. It is **not** "the slide has an editor":
   a section runs to the next `h2`, so a hands-on slide usually teaches
   something in the prose that follows it.

   > **Flip `questions:` in the SAME commit that supplies the questions and the
   > `NO_QUESTION` entries.** The declaration is a promise the suite checks the
   > moment it is written, so a commit that declares `per-section` over a
   > document that is not yet covered is red by construction — and nothing is
   > committed in red (root `CLAUDE.md`). Questions authored while the document
   > still says `none` are already checked for shape, so the order that stays
   > green is: write the questions, then flip the declaration and declare the
   > exemptions together. Same family as the slice rule in
   > [`../../conventions.md`](../../conventions.md) §Commit format. Learned in
   > #144, whose original slice plan could not produce a green commit.

   `presentation` controls the document's slide form (ADR-0013): `auto`
   (default when absent) slices the deck on `h2` headings; `explicit` decks
   ONLY content marked with `<Slide>` / `<SectionBreak/>` (loose prose stays
   book-only); `none` means book-only — no Presentar toggle, `/present`
   redirects back.

   **Optional in the schema, required in practice — declare it even when you
   want the default** (#108, enforced by `src/content/architecture.test.ts`).
   The field defaults to `auto`, so a document that omits it still ships a deck;
   omitting it does not mean "no slides", it means slides nobody chose. Two of
   the documents here had exactly that, and one of them projected the book's own
   navigation sentence alone on a slide. Both were retired in #135; the surviving
   worked case is `06-java-desde-cpp.mdx`, which ends the same way — _"Es el
   próximo documento: …"_ after its last `<Slide>` — and
   `presentationRoute.test.tsx` pins that the deck leaves it out.

   Deciding is cheap and takes one walk through `/d/<id>/present`. Note that the
   walk is the only way to find this: an undeclared deck is never clipped or
   unreadable, so nothing in the build or the suite can tell you it is wrong —
   only that it exists.

   > **The seed course is also the suite's fixture set**, and that constrains
   > what you may declare here. Several tests bind to real documents; three
   > constrain the presentation declaration:
   >
   > - `documentSections.test.tsx` and `presentationRoute.test.tsx` both name
   >   `java-tipos-y-flujo` as their explicit-mode fixture, chosen because it
   >   carries BOTH heading sources — twelve `<Slide title>` h2s and two markdown
   >   ones — which is the equivalence those cases assert. A document with only
   >   one source would leave them green and meaningless.
   > - `java-desde-cpp` is pinned BOTH ways by `presentationRoute.test.tsx`: it
   >   is named as `CLOSING_FIXTURE`, whose deck must keep its closing navigation
   >   sentence OUT (the behaviour #108 bought), and it is driven at a **fixed
   >   slide index** (`?slide=10`, the "Compilar y ejecutar" slide — the deck's
   >   only `<pre>`), so re-cutting it must preserve that index. It was a bare
   >   URL and nothing else until #135 repointed `CLOSING_FIXTURE` onto it.
   > - **Both decks are pinned at 13 slides.** `1 / 13` is asserted for
   >   `java-desde-cpp` and for `java-tipos-y-flujo` alike — twelve `<Slide>`
   >   markers plus one `<SectionBreak>`. Writing a lesson that gains or loses a
   >   slide reddens `presentationRoute.test.tsx`, which is expected: update the
   >   count. Each document carries the same warning under its own frontmatter.
   > - `planificacion` is named by three test files (#136, renamed in #135): as
   >   the book-only fixture of `presentationRoute.test.tsx` and
   >   `documentSections.test.tsx`, and as `deployedApp.test.tsx`'s deep-link
   >   fixture — plus a `SectionNav.test.tsx` comment. It must keep
   >   `presentation: none` and **no `h2` at all**, must stay in `content/`, and
   >   must not become the landing page. The document says so itself, under its
   >   frontmatter — read that before adding a `## Septiembre`.
   > - `documentBreadcrumb.test.tsx` pins the SET of unlisted documents at empty
   >   — see step 8.
   >
   > **No document here declares `auto` any more** (#120): `01-bienvenida.mdx`
   > was the last one, and it became the course's opening class, cut by hand into
   > slides. Nothing was re-declared to replace it — giving a deck to material
   > whose author did not choose one is the defect #108 exists to prevent. Auto
   > slicing is covered over synthetic MDX in `presentation/parser.test.tsx`, and
   > the rail over a markdown `##` by the explicit fixture's own `## Ejercicios`. The
   > value is still supported and still a legitimate choice; if you declare it,
   > `documentSections.test.tsx` says where the retired case goes back.
   >
   > Changing a declaration here can break a test that never mentions your
   > document — **run the full suite, not just the build** (#108).

3. **Write prose in Markdown.** Headings h2–h4 get automatic slug anchors
   (deep-linkable). Code fences render book-style.

   **How the prose reads — voice, register, titles, cross-reference discipline
   — lives in [`course-content-style.md`](course-content-style.md).** Read it
   before writing any paragraph. Same shape as the split between
   [`write-control-questions.md`](write-control-questions.md) and this page:
   mechanics here, wording there.

   **`h2` is also the section spine** (ADR-0021): every `h2` the page paints
   becomes an entry in the "En esta página" list — the rail from `2xl`, the
   drawer below it. `h3`/`h4` stay deep-linkable but never appear there, so a
   document you want navigable is structured with `##`. A document with no `h2`
   at all simply has no section navigation, which is a choice rather than a bug
   (`04-planificacion.mdx` is the worked case) — and in that document it is also
   PINNED: it is the only section-less document left in the tree, so
   `documentSections.test.tsx` uses it for exactly that, and giving it a `##`
   reddens the suite. Use `###`, or a table, or move that case first (step 2, and
   the note in the document itself).

   Running text is narrowed to ~70 characters inside the 768px column, while
   code, tables and components keep the full width (ADR-0022). You write nothing
   for this; it matters only if you add a component of your own — see
   `add-a-content-component.md`.

   **A fence in a language the platform runs is highlighted and copyable.**
   ` ```java `, ` ```cpp ` and ` ```python ` render through
   the same editor the runnable blocks use — same colours, a copy button, and
   not editable or runnable (#85, ADR-0024). Write the language whenever the fence holds
   code. A fence with **no** language, or one the platform has no runtime for
   (` ```bash `), stays plain monospace and loads nothing — which is what
   an ASCII diagram wants.

   **The three ids are matched exactly**, so an alias is silently a different
   language: ` ```C++ `, ` ```c++ `, ` ```py ` and
   ` ```Java ` all fall through to plain monospace. Nothing warns you —
   the page renders, it just renders grey. If a fence you expected to be
   coloured is not, check its tag before anything else. A ```` ```java ````
   fence of methods on their own colours since #322 — the grammar re-reads a
   source that fails as a program as the members of a class — except after
   an `import` or `package` line, in a source over 20,000 characters, or when
   the methods are mixed with statements outside them: split such a fence,
   or wrap it in its class (`runtime/java/grammar.ts`).

   Three consequences worth knowing, all measured rather than assumed:

   - The **first** highlighted fence on a page pulls the editor: ~162 kB gzip
     of CodeMirror, its parser and the language grammar — lazily, never in the
     entry chunk, and it roughly doubles the JavaScript of a prose page
     (ADR-0018 §Consequences). Further fences on the same page are free. No
     runtime is fetched — a listing runs nothing — so this is not the CDN cost
     the Run button pays.

   - In the book a listing is never given a scrollbar of its own; the page
     scrolls. On a slide it keeps one, because the screen does not grow.
   - The reader's own `Ctrl+F` still finds text inside a listing, including
     lines scrolled out of view on a slide. Measured on
     `06-java-desde-cpp.mdx`: in the book at 1440px and at 390px, and on a slide
     with the window shortened enough for the 55vh cap to bite — 51px hidden,
     still found. This is worth stating because it is not
     guaranteed in general: the editor renders by viewport, so a listing of
     hundreds of lines could hide its tail from the browser's search. Nothing in
     a course document is near that size (the longest here is 27 lines), and if
     you ever write one that is, split it.

3b. **Write mathematics (optional)**: delimited by **two** dollar signs, never one.

```mdx
Sobre $$n$$ elementos hay a lo más

$$
\lfloor \log_2 n \rfloor + 1
$$

iteraciones.
```

Inline and display differ by **where the delimiters sit**, the way a code
fence does: `$$x$$` on one line is inline, `$$` alone on its own lines opens
a block. One line break apart, and the two look nearly identical in a diff.

**Two dollars, not one — and this is the part that will surprise you if you
have written LaTeX before** (ADR-0027 §2). With single-dollar math enabled,
an ordinary sentence about money becomes a formula:

```
Cuesta $200 al mes, el otro $350.
```

would render "200 al mes, el otro" as mathematics, with a green build and no
warning of any kind. The alternative breaks prose written by someone who
never intended to write mathematics at all.

**If you paste a formula written with single dollars, it does not merely stay
as text.** MDX reads braces as expressions, so `$\frac{1}{2}$` renders as
`$\frac12$` — the braces silently gone — and `$\sum_{i=1}^{n} i$` **fails the
build** with `ReferenceError: i is not defined`. Retype the delimiters; the
`$$` form takes its content raw and is immune.

**An unclosed `$$` eats the rest of the page.** Not one red formula: the
prose below it, the headings, everything, swallowed into a single error span
— so the section list empties and, in an `auto` document, every slide below
the typo vanishes from the deck. The build stays green and the content gate
sees nothing, because it checks frontmatter and the index, not body syntax.
The symptom to recognise is _"the document ends here"_.

**A decimal comma needs braces.** This one will bite a Spanish-language
course immediately, and it is silent. In mathematics a comma is _punctuation_,
so `0,25` renders as `0, 25` — with a gap — and its MathML comes out as three
tokens (number, operator, number) instead of one number, which is what a
screen reader reads aloud. Write `0{,}25`:

```mdx
$$
N_p = 0{,}25\,S_1 + 0{,}25\,S_2 + 0{,}25\,N_{TC} + 0{,}25\,N_L
$$
```

The `\,` between the number and the symbol is a thin space, which is how
multiplication is conventionally set. Neither is optional if you want the
formula to read as mathematics rather than as a list.

**A heading wants text in it.** `## $$\log_2 n$$` — a heading that is only a
formula — gets no id, no anchor and no entry in the section list, silently.
Write `## El costo, $$\log_2 n$$` instead.

**`<Slide title="...">` DOES support inline math and inline code** — since
ADR-0057, a small runtime tokenizer (`renderInlineTitle`) walks the string
looking for `$$…$$` math and `` `…` `` code. Both work:

```mdx
<Slide title="El costo del algoritmo: $$\Theta(N \log N)$$">
<Slide title="`power(x, e)`: elevar cortando el exponente a la mitad">
<Slide title="El widget `<StepShow>` para $$\log_2 n$$ pasos">
```

Tokenizing rules: only the `$$` / `$$` pair (double delimiter) is math,
so a single `$` in a title is left alone; a backtick pair marks inline
code the same way it does in prose. Malformed markers (unmatched `$$` or
lone `` ` ``) fall back to literal text — no build error, no crash. A
title that is ONLY a formula still gets a valid section anchor: `<Slide>`
passes the raw string to the heading's `slugSource` prop so the id is
computed from the source, not the KaTeX HTML.

While the KaTeX chunk loads (lazy, per ADR-0057), the raw LaTeX shows
briefly as fallback text — subsecond on a warm cache. The math renders
in the reader's theme automatically.

**Body math still uses `$$…$$` in prose**: rehype-katex processes it at
build time, so no runtime code loads for a page whose math is all in
plain prose.

Three things worth knowing, all measured rather than assumed:

- **No JavaScript is shipped.** KaTeX renders during the build, so a formula
  costs the reader a stylesheet and the font faces its own glyphs use — about
  42 kB for a typical formula, against ~162 kB gzip of editor for the first
  highlighted fence on a page (ADR-0018). The stylesheet is global — **3.94 kB
  gzip on every page in the site**, including pages with no mathematics
  (measured 2026-08-14; ADR-0027 §3 carries the figure and why it is debt). A
  page without a formula downloads **no fonts at all**.
- **A malformed formula does not fail the build.** It renders in KaTeX's
  error colour, like a broken wiki-link renders visibly broken. Nothing stops
  you publishing it — look at the page.
- **On a slide it is fine but not free.** A long display equation is wide, and
  ADR-0013 scales the whole slide down rather than clipping — so a formula
  that does not fit shrinks the prose beside it. No shipped document puts a
  formula in a deck yet, so there is no measured example to copy: check any
  slide carrying one, in landscape, and judge it yourself.

Screen readers are covered: KaTeX emits MathML beside the visual rendering,
so a formula is read as mathematics rather than skipped as decoration.

**`<Math>` for math inside JSX expressions**: when a formula has to live
inside a JSX expression attribute (a widget prop like `reveal={...}`) or
inside a JSX children expression that MDX has already interpreted, the
`$$…$$` route doesn't reach — rehype-katex only runs on prose. Use the
`<Math>` component:

```mdx
<ComplexityExercise
  reveal={
    <div>
      <p>
        El costo del paso es <Math>{"T(N-1) + c"}</Math>.
      </p>
      <Math block>{"T(N) = Nc \\Rightarrow T(N) \\in \\Theta(N)"}</Math>
    </div>
  }
/>
```

Same KaTeX pipeline as prose math, but loaded lazily at runtime — pages
that never mount a `<Math>` never fetch the KaTeX chunk. Two things worth
knowing:

- **Backslashes must be doubled inside JS string literals**: write
  `{'\\Theta(N)'}` and `{'\\log_2 e'}`, not `{'\Theta(N)'}` (the JS
  string parser eats the single `\`).
- `<Math>` is inline by default (rendered in a `<span>`); pass `block`
  for centered display math (`<Math block>{'…'}</Math>`).

Prefer `$$…$$` in ordinary prose — it renders at build time and costs no
runtime code. `<Math>` earns its cost only where prose math can't reach.

4. **Mark slides (optional)**: `<Slide title="...">...</Slide>` and
   `<SectionBreak />` are available WITHOUT imports. In the book view a Slide
   renders as its heading + flowing prose and a SectionBreak as a subtle
   divider; in presentation they cut slide boundaries. Worked example:
   `06-java-desde-cpp.mdx`.

   A `<Slide title>` renders that same `h2`, so **slide titles appear in the
   section list** — one more reason to give every Slide a title. An untitled
   Slide cuts a slide but contributes no section.

   **Each `<Slide title>` is deep-linkable from the book, and returns the
   reader to its title on exit** (ADR-0051). The h2 of a titled slide gets a
   `Presentar` button next to its `#` anchor, linking to
   `/d/:id/present?section=<slug>`; leaving the deck from a slide with a
   title lands the reader on the same h2 via `#<slug>`. Both work off the
   same slug the `#` anchor already exposes, so the title you write is what
   gets bookmarked — keeping it stable keeps live links working. In an
   `explicit` deck, only `<Slide title>` boundaries publish a slug — a
   loose book-only h2 like `## Ejercicios` stays button-less on purpose
   (there is no slide to link to).

   **A `<SectionBreak />` collects, it does not cut.** In an `explicit` deck
   only marked content forms slides: a markdown `##` after a SectionBreak does
   NOT cut a slide (only `auto` slices on h2 — `presentation/parser.ts`), so
   the heading is swallowed into one untitled slide and the deck gains a slide
   nobody chose. #79 shipped exactly that extra slide; only the `/present`
   walk finds it. Where you want a titled cut, write `<Slide title="…">`.

   **The same mechanism is a deliberate pattern when the swallowed `h2` IS the
   slide you want.** A break followed by an act heading and nothing else
   produces a title-only divider slide, which is what a lecture wants between
   acts — chapters 16 and 17 both ship it. The defect is an _unchosen_ slide,
   not the mechanism; the test is whether you walked `/present` and wanted what
   you saw. See [`teach-a-data-structure.md`](teach-a-data-structure.md) §1,
   which also records the other half of the rule: never put a break before
   `## Lo que sigue`, or the closing navigation gets projected.

5. **Add runnable code (optional)**: `<CodeEditor language="java" />` is
   likewise available without imports — Java, C++ or Python, compiled and run in
   the reader's own browser. Worked example: `07-java-tipos-y-flujo.mdx`, which
   ships five of them.

   > **Java has a sharp edge.** It runs on the page's main thread (ADR-0017), so
   > a student's `while (true)` freezes the tab and nothing recovers it — they
   > must close it. C++ and Python run in workers and are cut off cleanly, so
   > prefer them whenever the language does not matter to the lesson.
   >
   > When it does — a Java course teaching Java loops — ship it anyway, with
   > eyes open (accepted for #76). The editor is saved to `localStorage`
   > immediately before every run, so a frozen tab costs the reader a reload
   > rather than their work — but only what was in the editor **at that run**:
   > edits made and never run are lost. Warn in the prose where a loop is the point, keep
   > runaway inputs out of your examples, and never leave such an editor where
   > an unattended reader has no way to recover.

   Use a reading variant (`variant="read"`) for code you only cite: it loads no
   compiler at all.

5b. **Add an exercise (optional)**: `<Exercise>` gives the reader a problem to
solve, checked automatically in their browser. The statement is ordinary
prose; up to three annotated fences carry the rest (`starter` and `test` are
required, `solution` is optional).

**Read [`write-an-exercise.md`](write-an-exercise.md) before drafting one.**
This section is the mechanics — the tag and its fences. That guide is the
shape: the five beats a worked exercise moves through, the rule that nothing
is called before it is written, and the split between a worked exercise
(all five beats, the finished algorithm as `starter`, and its runnable block
ships on a slide), a posed one (beat 1 and stop, a skeleton `starter`, a
`solution` fence, and it stays book-only), and one solved in the book (the
statement and the finished program as `starter`, its `test` cases, no
`solution`, book-only).

````mdx
<Exercise title="¿Es par?">

Escribe `esPar`, que devuelve `true` si el número es par.

```java starter
class Solution {
    static boolean esPar(int n) {
        return false;
    }
}
```

```java test
check(Solution.esPar(4), true);
check(Solution.esPar(7), false);
```

```java solution
class Solution {
    static boolean esPar(int n) {
        return n % 2 == 0;
    }
}
```

</Exercise>
````

The `test` fence is inlined as the body of a generated `main` (in class
`NalandaCheck`), which is compiled beside the student's class and calls it —
so what is checked is the method, not what the program printed. Three
consequences worth knowing before you write one:

- **Statements only.** No method or field declarations: they are legal in a
  class body and illegal in a method body. Get it wrong and the _student_
  sees compiler errors for code they never wrote.
- **`check(obtenido, esperado)`** — the student's value first, the expected
  value second. Reversed, it still compiles and the feedback reads backwards.
  `check` is the only helper available, overloaded for `int`, `long`,
  `double` (compared with a 1e-9 tolerance, never `==`), `boolean`, `char`,
  `Object` (arrays compared by contents) and `int[]`, `long[]`, `char[]`,
  `boolean[]`.
- **The starter's imports do not reach the fence, and the compiler is Java
  8.** The fence sees one import, `java.util.Arrays`, which the harness
  writes itself (`harness.ts`); qualify every other library call in a case —
  `java.util.List`, `java.util.ArrayList` — and never `List.of(…)`, which
  Java 8 does not have either. #321's posed
  exercises shipped `List.of` checked against a newer JDK, and the browser
  answered `List cannot be resolved`, then `of` undefined: check a fence with
  `javac --release 8`, or by pressing **Comprobar** in the built site.

The class named in `starter` and the one the cases call must agree.
**Only Java validates**; C++ and Python refuse an exercise rather than report
a pass for something they never checked. Two class names are reserved by the
platform — `NalandaLauncher` and `NalandaCheck` — and a Java program declaring
either **at top level** is refused before it compiles, in an exercise or a
plain editor alike: the entry class or any other declaration in the file,
`class`, `interface` or `enum` (#123 — until then only the entry class was
checked). A _nested_ declaration is fine, since it compiles to
`Solucion$NalandaLauncher.class` and overwrites nothing.

**This applies to your `test` fence too, and its failure is addressed to you.**
The fence is compiled as `NalandaCheck`, so that one name is the harness's own
and costs you nothing. Your cases land inside its `main`, so a class you declare
there is local and equally harmless. But a fence whose braces do not balance
spills into the compilation unit, and if what spills is a reserved name the
exercise is refused **for every reader**, with a message telling them the fault
is the document's and not theirs. If a student sends you that screenshot, count
your braces.

The `solution` fence is **optional and display-only**: nothing about it ever
reaches the compiler. The widget shows a "Ver solución" button under the
exercise that toggles a read-only panel with the fence content; omitting the
fence hides the button entirely. Because nothing is compiled from `solution`,
the reserved-name rules above do not apply to it — reuse the same class name
you seeded in `starter`, and let the reader compare shape for shape. Put it
AFTER `test` so the source order matches what the reader sees. The panel
appears on demand alongside the student's own draft; their code is never
overwritten by the solution.

Editing a shipped `starter` fence changes the key its drafts are stored
under: every student's saved attempt at that exercise becomes unreachable
(ADR-0020 §3). Fixing a typo in a starter is cheap; rewriting one after a
class has used it is not.

The cases are hidden until the first run — pacing, not secrecy. Everything
under `content/` is published, so the page source reveals them to anyone who
looks: never author an exercise whose cases must stay private.

Worked example: `07-java-tipos-y-flujo.mdx` (six exercises, one of them on a slide).

**Exercises are book-first sections.** An exercise lives under `## Ejercicios`
unless the classroom flow needs it projected — an exercise earns a slide only
then, and any deck an issue promises must either ship as slides or the issue
must be amended when the delivered deck differs (#79's issue promised five
exercise slides plus a closing slide; the deck shipped cover + 25 slides with
exercises and «Lo que sigue» as book-only sections).

5c. **Compare two listings (optional)**: `<SideBySide left="C++" right="Java">`
places exactly two blocks next to each other, stacking on a narrow screen.
For a course whose students already program, the comparison is often the
lesson itself. Half the page is all a column gets: check the longest line of
both listings on a slide, not only in the book.
Worked example: `06-java-desde-cpp.mdx`.
A listing beside the drawing of what it builds — a class beside the node it
makes in memory — is the other use, with `align="center"`: the listing fills
its column and its lines sit in the middle beside a taller drawing, and the
drawing sits in the middle beside a taller listing (#321, ADR-0029 §Amended
by). Two listings keep the default, `align="start"`, so they stay level line
by line. Worked example: `21-edd-arboles-i.mdx`, «El nodo binario».

Full usage docs, props and live examples for every document-facing component
live in the catalog — browse `/catalog`, which is generated from the components
themselves rather than maintained by hand.

5d. **Draw the memory (optional)**: `<StepShow>` + `<MemoryVisual>` show
variables, stack frames and heap objects — from a **state you write** beside
the code, walked one step at a time. Each `<Step>` declares which lines to
highlight and holds any JSX (usually a `<MemoryVisual>` for a memory picture,
but other visuals plug in the same way):

```mdx
<StepShow
  language="java"
  code={`class Punto {
    int x, y;
    Punto(int x, int y) { this.x = x; this.y = y; }
}

public class Demo {
public static void main(String[] args) {
Punto a = new Punto(1, 2);
Punto b = a;
b.x = 99;
}
}`}

>

  <Step lines={[8]}>
    <MemoryVisual state={{
      frames: [{ name: 'main', variables: [{ name: 'a', value: { kind: 'ref', id: 1 } }] }],
      objects: [{ id: 1, kind: 'object', type: 'Punto', fields: [
        { name: 'x', value: { kind: 'primitive', type: 'int', text: '1' } },
        { name: 'y', value: { kind: 'primitive', type: 'int', text: '2' } },
      ]}],
    }} />
  </Step>
  <Step lines={[9]}>
    {/* a and b share one box now — write it literally: two variables carrying
        the SAME ref id. That equality is the whole lesson. */}
    <MemoryVisual state={{
      frames: [{ name: 'main', variables: [
        { name: 'a', value: { kind: 'ref', id: 1 } },
        { name: 'b', value: { kind: 'ref', id: 1 } },
      ]}],
      objects: [{ id: 1, kind: 'object', type: 'Punto', fields: [
        { name: 'x', value: { kind: 'primitive', type: 'int', text: '1' } },
        { name: 'y', value: { kind: 'primitive', type: 'int', text: '2' } },
      ]}],
    }} />
  </Step>
</StepShow>
```

**You are responsible for the picture being TRUE.** This is the reversal of
ADR-0028 (the ADR superseding 0028 records it in full): the predecessor widget
compiled the snippet beside the diagram and ran it, so the drawing could never
drift from the code — at the cost of a Java compile + JVM per instance. The
new pattern trades that guarantee for a fraction of the load, and hands the
truth-preserving job back to you. Draft the states with the snippet in a
`<CodeEditor>` open beside the doc, and step through them at 1440px in both
themes before committing.

What is worth knowing before you write one:

- **The step highlight is a per-line box**, over a syntax-coloured listing
  (`lines={[8, 9]}` lights lines 8 and 9 of the listing; numbers are 1-based
  and blank lines count). Empty is legal — a step whose lesson is what
  appears beside the code, not which line is running, passes `lines={[]}`.
  A listing quoted from a file (§5i) is the exception: its steps name the
  FILE's lines, and one outside the quoted range is refused with an
  authoring error that names the step — on the page, in `npm run preview`
  (the widget is lazy, so no render test reaches it), and in the content
  suite (`content/architecture.test.ts`).
- **A wrong `lines` in a written listing is invisible to every gate.**
  `CodeStepper` drops an out-of-range number silently, so an in-range but wrong one survives the
  build, the suite, the preview and the `sr-only` live region alike. Read each
  step's lit line against its own caption in the browser; when two steppers
  share a listing, their `lines` arrays must agree. #277 shipped two
  off-by-ones this way, both from re-wrapping a guard onto two lines and
  renumbering the steps by hand afterwards — so wrap the fence FIRST, then
  write the arrays.
- **Style with inline `style` and `var(--color-*)`, never a Tailwind class.**
  Tailwind's scanner is rooted at `apps/web`; `content/` sits outside it, so a
  utility class that appears only in an `.mdx` is never generated and the
  element paints with inherited styling past a green build. Verified against
  the published stylesheet: `space-y-3`, `leading-relaxed` and `font-sans`,
  used only under `content/`, are absent from it.
- **Any JSX inside a `<Step>`.** For memory pictures, `<MemoryVisual>`; for a
  call-stack, tree, hash-table or sequence-diagram widget as they land, the
  same shape.
- **Two `new String("hola")` draw as two boxes**, because the shape carries
  IDs and you assign two of them. That is what makes the `==` trap visible
  instead of asserted.
- **Cross-frame aliasing is announced in the accessible name** —
  `main.a` and `swap.q` naming the same object id come out as "apuntan al
  mismo objeto" so a reader who cannot see the arrows still gets the lesson.
- **One assignment per step.** Each `<Step>` lights the one statement that
  changes something — a loop's test and its body are two steps, a push and
  the move that follows it two more. Several lines lit at once collapse the
  lesson into a summary (Miguel, #209; re-applied to every walk of #322's
  exercises). Worked case: the iterator's walk in `22-edd-arboles-ii.mdx`.
- **On a slide, every frame keeps one size — and `<StepShow>` keeps it for
  you.** The deck rescales the slide whenever its content changes size, so a
  frame taller than the others would shrink the whole slide as the reader
  steps onto it. Since #363 the widget lays every step's frame (and every
  `under`) in one cell, only the current one visible, so the box is the size
  of the largest frame from step 1. In the book a walk far from the viewport
  lays only its current frame and its last, and lays all of them once it is
  within a screen of it — so **make the last frame the largest** where you
  can. What stays yours is the drawing: every frame at its final layout,
  room for its most items, what does not exist yet drawn empty — a smaller
  frame is centred in the cell and the picture shifts. Sweep every frame for
  one scale (`teach-a-data-structure.md` §Checklist; the rule is
  `frontend-code-style.md` §Styling). A widget that mounts one frame at a
  time (`<SequenceStepper>`, a hand-rolled one) still needs its largest
  frame reserved by hand.
- **State is scoped per widget.** Two `<StepShow>`s on one page step
  independently.
- **A long listing with a small drawing goes `beside`.** On a slide,
  `<StepShow beside>` puts the drawing to the right of the code and breaks
  out to three quarters of the viewport instead of half; the book stacks as
  always. It exists for a whole class walked in one widget — #322's BST
  iterator, twenty-eight lines, put the slide at 0.577 stacked and at 0.755
  beside. The code column it leaves is narrower than the stacked panel; its
  measurements are in `teach-a-data-structure.md` §6bis. `ratio` splits the
  two columns: `"55/45"` (the default), `"50/50"`, `"60/40"` or `"40/60"`;
  any other value is an authoring error. Its other props — `program` and
  `helper` listings over the method, `<Step under>` for what the program
  holds after the step, `codeName` — are in `/catalog/c/StepShow`.
- **No Java compiler.** The widget mounts no JVM. It DOES load CodeMirror
  for syntax-coloured listings (through `<CodeStepper>` and
  `loadGrammar('java')`, same shape every other `java` fence on the site
  gets since #85), so `<StepShow>` ships behind a lazy wrapper — pages
  without a diagram pay none of it. `<MemoryVisual>` stays eager because it
  is pure SVG code and pulls no third-party. ADR-0049 §Consequences carries
  the measured deltas.
- **Author-driven state has an author-catchable safety net.** `<MemoryVisual>`
  refuses two structural mistakes before rendering: two objects sharing an
  `id`, and a `{ kind: 'ref', id }` pointing at an `id` not in `objects`.
  You see an `AuthoringError` naming the frame/field, not a silently wrong
  picture (ADR-0049 §Consequences).

Decisions behind all this: ADR-0049 (which supersedes ADR-0028, #209).
Worked examples, live: `/catalog/c/StepShow` and `/catalog/c/MemoryVisual`.

5e. **Predict before revealing (optional)**: `<PredictOutput>` shows a snippet
and lets the reader commit to a prediction — typed into a textarea — before
executing the code and revealing what it **actually printed**. The reveal is
what the JVM said, never an answer you write in prose, so the trap has to
demonstrate itself for the card to show anything at all:

````mdx
<PredictOutput title="Dos veces new String">

¿Qué imprime este programa?

```java predict
class Trampa {
    public static void main(String[] args) {
        String a = new String("hola");
        String b = new String("hola");
        System.out.println(a == b);
        System.out.println(a.equals(b));
    }
}
```

</PredictOutput>
````

Contract: prose + **exactly one** fence marked `predict` (` ```java predict `).
The fence never renders in the flow — its source lands in the read-only
listing, and showing it twice would spoil the point. Same shape as an
`<Exercise>` reads its `starter`/`test` fences.

Six things worth knowing before you write one:

- **Java only**, and Java 8 like everything else here. `language` accepts the
  three runtime ids but no shipped document uses another today; changing that
  needs a decision about what "predict the output" means for a language whose
  interesting mistakes are not `System.out.println`.
- **The reveal is a real run.** An answer written in prose can be wrong and
  ship past a green build (the general principle behind ADR-0019 §7 — _a
  written verdict is feedback, not evidence_); wrapping a real editor and
  running through the shared runtime seam is what defeats it. The JVM is
  the one saying so.
- **The reader's typed prediction is deliberately disposable.** Unlike
  `<CodeEditor>` and `<Exercise>` — which save to localStorage before every
  run (step 5 above) — `<PredictOutput>` keeps the prediction in React state
  and never persists it. A Java freeze loses it; a reload loses it. That is
  the design: the prediction only earns its keep next to the reveal that
  falsifies or confirms it, and pretending the reader is committed for the
  next session would be pretending.
- **The same Java sharp edge as step 5** (ADR-0017): main-thread execution
  means a `while (true)` freezes the tab. Keep every predict snippet
  terminating — this component is for pinpoint programs, not loops.
- **Two of these on one page share one JVM and one queue** with every other
  Java editor, so a page of six PredictOutputs is what a reader waits behind
  one at a time. The footer chip says so while it waits.
- **Both platform class names are reserved** — `NalandaLauncher` and
  `NalandaCheck`. A snippet declaring either at top level is refused before
  the JVM boots.

Decisions behind all this: same frame as ADR-0010 (catalog contract),
ADR-0017 (Java threading), and the "verdict-is-feedback" principle of
ADR-0019 §7. Worked examples, live: `/catalog/c/PredictOutput`.

5f. **External links**: write them as explicit `https://`. Markdown now parses
GFM, so a bare URL becomes a link on its own — and a bare `www.host` resolves
to **`http://`**, a cleartext link the reader can be downgraded on. Tables,
strikethrough (`~~`), task lists and footnotes also work now.

**An MDX comment — `{/* … */}` — is written on ONE line.** Spread it over two
and a Prettier run over the file rewrites it to `{/_ … _/}`: prettier parses it as
markdown first, does not recognise a multi-line brace expression, and reads the
asterisks as emphasis. What lands is not a comment, and the build stops on it
with `SyntaxError: Unterminated regular expression` pointing at acorn rather
than at your document. Single-line comments survive formatting untouched. Both
forms hit while writing `01-bienvenida.mdx` (#120).

**Note which Prettier.** `npm run format` runs from `apps/web/` and does NOT
reach `content/`, so the tree is unformatted by convention and the hazard comes
from an editor's format-on-save or from aiming `prettier --write` at `content/`
by hand — which also rewrites hundreds of lines nobody asked to change.

**An email address is written bare**, never in markdown's `<…>` autolink form.
This is MDX: `<name@host.cl>` opens a JSX tag, and the compiler stops the
build on the `@` (`Unexpected character '@' (U+0040) in member name`). GFM
autolinks the bare address anyway, so the angle brackets buy nothing and cost
a red build — hit while writing `01-bienvenida.mdx` (#120).

5g. **Draw a diagram (optional)**: `<Mermaid>` renders a diagram from its
source, written as a prop — a class diagram today, and the same surface will
carry sequence, state and entity-relationship diagrams as the course needs
them (ADR-0040). The source is exactly what would sit inside a ```mermaid
fence:

```mdx
<Mermaid
  title="Un mismo dispatch, dos jerarquías"
  source={`classDiagram
    class Vehiculo {
        +describir()
    }
    class Auto
    Vehiculo <|-- Auto`}
/>
```

- **`source` is required** — missing or blank renders an authoring error, not
  a broken figure. `title` is the figure's accessible label (defaults to
  "diagrama").
- **The library is heavy and lazy.** The mermaid chunks (~200 kB gzipped)
  download only when a page actually mounts a diagram, once per reader. Keep
  to one diagram per section — the budget ADR-0040 declares.
- **The paint exists only in a real browser.** The suite parses the syntax of
  every authored diagram with the real library
  (`app/mermaidSources.test.ts`), but cannot lay the diagram out — open it in
  `npm run preview`, in both themes, in the book and on its slide. Same reason
  as in 5d and 5e.
- A diagram mermaid rejects renders the library's message in an authoring
  banner and re-renders on the next source or theme change — the error is for
  you, not for the reader.

Decisions behind all this: ADR-0040. Worked example:
`content/courses/sample-course/10-objetos.mdx` (§7); live:
`/catalog/c/Mermaid`.

5h. **Run an operation over a data structure (optional)**: `<SequenceStepper>`
animates one operation over one structure, frame by frame — the Java listing on
top with the running line lit, the structure drawn below, a narration line and
the controls at the foot. Two props choose what it shows:

```mdx
<SequenceStepper
  eda="linked-list-singly"
  operation="insert-at"
  values={[7, 3, 1, 5]}
  value={9}
  index={2}
/>
```

`eda` is the structure — `dynamic-array`, `linked-list-singly`,
`linked-list-doubly` or `linked-list-circular` — and `operation` is what to
animate: `get-at`, `insert-first`, `insert-last`, `insert-at`,
`insert-ordered`, `remove-first`, `remove-last`, `remove-at` or `search`.
(A fixed-capacity `array` recipe existed until #304 deleted it, with no class
having mounted it — ADR-0074 §Amended by #304.)
Since #304 there is also `heap-max` (ADR-0077): a binary max-heap drawn
twice — as the complete binary tree and as the 1-based array `data[0..]`,
side by side on a slide and stacked in the book — with two operations of its
own and valid nowhere else: `insert` (swim, growing the block when full) and
`extract-max` (swap root and last, `n--`, sink, then the dynamic array's
`shrinkIfSparse()`, which halves the block by integer division). An empty
heap starts at `new int[2]`, so `values={[]}` with several `value`s shows the
block growing 2 → 4 → 8. Its readout is `n`, `data[0]` is drawn as unused,
and `capacity` is `data.length` with slot 0 included. `insert` and
`extract-max` refuse a starting array that is not already a max-heap.
Since #321 there is also `binary-tree` (ADR-0083): a linked binary tree
with every node in the column of its inorder position and a strip under it,
and operations of its own — `preorder`, `inorder` and `postorder`, each
filling the strip one visit at a time, and `height`, each call answering
after both of its sides; none of the four is valid on any other recipe.
Every call is a frame of its own, the empty ones too: a call that lands on
`null` lights the base case and draws the empty subtree (ADR-0083 §5). It
also takes `search` (`target`), which may have to compare every node. Its
`values` is the tree in LEVEL ORDER with `null` for a missing child
(`values={[3, 9, 1, 4, 7, null, 6]}`), and a `null` has no children written:
the entries after it belong to the next node still waiting, so
`[1, 2, null, 3, 4, null, null, 5]` hangs 5 under 4 — not the heap's
numbering, which would hang it under 3 (ADR-0083 §4). A value with no parent
is refused, so are gaps left over at the end, a `null` on any other recipe is
refused, and the cap of eight counts nodes, not gaps. A value may also be a symbol, so an expression tree keeps its operators
(`values={['*', '+', '−', 3, 4, 5, 1]}` is (3 + 4) * (5 − 1)); a symbol on
any other recipe is refused too. A second tree recipe, `bst`, is the search tree: `values` is the
insertion order that builds it (a repeated value is refused), `search`
chooses a side at every node and fades the one the invariant rules out,
`insert` (`value`, an array for several) hangs each value as a leaf in a
column reserved from the first frame — with no strip under it: a search tree
keeps no array, and a strip there read as one (#322); with `program` and
`values={[]}` the listing is the program that builds the tree, one frame per
`tree.insert(x);` line — and `remove` (`target`) runs the three cases — a leaf, one child, and two
children by copying the successor's value into the node and removing the
successor; with `program` and `target` an array, the program — the tree
built by a loop of insertions, then one `tree.remove(x);` per target — is
listed beside the method, which is walked for every removal with the
program's line lit. `inorder` walks it as the binary tree's does. Every `bst` listing
is the method the tree offers, `public`, and for the recursive ones the
`private` method it calls with the root; the first frame lights that call
(#322). `search` keeps one name over the chains and both trees, `insert`
over the heap and `bst`. The binary search and `bst`'s `search` write the
value sought beside the structure on every frame («se busca el 6»).
`iterative` puts the recursive version of an
operation on the left and the iterative one on the right, the two listings
lit at the same moment (#322): on `bst` × `search` and `insert`,
and on `dynamic-array` × `binary-search` with one target — the operations
whose two versions take the same decisions in the same order. `remove`, the
AVL's operations and the traversals stay recursive: the first needs the
parent of every node, the AVL rebalances on the way back, and an iterative
traversal needs a stack of its own. Anywhere else `iterative` is an
authoring error.
Since #322 a third tree recipe, `avl`, rotates: `rotate-right` and
`rotate-left` (`target`, the node that rotates; it needs the child that goes
up), valid on no other recipe. For them `values` builds a PLAIN search tree,
inserted in that order with no rebalancing, so a slide can rotate a tree
that leans (`values={[3, 2, 1]} target={3}`). One frame per reference the
method changes; every node holds its level until the caller takes `q`, so
the frames in between show a subtree with two parents and `q` pointing back
up at `p` — that reference gets an arrowhead — and the strip keeps the same
inorder from the first frame to the last. The listing is the class's
rotation before the AVL gives its nodes a height (ADR-0086). The double rotations are operations too, `rotate-left-right` and
`rotate-right-left` (`target`, the node; it needs the child on the side it
leans and that child's grandchild inside): their listing is the method of
two calls, with `rotateLeft` and `rotateRight` side by side under it, and
each call is walked inside its simple rotation an assignment at a time
while the call stays lit above; the names on the drawing are the running
method's (Miguel's review: with one frame per call "the steps get lost"). Rotate a tree that LEANS, so the rotation lowers it
and the last frame says so — equal sides come out as a mirror (#322).
`avl` also takes `insert` (`value`, an array for several) and
`remove` (`target`), the search tree's listings — the public method over the
private one, the first frame lighting the public call — with `return
balance(node)` as the private one's last line; for these two `values` builds a REAL AVL, rotating as it goes,
with no frames. Every node carries its balance factor in a badge (`+1`,
`0`, `−2`), read off the heights the nodes store — so a factor above the
node being balanced may still be the old one, and changes when the walk
back reaches it. Each node of the way back gets its `balance` frame; a
rotation inside them is one frame, a double one two. `insert` and `remove`
list `balance` beside them, and every frame of the walk back lights what
`balance` does in it (stacked under `insert` the slide measured 0.545; side
by side it is as tall as the taller listing). Two listings share the width
in halves, three (with `program`) a fifth and two fifths each; `remove` is
the search tree's without its comments, which do not fit. The class also puts `balance` on a slide of its own, as a fence, with
the same lines. The drawing
holds twelve nodes on `avl` × `insert` and `remove` (a real AVL is at most
four levels tall with twelve) and eight everywhere else: enough for a
removal that rotates at two levels, whose smallest tree has twelve nodes.
`avl` × `insert` (from `values={[]}`) and `avl` × `remove` (from the tree
`values` builds, `target` an array) also run as a program, shown as the
search tree's program of removals: the program beside the method and
`balance`, walked for every call with its program line lit. A class walks
ONE value through the code first, then the run beside it; a run of
removals is chosen to go through every case of the rebalancing.
Since #326 there is also `hash-chaining` (ADR-0084): a hash table drawn as a
contiguous strip — `table`, with its index — with the list of each position
hanging under its cell, and four operations: the class's `contains`, `add`
and `remove`, and `resize`, the method `add` calls when
`size == table.length`. `search` and `insert` keep their names from the other
recipes, `remove` shares its name with the search trees, and `resize` is
valid on no other recipe. `resize` draws the old
table beside the new one, of `nextPrime(2 * capacity)` positions, and puts
every key back through `add`, so it takes a `capacity` of at most five.
`hash-probing` is the same set of keys with linear probing: `keys` and a
parallel `deleted` drawn as two contiguous strips, the cursor `i` under them,
and `search`, `insert` and `remove` — `remove` marks `deleted[i]` and leaves
the key in its cell. Its listing keeps `used`, the cells that are not null,
marks included, shown to the right of `size`, and its `add` resizes before the new key
would use more than half of them; it refuses a starting table past the half,
and, without `grow`, an insertion that would trigger that resize. A table
starts with no marks: they come from `remove`, and a later removal of the
same program walks past them. On both tables the keys are TEXT: `values` is the keys
already in the table, added in order — with lists each at the front of the list
of its position, with probing in the first free cell from its hash
(`values={['Ana', 'Bea', 'Eva']}`), the key an operation works with
is `target` (`search`, `remove`) or `value` (`insert`), and `capacity` is the
number of positions, two to eleven (seven when it is left out). The position
drawn is the class's own `hash(String key)`, pinned against the JVM. A number
where a key goes is refused, and so is text on any other recipe. Several keys
replay the same listing over the same table. With `program`, `insert` and
`remove` show the program that calls them beside the method, as on the search
trees: the table created (`ChainedHashTable names = new ChainedHashTable(7);`,
or `ProbingHashTable`), the keys of `values` added one per line, and one call
per key of the run; every call is walked through the method with its program
line lit (#326 review: «Inserciones en una misma tabla», «Eliminaciones en una
misma tabla»). `grow` (on `hash-chaining` and `hash-probing` × `insert`, never
with `program`) lists `add` with the
lines that resize and `resize` under it, and walks `resize` inside the run
whenever `add` would resize: with lists when `size == table.length`, with
probing when `2 * (used + 1) > keys.length` (from `capacity={2}` both go
2 → 5 → 11). On a slide its
listings go in a column on the left and the table on the right; a resize whose
two tables pass twelve positions together draws `old` on top and the new
table under it («Inserciones que hacen crecer la tabla»: from `capacity={2}`,
2 → 5 → 11; on the probing table «Una tabla con sondeo que crece», the old
arrays over the new ones). A growing run refuses a key it would add twice and,
on `hash-chaining`, a starting table with more keys than positions: `add`
would have resized it already.
`values` is the starting contents; `value` feeds the inserts, `index` the
positional operations (`get-at` included), and `target` the searches
(`search`, `binary-search`), `insert-ordered`, and on the trees the node an
operation acts on (`remove`, the rotations).

**Every argument also takes an ARRAY, and that is the default shape for a
slide about cost.** `value={[9, 4, 6]}`, `index={[0, 3, 6]}`,
`target={[7, 8, 4]}` run the operation once per element over the same
structure, and `times={3}` does the same for the three removals that take no
argument (`remove-first`, `remove-last`, `extract-max`); a traversal or a
height on `binary-tree` takes none either, runs once over the whole tree and
ignores `times`. **At most twelve runs**, on every recipe — beyond that nobody
follows the steps on a slide, and the widget says so. One run shows what the operation DOES;
several runs show what it COSTS, because the reader watches the walk change
length instead of being told it does. `insert-at` needs one `index` per
`value`. `insert-first`, `insert-last`, the heap's `insert` and the search
trees' `insert` also accept `values={[]}`, so a slide can build a chain, a
heap or a tree from nothing.

The widget's own chrome carries a speed selector and, in the corner of the
structure panel, two readouts: the live `size` (`n` on the heap, the name its
listing uses; the keys on the two hash tables, not counting a marked one) and the `capacidad` on
the dynamic array and the heap — and on `hash-probing` a third, `used`, to
the right of `size`. The tree gets neither: its listings have no size field to show (ADR-0083,
ADR-0074 §Amended by — #321). The
elementary-operation count is not on screen: #294 took it off, because one
run shows one number and one number is not a growth rate. Neither readout is
an authoring choice, and no slide has to ask for them.

The multi-run form appends the calling program under the method, and each
frame lights both the line inside the method and the call being run — on
the chains, the dynamic array and the heap. `binary-tree`'s listings are the
recursive methods themselves: several `target`s replay the same `contains`
listing from a clean tree, with no calling program. The search trees put the
program BESIDE the method instead, and only with `program` (above): on
`bst`'s removals and `avl`'s insert and remove; `bst`'s insertions show the
program alone, one frame per line. Indices
are checked against the structure as it is BY THEN, not as it started, and a
removal asked for more times than the chain has nodes is refused at boot —
the listing throws there. `tail` draws a tail pointer on a list, and on
`linked-list-doubly` it is what makes `remove-last` legal at all;
`showCode={false}` hides the listing for either of two reasons — the slide
already carries it, or the class deliberately shows no code for that
structure at all (the array acts of `19-edd-stack-queue.mdx`, where printing
the widget's `insertLast` would introduce a listing the class chose not to
teach, under a name the slide teaches as `push`) — and
`autoplay` / `speed` behave as in every other stepper.

What is worth knowing before you write one:

- **Showing the same operation over two structures is two nearly identical
  tags.** That is what the widget is for; the surface does not change between
  combinations, so the reader compares the COST rather than re-reading a new
  widget — and since #294 closed the single-run restriction, a pair that
  crosses families is two tags of the same shape as well. Worked case, the
  Queue act of `19-edd-stack-queue.mdx`: `eda="dynamic-array"` against
  `eda="linked-list-singly" tail` (ADR-0074 §Amended by — #294).
- **Not every recipe takes every operation.** The widget prints Java a student
  may copy, so a pair is valid only when the listing belongs to the structure
  the picture draws. `dynamic-array` and `linked-list-singly` take all nine
  (bar `insert-ordered` on the dynamic array — this course presents order as
  a variant of the list and never defines an ordered array). The dynamic
  array alone takes a tenth, `binary-search` (#322): a list cannot reach its
  middle in one step, and `values` must be sorted with no repeats, or the
  widget refuses it — it would otherwise answer wrongly with no error. The
  two VARIANT recipes take less, and the heap and the trees take only their
  own:

  | Receta                 | Operaciones                                                                             |
  | ---------------------- | --------------------------------------------------------------------------------------- |
  | `linked-list-doubly`   | `get-at`, `search`, `insert-first`, `remove-first`, y `remove-last` **solo con `tail`** |
  | `linked-list-circular` | `insert-first`                                                                          |
  | `heap-max`             | `insert`, `extract-max` (y ninguna otra receta acepta estas dos)                        |
  | `binary-tree`          | `preorder`, `inorder`, `postorder`, `height` (y ninguna otra receta acepta estas cuatro), y `search` |
  | `bst`                  | `search`, `insert`, `inorder`, `remove` (la última, solo en los árboles de búsqueda y en las tablas hash) |
  | `avl`                  | `rotate-right`, `rotate-left`, `rotate-left-right`, `rotate-right-left` (solo aquí), `insert`, `remove` |
  | `hash-chaining`        | `search`, `insert`, `remove` (compartida con los árboles de búsqueda), `resize` (solo aquí) |
  | `hash-probing`         | `search`, `insert`, `remove` (compartida con los árboles de búsqueda y la otra tabla) |

  Anything else is an `<AuthoringError>` naming the operations that recipe does
  have; a heap operation on a Sequence recipe is refused pointing at
  `eda="heap-max"`, a traversal or `height` pointing at
  `eda="binary-tree"`, a rotation at `eda="avl"`, `remove` at
  `eda="bst"`, `eda="avl"`, `eda="hash-chaining"` or `eda="hash-probing"`, and
  `resize` at
  `eda="hash-chaining"`.
  Ask for one it does not and the answer tells you which to
  use instead.

- **Every recipe animates as many runs as you ask for**, up to twelve —
  more steps than anyone follows on a slide. Pass an array on `value`,
  `index` or `target`, or `times` on the three removals that take no
  argument. A removal is checked against the structure as the runs before it
  left it, so three `pop` over two elements is refused at boot.
- **`method` and `receiver` show the listing under the document's own
  names** — on the chains and the heap. The trees ignore them: `binary-tree`
  has no calling program to rename, and the programs of `bst` and `avl`
  always name the tree `tree`; the programs of the two hash tables always
  name the table `names`, and ignore them too. A class that has just taught `pop` =
  `deleteFirst` and then mounts
  the widget gets a listing saying `deleteFirst`, three times, over a
  variable called `list` — the pila's own method, wearing the chain's name.
  `method="pop" receiver="pila" receiverType="Stack"` renames the
  signature, every call and the line that constructs the object, together —
  all three, or the program says `LinkedList pila = new LinkedList();` and
  calls `push` on it. The body does not change, so use it only where the two really
  are the same method (which is what the mapping table of the class asserts).
- **`pointer` keeps a field of the structure on screen.** The dynamic array
  only. `pointer="top"` draws a named arrow on EVERY frame, aimed at
  the end the operation works on — the last live slot for the `*-last`
  operations, the first for the rest, and at nothing when the block is empty.
  The `i` / `j` cursors belong to the OPERATION and vanish between runs; this
  one is the structure's own field, which is what the contract is written in
  terms of. **Naming it stands the cursors down**, because `i` lands on the
  same cell as `top` and says the same thing with a second arrow. A slide
  that names no pointer keeps them — though no slide of #294 does: all four
  of its array mounts name one (`top`, `top`, `rear`, `front`), so the
  cursors stand down everywhere and the `i` / `j` path ships with no reader.
- **`capacity` is the block; the dynamic array and the heap have one.** On
  `dynamic-array` it is where the resize falls: the default starts the block
  FULL, so a single insertion shows the growth, and an author running several
  passes a larger one to choose which of them pays (#294's push slide runs
  four over a block of four, and the third doubles it). The drawing shows the
  block this frame has, so the filling and the doubling happen on screen. On
  `heap-max` it is `data.length` with slot 0 included, so at least
  `values.length + 1`, and it defaults to full exactly as on the dynamic
  array.
- **The widget refuses the author, not the reader.** An index outside the
  structure, an unsorted list handed to `insert-ordered`, a heap that does not
  start as a max-heap, a `capacity` that is not an integer or is too small for
  `values`, `values` that are not sorted with no repeats on `binary-search`,
  an unknown recipe, a pair the recipe does not offer, `program` together
  with `iterative` or with `grow`, or more nodes than the cap below — each renders an
  `<AuthoringError>` naming the problem. A combination of two props that
  each has its slide is not thereby supported: when it would need code of
  its own and no slide mounts it, `traceFor` refuses it instead of carrying
  that code (#331 review: `program` with `grow` had a constructor on two
  lines, a row of three listings and a layout branch no trace reached).

  **`npm run test` does NOT see these.** The widget is registered lazily, so
  `app/contentRenders.test.tsx` paints the `<Suspense>` fallback and never
  mounts it: an authoring error on a published slide stays green in the full
  suite and appears only under `npm run preview` (`apps/web/CLAUDE.md` §2,
  class 4). Walk every slide that carries the widget, and add each combination
  the document mounts to `SequenceStepper.test.tsx`, which renders the real
  component.

- **Up to eight values — twelve on `avl` × `insert` and `remove`.** Beyond
  that the nodes stop being legible projected, and the widget says so
  instead of drawing them. The exception (ADR-0086 §4): a real AVL of twelve
  nodes is at most four levels deep, where a search tree of twelve can be a
  chain eleven deep. The bar for the next one: a recipe whose own invariant
  bounds the drawn height at that size, with the slide measured. A single
  `value` counts as one, as a list of one does.
- **It already breaks out of the prose column in presentation**, like
  `<SortStepper>` and `<StepShow>`. Do **not** wrap it in
  `<PresentationWide>` — that doubles the breakout and lands it off centre
  (§6b).
- **The picture only exists in a real browser.** The frames and the geometry
  are pinned by the suite, but nothing in the build or the suite can see the
  SVG — open it in `npm run preview`, in the book and on its slide, in both
  themes, and walk it.

Decisions behind all this: ADR-0074, extended by ADR-0077 for the heap, by
ADR-0083 for the binary tree and the search tree, by ADR-0086 for the
AVL, and by ADR-0084 for the two hash tables; ADR-0074's `Amended by: #322`
for `binary-search`.
Live: `/catalog/c/SequenceStepper`.

5i. **Quote code that lives in a file (optional, ADR-0091).** When a class
   quotes the same code on several slides — an interface, a class, a method a
   walk steps through — keep it once, in a folder beside the document named
   after it (`26-grafos-tda-modelado.code/AdjMatrixGraph.java`), and quote it
   by reference instead of pasting it:

   ```mdx
   <SourceFile src="./26-grafos-tda-modelado.code/AdjMatrixGraph.java" range="15-19" />

   <StepShow
     codeSrc="./26-grafos-tda-modelado.code/AdjMatrixGraph.java"
     codeRange="15-19"
     programSrc="./26-grafos-tda-modelado.code/Main.java"
     programRange="5-8"
     helperSrc="./26-grafos-tda-modelado.code/Graphs.java"
     helperRange="4-11"
   >
     <Step lines={[16]} programLines={[7]} helperLines={[9]}>…</Step>
   </StepShow>
   ```

   The program (`Main.java`, line 7) calls `Graphs.readEdges`, which calls
   `addEdge` (line 9 of `Graphs.java`): three listings, each lit by its own
   prop. Props: `/catalog/c/StepShow`, `/catalog/c/SourceFile`.

   - **Lines are the file's.** The listing numbers its lines as the file does,
     and a `<Step>` names FILE lines. Move a range when you add lines above it.
     A step that lights a line outside its range is an authoring error naming
     the step, and so is a listing given both written and quoted (`code` with
     `codeSrc`).
   - **The listing says what it leaves out.** A fold row counts the lines
     above and below the range, and «Ver archivo» opens every file of the
     listing whole. The quoted text drops the indentation its lines share.
   - **A path relative to the document**, like a figure's `src`, written as a
     quoted string (never `{…}`, which the rewrite skips), to a **`.java`**
     file: `lib/contentCode.ts` globs only `content/**/*.java`, so another
     language means widening that glob first. A missing file fails the suite
     (`content/architecture.test.ts`); one outside the glob shows an
     authoring error on the page. In `npm run dev`, a file added after the
     server started can stay out of the glob; restart the server.
   - **A later class may quote an earlier class's files** (Miguel,
     2026-11-12, for #357): `./26-grafos-tda-modelado.code/AdjListGraph.java` (from a sibling document)
     resolves like any relative path. A new class of code the later class
     writes — a traversal — goes in its own `<doc>.code/`. A method that
     belongs to an earlier file (`Graphs.degrees`) may be added at its END,
     which moves no quoted line; never above lines another slide quotes. A
     file another document quotes is not otherwise edited without moving that
     document's ranges too — the content suite catches a step pushed out of
     its range, not one that still lands inside it on the wrong line.
   - **An exercise's solution lives in `<doc>.code/<exercise>/Solution.java`**,
     which its walk quotes; the `<Exercise>` starter of a worked exercise
     carries the same `class Solution` verbatim, after its imports and
     support types (`write-an-exercise.md` C5). The content suite checks it.
   - **Code that exists only on its slide** stays a fence (optionally
     ```` ```java file=Graph.java ```` for its header) or an inline `code`.

5j. **Walk a graph step by step (optional, ADR-0092).** `<GraphWalk>`
   simulates a traversal over a small graph and plays it as a `<StepShow>`:
   the frames are computed, never written by hand, so none can disagree with
   the algorithm. The method is quoted from its file (5i); `lines` says which
   FILE lines each event of the walk lights, and the example calls go on the
   slide as `program`:

   ```mdx
   <GraphWalk
     beside
     nodes={[{ v: 0, x: 0, y: 0 }, { v: 1, x: 2, y: 0 }, { v: 2, x: 1, y: 2 }]}
     edges={[[0, 1], [0, 2], [1, 2]]}
     cols={3}
     rows={3}
     codeSrc="./27-grafos-recorridos.code/DepthFirstPaths.java"
     codeRange="17-25"
     lines={{ mark: 18, look: [19, 20], prev: 21, recurse: 22, return: 25 }}
     program={`DepthFirstPaths paths = new DepthFirstPaths(g, 0);`}
     programLines={[1]}
     label="Un triángulo."
   />
   ```

   - **The vertices are 0..V−1, in order**, each at a grid position as on
     `<NodeGraph>`. **The edges go in the order the program adds them**: that
     is the order of every adjacency list (`AdjListGraph.addEdge` appends), so
     the order the walk visits neighbours in.
   - **`algorithm` picks the walk**: `dfs`, the recursive depth-first search
     (the default); `dfs-iterative`, the same search with a `Stack` of its
     own, which marks on pop; `dfs-mark-on-push`, the tempting version that
     marks on push and does not walk depth first — its listing lives only on
     its slide, so it is written inline (`paths={false}` walks either
     depth-first search keeping only `visited`, with no `prev` line to map);
     `bfs`, the breadth-first search
     with a queue, which marks on enqueue and keeps `dist` and `prev` —
     `dist={false}` or `paths={false}` leaves one out, with its events and
     its row, for a problem that does not ask for it; and
     `bfs-mark-on-pop`, its tempting version, which enqueues a vertex twice
     and is written inline too; and `kahn`, the topological order of a
     graph drawn `directed`.
   - **Every event needs its lines**; one left out is an authoring error. For
     `dfs`: `mark`, `look` (the `for` and its `if`), `prev`, `recurse`,
     `return`. For `dfs-iterative`: `pushStart` (the stack and its first
     push), `pop`, `skip` (`if (visited[v]) continue`), `mark`, `look`,
     `prev`, `push`, `end` (the loop's test). For `dfs-mark-on-push`: the
     same without `skip`, plus `markStart` (`visited[s] = true`). For `bfs`:
     `markStart`, `distStart` (`dist[s] = 0`), `enqueueStart`, `dequeue`,
     `look`, `mark`, `dist`, `prev`, `enqueue`, `end`. For
     `bfs-mark-on-pop`: `enqueueStart`, `dequeue`, `skip`, `mark`, `look`,
     `enqueue`, `end`. For `kahn`: `inDegrees`, `check` (a vertex that is not
     a source), `enqueueStart` (one that is), `dequeue`, `append`, `lower`
     (`inDegree[w]--`), `enqueue`, `end`.
   - **`caption`** writes one line under every frame — what the vertex
     numbers stand for (`0 Ana · 1 Beto · …`) — when the problem named its
     vertices: the walk runs on numbers, as the code does.
   - **What a frame draws**: the vertex the walk is on in mark — the running
     call, or the vertex last popped —, the ones already finished or reached
     in keep, the way back to the start (the thread) and the edge being
     looked at as marked edges, the call stack or the walk's own stack beside
     the graph, and `visited` and `prev` under the listing, the cell just
     written in mark — `true` in keep, `false` in flag, −1 faint. Marking on push, a neighbour skipped though the walk
     never reached it is painted red. A breadth-first walk draws its queue,
     front first, adds `dist` under the listing and writes each reached
     vertex's distance beside it, one digit; marking on dequeue, a vertex
     enqueued while it is already in the queue is painted red. Kahn's walk
     takes each arc out of the graph as it stops counting, and
     draws its queue of sources, `inDegree` and `order` under the listing,
     and the line it builds under the graph, every arc a bow pointing right;
     a cycle leaves its vertices off the line, in red. One step per assignment, per neighbour
     looked at, per call and per return: a walk over six vertices runs about
     36 steps, so a slide walks a graph of four or five.
   - **The recursive and the iterative search are not paired** line by line
     (the `iterative` rule of `<SequenceStepper>`): the iterative one reads
     every neighbour of a vertex at once and pushes it, the recursive one
     reads one and goes down, and the stack turns the neighbours' order
     around. Each walks on its own slide.
   - **A maze is walked as `grid`**, in place of `nodes`, `edges`, `cols` and
     `rows`: its rows, all of one length, `.` a free cell and `#` a wall. The
     walk runs over the implicit graph — the cell in row r and column c is the
     vertex r · C + c, its neighbours computed up, down, left, right — so the
     listing is a method that computes them (`MazeExit.java`), and `look`
     lights the `for`, the lines computing the cell and the `if`. Every
     direction is a step, a wall and the border included, since the loop asks
     `free` about all four: about eight steps a cell. The frame is the grid,
     each free cell numbered: `visited` is the cells' paint, the thread one
     line in mark from the start to the cell the walk is on, and the arrays
     go under the grid, a cell per square — not under the listing, where
     twelve cells cost the slide its scale floor. `dfs` and `dfs-iterative`
     walk a grid; the second draws its stack beside it, and its thread ends
     at the cell it marked last, never at a copy it pops only to discard.
     `bfs` walks a grid too: its queue beside it, each reached cell's
     distance in its corner when it keeps `dist`.
     **`exit`** (a cell) makes the last frame say whether `visited` reached
     it and, with `prev`, draw the way back from it; **`programLinesAtEnd`**
     lights, on that frame, the program lines that use the answer.
   - Each other walk is added with the slide that first uses it (ADR-0083's
     rule).

6. **Show a picture, or embed a live document (optional)** — pictures in 6a–6f,
   a spreadsheet in **6g**, a Drive PDF (an evaluation's pauta) in **6h**. A
   picture lives **beside the `.mdx` that uses it**, addressed relatively, and a
   subfolder is fine when there are several
   (`./logos/java.svg`). Both syntaxes work and get the same
   pipeline: markdown `![alt](./curva.svg)` for a picture that just needs to be
   there, and `<Figure>` when it needs a caption or sits inside a layout.

   ```mdx
   <Figure
     src="./costo-busqueda.svg"
     alt="Dos curvas de costo..."
     caption="El costo de buscar"
   />
   ```

   **Never write a path into `src` that is not relative to your document.** The
   pipeline rewrites a relative reference into an asset the build emits and
   fingerprints, which is what makes it resolve under `/nalanda/`. A rooted path
   like `/assets/curva.svg` is left exactly as written and 404s in production
   while working in `npm run dev` — the failure the base-path rule exists for.

6a. **`alt` is required, in Spanish, and the component enforces it.** A `<Figure>`
without one renders an authoring error instead of an image; so does an empty
one. The single exception is a `<Mosaic>` cell — see below.

6b. **Beside, not under**: `<Split>` puts two blocks side by side and stacks them
on a narrow screen, with `ratio="60/40"` when the picture should not take half
the room from the text it illustrates.

```mdx
<Split ratio="60/40">

- La búsqueda lineal compara hasta $$n$$ veces.
- La binaria descarta la mitad en cada paso.

<Figure src="./costo-busqueda.svg" alt="Dos curvas de costo..." />

</Split>
```

**`<Split>` is not `<SideBySide>`.** SideBySide is the _code comparator_: it
draws a border and a language chip and shrinks type, all measured for a `<pre>`
(ADR-0022). A picture inside one renders in something that looks like a
listing, which is accepted only where a comparison under two labels is the
point. Two code fences → `SideBySide`. A listing beside the drawing of what
it builds → `SideBySide align="center"` (#321, §5c). Two pictures, or two
columns that each hold a listing with its drawing, compared under labels →
`SideBySide` as well: `11-complejidad-de-hilbert-al-big-o.mdx` (#219),
`16-diseno-algoritmos-ordenamiento.mdx` (#269) and `21-edd-arboles-i.mdx`
(«La profundidad baja» / «La altura sube», «El nodo» / «El árbol», #321) do
it, recorded only now in ADR-0029 §Amended by — #321. A picture beside
prose, or anything that is not a labelled comparison → `Split`. The next
behaviour either container borrows from the other is the one that merges
the two.

**`<PresentationWide>` widens a block past the slide's prose column.** In
presentation mode the `<Slide>` centres and caps its children at a reading
column; a wide visual — a comparison table, two side-by-side diagrams — gets
compressed and reads worse than the same block does in the book. Wrap the block
in `<PresentationWide fraction={0.75}>` and it re-anchors to that fraction of
the viewport in presentation, book mode unchanged. Do NOT wrap widgets that
already break out on their own — `<SortStepper>`, `<StepShow>`,
`<MergeStepper>`, `<PartitionStepper>` — that would double the breakout and
land the block off centre. Worked cases: chapter 16 wraps a
`<DivideCombineTree>` and a `<SideBySide>` of two more.

**Never wrap a markdown table in it.** The wrapper carries `not-prose`, which
strips the Tailwind Typography styles a markdown table depends on entirely: its
cells come out with `padding: 0` and the columns touch, in the book as well as
on the slide. A wide table stays bare inside its `<Slide>` (ADR-0067
§Addendum — #277, which is the WP that shipped the defect and measured it).

6c. **A wall of pictures**: `<Mosaic columns={2|3|4} description="...">` lays its
cells out in a grid. It carries **one** accessible description for the whole
group and its cells go silent (`alt=""`), because a screen reader announcing
nine brand names in a row tells the listener less than one sentence does. The
column count is required — six figures are 3×2 or 2×3 depending on what you
meant.

**`plate` for brand marks.** A logo is drawn to sit on white and is often
monochrome; served through `<img>` it never sees the page's `currentColor`, so
unplated it paints black and vanishes on the dark theme. `plate` gives the
cell the white the mark was drawn for, in both themes. Leave it off for
diagrams drawn for the page — those are transparent and coloured to clear both
grounds, and a plate would box them in for nothing.

```mdx
<Mosaic
  plate
  columns={3}
  description="Empresas que usan estructuras de datos a diario"
>
  <Figure src="./logos/una.svg" alt="" />
  ... eight more
</Mosaic>
```

Provenance for a mark you did not draw goes beside it — see
`content/courses/sample-course/logos/README.md` for the worked case.

6d. **Draw it at the size you want it read in the book.** In the book an image
keeps the dimensions of the file, bounded by the column; on a slide a mosaic
cell fills its column instead, because a 160px diagram projected on a wall is
a smudge. Measured both ways at 1024×768 and at 1440 (#119): forcing the fill
in the book blew a 160px diagram up to 384 and its lettering came out bigger
than the document's own headings.

6e. **Weight and format.** Prefer **SVG** for anything drawn — diagrams, curves,
logos — and a raster format only for photographs, at no more than ~1600px on
the long edge. Every image under `content/` is emitted as its own file rather
than inlined, so the page costs one small request per picture instead of
carrying it in JavaScript: measured, inlining one 1.2KB SVG added 2.4KB to the
entry chunk that _every_ page loads, and nine logos would have added twenty.

Two more things a drawn asset must do, because an `<img>` cannot inherit them:
**fix its own colours** (it never sees the page's `currentColor` — and it never
sees a CSS variable either, so `fill: var(--color-surface, #fff)` always paints
the fallback and nothing else; pick values that clear 3:1 on both the light and
the dark ground — or, in a `<Mosaic plate>` cell, against the white plate, which
is the ground the container supplies) and **never let colour be the only signal** — the cost curves are one solid line and one
dashed for exactly that reason (ADR-0026).

6e-bis. **A figure with text in it paints its own opaque panel, and draws the
text on that panel.** The 3:1 above is the _graphical_ floor; text is held to
4.5:1, and against the light ground `#f8f2ef` that needs a relative luminance
**≤ 0.160** while against the dark ground `#0d1117` it needs **≥ 0.200**. No
single value satisfies both, so text drawn straight on the page ground is wrong
in one theme by construction — this is arithmetic, not taste. A panel of the
figure's own removes the problem, because then you control the ground the text
sits on.

The registered palette and its measured pairs live in
[`../design-system.md`](../design-system.md) §"A static figure served through
`<img>`" (the fifth exemption from §The one rule); the decision and the reason
the pre-existing figures do not yet follow it are ADR-0026 §Addendum — #277.
Worked cases: the seven figures of chapter 17. **Nothing in the build or the
suite can see a figure**, so the check is rendering it over both grounds and
looking at it.

6e-ter. **A drawn figure with no raster content may be written INLINE in the
`<Slide>` instead, and then none of 6e-bis applies.** This is a third
category, and it was in use for two classes before anyone wrote it down
(#294 review, ARQ-10): #288 ships seven and #294 twenty, all standalone
`<svg>` in slide bodies rather than `<Step>` frames or sibling assets. The
rules invert, and the reason is the same one 6e gives: an `<img>` cannot see
the page, and inline SVG is the page.

- **Palette tokens, always** — `style={{ fill: 'var(--color-ink)' }}`, never
  the `#fdfbf9` / `#2b221d` values 6e-bis licenses for an `<img>`. Those
  paint a theme-blind rectangle inside a themed page. **Text takes a text
  token** (`ink`, `ink-soft`, `ink-faint`, `accent`, `flag`, `keep`,
  `mark`, and `ground` on an `ink` fill only, a red-black tree's black
  node): `focus` and `rule-strong` are strokes only, and so is a coloured
  disc under a digit (`design-system.md` §The pairing table and §The tree
  figures' palette, #322).
- **No opaque panel and no contrast arithmetic.** The tokens are already
  correct in both themes, which is the whole reason to author inline.
- **`role="img"` and a Spanish `aria-label`** on the `<svg>` itself.
  `contentRenders` enforces `alt` on `<Figure>`; nothing enforces anything on
  a raw `<svg>`, so this one is on you.
- **Prefix every `id` per figure.** All the figures of a page live in one
  DOM, so a repeated `<marker id="punta">` makes every `url(#punta)` resolve
  to whichever came first — silently correct only while the definitions
  happen to be identical. #294 uses `stack-arr-punta`, `cola-lista-punta`,
  `jos-pasar-punta`. (This line named `deque-punta` and then `jos-punta`,
  neither of which ever existed — a citation is a measurement too.)
- Colours go in the `style` object and never in a `fill=` / `stroke=`
  attribute — **not** because the attribute fails (it does not: the MDX
  pipeline passes `var(--color-*)` through verbatim and the browser resolves
  it identically), but because a presentation attribute has zero specificity
  and loses to any stylesheet rule that ever targets `svg`, while the style
  object always wins. Consistency with the rest of the unit is the other
  half of the reason.
- Every attribute is camelCase (`textAnchor`, `strokeWidth`). A kebab-case
  one is not dropped and not silent — React renders it, it paints, and React
  logs `Invalid DOM property` on every render. What is true is that no gate
  sees it: oxlint does not cover `content/**`, so the only witness is the
  browser console, which stops being usable for real errors.

Both grounds still get looked at. The same rules for a `<Step>` frame, with
the reasoning, are in
[`teach-a-data-structure.md`](teach-a-data-structure.md) §6bis.

6e-quater. **A document may define its own figure component, and it stays out
of the catalog.** When one figure shape repeats many times in a class, an
`export function` in the `.mdx` itself is allowed: MDX compiles the file as a
module, so the declaration is ordinary JavaScript and the tag is in scope for
the whole document. #294 defines `<Paso>` that way and mounts it 44 times.

What that costs, and the rules that follow from it:

- **It is NOT a content component.** No catalog entry, no registration in
  `mdxComponents.ts`, no per-mode test — the ADR-0010 contract exists for
  components many documents mount, and this one has exactly one consumer. Say
  so at the definition so the next reader does not go looking for its catalog
  page.
- **It stays file-local, and the SECOND document that wants it promotes it**
  through [`add-a-content-component.md`](add-a-content-component.md). (The
  TDA card, inline JSX rather than a figure, set its threshold at the third
  copy instead, and the extraction is overdue: `teach-a-data-structure.md`
  §2.)
- **§6e-ter's rules are discharged once, at the definition** rather than per
  call site: `role="img"` with a Spanish `aria-label` composed from the props,
  palette tokens only, prefixed `id`s, camelCase attributes. That is most of
  the reason to extract it — forty-four hand-written figures are forty-four
  chances to forget one.
- **Its identifiers and props are English**, like every other identifier in
  the repo (root `CLAUDE.md` §Language). Only the strings the reader SEES stay
  Spanish. #294 shipped `pila`, `etiqueta`, `nota` and `falla` as prop names
  through a full review before anyone noticed, because no rule had said it and
  no gate covers `content/`: prettier's scanner is rooted at `apps/web`, and
  oxlint does not read `content/**` either.
- **Its name is never a registered component's.** MDX binds a document's own
  export before the components map, so a file-local `Figure` takes `<Figure>`
  over for the whole document: an image written `<Figure src alt>` there
  draws the local one, empty, with no authoring error. #353's review found Set
  y Map's svg frame named so and renamed it `Frame`;
  `app/mdxComponents.test.ts` now fails on a document that exports a
  registered name.
- **Nothing else checks what it draws.** Past its name, the palette guard's
  ban on raw colours (`apps/web/src/architecture.test.ts` reads every
  document) and `app/contentRenders.test.tsx`, which fails only when it
  throws, no gate sees its output, so it is checked the way a figure is
  checked — in a browser, over both grounds, walking every frame. For the same reason a prop no call
  site passes, or a branch no call site reaches, is removed before merge: the
  review of #304 found nine of them left over from redraws. One exception, and
  the bar for the next: a prop that a copy of the component on a stacked
  branch passes stays, so the two copies remain the same for the branch that
  promotes them, and the note at the definition names that issue. Worked
  case, retired: `BinaryPicture`'s `notes` was kept on #321's copy for #322's,
  and #322's promotion deleted both copies with the note.
- **One that copies a tested module's geometry names it, and is named back.**
  #304 is the second worked case and the larger one — 23 exports plus
  `LIST_COLORS` for the heap pictures and three exercises, some composing
  others (`MergeFrame` draws `HeapPicture`, `LLNode` and `OutChain`). Its
  `HeapPicture` draws the same tree as the `heap-max` recipe of
  `<SequenceStepper>` and copies five of the constants of
  `sequenceStepperHeapLayout.ts`, so a static figure and the widget beside it
  match. The copy is the one that fails late — nothing tests it, so a moved
  constant shows only in a browser — and both ends say so
  (`documentation.md`, "Two shapes").
- **The first promotion is `<BinaryPicture>`** (#322). Árboles I drew 162
  trees with a local `BinaryPicture`; Árboles II was the second document to
  want it, and for a day carried a copy kept level by hand — five commits did
  nothing else. Promoting it cost a typed port, a catalog entry, a pure layout
  module with its tests and the two deletions, and it bought what the copy
  could not: the geometry it shared with the widget now lives in one module
  both import (`components/treeGeometry.ts`), and a test checks the figure
  against the widget instead of a comment asking the next author to. Promote
  at the second document, not after the second has started copying.
- **A piece of a figure is not a figure, and the promotion rule stops at
  figures.** A `<g>` that draws one box at an `x` and `y` cannot be mounted on
  its own in MDX — it needs an `<svg>` around it and has no `role` or label —
  so promoting it buys a catalog page nobody can use. When a second document
  copies one, the copy is kept and the two name each other at their
  definitions (`documentation.md`, "Two shapes"). Worked case: Árboles II's
  `ValueBox` is the heap class's `NumBox` without its struck-through and faint
  tones (#322 review).
- **A size difference is a prop, not another figure.** A file-local
  component whose diff from another document's is a few constants and props
  that only add is the same figure, and the second document promotes it.
  When the work package cannot promote, the copy ships with a tracked
  promotion issue — the #305 shape — and both definitions name each other.
  The same holds against a registered component: a file-local figure that
  forks one for its size is a prop owed to it. Set y Map's `KeyTree` is the
  stated exception — `<BinaryPicture>`'s circles do not hold a RUT, and the
  class shipped a pill-shaped copy rather than grow the component — and the
  next document that wants a wide-key tree adds the prop instead of a
  second fork, and moves `KeyTree` onto it in the same WP. Worked case: #352's review found Set y Map's `StepBoxes` copied from Tablas
  Hash with a two-line diff, and its `ChainTable` drawing Tablas Hash's
  `Chains` with a wider node and a value band; neither Tablas Hash copy named
  them. The back-references landed after the merge, and #353 then promoted
  both: `<StepBoxes>`, whose two differences became `boxWidth` and titles
  always read through `codeText` (a backticked name in the code face), and
  `<ChainTable>`, whose two node sizes became `size="name"` and `size="rut"`
  and whose heights come from `hashGeometry.ts`, the module the widget's
  layout imports too. Of the two documents' 127 figures, the only ones the
  promotions changed in a browser were the 7 Set y Map tables with a `keep`
  or `mark` node, drawn at the widget's stroke (2.4 for 2.2). The two
  layouts' tests pin the numbers each deleted copy had typed by hand, naming
  the copy, so the suite and not only a screenshot holds a promotion to the
  same picture.
- **A hand-run strip is a promotion candidate, and the next one promotes
  it.** One column per state — the step on top, its verdict, and under it
  what the structure holds, the newest item painted — is drawn six times in
  the unit, each with its own data: the heap class's `TopKStrip`, Árboles
  II's `PendingStrip` and `CrossStrip`, and Set y Map's `SeenStrip`,
  `WindowStrip` and `EnrollStrip`. They share a skeleton but not their
  contents, so the size-difference rule above does not bind them; the next
  document that wants a strip writes a shared `<HandRun>` (a column of a head
  chip, a verdict and a stack with tones) instead of a seventh copy (#352's
  review). It is promoted like any figure, through
  [`add-a-content-component.md`](add-a-content-component.md), and the same WP
  moves the six strips onto it, as #322 and #353 deleted the copies they
  promoted (the professor's decision in #353's review). The six are what its
  props must draw — `CrossStrip` and `WindowStrip` have no stack, so the
  shape above is the common case, not the whole set — and one that does not
  fit stays as a stated exception, named in that WP. Moving them rewrites
  and re-checks three published classes (20, 22 and 24) in a browser, so the
  class that needs the first strip sizes it when it is refined.

6e-quinquies. **Draw a binary tree: `<BinaryPicture>`**, a static figure with
the geometry of the binary-tree recipe of `<SequenceStepper>` — every node in
the column of its inorder position and on the row of its depth, at the same
sizes — so a figure and the widget beside it draw the same tree. Use it for a
tree in ONE state: a definition, a counterexample, one frame of a `<StepShow>`
beside its line of code. To walk an operation frame by frame, use the widget.
Its colours for a traversal, a level of the splits and the two sides of a
node are fixed across the unit (`design-system.md` §The tree figures'
palette).

- `tree` is `{ v, l, r }`, a side left out when empty; a value is a number or
  a symbol (an expression keeps its operators). `label`, in Spanish, is
  required.
- **Values are unique within one tree**, because everything else is keyed by
  value: `tones={{ 3: 'focus' }}` (`idle`, `focus`, `mark`, `keep`,
  `accent` — the unit's "being moved", the two nodes of a rotation — `done`,
  `faint`, `hidden`), `badges`, `notes`, `edgeLabels`, `frames`. A missing
  label or a repeated value renders an authoring error (§6f).
- **A whole subtree as a triangle**: `subtrees={['A', 'B', 'C']}` draws those
  values as named triangles in their columns — the generic rotation, whose
  subtrees move whole. A triangle draws no empty children. `tall={['A']}`
  draws some of them a level taller, the side that weighs more, so a
  rotation's before and after show the height it moves (#322: a rotation of
  equal subtrees reads as a mirror, Miguel's review).
- **A rotation about to happen**: `turn={{ at: 'p', dir: 'right' }}` draws a
  curved arrow over the edge from `p` to the child the rotation lifts —
  clockwise over the left child for `right`, counterclockwise over the right
  child for `left` — on the picture BEFORE the rotation, so the reader sees
  which way it turns (#322, Miguel's review: "the drawing should show the
  rotation's effect"). Without that child it is an authoring error.
- **An order**: `visits="pre" | "in" | "post"` numbers the nodes and draws an
  arrow from each visit to the next; `sequence` writes the order as a row of
  chips; `until` stops it at a value, as a search does; `strip` writes the
  inorder under the tree, each value under its own node.
- **A binary search's divisions**: `splits` replaces the strip with one row
  per level — every node over the stretch of the sorted array it halves, the
  node filled as its middle — and gives each level a colour its nodes and
  stretches share (a written tone still wins). Árboles II's decision tree
  (#322).
- **A recursion**: `path` lights the open calls from the root down; `probe`
  (`{ at, side: 'l' | 'r' }`) draws a call that landed on an empty side;
  `holes` draws the empty trees (all, or under a list of values — an empty
  list keeps their room, so the frames of one walk keep one height); `swap`
  joins two exchanged nodes; `seek` writes the value a search looks for.
- **A tree built in steps**: a node toned `hidden` keeps its place; `fresh`
  marks the edge of the node just added; `emptyNote` is what an all-hidden
  drawing says (`root = null`, or nothing).
- **Measure**: `levels`, `ruler="h = 2"`, `levelNotes`; **size**: `compact`
  for three in a row, `size` to scale it, `minColumns` so figures side by
  side come out the same size.

The full props table, with live examples, is its catalog page
(`/catalog/c/BinaryPicture`).

Two smaller figures came out of Árboles I the same way, when Árboles II
wanted them (#322):

- **`<NodeGraph>`** draws nodes at explicit grid positions joined by edges —
  for what `<BinaryPicture>` cannot draw because it is not a tree: a node with
  three children, a node with two parents. The counterexamples to a tree's
  invariants; `mark` on the node and the edges that break the rule. Since
  #356 it is also the Grafos unit's drawing of a graph: `directed` for
  arrows, `[from, to, weight]` to write a weight on an edge, the same pair
  twice for two parallel edges (they bend apart), `notes` for a short note
  beside a vertex (its degree), and a label longer than two characters in a
  pill. The tones keep the design system's meanings — an odd-degree vertex
  is `mark`, not `flag` — and a drawing with weights names its vertices with
  letters, so a vertex never reads as a weight.
- **`<OrderRule>`** writes a traversal's rule as pills joined by arrows
  (`izquierda → raíz → derecha`), in the traversal's colour. It goes first on
  the slide that introduces a traversal, before the drawing that walks it and
  before the widget that runs its code.

Both are pure markup with no package of their own and register eagerly, as
`<BinaryPicture>` does; their catalog pages carry the props.

**`<PenTrace>`** (#356) is the experiment before Euler's rule: a figure the
reader traces without lifting the pen, pressing the points one after
another. It refuses a jump and a stroke drawn twice, and says how many
strokes are left, when the tracing is stuck and when it is done. The last
stroke drawn is marked; on a lettered graph every drawn stroke carries its
step number and a line below writes the points in order, so the order of a
tracing — Resolver's included — stays readable after it is drawn. `figure`
draws unlabelled dots, so the figure looks like the drawing; without it the
points are lettered vertices (Königsberg). Put a point wherever strokes meet
or cross — the class builds each figure's graph that way. `solvable` adds a
Resolver button that draws one solution stroke by stroke, or says the figure
cannot be traced from any point, without saying why (the why is Euler's rule),
and loops through failed attempts from different points; Empezar de nuevo
stops it. `keepTrying` is the other choice, for a question the class has not
answered yet (Königsberg before Euler): a Buscar solución button loops through
those attempts forever and never says whether a tracing exists. A press on a
point stops either loop and goes on by hand. A mount asking for both is an
authoring error.
It loads on demand, like `<HanoiPlayground>`; its catalog page carries the
props.

6e-sexies. **Draw a hash table or a key's steps: `<ChainTable>`,
`<StepBoxes>`.** Two figures came out of Tablas Hash when Set y Map wanted
them (#353):

- **`<StepBoxes>`** draws the steps of a computation as a chain of boxes —
  a key, the number its type gives it, the position a table takes from it —
  with each step written over the arrow between two boxes. A title or the
  caption may write a Java name between backticks to draw it in the code
  face; `boxWidth` widens the boxes for a value as wide as a RUT.
- **`<ChainTable>`** draws a hash table with chaining in one state: the
  strip with its index, each position's list hanging under its cell, `null`
  where a list ends — the look of `<SequenceStepper eda="hash-chaining">`,
  whose cell and node heights it shares. `picked` and `only` show where a
  search goes, `tones` what it passes over and finds, `cut` a removal and
  the link that skips the node, `values` the node of a map, `order` the
  order a traversal meets the nodes, `window` part of the table;
  `size="rut"` widens the nodes for a RUT, in a key field two units taller
  than the widget's. A key may be written in two nodes — a class without its
  `equals` leaves one RUT in two lists — and its tone reaches both. To walk
  an operation step by step, the widget is the tool; this one is the still
  picture beside it.

Both register eagerly, for `<BinaryPicture>`'s reasons; their catalog pages
carry the props.

6f. **An authoring error does not fail the build**, on purpose: writing the
slides before drawing the diagrams is a real order of work, and gating the
build would take the dev server with it. A missing image, a `<Figure>` with no
alt, a `<Split>` given other than two blocks, a `<Mosaic>` with no `columns`, a
`<SheetEmbed>` with no `title` or pointed at something that is not a sheet —
each renders a visible box naming what is wrong, and **`npm run test` fails
until none of them survives** (`app/contentRenders.test.tsx` renders every
document in the registry). So an authoring error cannot be published, only
drafted. Same shape as a wiki-link (ADR-0002); decided in
ADR-0029.

6g. **Publish a spreadsheet instead of typing it out**: `<SheetEmbed>` frames a
shared Google Sheet inside the page, read-only. You edit the spreadsheet and the
page follows — **no commit and no deploy**. That is inferred rather than
watched: the build carries no cell of the sheet (#146); for the published link
below it also rests on Google republishing, which nothing here has measured.
Use it for what changes on its own
schedule and already lives in a sheet — today the week-by-week plan and each
evaluation's grades (6h).

```mdx
<SheetEmbed
  src="https://docs.google.com/spreadsheets/d/1_cxMU.../edit?usp=sharing"
  title="Planificación del semestre"
/>
```

**Paste the link the Compartir button gives you** — the component rewrites it
into the embeddable form itself, keeping the `gid` when your link points at one
tab of several — **that last part is unverified** (`sheetUrl.ts`: the course's
sheet has one tab, so nothing has yet distinguished a working tab selector from
an ignored one). If you link one tab of several, open the course page
(`npm run preview`, or the live site after merge) and check the right tab is
showing. The url out of the address bar works too,
including the
`/spreadsheets/u/0/d/…` shape you get when you are signed into more than one
Google account. Anything that is neither this nor the published link below is
an authoring error. The rewrite matters as much as the refusal: a hand-written
`/edit` url is not blocked by Google — it frames
happily — it just publishes Google's **editor**, whose own requests fail inside
the frame, so the reader gets the grid behind a "Se ha producido un error"
dialog. The rewrite is what avoids that.

**Or paste the "Publicar en la web" link**, when the frame should show less
than the whole spreadsheet (ADR-0087). Archivo → Compartir → Publicar en la web
hands out `/spreadsheets/d/e/<token>/pubhtml`; its query takes `gid=<tab>`,
`single=true` and `range=D1:Y27`, and the component frames it exactly as you
pasted it, query and all:

```mdx
<SheetEmbed
  src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ.../pubhtml?gid=0&single=true&range=D1:Y27"
  title="Notas del Solemne 1"
/>
```

The two links do not behave alike:

| | Compartir | Publicar en la web |
| --- | --- | --- |
| The setting it needs | _cualquiera con el enlace puede ver_ | Publicar en la web — a setting of its own, separate from sharing |
| What the frame shows | the whole spreadsheet, every tab, with the tab bar | one tab with `single=true`, its name still in a strip at the foot; `range` trims the columns |
| What anyone holding the link can read | the whole spreadsheet | every published tab, whole |
| Changing what the frame shows | edit the spreadsheet | edit `src`, which is a commit, or the publication in Drive |

**`range` hides nothing.** It sits in the frame's `src`, in the page source,
and anyone who edits it reads the rest of the tab — measured: the same link with
`range=A1:C27` served exactly the name columns a `D1:Y27` link leaves out, and
with no `range` the whole tab. What a published link exposes is every tab ticked
in the dialog, whole. To keep a column private, put the publishable columns in
a tab of their own (`=Hoja1!D1:Y27`), publish **only that tab**, and set the
file's own sharing back to _Restringido_ — or its share link still opens the
original. Two parts of that are Google's and have not been measured here, so
check them on your sheet before relying on them: the published link with the
other tab's `gid` is refused, and once sharing is restricted, the published link
still renders in a signed-out window. Whether a published sheet follows your
edits depends on the dialog's automatic-republish option and has not been
measured either: after an edit, look at the page.

The other outputs of that dialog — CSV, PDF — are downloads, not pages, and are
refused. So is any `/d/e/` url that does not end its path at `pubhtml`. (#146's
first pattern rewrote every `/d/e/` url into a framed Google "el archivo que
solicitaste no existe" with every test green; its review refused them, and that
stays fixed for every `/d/e/` url but `pubhtml`.) The older id-based published link,
`/spreadsheets/d/<id>/pubhtml`, is refused too: it used to be taken for a share
link and rewritten to `/preview`, silently losing its `range` and `single`.

**For the share link, share the sheet as "cualquiera con el enlace puede ver"
before you publish the document — _ver_, never _editar_.** (For the published
link, its own setting is what has to be on, and the file's sharing is set by
what it must not show, as above.) A sheet that is not shared — or not published
— renders Google's own page inside the rectangle, and that is cross-origin:
nothing here can detect it and no test will fail, so **look at the page**. The mistake
in the other direction has no page to look at — an editable share puts a
surface anyone can write on inside a public course page, and nothing here
detects that either. Anyone who can read the page can read the sheet, so what a
sheet carries is a decision you make in the spreadsheet, not here
(`docs/security-notes.md`). **That includes grades**: a grades sheet is
published when you link it, and what it shows — names, RUTs, marks — is yours to
decide (ADR-0076 §3). Names, RUTs and marks are personal data under Ley 21.719,
and a link-shared sheet has no expiry and no way back once the link has
travelled; choose the columns in the spreadsheet with that in mind.

**`title` is required, in Spanish, and the component enforces it**, the same way
`<Figure>` enforces `alt`. An iframe has no accessible name of its own, so a
frame without one is announced as an unnamed region a screen-reader user cannot
identify or skip past.

**It shows the sheet exactly as Google renders it** — cell colours, merged
cells, the tab bar. It reads nothing and transforms nothing, so **tidying
happens in the spreadsheet**, before the document ships: interleaved empty
columns and a stray block off to the right will be on the page exactly as they
are in the file.

**Two things about the rectangle**, both accepted rather than worked around:

- **It paints its own white ground**, so in the dark theme it is a white block
  on the page. The sheet's own cell colours are the information, and they are
  designed for white.
- **On a phone it shows a few columns and scrolls.** Dragging inside it pans the
  sheet and does **not** change the slide — measured — because that scroller
  lives inside Google's document, where the deck's swipe never reaches.

**It is the most expensive thing on the page, by a wide margin.** Measured on
`/d/planificacion` at 1440×900, cold: one frame adds **10 requests and ~570 kB**
to a page that weighed 190 kB without it — and ~490 kB of that is a single
Google stylesheet, **2.9× the whole application's entry chunk**. Google caches
its static assets for a year, so a return visit costs ~34 kB; the price is the
first visit, and on a slow connection (~1.6 Mbps) the last byte lands at ~6 s
instead of ~3.5 s. Nothing here is fixable from this repo — it is Google's app.
Worth knowing when you are choosing between a frame and a table: a calendar
that is genuinely static is cheaper typed out. This one is not, which is the
whole reason the component exists.

**`height` is a decision, not a fallback** (default 480px, about nine rows of
the course plan): an iframe has no content-driven height. Give it more for a
long sheet in the book. On a slide it is capped at 64vh whatever you write,
because a slide is _fit and scaled_ rather than clipped (ADR-0013 §5.1) — an
oversized frame does not get cut off, it shrinks the whole slide, your title
with it. Measured at 1024×768: the default draws at its full 480px and the slide
is not scaled at all.

6h. **An evaluation is a document of its own, with its pauta framed from
Drive**: `<PdfEmbed>` frames a PDF shared from Google Drive, drawn by Drive's
own viewer — every page, the same in every browser, a phone included (the
browsers' own PDF viewers disagree; ADR-0076). Like a sheet, you replace the
file in Drive and the page follows with no deploy. The pattern, one document
per evaluation under `evaluaciones/`, listed in the `Evaluaciones` group of
`index.yaml`:

```mdx
---
id: control-1
title: Control 1
presentation: none
questions: none
---

## Pauta

<PdfEmbed
  src="https://drive.google.com/file/d/1v3B7n.../view?usp=sharing"
  title="Pauta del Control 1"
/>

## Notas

<SheetEmbed
  src="https://docs.google.com/spreadsheets/d/1ZwBL8.../edit?usp=sharing"
  title="Notas del Control 1"
/>
```

**Paste the link the Compartir button gives you** for the PDF
(`drive.google.com/file/d/…/view?usp=sharing`); the component rewrites it to
the bare viewer. Anything that is not a `drive.google.com` file link is an
authoring error — including a PDF url from another host, which this frame, the
one granted `allow-same-origin`, must never hold. Share the file as
_cualquiera con el enlace puede ver_ and look at the page, for the same reason
as a sheet.

**The whole course's grades** live in one document,
`notas/notas-del-curso.mdx`, in a "Notas" group of its own; the evaluations
after Control 1 and Solemne 1 carry only their pauta. **For the grades, the
share link frames the whole sheet**, names included. To show fewer columns,
use the published link of 6g — and read what its `range`
does not hide before you choose it.

**Write the document after the evaluation, never before.** Everything under
`content/` is published, and a merged document pointing at a shared pauta is a
published answer key (`docs/security-notes.md` §"Everything under
content/courses/ is published").

**It is heavier than the sheet**: measured cold, the viewer alone is ~2.8 MB
over 44 requests, most of it Google's viewer script — the heaviest embed on
the site. `height` defaults to 800px, most of one letter page; the reader
scrolls inside the frame for the rest. Drive paints its own dark ground around
the page in both themes.

7. **Cross-reference with wiki-links**: `[[otro-id]]` renders that document's
   link, `[[otro-id|texto visible]]` overrides the label. A target that doesn't
   exist does NOT fail the build: it renders visibly broken (red wavy underline)
   and logs a console warning — forward links to drafts are allowed on purpose.

7b. **Write the control questions** — the pool an entrance control draws from.
One `<Questions>` block, **after the last section that TEACHES something and
before the document's closing section** — `## Lo que sigue` in both Java
documents: questions after a goodbye read as an appendix nobody scrolls to.
The closing section is then one of the gaps you declare in `NO_QUESTION`.
("After the last section" alone is wrong whenever the goodbye is itself a
section, which is every document on the path today.)

```mdx
<Questions>

<Question id="que-hace-import" anchor="import-y-paquetes">

¿Qué hace `import java.util.Scanner`?

- [x] Abrevia: al escribir `Scanner` te refieres a `java.util.Scanner`
- [ ] Pega el contenido de esa clase dentro de tu archivo
- [ ] Descarga la clase desde el paquete `java.util`
- [ ] Compila esa clase junto con tu programa

</Question>

</Questions>
```

Four things to get right, all enforced:

- **`id` is written by hand**, kebab-case, and **unique across the whole
  `content/` tree**. It is the join key all the way to a grade (ADR-0031), so
  a duplicate merges two students' answers into one column — and that one
  fails `npm run build`, the gate that must stop it publishing (the suite
  catches it too, in `content/questionBank.test.ts`, which drives the plugin
  over the real `content/`; the build is the one that matters and ADR-0032
  §Consequences says not to harmonise it down). Deriving it fails both ways:
  anchor-plus-ordinal renumbers when questions are reordered, and a hash of
  the statement changes when a typo is fixed.

  An id may still change while the question is **unmerged** — review can
  replace a question outright, as #144 did. Once the PR lands the bank is
  published and the id is frozen: from that point it is the join key from a
  printed sheet into a grade, and moving it orphans an answer column.

- **`anchor` is the slug of an `h2`** — and a `<Slide title>` renders an `h2`,
  so slide titles are anchorable and are where most anchors point. Omit it
  when the question belongs to the whole chapter. An anchor naming no section
  paints an authoring error on the page and reddens the suite; the build
  stays green, because drafting before the section exists is a real order of
  work.

  The slug is the title lowercased, accents stripped, every run of
  non-alphanumerics turned into `-`, and leading/trailing dashes removed
  (`apps/web/src/lib/slug.ts`). So `Cuatro diferencias con C++` anchors as
  `cuatro-diferencias-con-c` — the `++` disappears entirely — and
  `¿Qué imprime esto?` as `que-imprime-esto`. **Do not guess it**: read it off

**Two `<Slide title>`s with the same title in one document is a bug.**
`slugFor` does not de-duplicate, so both `h2`s render the same `id`: invalid
HTML, `#slug` resolving to the first, and two entries in the section list
pointing at one place. No gate catches it. A class that walks the same
operation for two structures is where it happens — disambiguate in the title
(#277: `insertar al final` and `insertar al final con resize`).

     the rendered heading's link, or off `headingSlugs()`.

     **A title with `<` or `>` in it breaks silently.** `## Pair<T>` is parsed
     by MDX as an opening JSX tag (no closing one nearby → build red or JSX
     interpreter error), and the escape-hatch spelling `## Pair&lt;T&gt;`
     makes the two slug readers disagree: the source reader sees the raw
     entities and produces `pair-lt-t-gt`, while the DOM reader sees the
     decoded characters and produces `pair-t` — `app/questionReaders.test.tsx`
     reddens the suite when they diverge. The remediation is to keep `<` and
     `>` out of headings entirely. `11-genericos-y-orden.mdx` (#80) did it
     with an interpunct — `## Pair · T`, which slugs to `pair-t` on both
     sides — but **`course-content-style.md` §5 has since retired that
     shape**: the interpunct is now only a series or a gloss, and
     `Pair · T` is neither. Spell the heading as a title that stands on its
     own (`## El tipo Pair`) and name the parameter in the prose under it.
     The concrete failure that motivates keeping the angle brackets out
     lives here.

- **The answer is marked in place** with `- [x]`, never named from outside.
  Naming one by position means reordering the alternatives silently changes
  the answer.
- **Mark more than one and it becomes a multiple** — the type is derived, not
  declared. Between one and three of the four.

A fenced block inside a question renders read-only: in a document body a
fence is a runnable editor, and a Run button would answer _"¿qué imprime este
programa?"_ before the student did. **One listing per question** — only the
first becomes the `code` field.

**Tag the fence with its language** (` ```java `). Without a tag it is not a
listing at all: both readers require a non-empty language
(`questionSource.ts`, `lib/questions.ts`), so the question ships with **no
listing** — missing from the page and missing from `questions.json` — past a
green build, and the printed sheet asks _"¿qué imprime este programa?"_ with
no program. In the two Java documents an untagged fence also reddens
`app/documentFences.test.tsx`, which pins THEIR untagged count at 2 (the two
ASCII diagrams) and whose failure message mentions neither questions nor your
listing. Everywhere else there is no guard: it ships silently. (#144)

**Type the opening tag on ONE line, with double-quoted attributes**, and put
the question's prose immediately after it. The gates read the `.mdx` source,
and a tag wrapped over two lines or written with single quotes is not
recognised — the page still renders the question, which is what makes it
worth stating here. `content/` is not formatted by Prettier (it sits outside
`apps/web`), so nothing will normalise it for you. `app/questionReaders.test.tsx`
catches the divergence, but reading this first is cheaper than reading that.

**Only a document listed in `index.yaml` reaches the published bank.** A
control covers a range of the reading order, so questions in an unlisted
document enter no control — every gate stays green and the work is
unreachable.

**Optionally attach a post-answer explanation with `<Explanation>`.** Nested
inside the `<Question>`, after the alternatives:

```mdx
<Question id="por-que-oe-no-segundos">

¿Por qué medimos la complejidad en operaciones elementales (OE) y no en
segundos?

- [ ] Porque el cronómetro es impreciso.
- [x] Porque los segundos dependen de la máquina y el compilador; las OE
      dependen solo del algoritmo.
- [ ] Porque los procesadores optimizan las constantes.
- [ ] Porque las OE se convierten a segundos por la frecuencia del CPU.

<Explanation>
  El cronómetro mide el entorno, no el algoritmo. Contar OE aísla la propiedad
  que queremos comparar entre algoritmos.
</Explanation>

</Question>
```

The reader sees the explanation only AFTER answering (same pacing as the
verdict). The source parser drops the block, so the note **never** travels
to `questions.json` — the printed control and the entrance-controls sheet
stay unaware. Use it when the WHY of the answer is worth teaching (a
distractor worth naming, a subtle rule); skip it when "the correct
alternative is obvious once you read it".

**Read [`write-control-questions.md`](write-control-questions.md) before
drafting any.** This step is how to type them; that is whether they are worth
asking, and the difference is most of the value.

8. **Register it in the teaching path** (`index.yaml`) — every document is
   listed, and the suite asserts it. Schema (strictly validated; unknown keys
   fail the build):

   ```yaml
   title: Estructuras de Datos y Algoritmos # optional course name; the first crumb of the breadcrumb
   entries: # the list of stops (title and entries are the only root keys)
     - docId: bienvenida # leaf entry: just a document reference
       label: Clase inaugural # optional: overrides the document's own title here
     - label: Java para quien viene de C++ # group entry: children + label (required unless it has a docId)
       levelName: Unidad # optional display name for the level (D8)
       children:
         - docId: java-desde-cpp
         - docId: java-tipos-y-flujo
   ```

   Depth-first order of `entries` = reading order (TOC, prev/next, and `/` lands
   on the FIRST entry — by convention the course welcome document). A document
   not listed in the index is still compiled and served at `/d/<id>`: **the index
   controls navigation, never visibility.**

   > **Unlisted is legal at runtime, and the suite gates it.** A document
   > absent from `index.yaml` is still compiled and still served at `/d/<id>`;
   > the index decides the teaching path, never existence (ADR-0015 §6). What
   > stops one from shipping that way by accident is
   > `documentBreadcrumb.test.tsx`, which asserts the set of unlisted documents
   > is EMPTY — the suite's only check in the registry→index direction.
   > Everything else runs the other way and cannot see a document that is in
   > `content/` and in no index.
   >
   > So a scratch document written to check a component in a browser turns the
   > protocol red until you delete it or list it. That is the point: merging
   > publishes, and there is no unpublish.
   >
   > If a document ever needs to be deliberately unlisted, do NOT delete the
   > case — weaken it. #136 did exactly that with a `RETIRED` allowlist naming
   > the exceptions, so the alarm survived them; #135 emptied the list when the
   > exceptions went away. The note in the test records where it goes back.

   `title` names the course wherever the reader needs to know which one they are
   in — today the breadcrumb above every document. Omit it and the trail starts
   at the unit; give it an empty or non-string value and the build fails like any
   other field.

9. **Verify**: `npm run build` from `apps/web/`. The contentIntegrity gate fails
   the build (and CI — `content/**` triggers it) with a file-and-field message
   on: missing/non-kebab/duplicate `id`, missing `title`, invalid `presentation`
   value (must be auto, explicit, or none), malformed `index.yaml` (unknown key,
   group without docId nor label, empty children), duplicate or unknown `docId`
   in the index.

   **A build cannot see inside an exercise or a diagram.** The fence labels are matched when
   the component renders, and the cases are Java compiled in the reader's
   browser — so a mistyped ` ```java Starter ` or a `test` fence that does
   not compile ships with a green build and a green suite. Open the document
   before the PR (`npm run build && npm run preview`, then
   `/nalanda/d/<id>`) and run every exercise you added: no amber authoring
   banner, the cases pass against a correct solution, and they fail against a
   skeleton starter; where the starter is the finished program (worked,
   solved in the book), each rule has a case only it decides
   (`write-an-exercise.md` §Checklist). If a `<SideBySide>` or a `<Slide>` is involved, look at it in
   presentation mode too — `/d/<id>/present`. A listing wider than the slide is
   **panned with a one-finger drag inside it** on a touch device, and that drag
   no longer advances the deck (#103, ADR-0013 §5.2) — so its tail is reachable,
   but only from inside the listing; a swipe anywhere else still changes slide.
   Worth dragging one in landscape when you check. **Slides are checked in
   landscape**: on a phone or tablet held upright the viewer deliberately shows
   a "Gira el teléfono" panel instead of the deck (ADR-0023), so an empty
   presentation there is the platform working, not a fault in your document.
   **What you are checking is legibility, not completeness** (ADR-0013 §5.1):
   a slide too tall or too wide is no longer clipped, it is scaled down whole,
   so nothing disappears and instead everything shrinks. Measured on a phone in
   landscape (2026-08-13, iPhone 13 at 750x342): below roughly half scale the
   body text stops being readable. If a slide gets there, the fix is yours and
   not the viewer's — split it into two titled `<Slide title="…">` blocks, or
   shorten the listing. **Not a `<SectionBreak/>`**: that adds an untitled
   slide instead (§4), which is a second defect rather than a fix.
   The same applies to width: an over-wide `<SideBySide>` column now shrinks
   the ENTIRE slide rather than overflowing on its own.

10. **Publish**: merging to `main` republishes
    <https://so77id.github.io/nalanda/> automatically — `content/**` is a deploy
    trigger (ADR-0015). **Everything under `content/courses/` becomes public**,
    listed or not: material that must not be seen (exam keys, solutions,
    unreleased classes) does not belong here — omitting it from the index is not
    a control (`docs/security-notes.md` §Accepted invariants). Check the document
    on the live URL after the merge.

## Archiving slides you removed

When you delete slides from a document but the copy is likely to come back in
a later revision (a section you want to try differently, a widget you want to
retire without losing the fixtures that fed it), save the removed `<Slide>`
blocks in a sibling `.txt` file named after the `.mdx` filename stem
(ordering prefix included) — e.g. `15-diseno-algoritmos-divide-y-venceras.mdx`
→ `15-diseno-algoritmos-divide-y-venceras.archive.txt`. The `.txt` extension
keeps every parser in this repo away from it — MDX does not compile it, the
content integrity gate does not walk it, `contentRenders.test.tsx` does not
mount it, and `questionReaders.test.tsx` does not scan it for question stems.
The file is opaque to the platform and open to the next author. Start it with
a one-line preamble naming its parent document, and paste each block verbatim
so a future restore is a copy back into the `.mdx`. When the material lands
again the file becomes empty — delete it in the same commit that restores the
last block, so no stale copies accumulate.

## Checklist

- [ ] Every `<Exercise>` reviewed against
      [`write-an-exercise.md`](write-an-exercise.md) §Checklist — the five
      beats, one example threading them, and nothing called before it is
      written — and a graph exercise also against its §«A graph exercise: the
      protocol» › «Checklist for a graph exercise».
- [ ] Frontmatter has kebab-case `id` (unique) + `title` + `presentation` —
      declared even when the value is the default (`architecture.test.ts` fails
      otherwise).
- [ ] The deck the chosen value produces was walked once in `/d/<id>/present`,
      unless the value is `none`.
- [ ] Wiki-links point at real ids (or are intentional forward links).
- [ ] `questions` declared, and what it promises is true: under `per-section`
      every section has a question or a declared reason for not having one;
      under `pool` the pool is not empty. Each question read against its own
      section, alone, and answered — the one failure no gate can see is a
      question that is perfectly formed and unanswerable from the section it
      claims (`write-control-questions.md`).
- [ ] Listed in `index.yaml`. Every document is, and
      `app/documentBreadcrumb.test.tsx` asserts the unlisted set is empty, so
      forgetting this turns the suite red rather than shipping a document that
      is served but unreachable in navigation. Deliberately unlisting one means
      weakening that assertion with a named allowlist — see step 8.
- [ ] `npm run build` **and** `npm run test` green from `apps/web/`. The build
      runs the content integrity gate; the declaration invariant and the fixture
      guards live in the suite, so the build alone goes green on content CI
      rejects (#108).
- [ ] A document of more than about a hundred figures or twenty editors:
      its book page's longest load task taken at full speed and at a 4x CPU
      throttle, beside the previous document's, and both put in the PR
      (`testing-strategy.md` §Conventions, "A book page renders in one long
      task"; #322).
- [ ] Every `<StepShow>` + `<MemoryVisual>` opened in `npm run preview` and
      stepped through: each `<Step>` renders the intended picture, prev / next /
      reset walk the sequence with the right line lit, cross-frame aliasing
      reads accessibly, both themes look right at 1440px. Nothing in the build
      or the suite can see the drawing (that is the trade-off the ADR
      superseding 0028 records — the truth-preservation is yours now).
- [ ] Every exercise opened in `npm run preview` and actually run: no authoring
      banner, cases pass against a correct solution and fail against a
      skeleton starter; where the starter is the finished program (worked,
      solved in the book), each rule has a case only it decides
      (`write-an-exercise.md` §Checklist).
      Nothing in the build or the suite can check this for you.
- [ ] Every `<PredictOutput>` opened in `npm run preview` and revealed: no
      authoring banner, the snippet actually runs to completion (no Java
      infinite loop), and the reveal panel prints. Same reason as the exercise
      case above — a snippet that fails to compile or that hangs is invisible
      to the build and the suite.
- [ ] Every `<Mermaid>` opened in `npm run preview` and **looked at**: the
      diagram paints (no authoring banner, no empty rectangle) in the book, on
      its slide, and in both themes. The paint runs only in a real browser —
      nothing in the build or the suite can see it (ADR-0040 §Consequences).
- [ ] Every `<SheetEmbed>` opened at `/nalanda/d/<id>` under
      `npm run build && npm run preview`, and **looked at**: the grid is on
      screen — not Google's request-access page, not a rectangle stuck on
      "Cargando la planilla…", not the wrong tab. Then check in Drive that the
      file's sharing is never _editar_ — for a share link, _cualquiera con el
      enlace puede **ver**_. For a published link, also check that every tab
      ticked in Publicar en la web is one you would publish whole (its `range`
      is a view, not a filter), and that the file's sharing is no wider than
      what it must not show allows — _Restringido_ if any of it is private
      (6g). All of it is cross-origin: no level of the suite and no
      part of the build can see any of it, and a wrong share setting in either
      direction publishes silently.
- [ ] Every `<PdfEmbed>` opened the same way and **looked at**: the viewer
      shows "Página 1 de N" and scrolls to the last page — not Google's
      request-access page, not a spinner that never resolves. The file shared
      as _ver_, and the evaluation already taken.
- [ ] Anything on a slide looked at in presentation mode, not only in the book.
- [ ] `npm run test` green — `app/contentRenders.test.tsx` renders every document
      and fails on any authoring error the build cannot see (a missing alt, a
      `<Split>` with the wrong number of blocks, a `<Mosaic>` missing a prop).
- [ ] Every picture looked at in **both** views and **both** themes. A drawn asset
      fixes its own colours — an `<img>` cannot inherit the page's — so a diagram
      that reads on the dark ground can be invisible on the light one, past a
      green build and a green suite (#109, #119). Sizes differ by view on purpose:
      the book keeps the drawn dimensions, a mosaic cell fills its column on a
      slide.
- [ ] Every `<Figure>` and markdown image has Spanish `alt` text, and every
      `<Mosaic>` a `description`. The components refuse to render without them,
      so this is really a check that
      you did not paper over the error by emptying the string.
- [ ] Every INLINE `<svg>` figure (§6e-ter) carries `role="img"` and a
      Spanish `aria-label`, palette tokens instead of hex, an `id` prefix per
      figure, camelCase attributes — and was looked at. **Nothing here is
      enforced.** The line above is true of `<Figure>` and false of a raw
      `<svg>`: `contentRenders` never asserts on one, so an inline figure with
      no accessible name ships green.
- [ ] Every formula looked at on the rendered page. A malformed one publishes in
      KaTeX's error colour and an unclosed `$$` swallows the rest of the
      document, both past a green build. Check the page still ends where you
      wrote its end, and check any slide carrying a formula in landscape.
- [ ] Content language: Spanish is fine (user-facing course material).
- [ ] Prose, slide titles, `<Exercise>` titles and question stems reviewed
      against [`course-content-style.md`](course-content-style.md) §Checklist
      (formal first-person plural, neutral Spanish, book register, no
      cross-references between sections or slides, noun-phrase titles). The
      suite cannot see any of this — a voice violation ships past a green
      build unless a human catches it here (course-content-style.md §6).
- [ ] If the document belongs to the **Estructuras de Datos** or **Estructuras
      de Datos Avanzadas** unit, or to the graphs unit after them (#354), its
      shape
      checked against
      [`teach-a-data-structure.md`](teach-a-data-structure.md) §Checklist —
      the act shape, the TDA card, the invariant list, the cost table with
      its invariant column, the closing trade, and the figure-panel rule. Same
      shape as the `course-content-style.md` bullet above, and required by
      `documentation.md` Rule 4.
- [ ] Nothing here must stay private — merging publishes it at `/d/<id>`.
