[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) 


Below are the **values of the attributes** as defined in the **SigiDoc schema**. Enforcing **consistency** through a set of rules defined in the schema for the edition of seals in SigiDoc is crucial because it ensures **uniformity in data entry and interpretation**. This consistency allows for accurate data analysis, easier collaboration among scholars, and the **reliable sharing of information across digital platforms**, which is essential for the integrity of historical research and Digital Humanities projects. When using an XML editor such as Oxygen, these values will be displayed automatically in a drop-down menu if the files are associated with SigiDoc's schema. The latest RNG version of the schema can be found at this link: https://sigidoc.github.io/Schema/schema/latest/sigidoc.rng.

# Seal's metadata

## Dating criteria

The following values belong to the `@evidence` attribute, which is a mandatory attribute of the `<rigDate>` element. Multiple values are allowed. The purpose of these values is to explain, in a machine-actionable way, the criteria by which a seal has been dated.

### Example 1

```xml
<origDate type="analysis" when="1192" evidence="epigraphy historical-context" cert="high" resp="#MCP">
<seg xml:lang="en">1192 CE</seg>
<seg xml:lang="fr">1192</seg>
</origDate>
```

### Example 2
```xml
<origDate type="analysis" notBefore="1067" notAfter="1100" evidence="epigraphy historical-context 
onomastics prosopography titulature" cert="high" resp="#MCP #JCC">
  <seg xml:lang="en">Last third of the 11th century</seg>
  <seg xml:lang="fr">Dernier tiers du XIe siècle</seg>
</origDate>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `archaeological-context`             | Seal dated according to the archaeological context.                                            |
| `coinage`                            | Seal dated according to the numismatic evidence.                                               |
| `epigraphy`                          | Seal dated according to the form of writing.                                                   |
| `iconography`                        | Seal dated according to the iconography.                                                       |
| `historical-context`                 | Seal dated according to the historical context.                                                |
| `internal-date`                      | Seal dated according to the internal date (e.g., indiction).                                   |
| `onomastics`                         | Seal dated according to the onomastics (e.g., first names and family names).                   |
| `overstrike`                         | Seal dated according to the overstrike.                                                        |
| `parallel`                           | Seal dated according to a parallel.                                                            |
| `prosopography`                      | Seal dated according to known prosopographical information.                                    |
| `reign`                              | Seal dated according to an emperor's reign.                                                    |
| `related-seal`                       | Seal dated according to a related or similar seal (but not a parallel).                        |
| `terminology`                        | Seal dated according to the terminology employed in the legend.                                |
| `titulature`                         | Seal dated according to the titles or offices mentioned in the legend.                         |
| `understrike`                        | Seal dated according to the understrike.                                                       |
| `monogram-type`                      | Seal dated according to the type of monogram.                                                  |

## Condition

The following values belong to the `@rend` attribute, which is a mandatory attribute of the `<condition>` element. Multiple values are allowed. The purpose of these values is to explain, in a machine-actionable way, the state of preservation of the seal, which can be described with more detailed and multilingual prose in the following `<p>` element.

### Example

```xml
<condition rend="well-preserved well-struck chipped">
  <p xml:lang="en">The seal is well preserved and well struck; slightly chipped at the channel opening.</p>
  <p xml:lang="fr">Le sceau est bien conservé et bien frappé; légèrement échancré aux orifices du canal.</p>
</condition>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `cut`                                | Seal has been cut on purpose.                                                                  |
| `clipped`                            | Seal has been clipped on purpose.                                                              |
| `pierced`                            | Seal has been pierced, possibly on purpose.                                                    |
| `broken`                             | Seal is broken due to involuntary mechanical damage.                                           |
| `blank-too-small`                    | Blank is too small for the matrix.                                                             |
| `deformed-blank`                     | Seal is deformed.                                                                              |
| `not-centered`                       | Imprint is not centered.                                                                       |
| `worn-edge`                          | Seal is worn on the edge.                                                                      |
| `obliterated`                        | Seal is obliterated.                                                                           |
| `crushed`                            | Seal is crushed.                                                                               |
| `well-preserved`                     | Seal is well preserved.                                                                        |
| `blank-too-large`                    | Blank is too large for the matrix.                                                             |
| `corroded`                           | Seal is corroded.                                                                              |
| `torn-channel`                       | Channel is torn.                                                                               |
| `chipped`                            | Seal is chipped.                                                                               |

## Matrix

The following values belong to the `@subtype` attribute, which is a mandatory attribute of the `<rs type="matrix">` element. This element is a child of  `<layout n="whole">`, referring to the matrix of the whole seal, and can be child of `<layout n="r">` and `<layout n="v">` in the case of assembled boulloteria. Default value is `not-surviving`. The purpose of these values is to explain, in a machine-actionable way, whether the seal's matrix is available in physical form (in the rare case that the boulloterion which created the seal being published has survived) or reconstructed, through the presence of parallel specimens. 

### Example 1

```xml
<rs type="matrix" subtype="not-surviving">
   <idno type="SigiDoc"/>
   <idno type="PBW"/>
</rs>
```

### Example 2
```xml
<rs type="matrix" subtype="surviving">
  <idno type="SigiDoc"/>
  <idno type="PBW" ana="http://pbw2016.kdl.kcl.ac.uk/boulloterion/1922/">1922</idno>
</rs>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `surviving`                          | Matrix is surviving.                                                                           |
| `not-surviving`                      | Matrix is not surviving.                                                                       |

# Edition

## Textpart

The following values belong to the `@subtype` attribute, which is a mandatory attribute of the `div type="textpart"` element. This element is a child of both `<div type="edition" subtype="editorial">` and `<div type="edition" subtype="diplomatic">`. Only one value is allowed. Therefore, if a seal has, for example, an iconography with a label in a column (`@subtype="label"`) and a circular legend (`@subtype="face"`), the entire `div type="textpart"` element must be repeated. The purpose of these values is to explain, in a machine-actionable way, the form and position of the text on the seal. This attribute is closely linked to the `@rend` attribute, which describes the text layout. On the `@rend` attribute see [Inscription layout](#inscription-layout). On the `@xml:lang` attribute see [Languages and scripts](https://github.com/SigiDoc/EFES-SigiDoc/wiki/Languages-and-scripts).

### Example

```xml
<div type="edition" subtype="editorial" xml:space="preserve">
  <div type="textpart" subtype="label" n="obv" rend="columns" xml:lang="grc">
    <ab>
      <cb n="a"/>Ὁ ἅγιος
      <cb n="b"/>Νικόλαος
    </ab>
  </div>
  <div type="textpart" subtype="face" n="obv" rend="circular" xml:lang="grc">
    <ab>
      <lb n="1"/>
      ...
    </ab>
  </div>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `label`                              | Text part consists of a label (e.g., ὁ ἅγιος Γεώργιος, ἡ Μαχαιρωθεῖσα etc.). Only possible `@rend` value is `columns`.                    |
| `sigla`                              | Text part consists of a sigla (e.g., Μήτηρ Θεοῡ). Only possible `@rend` value is `columns`.                                               |
| `face`                               | Text part consists of a legend. Possible `@rend` values are `linear`, `circular`, `monogram-block`, `monogram-cross`, `monogram-other`, `undetermined`.                                                                                              |

## Inscription layout

The following values belong to the `@rend` attribute, which is a mandatory attribute of the `div type="textpart"` element. This element is a child of both `<div type="edition" subtype="editorial">` and `<div type="edition" subtype="diplomatic">`. Only one value is allowed. Therefore, if a seal has, for example, an iconography with a label in a column (`@rend="columns"`) and a circular legend (`@rend="circular"`), the entire `div type="textpart"` element must be repeated. The purpose of these values is to explain, in a machine-actionable way, the layout of the text on the seal. This attribute is closely linked to the `@subtype` attribute, which describes form and position of the text. See also [Textpart](#textpart).

### Example

```xml
<div type="edition" subtype="editorial" xml:space="preserve">
  <div type="textpart" subtype="label" n="obv" rend="columns" xml:lang="grc">
    <ab>
      <cb n="a"/>Ὁ ἅγιος
      <cb n="b"/>Νικόλαος
    </ab>
  </div>
  <div type="textpart" subtype="face" n="obv" rend="circular" xml:lang="grc">
    <ab>
      <lb n="1"/>
      ...
    </ab>
  </div>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `linear`                             | Inscription is in lines. Only possible `@subtype` value is `face`.                                                                       |
| `circular`                           | Inscription is circular. Only possible `@subtype` value is `face`.                                                                       |
| `columns`                            | Inscription is in columns. Possible `@subtype` values are `label` and `sigla`.                                                                     |
| `monogram-block`                           | Inscription is a block monogram. Only possible `@subtype` value is `face`.                                                                     |
| `monogram-cross`| Inscription is a cruciform monogram. Only possible `@subtype` value is `face`.                                                                     |
| `monogram-other` | Inscription is a monogram, but neither a cruciform nor a block monogram. Only possible `@subtype` value is `face`.                                                                    |
| `undetermined` | An inscription is there, but it cannot be discerned what kind. Possible `@subtype` values are `label`, `sigla`, and `face`.                                                                      |

## Bibliography

The following values belong to the `@subtype` attribute, which is a mandatory attribute of the `<div type="bibliography">` element. The purpose of these values is to explain, in a machine-actionable way, the type of bibliographic references we are referring to.

### Example

``` xml
<div type="bibliography" subtype="discussion">
  <p>
    <bibl>
      <ptr target="Seyrig"/>, <citedRange unit="page">p. 143</citedRange>.
    </bibl>
  </p>
</div>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `edition`                            | Bibliography relating to the edition of the current seal.                                      |
| `parallels`                          | Bibliography relating to the edition of the parallels of the current seal.                     |
| `discussion`                         | Further bibliographic references, without publication, about the current item or its parallels.|

# Persons

## Issuer's milieu
The following values belong to the `@role` attribute, which is a mandatory attribute of the `<person>` element. This element is a child of `<listPerson type="issuer">`. Up to two values are allowed. The purpose of these values is to explain, in a machine-actionable way, the social environment of the seal's issuer as depicted by the seal itself. These value have to be given in accordance to the content of [Seal's category](https://github.com/SigiDoc/EFES-SigiDoc/wiki/Controlled-vocabularies#seals-category).

### Example

```xml
<person gender="M" role="aristocracy civil">
  <persName xml:lang="grc">
    <forename>Χριστοφόρος</forename>
    <surname>Ῥαδηνός</surname>
  </persName>
  <persName xml:lang="en">
    <forename>Christophoros</forename>
    <surname>Radenos</surname>
  </persName>
  ...
</person>
```

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| `imperial`                           | For rulers only (not the imperial family).                                                     |
| `civil`                              | Holder of an office in the civil administration.                                               |
| `military`                           | Holder of an office in the military apparatus.                                                 |
| `aristocracy`                        | When the legend does not allow a safe choice especially between ‘civil’ and ‘military’.        |
| `secular-church`                     | Holder of an office in the secular church.                                                     |
| `monastic`                           | Pertaining to the monastic milieu.                                                             |
| `civic`                              | Pertaining to the municipal level.                                                             |
| `corporate`                          | For institutions of different nature; not for “category”, where the choice will depend on the nature of the institution. |
| `private`                            | Without dignities or offices in the State or the Church, or in case of an anonymous legend, such as Οὗ δῶρόν εἰμι τὰς γραφὰς βλέπων νόει. |
| `undetermined`                       | Issuer's milieu cannot be determined.                                                          |

## Gender
## Prosopographical ID