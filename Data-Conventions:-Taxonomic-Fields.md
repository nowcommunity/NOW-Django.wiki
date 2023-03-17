The primary assumption is that species already exist in the database, so before creating a new species entry, always check whether the species is in the database already! If this is the case, please follow the instructions under [[Species at Localities|Data-Conventions:-Species-at-Localities]] for how to add the species to your desired location. However, if the species in question really is missing from the database, for example, it is a recently established species, from an area previously not included in the database, or an informal species, please follow the taxonomic conventions outlined below.

| Field | Description |
|-------|-------------|
| **Class** | The Linnean class to which the species belongs:  **Mammalia**. |
| **Order**| The Linnean order to which the species belongs. <br>Required field. **incertae sedis** when the order of the family is not known|
| **Family**| The Linnean family to which the species belongs. <br>Required field. **incertae sedis** when the family of the genus is not known <br>**indet.** when nothing but the order for this taxon is known <br>when there are any uncertainties in the assignment of the family for this genus, enter 'family attrib of genus uncertain' in the taxonomic status field <br>If the family is not known at data entry (a relatively common occurrence) the value **Findout** may be used. These species can be listed and updated later. <br>if there are any uncertainties in the family identification at a particular locality, enter 'family id uncertain' in the ID status field, genus and species should be indet. |
| **Tribe or Subfamily** | The Linnean subfamily or tribe to which the species belongs. <br>use the most meaningful rank between family and genus for the family in question <br>leave blank when tribes/subfamilies are not commonly used for the family in question <br>Enter **Findout** if tribes/subfamilies are commonly used for the family but it is not known to you Enter **Findout** <br>Enter **indet.** if a tribes/subfamilies are commonly used for this family but cannot be assigned for this taxon <br>leave blank when nothing but the order or family for this taxon is known |
| **Genus** | The generic name of the species. <br>Required field. **indet.** when the genus of the species cannot be assigned (when the genus is indet., species must also be indet.) <br>**gen.** when the "species" belongs to a distinct but unnamed genus (when the genus is gen., the species must always be sp.) <br>when there are any uncertainties in the assignment of the genus for this species, enter _**'genus attrib of species uncertain'**_ in the taxonomic status field <br>if there are any uncertainties in the genus identification at a particular locality, enter _**'genus id uncertain'**_ in the ID status field, species should be indet. |
| **Species** | The species epithet of the species. <br>Required field. **indet.** when the species of the taxon cannot be assigned (NOTE: indeterminate taxa are often referred to as 'sp.' in the literature but you should use 'indet.' for them in NOW) <br>**sp.** when the 'species' represents a distinct but unnamed species - when species is sp., the unique identifier must be completed <br>if there are any uncertainties in the species identification at a particular locality, enter _**'species id uncertain'**_ in the ID status field |
| **Unique** | Makes the species entry unique. <br>usually left blank (automatically filled with '-') <br>**mandatory** when sp. in the species field: to indicate new, unnamed species, use _**'nov. Locality'**_, or _**'nov. Author'**_, or simply _**'Locality'**_ (Note: NEVER enter the names of new, unpublished taxa, as this will invalidate the name) <br>**subspecies** name if absolutely necessary (avoid using subspecies where possible or enter into the 'Additional Info' field when adding the species into a location). Subspecies can often be considered actual species by different authors – for example, _Canis palmidens_ appears in literature also as _Canis chicliensis palmidens_ – so it is good to also check whether the genus in question already has the same subspecies name as a species-level entry in the database. <br>may also be used to create informal subdivisions ('small', 'large') of taxa <br>Avoid using meaningless distinctions such as 1, 2 or A, B in the unique field, unless following a Locality name **even if thus given in the literature** |
| **Taxonomic Status** | A taxonomic qualifier common to all occurrences of this taxon. Usually, the taxonomic status is blank. <br>Valid entries are: <br>family attrib of genus uncertain <br>genus attrib of species uncertain <br>informal species <br>species validity uncertain <br>taxonomic validity uncertain <br><br>_**'Species validity uncertain'**_ is used for taxa that belong to a specific genus but have an uncertain standing as separate species (often due to lack of knowledge). 'Taxonomic validity uncertain' indicates taxa that are most likely invalid, nomina dubia, listed only in very old literature, or chimaeras but still persist in literature sources as listed species. |
| Taxonomic Comment | For most taxa, Taxonomic Comment should be left blank <br>This field is meant for additional, relevant taxonomic information that does not fit into the common database fields <br>Could be, for example, _**'Several subspecies recognized'**_ or _**'Possibly synonymous with Machairodus aphanistus'**_ **' validity uncertain'** should be chosen for **'Taxonomic status'**) <br><br>Taxonomic comments can only be added by taxonomic coordinators or NOW administrators, but you are very welcome to suggest relevant comments |
| Synonym | If there are commonly known synonymous names, for example, the species used to be classified under a different genus, the synonymous name(s) should be entered here (see also examples for entering a taxon under a synonymous name into a locality - last example) <br>Some taxonomic names also have several different spellings which all appear in the common literature. For example, _Lynx pardinus_ and _Lynx pardina_ are both commonly used for the same species, but only one of the names is correct (_Lynx pardinus_ is the original name) and the other should be entered as its synonym <br>In any other (possible) synonymy cases, please contact Indrė Žliobaitė or Kari Lintulaakso before entering a new synonym into the database. |

<!-- End of Proper use of Taxonomic Fields -->
<!-- Taxonomic Examples -->
<section class="w3-container w3-responsive" id="TaxonomicExamples">
  As a guideline NOW uses the taxonomy of McKenna &amp; Bell's <i>Classification of Mammals Above the Species Level</i>, except for Muridae for which we use McKenna &amp; Bell's classification with the modifications suggested by <a href=/static/now/pdf/Muridae_tentative.pdf target="_blank">Hans de Bruijn</a>.
  <header>
    <h3>Taxonomic Examples</h3>
    <p>Below are a number of hypothetical examples as a guide to correct usage of the taxonomic fields in NOW.</p>
  </header>
  <!-- Taxonomic Examples - Well-defined taxa -->
  <section class="w3-container w3-responsive" id="Well-definedTaxa">
    <header>
      <h4>Well-defined taxa</h4>
      <p>NOTE: In most cases, it is preferred that you enter subspecies names into the <a href="/now/species_at_localities/#LocSubspecies">&#39;Additional Info&#39;</a> field within <strong>Localities > Species</strong> information tab instead of creating a new species entry.</p>
    </header>
    <table class="w3-table-all now-table-all">
      <tbody>
        <tr>
          <th>Order</th>
          <th>Family</th>
          <th>Subfamily</th>
          <th>Genus</th>
          <th>Species</th>
          <th>Unique</th>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> well-defined taxonomic unit
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>Amphicyon</td>
          <td>major</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> the family of genus <strong><i>Simocyon</i></strong> is not known
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>incertae sedis</td>
          <td>-</td>
          <td>Simocyon</td>
          <td>primigiensis</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a widely accepted subspecies
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>lynx</td>
          <td>lynx</td>
        </tr>
      </tbody>
    </table>
  </section>
  <!-- End of Taxonomic Examples - Well-defined taxa -->
  <!-- Taxonomic Examples - Indeterminate taxa -->
  <section class="w3-container w3-responsive" id="IndeterminateTaxa">
    <header>
      <h4>Indeterminate taxa</h4>
      <p>NOTE: indeterminate taxa are often referred to as 'sp.' in the literature.</p>
    </header>
    <table class="w3-table-all now-table-all">
      <tbody>
        <tr>
          <th>Order</th>
          <th>Family</th>
          <th>Subfamily</th>
          <th>Genus</th>
          <th>Species</th>
          <th>Unique</th>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> indeterminate carnivore
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>indet.</td>
          <td>-</td>
          <td>indet.</td>
          <td>indet.</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> family Amphicyonidae, but nothing further is known
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Amphicyonidae</td>
          <td>-</td>
          <td>indet.</td>
          <td>indet.</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> subfamily Amphicyoninae, genus and species unknown
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>indet.</td>
          <td>indet.</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> this material represents the tribe Bovini, genus and species unknown
          </td>
        </tr>
        <tr>
          <td>Artiodactyla</td>
          <td>Bovidae</td>
          <td>Bovini</td>
          <td>indet.</td>
          <td>indet.</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> cannot be assigned at the species level e.g. insufficient fossil material
            <br>
            <strong>May appear in literature as:</strong> <i>Amphicyon</i> sp., <i>Amphicyon</i> indet.
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>Amphicyon</td>
          <td>indet.</td>
          <td>-</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> material from genus <i>Lynx</i>, a small form but species unknown
            <br>
            <strong>May appear in literature as:</strong> <i>Lynx</i> indet. small, <i>Lynx</i> (small form)
          </td>
        </tr>
        <tr>
          <td>Carnivora</td>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>indet.</td>
          <td>small</td>
        </tr>
      </tbody>
    </table>
  </section>
  <!-- End of Taxonomic Examples - Indeterminate taxa -->
  <!-- Taxonomic Examples - Indeterminate taxa -->
  <section class="w3-container w3-responsive" id="InformalSpecies">
    <header>
      <h4>Informal species</h4>
      <p>NOTE: Informal species may be novel species or distinct but unnamed taxa from a particular locality. They are identified by 'sp.' in the species field, and an identifier in the unique field, usually the Locality name. Many taxa are listed as '<i>Genus</i> sp.' in the literature, but unless they refer to a distinct species, they should be entered in NOW as <a href="#IndeterminateTaxa">indeterminate taxa</a>, '<i>Genus</i> indet.'.</p>
    </header>
    <br>
    <table class="w3-table-all now-table-all">
      <tbody>
        <tr>
          <th>Family</th>
          <th>Subfamily</th>
          <th>Genus</th>
          <th>Species</th>
          <th>Unique</th>
          <th>Taxonomic Status</th>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a novel species within <i>Amphicyon</i> from locality Pasalar
            <br>
            <strong>May appear in literature as:</strong> <i>Amphicyon</i> sp. nov., <i>Amphicyon</i> nov.
          </td>
        </tr>
        <tr>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>Amphicyon</td>
          <td>sp.</td>
          <td>Pasalar</td>
          <td>informal species</td>
        </tr>
        <tr>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>Amphicyon</td>
          <td>sp.</td>
          <td>nov. Pasalar</td>
          <td>informal species</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a novel species in probably a novel genus from the locality Candir
          </td>
        </tr>
        <tr>
          <td>Amphicyonidae</td>
          <td>-</td>
          <td>gen.</td>
          <td>sp.</td>
          <td>Candir</td>
          <td>informal species</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a novel species within <i>Lynx</i> from locality Stockholm
            <br>
            <strong>May appear in literature as:</strong> <i>Lynx</i> sp.1
          </td>
        </tr>
        <tr>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>sp.</td>
          <td>Stockholm 1</td>
          <td>informal species</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a novel species, named but UNPUBLISHED
            <br>
            <strong>May appear in literature as:</strong> <i>Lynx newname</i> sp. nov.
          </td>
        </tr>
        <tr>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>sp.</td>
          <td>Werdelin new</td>
          <td>informal species</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> a novel species, named and PUBLISHED
            <br>
            <strong>May appear in literature as:</strong> <i>Lynx newname</i> sp. nov
          </td>
        </tr>
        <tr>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>newname</td>
          <td>-</td>
          <td>-</td>
        </tr>
      </tbody>
    </table>
  </section>
  <!-- End of Taxonomic Examples - Indeterminate taxa -->
  <!-- Taxonomic Examples - Uncertain taxonomic assignment -->
  <section class="w3-container w3-responsive" id="UncertainTaxAssig">
    <header>
      <h4>Uncertain taxonomic assignment</h4>
      <p>NOTE: Informal species may be novel species or distinct but unnamed taxa from a particular locality. They are identified by 'sp.' in the species field, and an identifier in the unique field, usually the Locality name. Many taxa are listed as '<i>Genus</i> sp.' in the literature, but unless they refer to a distinct species, they should be entered in NOW as <a href="#IndeterminateTaxa">indeterminate taxa</a>, '<i>Genus</i> indet.'.</p>
    </header>
    <table class="w3-table-all now-table-all">
      <tbody>
        <tr>
          <th>Family</th>
          <th>Subfamily</th>
          <th>Genus</th>
          <th>Species</th>
          <th>Unique</th>
          <th>Taxonomic Status</th>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> species <i>steinheimensis</i> may not belong to the genus <i>Amphicyon</i>
            <br>
            <strong>May appear in literature as:</strong> cf. <i>Amphicyon steinheimensis</i>, ?<i>Amphicyon steinheimensis</i>, "<i>Amphicyon</i>"
            <i>steinheimensis</i>
          </td>
        </tr>
        <tr>
          <td>Amphicyonidae</td>
          <td>Amphicyoninae</td>
          <td>Amphicyon</td>
          <td>steinheimensis</td>
          <td>-</td>
          <td>genus attrib of species uncertain</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> genus <i>Hecubides</i> may not belong to the family Amohycionidae
            <br>
            <strong>May appear in literature as:</strong> cf. Amohycionidae <i>Hecubides macrodon</i>
          </td>
        </tr>
        <tr>
          <td>Amohycionidae</td>
          <td>-</td>
          <td>Hecubides</td>
          <td>macrodon</td>
          <td>-</td>
          <td>family attrib of genus uncertain</td>
        </tr>
        <tr>
          <td colspan="6">
            <br>
            <strong>Situation:</strong> taxonomic validity of <i>Lynx fennicus</i> is uncertain
          </td>
        </tr>
        <tr>
          <td>Felidae</td>
          <td>Felinae</td>
          <td>Lynx</td>
          <td>fennicus</td>
          <td>-</td>
          <td>taxonomic validity uncertain</td>
        </tr>
      </tbody>
    </table>
  </section>
  <!-- End of Taxonomic Examples - Uncertain taxonomic assignment -->
  <!-- Taxonomic Examples - Two similar but separate species -->
  <section class="w3-container w3-responsive" id="TwoSimilarSpecies">
    <header>
      <h4>Two similar but separate species</h4>
      <p><strong>NOTE:</strong> In a few recognised cases, two similar but separate species may not be possible to tell apart (e.g. can tell them apart if skull material is present, but not just from the teeth). Where the taxon is thus indeterminate but limited to two known species, and <u>this is a regular occurrence</u>, the species may be entered into NOW as a new species entry (in less common cases, please see <a href="/now/species_at_localities/#UncertainOccTax_TwoSpecies">examples</a> under 'Species at Localities')</p>
    </header>
    <table class="w3-table-all now-table-all">
      <tbody>
        <tr id="TwoTaxa_Regular">
          <td><strong>Family</strong></td>
          <td><strong>Genus</strong></td>
          <td><strong>Species</strong></td>
          <td><strong>Unique</strong></td>
          <td><strong>Taxonomic Status</strong></td>
        </tr>
        <tr>
          <td colspan="5">
            <br>
            <strong>Situation:</strong> It is often impossible to tell whether <i>Stephanorhinus etruscus</i> or <i>Stephanorhinus hundheimensis</i> is present
            <br>
            <strong>May appear in literature as:</strong> <i>Stephanorhinus etruscus/hundsheimensis</i> or <i>Stephanorhinus hundsheimensis/etruscus</i>
          </td>
        </tr>
        <tr>
          <td>Rhinocerotidae</td>
          <td>Stephanorhinus</td>
          <td>etruscus/hundsheimensis</td>
          <td>-</td>
          <td>informal species</td>
        </tr>
      </tbody>
    </table>
  </section>
  <!-- End of Taxonomic Examples - Two similar but separate species -->
</section>
<!-- End of Taxonomic Examples -->

### Links to
- [[Background|Background]]
- [[Species at Localities|Data-Conventions:-Species-at-Localities]]

### References
McKenna, M.C. &amp; Bell, S.K. 2000. Classification of Mammals Above the Species Level. i-xii, 1-631. Columbia University Press.
