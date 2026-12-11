# Drawline: open calculator validation and syringe accuracy data

**Drawline** ([usedrawline.com](https://usedrawline.com/)) is a free, independent peptide and GLP-1 reconstitution calculator, vial tracker and reference. It is not the `drawLine()` method found in graphics and plotting libraries.

This repository publishes the data behind two of Drawline's pages, so anyone can check the arithmetic and cite the evidence.

| File | What it is | On the site |
|---|---|---|
| [`data/calculator-validation.csv`](data/calculator-validation.csv) ([JSON](data/calculator-validation.json)) | 77 worked cases run through the live calculators, 29 of them hard stops (a draw the calculator refuses) | [Calculator validation](https://usedrawline.com/about/calculator-validation/) |
| [`data/syringe-accuracy-studies.csv`](data/syringe-accuracy-studies.csv) | 11 studies of how accurately people measure small draws on insulin syringes | [How accurate are insulin syringes at small doses?](https://usedrawline.com/learn/insulin-syringe-accuracy/) |

## The calculators

- [Peptide calculator](https://usedrawline.com/peptide-calculator/): syringe units from the vial, the water added and the prescribed dose.
- [BAC water calculator](https://usedrawline.com/calculator/bac-water/): how much water puts a dose on a chosen line.
- [Same dose, new vial](https://usedrawline.com/calculator/same-dose-new-vial/): the new line when the strength changes.
- For AI assistants: a read-only MCP server at `https://usedrawline.com/api/mcp` (listed in the official MCP Registry as `com.usedrawline/calculator`), and [`llms.txt`](https://usedrawline.com/llms.txt).

The maths: strength (mg/mL) = vial mg / water mL, because the powder adds no volume; units on a U-100 syringe = (dose mg / strength) x 100. A strength printed on the label after mixing wins. Drawline never suggests a dose, a schedule or a compound.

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

Drawline. *Calculator validation cases* and *Insulin syringe accuracy at small doses*. usedrawline.com, 2026-12-11. https://usedrawline.com/about/calculator-validation/

## License

The data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it freely with a link to usedrawline.com. Drawline is built by [Nautilus Tech Labs LLC](https://nautilusdigital.net/drawline).

For research and educational use. Not medical advice. Confirm every calculation and dose with a licensed professional.

This repository is generated from Drawline's source; changes are made there, not here.
