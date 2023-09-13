# Home Page
## Hero Image
The page title, description, buttons and hero image can be updated in [this file](https://github.com/gbif/hp-uk-collections/blob/master/home.md)

## Blocks
Blocks can be added below the hero image. The [hosted portal documentation](https://hp-theme.gbif-staging.org/layout/compose) shows the block types that can be used (and links to the yml code)

Two files need to be updated to add a block:
1. [Examples.yml](https://github.com/gbif/hp-uk-collections/blob/master/_data/examples.yml) is where the yml code should be added
2. [Home.md](https://github.com/gbif/hp-uk-collections/blob/master/home.md) needs to be updated to add the block to the home page

# Top Navigation
The navigation can be updated in the [navigation.yml](https://github.com/gbif/hp-uk-collections/blob/master/_data/navigation.yml) file

# Specimen and Institution Filters
The filters used for the [specimen](https://data.dissco-uk.org/specimen/search) and [institution](https://data.dissco-uk.org/institution/search) pages can be updated in the [config.js](https://github.com/gbif/hp-uk-collections/blob/master/_includes/js/config.js) file (e.g. this is where you could add a filter to exclude an institution from the portal if they were to request this)

# CSS
CSS can be changed [here](https://github.com/gbif/hp-uk-collections/blob/master/_sass/_main.scss)

# Documentation
GBIF have two places for documentation:
1. [Theme documentation](https://hp-theme.gbif-staging.org/documentation-intro)
2. [Getting Started](https://github.com/gbif/hosted-portals/tree/main/getting-started)

For help from GBIF, you can post issues in [this repo](https://github.com/gbif/hp-uk-collections/issues) or on the [hosted portal GitHub](https://github.com/gbif/hosted-portals/issues)

# Site Updates
Changes made to the github repo will appear on the [staging site](https://uk-collections.hp.gbif-staging.org/). To make them available on the [live site](https://data.dissco-uk.org/), you need to [make a release](https://docs.github.com/en/github/administering-a-repository/managing-releases-in-a-repository).

More details on updating the site can be found [here](https://github.com/gbif/hosted-portals/tree/main/getting-started).
