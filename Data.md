This project includes data from Norwood farm project (Pocock et al (2012), https://doi.org/10.5061/dryad.3s36r118). The data contains information on species and their interaction in different habitats. 

## Raw Data
The raw data consists of four files:

* `Data/Raw_data/PLANT_HABITAT3.csv`: this file contains information on plant abundances in each habitat. The file format:


| lower                  | C   | CSF | GM  | LP  | LU | MH  | NH  | NL | PP  | RG  | ST | W   |
|------------------------|-----|-----|-----|-----|----|-----|-----|----|-----|-----|----|-----|
| 01PLANT.Ash            | 0   | 0   | 0   | 28  | 0  | 28  | 28  | 0  | 0   | 28  | 28 | 28  |
| 01PLANT.Autumn Hawkbit | 0   | 0   | 54  | 0   | 0  | 0   | 54  | 0  | 162 | 54  | 0  | 0   |
| 01PLANT.Bindweed sp    | 0   | 0   | 18  | 18  | 0  | 18  | 18  | 0  | 18  | 54  | 0  | 18  |
| 01PLANT.Black Bindweed | 22  | 22  | 0   | 0   | 11 | 0   | 11  | 0  | 0   | 0   | 0  | 0   |
| 01PLANT.Blackthorn     | 110 | 0   | 110 | 110 | 0  | 220 | 110 | 0  | 0   | 110 | 0  | 110 |
| 01PLANT.Bluebell       | 0   | 0   | 0   | 0   | 0  | 8   | 0   | 0  | 0   | 0   | 0  | 16  |


* `Data/Raw_data/nore2.csv`: this file contains information on the interaction between species, abundances of the upper trophic group in each habitat and month (scaled up to the area of transect). The file format:

| lower                  | upper                      | fortotals | habitat | round |
|------------------------|----------------------------|-----------|---------|-------|
| 01PLANT.Charlock       | 02FV.Tetramesa sp          | 747.57433 | C       | 13    |
| 01PLANT.Charlock       | 02FV.Andrena dorsata       | 747.57433 | C       | 13    |
| 01PLANT.Sow-thistle sp | 02FV.Sphaerophoria scripta | 747.57433 | C       | 16    |
| 01PLANT.Sow-thistle sp | 02FV.Helophilus pendulus   | 747.57433 | C       | 16    |

* `Data/Raw_data/service_edgelist.csv`: this file contains raw information on the potential ecosystem (dis)services provided by species. The file format:

| lower                    | upper           | weight |
|--------------------------|-----------------|--------|
| 01PLANT.zCROP Barley     | Crop production | 1      |
| 01PLANT.zCROP Lucerne    | Crop production | 1      |
| 01PLANT.zCROP Oat spring | Crop production | 1      |
| 01PLANT.zCROP Oat winter | Crop production | 1      |
| 01PLANT.zCROP Triticale  | Crop production | 1      |
| 01PLANT.zCROP Wheat      | Crop production | 1      |
| 02FV.Agriotes pallidulus | Pollination     | 1      |
| 02FV.Alysiinae sp        | Pollination     | 1      |
| 02FV.Anapausis soluta    | Pollination     | 1      |
| 02FV.Anaspis maculata    | Pollination     | 1      |
| 02FV.Anaspis pulicaria   | Pollination     | 1      |
| 02FV.Andrena dorsata     | Pollination     | 1      |
| 02FV.Andrena minutula    | Pollination     | 1      |


* `Data/Raw_data/habitatarea.csv`: contains information on the area of each habitat. The file format:

| HabitatCode | HabitatDescription                        | Area_2007 | Area_2008 |
|------------|-----------------------------------------|----------|----------|
| C          | Cereal - spring-sown barley, lucerne    | 33       | 59.8     |
| SF         | Spring fallow                           | 5.7      | 0        |
| GM         | Grass margin around arable field       | 5.5      | 0.2      |
| LP         | Ley pasture (established)              | 48.2     | 14.3     |






