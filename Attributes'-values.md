# Ensuring Consistency in SigiDoc through Schema-Defined Attribute Values

Below are the **values of the attributes** as defined in the **SigiDoc schema**. Enforcing **consistency** through a set of rules defined in the schema for the edition of seals in SigiDoc is crucial because it ensures **uniformity in data entry and interpretation**. This consistency allows for accurate data analysis, easier collaboration among scholars, and the **reliable sharing of information across digital platforms**, which is essential for the integrity of historical research and Digital Humanities projects. When using an XML editor such as Oxygen, these values will be displayed automatically in a drop-down menu if the files are associated with SigiDoc's schema. The latest RNG version of the schema can be found at this link: https://sigidoc.github.io/Schema/schema/latest/sigidoc.rng.

## Dating criteria

The following values belong to the `@evidence` attribute, which is a mandatory attribute of the `origDate` element. Multiple values are allowed.

### Example 1
`<origDate type="analysis" when="1192" evidence="epigraphy historical-context" cert="high" resp="#MCP">`
`<seg xml:lang="en">1192 CE</seg>`
`<seg xml:lang="fr">1192</seg>`
`</origDate>`

### Example 2
`<origDate type="analysis" notBefore="1067" notAfter="1100" evidence="epigraphy historical-context onomastics prosopography titulature" cert="high" resp="#MCP #JCC">`
`<seg xml:lang="en">Last third of the 11th century</seg>`
`<seg xml:lang="fr">Dernier tiers du XIe siècle</seg>`
`</origDate>`

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| archaeological-context             | Seal dated according to the archaeological context.                                            |
| coinage                            | Seal dated according to the numismatic evidence.                                               |
| epigraphy                          | Seal dated according to the form of writing.                                                   |
| iconography                        | Seal dated according to the iconography.                                                       |
| historical-context                 | Seal dated according to the historical context.                                                |
| internal-date                      | Seal dated according to the internal date (e.g., indiction).                                   |
| onomastics                         | Seal dated according to the onomastics (e.g., first names and family names).                   |
| overstrike                         | Seal dated according to the overstrike.                                                        |
| parallel                           | Seal dated according to a parallel.                                                            |
| prosopography                      | Seal dated according to known prosopographical information.                                    |
| reign                              | Seal dated according to an emperor's reign.                                                    |
| related-seal                       | Seal dated according to a related or similar seal (but not a parallel).                        |
| terminology                        | Seal dated according to the terminology employed in the legend.                                |
| titulature                         | Seal dated according to the titles or offices mentioned in the legend.                         |
| understrike                        | Seal dated according to the understrike.                                                       |
| monogram-type                      | Seal dated according to the type of monogram.                                                  |

## Condition

The following values belong to the `@rend` attribute, which is a mandatory attribute of the `condition` element. Multiple values are allowed.

### Example 1
`<condition rend="well-preserved well-struck chipped">`
`<p xml:lang="en">The seal is well preserved and well struck; slightly chipped at the channel opening.</p>`
`<p xml:lang="fr">Le sceau est bien conservé et bien frappé; légèrement légèrement échancré aux orifices du canal.</p>`
`</condition>`

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| cut                                | Seal has been cut on purpose.                                                                  |
| clipped                            | Seal has been clipped on purpose.                                                              |
| pierced                            | Seal has been pierced, possibly on purpose.                                                    |
| broken                             | Seal is broken due to involuntary mechanical damage.                                           |
| blank-too-small                    | Blank is too small for the matrix.                                                             |
| deformed-blank                     | Seal is deformed.                                                                              |
| not-centered                       | Imprint is not centered.                                                                       |
| worn-edge                          | Seal is worn on the edge.                                                                      |
| obliterated                        | Seal is obliterated.                                                                           |
| crushed                            | Seal is crushed.                                                                               |
| well-preserved                     | Seal is well preserved.                                                                        |
| blank-too-large                    | Blank is too large for the matrix.                                                             |
| corroded                           | Seal is corroded.                                                                              |
| torn-channel                       | Channel is torn.                                                                               |
| chipped                            | Seal is chipped.                                                                               |

## Inscription layout

| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| linear                             | Inscription is in lines.                                                                       |
| circular                           | Inscription is circular.                                                                       |
| columns                            | Inscription is in columns.                                                                     |
| monogram                           | Inscription is a monogram.                                                                     |

## Matrix 
| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| surviving                          | Matrix is surviving.                                                                           |
| not-surviving                      | Matrix is not surviving.                                                                       |

## Textpart
| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| label                              | Text part consists of a label (e.g., ὁ ἅγιος Γεώργιος, ἡ Μαχαιρωθεῖσα etc.).                    |
| sigla                              | Text part consists of a sigla (e.g., Μήτηρ Θεοῡ).                                              |
| face                               | Text part consists of a legend, usually linear                                                                                              |

## Bibliography
| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| edition                            | Bibliography relating to the edition of the current seal.                                      |
| parallels                          | Bibliography relating to the edition of the parallels of the current seal.                     |
| discussion                         | Further bibliographic references, without publication, about the current item or its parallels.|

## Issuer's milieu
| Values                      | Description                                                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| imperial                           | For rulers only (not the imperial family).                                                     |
| civil                              | Holder of an office in the civil administration.                                               |
| military                           | Holder of an office in the military apparatus.                                                 |
| aristocracy                        | When the legend does not allow a safe choice especially between ‘civil’ and ‘military’.        |
| secular-church                     | Holder of an office in the secular church.                                                     |
| monastic                           | Pertaining to the monastic milieu.                                                             |
| civic                              | Pertaining to the municipal level.                                                             |
| corporate                          | For institutions of different nature; not for “category”, where the choice will depend on the nature of the institution. |
| private                            | Without dignities or offices in the State or the Church, or in case of an anonymous legend, such as Οὗ δῶρόν εἰμι τὰς γραφὰς βλέπων νόει. |
| undetermined                       | Issuer's milieu cannot be determined.                                                          |
