# OpenSidewalkMap, <CITYNAME>Curitiba<CITYNAME> node

<!-- TODO: README SHALL BE GENERATED AUTOMATICALLY -->

Main project repository: https://github.com/kauevestena/opensidewalkmap

Codebase Repository: https://github.com/kauevestena/oswm_codebase

OSWM is a project intended to be a full-fledged inventory solution for the management of pedestrian network data, using only open data, basically OpenStreetMap data!

It is a *decentered* and *modular* project, fully GitHub hosted and maintained!

By *decentered* we mean that each city/region is stored in a separate repository, (inspired by https://equalstreetnames.org/ which uses the same concept)

By *modular* we mean that each node has several apps, each intended to
accomplish a task in pedestrian-network data management:

<!-- TODO: GENERATE AUTOMATICALLY THE DESCRIPTION OF THE MODULES  -->

* Webmap: an interactive cartographic representation of the data;
* Accessible Routing: static distance, wheelchair, blind/low-vision, and
  older/reduced-mobility routing profiles with directional precomputed grades;
* Hazard Analysis: profile-specific screening from OSM kerb, tactile, surface,
  cross-slope, barrier, and longitudinal-slope evidence;
* Dashboard: featuring charts containing the bigger picture of the data;
* Data Quality Tool: indexing possible errors in the data, mainly invalid values on tags, which are easy to find, but still errors;
* Data Watcher: to monitor edits on data creating .rss feeds, which may have alerts if there are huge modifications, mainly deletions or possible vandalism;
* Data Hub and Acquisition: distributing node data and listing projects on
  platforms such as Tasking Manager, MapRoulette, and Pic4Review.

Routing and hazard terrain context uses the globally available Copernicus DEM
2021 Cloud Optimized GeoTIFFs from the AWS Open Data Registry. GLO-30 is the
preferred source and GLO-90 is the worldwide fallback. These are surface models
used as contextual terrain evidence, not surveyed sidewalk or cross slope.

## Creating a new node

1. Create a repository from this template. Set the city name, `CITY_SHORTNAME`, boundary settings, GitHub owner and repository in `config.py`.
2. Follow the [local setup instructions](https://github.com/kauevestena/oswm_codebase#local-development) to install the build engine. From the new node root, preview `python oswm_codebase/node_outputs.py --root . reset-node`. Run it with `--apply` to clear inherited Curitiba products, then commit the cleanup and your configuration.
3. For a local preview, run `bash oswm_codebase/runners/daily.sh`. The first run creates the boundary and Geofabrik city checkpoint.
4. Add your city to the [OSWM index map](https://github.com/kauevestena/opensidewalkmap#add-or-update-a-node) and assign an unused day in its quarterly refresh table. Use the same ID as `CITY_SHORTNAME`.
5. In **Settings → Pages**, set the source to **GitHub Actions**. The template includes `.github/workflows/pages.yml`.
6. Run **data_daily_updating**. It builds the first publication and dispatches **deploy_pages**. Verify the result at `https://<owner>.github.io/<repository>/`.

### Organization repositories

An organization owner may first need to allow Pages publication:

1. Open the organization **Settings**.
2. Go to **Member privileges**.
3. Under **Pages creation**, allow **Public** Pages sites and save.
4. Return to the repository's **Settings → Pages** and select
   **GitHub Actions**.

This is a required one-time repository bootstrap step. A workflow's
`GITHUB_TOKEN` may have `pages: write` permission but still be unable to
create the Pages site for a new organization repository. In that case,
`actions/configure-pages` fails with
`Resource not accessible by integration`. Enable Pages in the repository
settings, then rerun the failed deployment; no replacement workflow is needed.
