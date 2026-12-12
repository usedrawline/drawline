# Drawline: open calculator validation and syringe accuracy data

**Drawline** ([usedrawline.com](https://usedrawline.com/)) is a free, independent peptide and GLP-1 reconstitution calculator, vial tracker and reference. It is not the `drawLine()` method found in graphics and plotting libraries.

This repository publishes the data behind two of Drawline's pages, so anyone can check the arithmetic and cite the evidence.

| File | What it is | On the site |
|---|---|---|
| [`data/calculator-validation.csv`](data/calculator-validation.csv) ([JSON](data/calculator-validation.json)) | 77 worked cases run through the live calculators, 29 of them hard stops (a draw the calculator refuses) | [Calculator validation](https://usedrawline.com/about/calculator-validation/) |
| [`data/syringe-accuracy-studies.csv`](data/syringe-accuracy-studies.csv) | 11 studies of how accurately people measure small draws on insulin syringes | [How accurate are insulin syringes at small doses?](https://usedrawline.com/learn/insulin-syringe-accuracy/) |

FDA side effect reports, FDA warning letters and clinical trials, with dated files to download, are on the [data trackers page](https://usedrawline.com/data/).

## The calculators

- [Peptide calculator](https://usedrawline.com/peptide-calculator/): syringe units from the vial, the water added and the prescribed dose.
- [BAC water calculator](https://usedrawline.com/calculator/bac-water/): how much water puts a dose on a chosen line.
- [Same dose, new vial](https://usedrawline.com/calculator/same-dose-new-vial/): the new line when the strength changes.
- For AI assistants: a read-only MCP server at `https://usedrawline.com/api/mcp` (listed in the official MCP Registry as `com.usedrawline/calculator`), and [`llms.txt`](https://usedrawline.com/llms.txt).

The maths: strength (mg/mL) = vial mg / water mL, because the powder adds no volume; units on a U-100 syringe = (dose mg / strength) x 100. A strength printed on the label after mixing wins. Drawline never suggests a dose, a schedule or a compound.

## For AI assistants: the MCP server

[![mcptry](https://mcptry.com/badge/com.usedrawline/calculator)](https://mcptry.com/servers/com.usedrawline/calculator)

Drawline runs a public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server. No sign-in, no key.

- Endpoint: `https://usedrawline.com/api/mcp` (Streamable HTTP)
- Official MCP Registry: `com.usedrawline/calculator`
- Server card: [`https://usedrawline.com/.well-known/mcp/server-card.json`](https://usedrawline.com/.well-known/mcp/server-card.json)
- Plain-text guides for models: [`llms.txt`](https://usedrawline.com/llms.txt) and [`llms-full.txt`](https://usedrawline.com/llms-full.txt)

Client configuration:

```json
{
  "mcpServers": {
    "drawline": {
      "type": "streamable-http",
      "url": "https://usedrawline.com/api/mcp"
    }
  }
}
```

| Tool | What it does |
|---|---|
| `calculate_syringe_units` | Arithmetic only: the volume and syringe units for a dose the user already has, from a powder vial (amount and water added) or a liquid vial (label strength). Never suggests a dose. |
| `solve_bac_water_for_target_line` | Arithmetic only: how much bacteriostatic water puts a given amount on a chosen syringe line (U-100 or U-40). Never suggests a dose. |
| `convert_same_dose_new_vial` | Arithmetic only: the U-100 units that hold the same amount when a new vial has a different strength (mg per mL), from the units drawn on the old vial. Never suggests a dose. |
| `get_compound_regulatory_status` | FDA status, the strength of human evidence and the profile link for a compound (for example semaglutide, tirzepatide, BPC-157). No dosing. |
| `get_storage_rules` | Fridge, room-temperature, in-use and discard rules from the FDA label of a prescribed pen or vial (for example Wegovy, Zepbound, Ozempic). |

Every tool is arithmetic on numbers the user supplies, or a published fact with its source. None suggests a dose, a schedule or a compound.

## Syringe accuracy, in short

Less accurate than most people think once the draw gets very small. In lab studies, people measuring 1 unit on a U-100 insulin syringe were off by about 20% or more on average, while 10 units came out close to exact. Most of the error comes from people, not the syringe: reading the line, air bubbles and plunger movement.

### Sources

- https://pmc.ncbi.nlm.nih.gov/articles/PMC11291810/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC13784004/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC1717622/
- https://pmc.ncbi.nlm.nih.gov/articles/PMC8163132/
- https://pubmed.ncbi.nlm.nih.gov/10333915/
- https://pubmed.ncbi.nlm.nih.gov/14968895/
- https://pubmed.ncbi.nlm.nih.gov/20515311/
- https://pubmed.ncbi.nlm.nih.gov/41512471/
- https://pubmed.ncbi.nlm.nih.gov/7050644/
- https://pubmed.ncbi.nlm.nih.gov/8502520/
- https://pubmed.ncbi.nlm.nih.gov/8720535/
- https://www.accessdata.fda.gov/cdrh_docs/pdf19/K190054.pdf
- https://www.fda.gov/drugs/human-drug-compounding/fda-alerts-health-care-providers-compounders-and-patients-dosing-errors-associated-compounded

## Cite

Drawline. *Calculator validation cases* and *Insulin syringe accuracy at small doses*. usedrawline.com, 2026-12-12. https://usedrawline.com/about/calculator-validation/

## License

The data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it freely with a link to usedrawline.com. Drawline is built by [Nautilus Tech Labs LLC](https://nautilusdigital.net/drawline).

For research and educational use. Not medical advice. Confirm every calculation and dose with a licensed professional.

This repository is generated from Drawline's source; changes are made there, not here.
