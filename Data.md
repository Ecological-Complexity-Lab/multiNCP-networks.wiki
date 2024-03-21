This project includes data from Norwood farm project (Pocock et al (2012), https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/1365-2664.14007#jpe14007-bib-0042). The data contains information on species and their interaction in different habitats. 

## Raw Data
The raw data consists of three files:

* "Data/PLANT_HABITAT3.csv": this file contains information on plant abundances in each habitat. The file format:


| lower                  | C   | CSF | GM  | LP  | LU | MH  | NH  | NL | PP  | RG  | ST | W   |
|------------------------|-----|-----|-----|-----|----|-----|-----|----|-----|-----|----|-----|
| 01PLANT.Ash            | 0   | 0   | 0   | 28  | 0  | 28  | 28  | 0  | 0   | 28  | 28 | 28  |
| 01PLANT.Autumn Hawkbit | 0   | 0   | 54  | 0   | 0  | 0   | 54  | 0  | 162 | 54  | 0  | 0   |
| 01PLANT.Bindweed sp    | 0   | 0   | 18  | 18  | 0  | 18  | 18  | 0  | 18  | 54  | 0  | 18  |
| 01PLANT.Black Bindweed | 22  | 22  | 0   | 0   | 11 | 0   | 11  | 0  | 0   | 0   | 0  | 0   |
| 01PLANT.Blackthorn     | 110 | 0   | 110 | 110 | 0  | 220 | 110 | 0  | 0   | 110 | 0  | 110 |
| 01PLANT.Bluebell       | 0   | 0   | 0   | 0   | 0  | 8   | 0   | 0  | 0   | 0   | 0  | 16  |


* "Data/nore2.csv": this file contains information on the interaction between species, and abundances (scaled up to the area of transect) of the upper trophic group in each habitat and month. The file format:

| lower                  | upper                      | fortotals | habitat | round |
|------------------------|----------------------------|-----------|---------|-------|
| 01PLANT.Charlock       | 02FV.Tetramesa sp          | 747.57433 | C       | 13    |
| 01PLANT.Charlock       | 02FV.Andrena dorsata       | 747.57433 | C       | 13    |
| 01PLANT.Sow-thistle sp | 02FV.Sphaerophoria scripta | 747.57433 | C       | 16    |
| 01PLANT.Sow-thistle sp | 02FV.Helophilus pendulus   | 747.57433 | C       | 16    |
