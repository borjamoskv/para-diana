# Para Diana: Tesis Doctoral de Borja Fernández Angulo

> **Beckett como Transductor: Filología de la Sustracción, Dinámica de Estados Finitos (Myhill-Nerode) y la Persistencia del Decir.**

[PDF workflow](./.github/workflows/deploy.yml) · [Workflow runs](https://github.com/borjamoskv/para-diana/actions/workflows/deploy.yml) · [License terms](./LICENSE)

**Por Borja Fernández Angulo**  
*Investigador en Sistemas Complejos*  
*(Tesis para Diana)*

---

## Build the thesis PDF

Run these commands from the repository root on macOS.

```bash
brew install pandoc typst
bash compile.sh
```

The build combines the introduction, four chapters, conclusions and methodology appendix listed in [compile.sh](./compile.sh). It produces `Tesis_Para_Diana_Borja_FA.pdf`.

## Release a reviewed PDF

Run **Prepare thesis PDF** manually on `main`. The workflow builds only the thesis and uploads the PDF as an Actions artifact for three days. Anyone with read access to a public repository may be able to download its artifacts. Only run it on material cleared for public distribution.

Select **Create a draft release** to prepare a draft. Check the PDF and the single attachment before publishing the draft from GitHub Releases. Pushes do not trigger this workflow.

---

## 🧬 Architecture & Transductive Model

```mermaid
flowchart TD
    classDef input fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef filter fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    classDef fixed fill:#450a0a,stroke:#f87171,stroke-width:2px,color:#f8fafc

    A["Adición Demiúrgica (Joyce / Retórica Ornamental)"]:::input -->|"Ruptura de 1946"| B["Filtro de Paso Bajo Interlingüístico<br/>('pour m'appauvrir' · Francés ↔ Inglés)"]:::filter
    B -->|"Cociente de Myhill-Nerode"| C["Compresión Espacial y Dramática<br/>(Godot ➔ Fin de partie ➔ Not I)"]:::filter
    C -->|"Aporía: 'I can't go on, I'll go on'"| D["Punto Fijo Asintótico en Kl(D)<br/>(blottställdhet ➔ resning · Nobel 1969)"]:::fixed
```

### Eje Central de la Investigación: Beckett como Transductor

La tesis articula la obra de Samuel Beckett no desde el nihilismo pasivo ni la demiurgia aditiva, sino bajo el paradigma de **Beckett como Transductor**: un operador de sustracción, filtro de paso bajo lingüístico («*pour m'appauvrir*») y reducción asintótica a la máquina de estados mínima (Myhill-Nerode).

---

## 📚 Qué hay aquí

### Manuscrito Completo de la Tesis (Introducción, 4 Capítulos y Conclusiones)
- `capitulos/00_introduccion_general.md` — **Introducción General.** El estado de la cuestión, la justificación transductiva y la arquitectura de la tesis.
- `capitulos/capitulo_01_la_transduccion_institucional.md` — **Cap. 1: La Transducción Institucional.** El Nobel de 1969, la historia de la cláusula testamentaria, el veto de Österling y la filología de *blottställdhet* → *resning*.
- `capitulos/capitulo_02_la_transduccion_interlinguistica.md` — **Cap. 2: La Transducción Interlingüística.** Ruptura con Joyce (1946), el francés como ascesis (*«pour m'appauvrir»*), el bucle de autotraducción y el cierre de *L'Innommable*.
- `capitulos/capitulo_03_la_transduccion_dramatica.md` — **Cap. 3: La Transducción Dramática.** Del *slapstick* y el vodevil (*Godot*) a la asfixia espacial (*Fin de partie*, *Happy Days*), la boca de *Not I* y la dirección del Schiller Theater.
- `capitulos/capitulo_04_el_punto_fijo_del_desastre.md` — **Cap. 4: El Punto Fijo del Desastre.** Más allá de Adorno y Badiou; la aporía *«I can't go on, I'll go on»*, la restitución de *Worstward Ho* y la dignidad como invariante.
- `capitulos/05_conclusiones.md` — **Conclusiones Generales.** Las seis tesis fundamentales sobre la poética de la sustracción y la coda ética de la investigación.
- `capitulos/06_anexo_metodologico.md` — **Anexo Metodológico.** La demostración matemática en silicio ($\mathrm{Kl}(\mathcal{D})$) que confina el rigor topológico en el subsuelo del texto.

### Aparato Teórico y Metodológico
- `teoria/beckett_como_transductor.md` — **Marco teórico maestro:** Teoría de la sustracción, filtro de notch y dinámica de estados finitos.
- `teoria/desmontaje_mitos_beckett.md` — **Desmontaje de 5 tópicos críticos:** Falsación del nihilismo fúnebre, el eremita pasivo, la alegoría, el esnobismo y el premio a la desesperanza.
- `capitulos/01_arquitectura_doctoral_definitiva.md` — Plan maestro de redacción y esquema analítico.
- `capitulos/00_guia-de-arranque.md` — Las siete preguntas fundamentales de arquitectura.
- `beckett-nobel-1969-redencion-hermeneutica.docx` / `.md` — Dossier crítico monográfico del Nobel de 1969.
- `teoria/` — Formalización matemática complementaria en $\mathrm{Kl}(\mathcal{D})$ y simulaciones.
- `fuentes-primarias/` — Directorio local opcional para los facsímiles de la Academia Sueca.
- `bibliografia/00_bibliografia-anotada.md` — Veinte entradas comentadas y categorizadas.
- `fichas/00_plantilla-ficha.md` — Plantilla de lectura con protocolo estricto anti-apócrifos.

---

## 🏛️ Dos fuentes primarias para descargar a mano

El servidor de la Academia bloquea la descarga automatizada; en el navegador se abren sin problema. Guardarlas en `fuentes-primarias/`:

- Dictamen del comité Nobel 1969 (facsímil): <https://www.svenskaakademien.se/sites/default/files/nobelkommittens_utlatande_1969.pdf>
- Lista de candidaturas 1969 (facsímil): <https://www.svenskaakademien.se/sites/default/files/forslag_1969.pdf>

Una vez descargadas, se pueden transcribir, traducir del sueco y cotejar con el dossier (las citas de los protocolos circulan hoy solo en versión inglesa de prensa).

## 📖 Bibliografía de arranque

Knowlson, *Damned to Fame* (biografía de referencia) · Adorno, «Intento de entender *Fin de partida*» · Esslin, *El teatro del absurdo* · Espmark, *The Nobel Prize in Literature* (historia de la cláusula «idealista») · H. Simpson, «Samuel Beckett and the Nobel Catastrophe» (Oxford Research Archive) · Discurso de presentación de K. R. Gierow, 10-XII-1969 (nobelprize.org).

---

## License and archival sources

See the [Sovereign Dual-License v4.0](./LICENSE) for the repository’s software terms. Check permissions separately for manuscripts, archival material and third-party sources.

Use the [reading template](./fichas/00_plantilla-ficha.md) to record source provenance and consult [SECURITY.md](./SECURITY.md) for reporting guidance.
