# Inat_Images

> **Want to try something new?** For new projects, we recommend [inatimgR](https://github.com/ghuertaramos/inatimgR), a new implementation of this workflow as an R package with an optional AI skill. It queries the iNaturalist API directly, downloads images from AWS Open Data by default, and adds candidate previews, observation quotas after filtering, individual photo license checks, an option to download all eligible photos per observation, and detailed download logs. See its [README](https://github.com/ghuertaramos/inatimgR#readme) and [usage guide](https://github.com/ghuertaramos/inatimgR/blob/main/vignettes/getting-started.md) for installation and examples.

#### [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4725851.svg)](https://doi.org/10.5281/zenodo.4725851) 

Script to download images from inaturalist.org

1.- Clone this repository using `git clone https://github.com/ghuertaramos/Inat_Images.git` or download directly clicking [here](https://github.com/ghuertaramos/Inat_Images/archive/refs/heads/master.zip)

2.- Make a species list on a *csv* file named *species.csv* (see the sample file [here](./species.csv))

![](./samples/list.png)

3.- Run the script on the command line.
```bash
Rscript inat_images.R -args
```
 (You must have R, *rinat* and *optparse* packages installed, the script tries to install and load the packages,  but if you have a problem install them manually). Check default parameters, the available flags are the following: 

```bash
Rscript inat_images.R [-h HELP] [-i INPUT] [-o OBSERVATIONS] [-q QUALITY] [-l LICENSE] [-s SIZE]
              [-y YEAR] [-m MONTH] [-d DAY] [-b BOUNDS] [-f FOLDER] [-output OUTPUT]
```
`-i` `--input` - Path to the input CSV file containing species data [default -- species.csv].

`-h` `--help` - Show **help** message and exit.

`-o` `--observations` - The maximum number of results to return [default -- `100`], limited to 10000, keep in mind this is before filtering.

`-q` `--quality`  - **Quality grade** [default -- `Research`].

- `Research` - Includes only research-grade observations (ID agreed by two or more iNaturalist users).

- `Casual` - Includes only casual-grade observations.

- `All_Q`      -  Includes "Research-grade", "Needs ID" and "Casual" observations.

`-l`  `--license`  - **License type** [default -- `NonCC`].

- `Wikicommons` - includes only photos with a license acceptable to WikiCommons  (i.e., CC-0, CC-BY, CC-BY-SA). Unfortunately, this filter greatly decreases the amount of pictures you can retrieve, since most images have a "CC-BY-NC" license.
- `NonCC` - Exclude only the strict string "CC"; keep all CC variants (CC0, CC-BY, CC-BY-NC, …)
- `All_L`  - Downloads all license types.

`-s`  `--size`  - **Image size** [default -- `Medium`].

- `Small`  - Maximum width or length = 240px.
- `Medium`  - Maximum width or length =500px.
- `Large`  - Maximum width or length =1024px.
- `Original`  - Maximum width or length =2048px.

`-a` `--annotation` - Filter by annotation. [default --  `None`].
Provide a vector of two IDs:
The first ID corresponds to the annotation term (e.g., Life Stage, Sex, etc.).
The second ID corresponds to the annotation value (e.g., Adult, Flowering, etc.).
Example: `-a` 1,2 filters for "Life Stage = Adult".
For more details about annotations and their IDs, see this guide on [iNaturalist](https://forum.inaturalist.org/t/how-to-use-inaturalists-search-urls-wiki-part-2-of-2/18792#heading--annotations).

`-y` `--year`  - Return observations for a given **year** (can only be one year) [default --  `None`].

`-m` `--month` - Return observations for a given **month**, must be numeric, 1-12 [default -- `None`].

`-d` `--day`   - Return observations for a given **day** of the month, 1-31 [default -- `None`].

`-b` `--bounds`  - A txt file with a **"box"** of longitude (-180 to 180) and latitude (-90 to 90). See [bounds.txt](./bounds.txt) sample file [default -- `None`].

`-f` `--folder` - Path to the output folder where images will be stored [default -- images].

`-output` `--output` - Path to the output CSV file for storing the results [default -- inat_data.csv].
***

Examples:

```bash
Rscript inat_images.R -o 2000 -q All_Q -l Wikicommons
```

Query for a maximum of 2000 research grade observations and then filter the results to download only images with a license compatible with Wikicommons

```bash
Rscript inat_images.R -o 500 -l All_l -y 2015 -b bounds.txt
```

Query for a maximum of 500 research grade observations, including all license types, from the year 2015 and use the coordinates on *bounds.txt* to filter results 

```bash
Rscript inat_images.R -q Casual -a 12,15 -output flower_buds.csv
```
Query for Casual-grade observations with specific annotations (e.g., flower buds) and save observations lst to custom file.
***

4.- If everything goes well you should have a folder for each species from your list

![](./samples/folders.png)

5.- Image file names are formatted as follows: `species_user_license_observation-id.jpeg`

![](./samples/images.png)

6.- A file *inat_data.csv* with the results of your query will be saved, this files includes various information like :species, date, url, coordinates, user, etc.

# Notes


Depending on the intended use of the images, be aware of license properties and limitations, some licenses require attribution, asking the original holder for permission to reuse, etc. See [creativecommons]( https://creativecommons.org/licenses/?lang=en) and [iNaturalist help page](https://www.inaturalist.org/pages/help)  for more information.

In order to comply with iNaturalist [citation policy](https://www.inaturalist.org/pages/help#cite), it is important to include in your publication some sort of table/appendix with a link to each of the  observations. You could base the table on the *inat_data.csv* output file.

The script has a time delay to be able to comply with iNaturalist query limits. The INaturalist API is set to a max of 100 requests per minute,  though it is recommended to reduce usage to 60 requests per minute or lower. There is a hard limit of 10,000 observations with the  per species per query.  Be aware that bulk download may severely impact server usage.  Downloading over 5 GB of media per hour or 24 GB of media per day may  result in a permanent block. Consider supporting [iNaturalist.org](https://www.inaturalist.org/donate?utm_medium=web&utm_source=iNaturalist)

Annotations are not very common across iNaturalist observations.
The script downloads images based on observation IDs, and only the first image of an observation is retrieved. This means the downloaded image may not correspond to the requested annotation.

License Filtering: The `-o` option specifies the maximum number of observations to query, but if you apply the license filter, the final results will be fewer than the maximum. To get an approximate number of desired results after filtering, you should set a higher value for `-o`.

# Citations


Guillermo Huerta-Ramos, & Roman Luštrik.  (2025, Oct 19). Inat_Images: v.1.2 (Version 1.2). Zenodo.  http://doi.org/10.5281/zenodo.4725851


Vijay Barve & Edmund Hart (2024). rinat: Access iNaturalist data through APIs. R package version 0.1.9.
